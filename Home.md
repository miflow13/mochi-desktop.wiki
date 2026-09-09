Mochi 🌱 Wiki
A tiny friend for your Linux desktop.

Mochi is a small pixel-art Linux desktop companion built to feel like a quiet little creature living on the desktop rather than a dashboard, widget, or chatbot.

The project is currently in Phase 2 — Make Mochi Feel Alive. The focus is interaction quality, animation continuity, input reliability, and preparing a stable public alpha.

What Mochi is
Mochi is designed to be:

cute, expressive, and unobtrusive
lightweight enough to leave running
responsive to clicks, dragging, sleep/wake actions, and contextual actions
visually consistent pixel art with crisp nearest-neighbor rendering
Linux-native, with Fedora + GNOME as the primary development environment
The project intentionally keeps the creature core small. Systems such as health, hunger, XP, shops, accessories, and deeper progression belong to later phases, not the current alpha foundation.

Wiki map
[Getting Started](https://github.com/miflow13/mochi-desktop/blob/main/docs/wiki/Getting-Started.md) — install the development checkout, launch Mochi, run tests, and understand Wayland expectations
[Current Development Status](https://github.com/miflow13/mochi-desktop/blob/main/docs/wiki/Current-Development-Status.md) — dated handoff snapshot, current WIP, checkpoint history, and next-session priorities
[Architecture and Tech Stack](https://github.com/miflow13/mochi-desktop/blob/main/docs/wiki/Architecture-and-Tech-Stack.md) — runtime, modules, rendering, packaging, and platform assumptions
[Interaction Core](https://github.com/miflow13/mochi-desktop/blob/main/docs/wiki/Interaction-Core.md) — the behaviors that define the public-alpha creature experience
[Animation and Art Pipeline](https://github.com/miflow13/mochi-desktop/blob/main/docs/wiki/Animation-and-Art-Pipeline.md) — assets, manifests, spritesheets, timing, and PixelLab/Pixelorama workflow
[Development and Testing](https://github.com/miflow13/mochi-desktop/blob/main/docs/wiki/Development-and-Testing.md) — development loop, validation gates, debugging, and release discipline
[Troubleshooting and Regressions](https://github.com/miflow13/mochi-desktop/blob/main/docs/wiki/Troubleshooting-and-Regressions.md) — known failure modes and what to check when Mochi becomes stuck
[Contributing and Issues](https://github.com/miflow13/mochi-desktop/blob/main/docs/wiki/Contributing-and-Issues.md) — issue-writing guidance, contribution scope, and acceptance criteria
[Roadmap and Public Alpha](https://github.com/miflow13/mochi-desktop/blob/main/docs/wiki/Roadmap-and-Public-Alpha.md) — current priorities, alpha definition of done, and later roadmap
[Project Philosophy](https://github.com/miflow13/mochi-desktop/blob/main/docs/wiki/Project-Philosophy.md) — the design rules that protect Mochi's identity and reliability
Current development focus
The interaction core is the immediate priority:

IDLE
├── click → SQUISH → IDLE
├── double-click → HEART → IDLE
├── ambient → TYPING → IDLE
├── context menu → WALK / SLEEP / EMOTE / COMPUTER
└── PICKUP → HELD / DRAG → PUT_DOWN → IDLE
The most important rule underneath every interaction is simple:

Mochi must always recover and remain interactable.

Every temporary animation state needs a deterministic exit path. Direct user input takes priority over ambient behavior. A feature is not complete if it looks correct but leaves Mochi unable to click, drag, right-click, wake, or return to idle.

Canonical visual rules
Mochi's runtime art uses a fixed pixel-art presentation:

128×128 logical runtime canvas
bottom-center anchoring
transparent RGBA artwork
nearest-neighbor scaling only
integer scale factors where possible
cached frames rather than decoding PNGs every animation tick
one canonical visual design; legacy artwork must not reappear through fallback paths
Primary development environment
Fedora Linux
GNOME
Wayland-first desktop environment
XWayland where GNOME/Wayland restrictions require it
Python 3
GTK4 / PyGObject
Cairo rendering
Repository status note
Mochi is under active development, and local development work may temporarily be ahead of the default branch. Treat the current branch, issue tracker, test results, and explicit checkpoint commits as the authoritative source when debugging an in-progress feature.

The repository README currently identifies the project as 0.2.0-alpha, while package metadata may still report an earlier package version. Reconcile release metadata before the public alpha rather than assuming either string alone is authoritative.

Development discipline
For runtime work, use this loop:

one meaningful change
→ focused tests
→ full test suite
→ live visual/input test
→ clean Git checkpoint
→ next change
Avoid stacking unrelated refactors, art migrations, and interaction changes in one dirty working tree.

Quick links
Main repository: https://github.com/miflow13/mochi-desktop
Issues: https://github.com/miflow13/mochi-desktop/issues
Regression watchlist: ../../REGRESSION_WATCHLIST.md
Mochi's goal is not to do everything. The goal is to feel alive, dependable, and pleasant to share a desktop with. 🌱