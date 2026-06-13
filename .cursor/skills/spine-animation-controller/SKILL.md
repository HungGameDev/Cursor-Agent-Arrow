---
name: spine-animation-controller
description: Controls Cocos Creator 3.8.x Spine animations (sp.Skeleton) with safe name checks, multi-track layering, event/complete listeners, and Promise-based View methods for Controller await. Use when implementing, refactoring, or reviewing Spine animation code, sp.Skeleton, setCompleteListener, setEventListener, animation state transitions, or slot symbol/reel effects.
---

# Spine Animation Controller

Apply when writing or reviewing View-layer Spine code in this slot game (MVC: Model has no Spine; View is passive; Controller orchestrates and `await`s visuals).

## Core Rules

When controlling Spine animations (`sp.Skeleton`):

1. Always check for the existence of the animation name before playing.
2. Properly handle track indexes (e.g., Track 0 for loop idle, Track 1 for overlay win effects) to avoid visual overriding.
3. Utilize Spine event listeners (`setCompleteListener`, `setEventListener`) effectively when transitioning between animation states (e.g., waiting for `reel_stop_anticipation` to complete before playing `symbol_win_loop`).
4. Ensure the View code returns a `Promise` when an animation/tween finishes, allowing the Controller to easily `await` the visual presentation before moving to the next state.

## Track Conventions

| Track | Purpose | Loop? | Cleared by |
|-------|---------|-------|------------|
| **0** | Base state — idle, spin loop, character pose | Usually `true` | `setAnimation(0, …)` replaces track |
| **1+** | Overlay — win flash, anticipation, one-shot FX | Usually `false` | `clearTrack(n)` or `setEmptyAnimation(n, …)` |

Rules:
- Never call `setAnimation(0, …)` for a one-shot overlay while Track 0 idle must keep running — use Track 1+ instead.
- After overlay finishes, clear that track so it does not block future overlays: `skeleton.clearTrack(1)` or `setEmptyAnimation(1, 0)`.
- Do not use `clearAnimation()` unless the entire skeleton should reset (stops all tracks).

## 1. Check Animation Exists

Before every `setAnimation` / `addAnimation`:

```typescript
function hasSpineAnimation(skeleton: sp.Skeleton | null, name: string): boolean {
    if (!skeleton?.skeletonData || !name) return false;
    return skeleton.findAnimation(name) != null;
}
```

On missing animation: log once with skeleton node name, resolve the Promise immediately (do not hang Controller), skip playback.

Prefer extending `common.Utils.setAnimation` / `playTransitionAnim` in `assets/resources/CoreGame/Scripts/common/Utils.ts` when the helper fits; add `findAnimation` guard if missing.

## 2. Listeners — Chaining State Transitions

### One-shot → next anim (complete)

Pattern used in this project — always clear listener after fire:

```typescript
skeleton.setCompleteListener(() => {
    skeleton.setCompleteListener(() => { });
    skeleton.setAnimation(0, idleAnim, true);
    onDone?.();
});
skeleton.setAnimation(0, transitionAnim, false);
```

### Wait for named Spine event (mid-clip)

Use when the next state must sync to an authored event, not clip end:

```typescript
skeleton.setEventListener((_entry, event) => {
    if (event.data.name !== 'reel_stop_anticipation') return;
    skeleton.setEventListener(null);
    skeleton.setAnimation(1, 'symbol_win_loop', true);
});
skeleton.setAnimation(0, 'reel_stop_anticipation', false);
```

### Anti-patterns

- Leaving stale `setCompleteListener` callbacks (causes double-fires on unrelated anims).
- Chaining with `scheduleOnce(duration)` when `setCompleteListener` or `setEventListener` is available.
- Registering listeners after `setAnimation` when order matters — register listener first, then play.

## 3. Promise-Based View API

View methods that play Spine or tween sequences **must** return `Promise<void>` so Controller can:

```typescript
await this.symbolView.playWinHighlight();
await this.reelView.playAnticipationThenStop();
EventBus.emit(GameEvents.REELS_STOPPED);
```

### Spine one-shot

```typescript
playTransition(idleAnim: string, transitionAnim: string): Promise<void> {
    return new Promise((resolve) => {
        if (!hasSpineAnimation(this.spine, transitionAnim)) {
            resolve();
            return;
        }
        this.spine.setCompleteListener(() => {
            this.spine.setCompleteListener(() => { });
            if (hasSpineAnimation(this.spine, idleAnim)) {
                this.spine.setAnimation(0, idleAnim, true);
            }
            resolve();
        });
        this.spine.setAnimation(0, transitionAnim, false);
    });
}
```

### Overlay on Track 1 (base idle keeps running)

```typescript
playWinOverlay(): Promise<void> {
    return new Promise((resolve) => {
        const anim = 'symbol_win_burst';
        if (!hasSpineAnimation(this.spine, anim)) {
            resolve();
            return;
        }
        this.spine.setCompleteListener((entry) => {
            if (entry.trackIndex !== 1) return;
            this.spine.setCompleteListener(() => { });
            this.spine.clearTrack(1);
            resolve();
        });
        this.spine.setAnimation(1, anim, false);
    });
}
```

Filter `entry.trackIndex` in shared skeletons so Track 0 completions do not resolve overlay Promises.

### Parallel visuals

```typescript
await Promise.all([
    this.playBgTween(),
    this.playSymbolWinOverlay(),
]);
```

## 4. Controller Usage

```typescript
// Controller — never touch sp.Skeleton directly
async onSpinResult(result: SpinResult): Promise<void> {
    await this.reelView.stopReels(result.stops);
    if (result.hasWin) {
        await this.winView.playWinSequence(result.lines);
    }
    this.model.setState(GameState.IDLE);
    EventBus.emit(GameEvents.SPIN_COMPLETE);
}
```

Controller **awaits** View Promises; View **does not** emit game-logic events that advance state unless instructed by Controller (EventBus for audio/VFX is fine).

## Checklist

Before finishing Spine View work:

- [ ] Every anim name guarded with `findAnimation`
- [ ] Track 0 = base loop; overlays on Track 1+
- [ ] Listeners cleared after use (`() => { }` or `null`)
- [ ] State chains use complete/event listeners, not magic delays
- [ ] Public View anim methods return `Promise<void>`
- [ ] Controller `await`s sequences before next game state

## Additional Resources

- Slot-specific transition examples: [examples.md](examples.md)
