# Dynamic Island

A SwiftUI implementation of Apple's Dynamic Island with physics-driven spring animations, adaptive state transitions, and context-aware content panels.

## Overview

Renders a live, interactive Dynamic Island that morphs between collapsed and expanded states based on events: calls, now-playing media, timers, navigation alerts, and custom payloads.

**Key differentiator:** Custom Verlet-integrated spring solver (frame-rate-independent) + declarative event bus decoupling ViewModel from UI.

---

## Installation

### Requirements

- Xcode 15.2+
- iOS 17.0 deployment target
- Physical device recommended (for Taptic Engine feedback)

### Add to your project

```swift
// In your Package.swift
dependencies: [
    .package(url: "https://github.com/sarangnayak/Dynamic-Island.git", from: "1.0.0")
]
```

Or add via Xcode: **File > Add Packages...** and enter the repository URL.

---

## Usage

### Basic Setup

```swift
import DynamicIsland

struct ContentView: View {
    @StateObject private var island = DynamicIslandViewModel()
    
    var body: some View {
        VStack {
            // Your app content
            Text("Hello, World!")
            
            // The Dynamic Island
            DynamicIsland(viewModel: island)
                .padding(.top, 50)
        }
    }
}
```

### Publishing Events

```swift
// Trigger events through the view model
island.publish(.call(number: "+1 555-0192", name: "Alex"))
island.publish(.nowPlaying(album: "Midnights", track: "Anti-Hero"))
island.publish(.timer(seconds: 300))
island.publish(.custom(type: .navigation, title: "Arriving in 2 min"))
```

### Handling Expand Events

```swift
island.onExpand { state in
    switch state {
    case .call(let info):
        haptic.notify(.incomingCall)
    case .music(let info):
        haptic.notify(.mediaChange)
    }
}
```

---

## Configuration

```swift
struct IslandConfig {
    static let collapsedHeight: CGFloat = 42
    static let expandedWidth: CGFloat = UIScreen.main.bounds.width - 64
    static let maxExpandDuration: TimeInterval = 1.2
    static let springStiffness: CGFloat = 180   // N/m — higher → snappier
    static let springDamping: CGFloat = 12      // kg/s — lower → more overshoot
}
```

---

## Panel Types

| Case | Content | Auto-dismiss |
|------|---------|--------------|
| `.call` | Caller ID, accept/decline | On action |
| `.nowPlaying` | Album art, track, scrubber | Manual |
| `.timer` | Countdown ring, pause/resume | On completion |
| `.navigation` | Turn direction, ETA banner | On destination |
| `.backgroundTask` | Progress spinner, ETA | On complete |
| `.custom(payload:)` | Developer-defined | Configured |

---

## Architecture

```
Events (SwiftUI actions) 
    ↓
EventBus (Combine pub/sub)
    ↓
State Machine (FSM with transition guards)
    ↓
Spring Engine (Verlet integrator + SpringComposer)
    ↓
Morph Interpolator (CGPath interpolation)
    ↓
UI Rendering (Safe-area anchored root view + panels)
```

### Design Decisions

- **Verlet over `.spring()` animation** — Built-in spring doesn't expose velocity per-frame; Verlet gives observable state for haptic phasing and pause/resume mid-animation. Trade-off: more setup code.

- **State machine over reactive publishers alone** — Publishers express that something happened; a state machine expresses what is valid now. Eliminates impossible transition races and enables snapshot-based undo. Trade-off: enum boilerplate.

- **Composition > inheritance for panels** — Each panel conforms to `IslandPanel` protocol. Independently swappable and testable. Trade-off: some layout boilerplate duplication.

---

## Haptics

| Transition | Feedback |
|------------|----------|
| Collapse start | `impactLight` |
| Expand begin | `notification.success` |
| Panel change | `selection` |
| Timer ends | `directionDown` pulse sequence |

---

## Testing

```bash
make test           # Unit tests
make test-ui        # UI tests (requires simulator)
make coverage       # Report → build/coverage/index.html
```

Coverage targets: all FSM edges, spring convergence (ε < 0.1 px / 60 frames), no retain cycles in subscriptions, leak-checked under concurrent publishes.

---

## Contributing

1. Branch: `git checkout -b feat/island-resize`
2. Run `make test` locally
3. Open PR to main; link issue number
4. CI: SwiftLint → unit → UI → static analyzer
5. Two approvals → squash-merge

**Style Guidelines:**
- PascalCase types, camelCase vars
- ≤ 30-line functions
- Doc comments on public API
- AAA test pattern
- Commits follow Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`, `perf:`)

---

## Security & Privacy

- No network requests by default; data stays on-device
- Camera and microphone never accessed
- No third-party telemetry or crash reporting in production
- Transient data (caller name, track title) discarded after session

Supply chain verified via SPM signature validation in CI.

---

## License

MIT — see LICENSE.

---

## Maintainers

[@sarangnayak](https://github.com/sarangnayak) — Lead Maintainer

---

## References

- [Apple Dynamic Island Docs](https://developer.apple.com/documentation/swiftui/dynamic-island)
- [HIG: Spatial Interfaces](https://developer.apple.com/design/human-interface-guidelines/spatial-user-interfaces)
