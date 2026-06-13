---
name: slot-timeline-and-performance
description: Orchestrates slot main-loop timeline (Idle → Spin → Reel Stop → Win Lines → Balance) with async/await, 60fps reel performance, cc.NodePool symbol pooling, win-line flash/loop rendering, and skip/timeout interrupts. Use when implementing or reviewing spin flow, reel controllers, symbol pools, win-line presentation, turbo/skip, or network timeout during spin.
---

# Slot Timeline & Performance

Apply when building or reviewing **slot reel** gameplay in this Cocos Creator 3.8.x project (MVC: Model = server data only; View = passive visuals; Controller = async orchestrator). Cross-reference [spine-animation-controller](../spine-animation-controller/SKILL.md) for Spine Promise APIs.

## Core Rules

1. **Timeline Sequence**: Maintain a strict asynchronous flow for the main game loop: `Idle` -> `Request Spin` -> `Receive Data` -> `Reel Spin` -> `Reel Stop (with easing/anticipation)` -> `Win Check & Line Showing` -> `Big Win/Feature Trigger (if any)` -> `Update Balance` -> `Idle`. Use `async/await` to avoid callback hell.
2. **Performance First**: Since slot games require fluid 60fps reel spins, ensure any code inside `update(dt)` is highly optimized or avoided entirely by leveraging `cc.tween` and Spine timelines.
3. **Symbol Pooling**: For the rolling effect (blur symbols, infinite scrolling), use Node Pooling (`cc.NodePool`) for Symbol nodes instead of instantiating new nodes continuously.
4. **Win Line Rendering**: Separate logic for:
   - All-lines flash: Quick flash of all winning lines simultaneously.
   - Single-line loop: Cycling through each winning line one by one, playing the Spine `win_loop`.
5. **Edge-Case & Interrupts**: Provide a mechanism (Fast-forward/Skip) to immediately force Spine animations and Tweens to their final state if the player skips. Handle network timeouts gracefully by maintaining the continuous spin loop state.

## Architecture

| Layer | Responsibility |
|-------|----------------|
| **Model** | `SpinResult`, paylines, balance — no Cocos/Spine |
| **Controller** | Single `runSpinSequence()` async pipeline; owns skip flag + abort |
| **View** | `ReelView`, `SymbolView`, `WinLineView` — Promise methods only |

Communicate via `EventBus` (`GameEvents` in `assets/resources/Share/Scripts/GameTypes.ts`). Controller **never** calls `setAnimation` directly.

## 1. Timeline Sequence

### State enum (slot-specific)

Extend or parallel existing `GameState` with reel phases:

```typescript
enum SlotPhase {
    Idle = 'Idle',
    RequestSpin = 'RequestSpin',
    ReceiveData = 'ReceiveData',
    ReelSpin = 'ReelSpin',
    ReelStop = 'ReelStop',
    WinCheck = 'WinCheck',
    BigWinOrFeature = 'BigWinOrFeature',
    UpdateBalance = 'UpdateBalance',
}
```

### Controller pipeline — one async method, no nested callbacks

```typescript
async runSpinSequence(): Promise<void> {
    if (this._busy) return;
    this._busy = true;
    this._skipRequested = false;

    try {
        this.setPhase(SlotPhase.RequestSpin);
        if (!this.model.canSpin()) return;

        this.model.deductBet();
        EventBus.emit(GameEvents.UI_UPDATE_BALANCE);

        this.setPhase(SlotPhase.ReelSpin);
        this.reelView.startSpinLoop(); // infinite blur scroll — no await yet

        this.setPhase(SlotPhase.ReceiveData);
        const result = await this.requestSpinWithTimeout(); // reels keep spinning

        this.setPhase(SlotPhase.ReelStop);
        await this.reelView.stopReels(result.stops, { turbo: this.isTurbo });

        this.setPhase(SlotPhase.WinCheck);
        if (result.hasWin) {
            await this.winLineView.playAllLinesFlash(result.lines);
            await this.winLineView.playSingleLineLoop(result.lines);
        }

        if (result.bigWin || result.feature) {
            this.setPhase(SlotPhase.BigWinOrFeature);
            await this.featureView.play(result);
        }

        this.setPhase(SlotPhase.UpdateBalance);
        this.model.applyWin(result);
        EventBus.emit(GameEvents.UI_UPDATE_BALANCE);
    } catch (err) {
        this.handleSpinFailure(err);
    } finally {
        this.setPhase(SlotPhase.Idle);
        this._busy = false;
        EventBus.emit(GameEvents.SPIN_COMPLETE);
    }
}
```

Rules:
- Each phase `await`s View Promises before advancing — never `scheduleOnce` chains in Controller.
- `startSpinLoop()` begins **before** network call so reels spin during latency.
- Guard `_busy` to block double-tap spin.
- Use `_active` flag in View (see `CheckResultState`) to bail async work on forced exit.

## 2. Performance First

### Do NOT use `update(dt)` for reel motion

| Use instead | For |
|-------------|-----|
| `cc.tween` + easing | Reel strip Y offset, stop bounce, anticipation nudge |
| Spine loop on Track 0 | Blur symbol strip, reel frame FX |
| `scheduleOnce` (stagger only) | Per-reel stop delay — not per-frame position |

### `update(dt)` allowed only when

- Reading input (skip tap) — O(1), no allocations
- Delegating to engine systems already required

