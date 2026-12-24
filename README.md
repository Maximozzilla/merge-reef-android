# NoPop Merge Reef (Android)

A swipe-and-merge sea-creature puzzle for Android: slide the reef together, merge matching creatures into bigger ones — shell to crab to fish to octopus — and grow the legendary **Reef Dragon**. **12 levels** with target creatures, plus endless merging. Works fully offline.

## The NoPop promise

> **No ads. No popups. Just play.**
> AD-FREE GAMES AND APPS

NoPop games are **free and ad-free** — no ad banners, no popups in the
middle of your game, no accounts, no lives, no energy timers, and no
network needed. They work fully **offline** and never interrupt play to
sell you something. Merge Reef is part of the NoPop family of ad-free
games and apps; every NoPop title keeps this promise.

## Features

- **12 levels** with growing targets, from a 64-point squid to the 2048-point Reef Dragon. Finish a level to unlock the next; any unlocked level can be replayed any time.
- **Swipe to merge**: every creature slides together, and two of a kind merge into the next creature. A new creature appears after each swipe, so plan ahead.
- **Stars and best score**: up to ★★★ per level for a high-scoring run, with your best score saved on-device.
- **Undo and endless mode**: take back your last swipe if a move goes wrong, and keep merging past the target in endless mode after you win.
- **Look & feel**: a sunny coral-reef scene with a creature ladder from 🐚 to 🐉, menu and level select with stars and locks, and a small dimmed corner HUD (level, target, score, best) — no popups in the middle of the screen during play.
- **Touch-first**: swipe anywhere (arrow keys work too), haptic feedback, synthesized sounds with a mute toggle. No zoom, no scrolling, no network.

## Build

Requires JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```

This produces `build/MergeReef-v1.0.apk`.

## Install

[⬇ Download MergeReef-v1.0.apk](https://github.com/maximozzilla/merge-reef-android/releases/download/v1.0/MergeReef-v1.0.apk)
on your phone and open it. Android may ask you to allow installs from your
browser once. New games and apps are added daily at
[maximozzilla.github.io/nopop](https://maximozzilla.github.io/nopop/).

NoPop by Maximozzilla.

## How to play

1. Tap **Play** to continue at your furthest unlocked level, or choose any unlocked level from **Levels**.
2. **Swipe** up, down, left or right — every creature slides that way.
3. When two matching creatures bump, they **merge** into the next, bigger creature.
4. Reach the level's **target creature** to win stars, then keep merging in endless mode if you like.
5. If the reef fills up with no merges left, the dive ends — tap **Undo** or try again.
