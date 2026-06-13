# Spine Animation Controller — Examples

## Reel stop → symbol win (event-driven chain)

```typescript
// ReelView.ts
async playAnticipationThenWin(winAnim: string): Promise<void> {
    await this.waitForSpineEvent('reel_stop_anticipation');
    await this.playOverlay(winAnim, true); // loop on track 1
}

private waitForSpineEvent(eventName: string): Promise<void> {
    return new Promise((resolve) => {
        if (!this.spine?.skeletonData) {
            resolve();
            return;
        }
        this.spine.setEventListener((_entry, event) => {
            if (event.data.name !== eventName) return;
            this.spine.setEventListener(null);
            resolve();
        });
    });
}

private playOverlay(name: string, loop: boolean): Promise<void> {
    return new Promise((resolve) => {
        if (!this.spine.findAnimation(name)) {
            resolve();
            return;
        }
        if (loop) {
            this.spine.setAnimation(1, name, true);
            resolve();
            return;
        }
        this.spine.setCompleteListener((entry) => {
            if (entry.trackIndex !== 1) return;
            this.spine.setCompleteListener(() => { });
            this.spine.clearTrack(1);
            resolve();
        });
        this.spine.setAnimation(1, name, false);
    });
}
```

## Match existing project pattern (transition → idle)

From `Utils.playTransitionAnim` — wrap for Promise:

```typescript
static playTransitionAnimAsync(
    skeleton: sp.Skeleton,
    transition: string,
    idle: string,
): Promise<void> {
    return new Promise((resolve) => {
        if (!skeleton?.findAnimation(transition)) {
            resolve();
            return;
        }
        skeleton.setCompleteListener(() => {
            skeleton.setCompleteListener(() => { });
            if (skeleton.findAnimation(idle)) {
                skeleton.setAnimation(0, idle, true);
            }
            resolve();
        });
        skeleton.setAnimation(0, transition, false);
    });
}
```

## Controller sequence (TableView-style extra phase)

```typescript
async enterExtraPhase(): Promise<void> {
    await this.tableView.playTransitionToExtra(); // Promise wrapper around setCompleteListener chain
    EventBus.emit(GameEvents.BINGO_EXTRA_PHASE_START, { purchased: 0, max: 12 });
    await this.logoView.playTransitionToExtraIdle();
}
```

## Wrong vs right — track usage

```typescript
// WRONG — kills idle loop on track 0
this.spine.setAnimation(0, 'symbol_win_burst', false);

// RIGHT — overlay on track 1, idle keeps playing on track 0
this.spine.setAnimation(1, 'symbol_win_burst', false);
```