### Reel stop easing (View)

```typescript
// ReelView — tween to final offset, not manual dt accumulation
tween(this.stripNode)
    .to(stopDuration, { position: finalPos }, { easing: 'quintOut' })
    .call(() => resolve())
    .start();
```

Anticipation: short reverse tween or Spine one-shot on Track 1 before final stop (see spine skill).

### Anti-patterns

- Per-frame `instantiate` / `destroy` during spin
- String concat or array spread inside `update`
- `findAnimation` or JSON parse per frame
- Magic `scheduleOnce` durations instead of Spine complete listeners for state gates

## 3. Symbol Pooling

Use `cc.NodePool` for rolling blur symbols. Reference pattern: `ListView.ts` (`itemStorage`).

```typescript
@ccclass('SymbolPool')
export class SymbolPool {
    private pool = new NodePool('Symbol');
    constructor(private prefab: Prefab, prewarm = 20) {
        for (let i = 0; i < prewarm; i++) this.pool.put(instantiate(this.prefab));
    }
    acquire(): Node {
        return this.pool.size() > 0 ? this.pool.get()! : instantiate(this.prefab);
    }
    release(node: Node): void {
        node.removeFromParent();
        this.pool.put(node);
    }
}
```

Reel strip rules:
- Fixed visible window (e.g. 3 rows + 2 buffer) — recycle nodes when they scroll off-screen
- `release()` on strip reset; never `destroy()` during gameplay
- Set symbol id via View method (`setSymbolId(id)`), not re-instantiate

## 4. Win Line Rendering

Keep **two separate View methods** — do not merge flash and loop.

### All-lines flash

Quick simultaneous highlight; short fixed duration or one-shot Spine burst:

```typescript
async playAllLinesFlash(lines: PaylineWin[]): Promise<void> {
    this.showLines(lines); // enable all line overlays + symbol highlights
    EventBus.emit(GameEvents.AUDIO_PLAY_SFX, { key: SoundEvents.SFX_WIN_LINE });
    await Promise.all(lines.map(l => this.symbolAt(l.positions).playWinBurst())); // Track 1 overlay
    await this.delayOrSkip(0.4);
    this.hideAllLines();
}
```

### Single-line loop

Cycle each line; base idle on Track 0, `win_loop` on winning symbols:

```typescript
async playSingleLineLoop(lines: PaylineWin[]): Promise<void> {
    for (const line of lines) {
        if (this.skipRequested) break;
        this.showLine(line);
        await Promise.all(line.positions.map(p =>
            this.symbolAt(p).playWinLoop('win_loop') // loop on Track 1
        ));
        await this.delayOrSkip(1.2);
        this.hideLine(line);
    }
    this.clearAllWinTracks();
}
```

Controller order: **flash first**, then **loop** (or skip loop in turbo — flash only).

## 5. Edge-Case & Interrupts

### Skip / fast-forward registry

Centralize in Controller; View exposes `forceComplete()`:

```typescript
requestSkip(): void {
    this._skipRequested = true;
    this.reelView.forceComplete();
    this.winLineView.forceComplete();
    this.featureView.forceComplete();
}

// ReelView.forceComplete()
forceComplete(): void {
    Tween.stopAllByTarget(this.stripNode);
    this.stripNode.setPosition(this._finalPos);
    this.spine.timeScale = 1;
    this.spine.clearTrack(1);
    this._stopResolve?.(); // resolve pending Promise
}
```

Turbo at spin start: skip anticipation + shorten stop tweens (pattern: `TableView` `skipRolling` / `PlaceAtFinal`).

Register skip on spin button re-tap or dedicated skip control during win presentation only.

### Network timeout — keep spin loop alive

```typescript
async requestSpinWithTimeout(ms = 15000): Promise<SpinResult> {
    const timeout = new Promise<never>((_, reject) =>
        setTimeout(() => reject(new Error('timeout')), ms)
    );
    try {
        return await Promise.race([this.network.spin(), timeout]);
    } catch (e) {
        this.reelView.stopSpinLoop(); // halt blur scroll
        EventBus.emit(GameEvents.SPIN_ERROR, { message: 'err:request_timeout' });
        this.model.refundBet();
        throw e;
    }
}
```

On error: stop reel loop → refund bet → emit `UI_UPDATE_BALANCE` → return to `Idle`. Do **not** leave reels spinning indefinitely after timeout.

Pattern reference: `WaitResultState` in `SpinRequestStates.ts`.

## Checklist

Before finishing slot timeline work:

- [ ] Single Controller `async` pipeline covers full `Idle` → `Idle` loop
- [ ] Reels spin during network wait; stop only after data received (or error)
- [ ] No heavy logic in `update(dt)` — tweens + Spine for motion
- [ ] Symbol nodes pooled via `cc.NodePool`; no per-frame instantiate
- [ ] `playAllLinesFlash` and `playSingleLineLoop` are separate View methods
- [ ] Skip forces tweens + Spine to final state and resolves Promises
- [ ] Timeout stops spin loop, refunds, emits error, returns to Idle
- [ ] View anim methods return `Promise<void>`; Spine guarded per spine skill

## Additional Resources

- Win-line and reel examples: [examples.md](examples.md)
- Spine Promise patterns: [spine-animation-controller/SKILL.md](../spine-animation-controller/SKILL.md)
