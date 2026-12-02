# Dynamic Island

[![iOS](https://img.shields.io/badge/iOS-17%2B-blue.svg)]()
[![Swift](https://img.shields.io/badge/Swift-5.9-orange.svg)]()
[![License](https://img.shields.io/badge/license-MIT-green.svg)]()
[![GitHub stars](https://img.shields.io/github/stars/sarangnayak/Dynamic-Island?style=social)](https://github.com/sarangnayak/Dynamic-Island)

A SwiftUI implementation of Apple's Dynamic Island — physics-driven spring animations, adaptive state transitions, and context-aware content panels.

---

## Overview

Renders a live, interactive Dynamic Island that morphs between collapsed and expanded states based on events: calls, now-playing media, timers, navigation alerts, and custom payloads.

**Key differentiator:** Custom Verlet-integrated spring solver (frame-rate-independent) + declarative event bus decoupling ViewModel from UI.

---

## Architecture

```mermaid
graph TB
    subgraph Inputs ["Events"]
        A[User Action / System Event]
        E[EventBus]
    end
    subgraph Core ["State Machine"]
        S["CurrentIslandState<br>.collapsed &#124; .expanding(Type)"]
        T[Transition Guards]
    end
    subgraph Animation ["Spring Engine"]
        V[Verlet Integrator]
        SC["SpringComposer<br>stiffness × damping"]
        MP[Morph Path Interpolator]
    end
    subgraph UI ["Presentation"]
        IC[IslandContainer]
        PANELS["Content Panels<br>call · music · timer · nav · custom"]
    end
    A --> E --> S --> T --> V --> SC --> MP --> IC --> PANELS

┌────────┬───────────────────────────────────────────────────┬────────────────────────────────┐
│ Layer  │                  Responsibility                   │              Tech              │
├────────┼───────────────────────────────────────────────────┼────────────────────────────────┤
│ Events │ Typed events, Combine pub/sub                     │ Swift protocols, Combine       │
├────────┼───────────────────────────────────────────────────┼────────────────────────────────┤
│ State  │ FSM with legal transition graph                   │ Swift enums, associated values │
├────────┼───────────────────────────────────────────────────┼────────────────────────────────┤
│ Spring │ Verlet integrator (position + velocity per frame) │ SIMD math                      │
├────────┼───────────────────────────────────────────────────┼────────────────────────────────┤
│ Morph  │ CGPath interpolation between shapes               │ Core Animation                 │
├────────┼───────────────────────────────────────────────────┼────────────────────────────────┤
│ UI     │ Safe-area anchored root view + panels             │ SwiftUI                        │
└────────┴───────────────────────────────────────────────────┴────────────────────────────────┘

Design Decisions

- Verlet over .spring() animation — Built-in spring doesn't expose velocity per-frame; Verlet gives observable state for haptic phasing and pause/resume mid-animation. Trade-off: more setup code.
- State machine over reactive publishers alone — Publishers express that something happened; a state machine expresses what is valid now. Eliminates impossible transition races and enables snapshot-based undo. Trade-off: enum boilerplate.
- Composition > inheritance for panels — Each panel conforms to IslandPanel protocol. Independently swappable and testable. Trade-off: some layout boilerplate duplication.

---

Getting Started

Prerequisites

- Xcode 15.2+
- iOS 17.0 deployment target
- Physical device recommended (Taptic Engine feedback)

Install

git clone https://github.com/sarangnayak/Dynamic-Island.git
cd Dynamic-Island
swift package resolve
make build

Run demos:
make demo-call       # incoming call
make demo-music      # now-playing
make demo-timer      # countdown
make demo-custom     # arbitrary payload

Configuration

struct IslandConfig {
    static let collapsedHeight: CGFloat = 42
    static let expandedWidth: CGFloat = UIScreen.main.bounds.width - 64
    static let maxExpandDuration: TimeInterval = 1.2
    static let springStiffness: CGFloat = 180   // N/m — higher → snappier
    static let springDamping: CGFloat = 12      // kg/s — lower → more overshoot
}

---

Usage

API

import DynamicIsland

island.publish(.call(number: "+1 555-0192", name: "Alex"))
island.publish(.nowPlaying(album: "Midnights", track: "Anti-Hero"))
island.publish(.timer(seconds: 300))
island.publish(.custom(type: .navigation, title: "Arriving in 2 min"))

island.onExpand { state in
    switch state {
    case .call(let info): haptic.notify(.incomingCall)
    case .music(let info): haptic.notify(.mediaChange)
    }
}

Panel Types

┌───────────────────┬──────────────────────────────┬────────────────┐
│       Case        │           Content            │  Auto-dismiss  │
├───────────────────┼──────────────────────────────┼────────────────┤
│ .call             │ Caller ID, accept/decline    │ On action      │
├───────────────────┼──────────────────────────────┼────────────────┤
│ .nowPlaying       │ Album art, track, scrubber   │ Manual         │
├───────────────────┼──────────────────────────────┼────────────────┤
│ .timer            │ Countdown ring, pause/resume │ On completion  │
├───────────────────┼──────────────────────────────┼────────────────┤
│ .navigation       │ Turn direction, ETA banner   │ On destination │
├───────────────────┼──────────────────────────────┼────────────────┤
│ .backgroundTask   │ Progress spinner, ETA        │ On complete    │
├───────────────────┼──────────────────────────────┼────────────────┤
│ .custom(payload:) │ Developer-defined            │ Configured     │
└───────────────────┴──────────────────────────────┴────────────────┘

Haptics

┌────────────────┬──────────────────────────────┐
│   Transition   │           Feedback           │
├────────────────┼──────────────────────────────┤
│ Collapse start │ impactLight                  │
├────────────────┼──────────────────────────────┤
│ Expand begin   │ notification.success         │
├────────────────┼──────────────────────────────┤
│ Panel change   │ selection                    │
├────────────────┼──────────────────────────────┤
│ Timer ends     │ directionDown pulse sequence │
└────────────────┴──────────────────────────────┘

---

Testing

make test           # unit tests
make test-ui        # UI tests (requires simulator)
make coverage       # report → build/coverage/index.html

Coverage targets: all FSM edges, spring convergence (ε < 0.1 px / 60 frames), no retain cycles in subscriptions, leak-checked under concurrent publishes.

---

Deployment

┌──────┬────────────────────┬──────────────┐
│ Env  │       Target       │   Purpose    │
├──────┼────────────────────┼──────────────┤
│ Dev  │ Simulator + device │ Feature work │
├──────┼────────────────────┼──────────────┤
│ Beta │ TestFlight         │ QA           │
├──────┼────────────────────┼──────────────┤
│ Prod │ App Store          │ GA release   │
└──────┴────────────────────┴──────────────┘

Build:
make build-debug   # Debug archive
make build-release # Release xcarchive
make install-beta  # Upload to TestFlight

App Store checklist: Privacy manifest ✅ · Dark mode ✅ · VoiceOver labels ✅ · Touch targets ≥ 44pt ✅ · Portrait only ✅

Observability:
analytics.track("island_expand_duration_ms", value: duration)
analytics.track("island_transition_success_rate", value: rate)
Debug logs: SWIFT_LOG_LEVEL=debug env var.

---

Contributing

1. Branch: git checkout -b feat/island-resize
2. Run make test locally
3. Open PR to main; link issue number
4. CI: SwiftLint → unit → UI → static analyzer
5. Two approvals → squash-merge

Style: PascalCase types, camelCase vars, ≤ 30-line functions, doc comments on public API, AAA test pattern. Commits follow Conventional Commits (feat:, fix:, docs:, refactor:, test:, chore:, perf:).

---

Security & Privacy

- No network requests by default; data stays on-device
- Camera and microphone never accessed
- No third-party telemetry or crash reporting in production
- Transient data (caller name, track title) discarded after session

Supply chain verified via SPM signature validation in CI.

---

License

MIT — see LICENSE.

---

Maintainers

- @sarangnayak (https://github.com/sarangnayak) — Lead Maintainer

---

References

- Apple Dynamic Island Docs (https://developer.apple.com/documentation/swiftui/dynamic-island)
- HIG: Spatial Interfaces (https://developer.apple.com/design/human-interface-guidelines/spatial-user-interfaces)
