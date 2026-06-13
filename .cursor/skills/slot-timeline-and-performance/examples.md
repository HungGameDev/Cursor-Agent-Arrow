# Slot Timeline & Performance — Examples

## Full Controller with skip + cancellation token

```typescript
@ccclass('SlotController')
export class SlotController extends Component {
    private _busy = false;
    private _skipRequested = false;
    private _sequenceGen = 0;

    async onSpinPressed(): Promise<void> {
        if (this._busy) {
            this.requestSkip();
            return;
        }
        await this.runSpinSequence();
    }

    requestSkip(): void {
        this._skipRequested = true;
        this.reelView.forceComplete();
        this.winLineView.forceComplete();
    }

    private async runSpinSequence(): Promise<void> {
        const gen = ++this._sequenceGen;
        this._busy = true;
        this._skipRequested = false;

        try {
            if (!this.model.canSpin()) return;

            this.model.deductBet();
            EventBus.emit(GameEvents.UI_UPDATE_BALANCE);

            this.reelView.startSpinLoop();
            const result = await this.requestSpinWithTimeout(15000);
            if (gen !== this._sequenceGen) return;

            await this.reelView.stopReels(result.stops, {
                turbo: BingoGlobal.IsTurbo || this._skipRequested,
            });
            if (gen !== this._sequenceGen) return;

            if (result.totalWin > 0) {
                await this.winLineView.playAllLinesFlash(result.lines);
                if (!this._skipRequested) {
                    await this.winLineView.playSingleLineLoop(result.lines);
                }
            }

            if (result.featureId) {
                await this.featureView.playFeature(result.featureId);
            }

            this.model.applyWin(result);
            EventBus.emit(GameEvents.UI_UPDATE_BALANCE);
        } catch (e) {
            this.model.refundBet();
            EventBus.emit(GameEvents.UI_UPDATE_BALANCE);
        } finally {
            this.reelView.stopSpinLoop();
            this._busy = false;
        }
    }
}
```

## Reel strip with NodePool recycle

```typescript
@ccclass('ReelStripView')
export class ReelStripView extends Component {
    @property(Prefab) symbolPrefab!: Prefab;
    @property(CCInteger) visibleRows = 3;
    @property(CCFloat) cellHeight = 120;

    private pool!: SymbolPool;
    private slots: Node[] = [];
    private scrollTween: Tween<Node> | null = null;
    private _finalY = 0;
    private _stopResolve: (() => void) | null = null;

    onLoad(): void {
        this.pool = new SymbolPool(this.symbolPrefab, this.visibleRows + 4);
        for (let i = 0; i < this.visibleRows + 2; i++) {
            const node = this.pool.acquire();
            this.node.addChild(node);
            node.setPosition(0, i * this.cellHeight, 0);
            this.slots.push(node);
        }
    }

    startSpinLoop(): void {
        Tween.stopAllByTarget(this.node);
        this.scrollTween = tween(this.node)
            .by(0.08, { position: new Vec3(0, -this.cellHeight, 0) })
            .call(() => this.recycleTopSymbol())
            .union()
            .repeatForever()
            .start();
    }

    stopSpinLoop(): void {
        Tween.stopAllByTarget(this.node);
        this.scrollTween = null;
    }

    stopReels(stops: number[], opts: { turbo?: boolean }): Promise<void> {
        this.stopSpinLoop();
        this._finalY = this.computeFinalOffset(stops);
        const duration = opts.turbo ? 0.15 : 0.6;

        return new Promise((resolve) => {
            this._stopResolve = resolve;
            tween(this.node)
                .to(duration, { position: new Vec3(0, this._finalY, 0) }, { easing: 'backOut' })
                .call(() => {
                    this._stopResolve = null;
                    resolve();
                })
                .start();
        });
    }

    forceComplete(): void {
        Tween.stopAllByTarget(this.node);
        this.node.setPosition(0, this._finalY, 0);
        this._stopResolve?.();
        this._stopResolve = null;
    }

    private recycleTopSymbol(): void {
        const top = this.slots.shift()!;
        const bottom = this.slots[this.slots.length - 1];
        top.setPosition(bottom.position.x, bottom.position.y + this.cellHeight, 0);
        this.slots.push(top);
        top.getComponent(SymbolView)!.setRandomBlurSymbol();
    }
}
```

## WinLineView — flash vs loop

```typescript
@ccclass('WinLineView')
export class WinLineView extends Component {
    private _skip = false;

    forceComplete(): void {
        this._skip = true;
        this.hideAllLines();
        this.unscheduleAllCallbacks();
    }

    async playAllLinesFlash(lines: PaylineWin[]): Promise<void> {
        this._skip = false;
        for (const line of lines) this.lineOverlay[line.index].active = true;
        await Promise.all(
            lines.flatMap(l => l.positions.map(p => this.grid[p].playWinBurst()))
        );
        if (!this._skip) await this.wait(0.35);
        this.hideAllLines();
    }

    async playSingleLineLoop(lines: PaylineWin[]): Promise<void> {
        for (const line of lines) {
            if (this._skip) break;
            this.lineOverlay[line.index].active = true;
            const loops = line.positions.map(p => this.grid[p].playWinLoop('win_loop'));
            if (!this._skip) await this.wait(1.0);
            await Promise.all(loops.map(p => p)); // resolve when skip clears tracks
            this.lineOverlay[line.index].active = false;
        }
    }

    private wait(sec: number): Promise<void> {
        return new Promise(r => this.scheduleOnce(r, sec));
    }
}
```

## Network timeout — continuous spin until response or error

```typescript
private async requestSpinWithTimeout(ms: number): Promise<SpinResult> {
    let timedOut = false;
    const timer = setTimeout(() => { timedOut = true; }, ms);

    try {
        const result = await this.api.spin(this.model.buildRequest());
        clearTimeout(timer);
        return result;
    } catch (e) {
        clearTimeout(timer);
        this.reelView.stopSpinLoop();
        EventBus.emit(GameEvents.SPIN_ERROR, {
            message: timedOut ? 'err:request_timeout' : 'err:network',
        });
        throw e;
    }
}
```

## Wrong vs right — timeline ownership

```typescript
// WRONG — callback hell in View; Controller loses ordering
reelView.stopReels(stops, () => {
    winView.showLines(lines, () => {
        model.updateBalance();
    });
});

// RIGHT — Controller owns sequence
await this.reelView.stopReels(stops);
await this.winLineView.playAllLinesFlash(lines);
await this.winLineView.playSingleLineLoop(lines);
this.model.applyWin(result);
```

## Wrong vs right — update(dt) reel scroll

```typescript
// WRONG — manual scroll in update allocates and drifts
update(dt: number) {
    this.offsetY -= this.speed * dt;
    this.repositionAllSymbols(); // 15 nodes × 5 reels × 60fps
}

// RIGHT — tween repeatForever + pool recycle on wrap callback
tween(strip).by(0.08, { position: v3(0, -cellH, 0) }).call(recycle).union().repeatForever().start();
```
