# Dynamic Menu-Bar Icon Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:test-driven-development for the unit-tested logic. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace Reef's static menu-bar glyph with a live `profile | app` indicator (e.g. `1 | 3`).

**Architecture:** A new `@MainActor ObservableObject` (`FrontmostAppTracker`) watches `NSWorkspace` app-activation events and maps the frontmost app's bundle id to a slot in the current profile via the existing `Profile.slot(for:)`. A new `MenuBarLabel` SwiftUI view observes the tracker + `ProfileManager` and renders the numbers. `ReefApp` owns the tracker as a `@StateObject` and uses the label.

**Tech Stack:** SwiftUI, AppKit (`NSWorkspace`), Combine, Swift Testing (`import Testing`, `@Test`, `#expect`). Xcode 16 file-system-synchronized groups (new files under `Reef/` auto-join the target). Bundle id `xandergouws.Reef`.

**Context:** The menu bar currently shows a static template image (`ReefApp.swift:45`). Users want at-a-glance confirmation of which profile is active and which bound app is frontmost, since both are driven by number keys. The app number is the *frontmost* app's bound slot (live), so it works regardless of how the user switched apps — meaning no `ShortcutController` change is needed.

---

### Task 1: `FrontmostAppTracker` core logic (TDD)

**Files:**
- Create: `Reef/UI/AppMenu/FrontmostAppTracker.swift`
- Test: `ReefTests/FrontmostAppTrackerTests.swift`

The pure mapping reuses `Profile.slot(for:)` (`Reef/Models/Profile.swift:77`). The tracker exposes an internal `appActivated(bundleID:)` so tests drive it without `NSWorkspace`. Recompute keys off the explicitly-passed profile id to avoid `@Published` willSet timing bugs.

- [ ] **Step 1: Write failing tests**

```swift
import Testing
import Foundation
@testable import Reef

@MainActor
struct FrontmostAppTrackerTests {
    private func makeManager() -> ProfileManager {
        let tmp = FileManager.default.temporaryDirectory
            .appendingPathComponent(UUID().uuidString).appendingPathComponent("profiles.json")
        return ProfileManager(storeURL: tmp)
    }

    @Test func boundApp_returnsSlot() {
        let pm = makeManager()
        let p = pm.currentProfile!
        pm.bind(bundleIdentifier: "com.foo.editor", to: 3, in: p)
        let tracker = FrontmostAppTracker(profileManager: pm, ownBundleID: "x.Reef", initialFrontmostBundleID: nil)
        tracker.appActivated(bundleID: "com.foo.editor")
        #expect(tracker.frontmostSlot == 3)
    }

    @Test func unboundApp_returnsNil() {
        let pm = makeManager()
        let tracker = FrontmostAppTracker(profileManager: pm, ownBundleID: "x.Reef", initialFrontmostBundleID: nil)
        tracker.appActivated(bundleID: "com.unbound.app")
        #expect(tracker.frontmostSlot == nil)
    }

    @Test func profileSwitch_recomputesSameApp() {
        let pm = makeManager()
        let a = pm.currentProfile!
        pm.bind(bundleIdentifier: "com.foo.editor", to: 3, in: a)
        let b = pm.createProfile(name: "B")
        pm.bind(bundleIdentifier: "com.foo.editor", to: 1, in: b)
        let tracker = FrontmostAppTracker(profileManager: pm, ownBundleID: "x.Reef", initialFrontmostBundleID: nil)
        tracker.appActivated(bundleID: "com.foo.editor")
        #expect(tracker.frontmostSlot == 3)
        pm.switchProfile(b)
        #expect(tracker.frontmostSlot == 1)
    }

    @Test func ownAppActivation_isIgnored() {
        let pm = makeManager()
        let p = pm.currentProfile!
        pm.bind(bundleIdentifier: "com.foo.editor", to: 3, in: p)
        let tracker = FrontmostAppTracker(profileManager: pm, ownBundleID: "x.Reef", initialFrontmostBundleID: nil)
        tracker.appActivated(bundleID: "com.foo.editor")
        tracker.appActivated(bundleID: "x.Reef")
        #expect(tracker.frontmostSlot == 3)
    }
}
```

- [ ] **Step 2: Run, verify failure** — `xcodebuild test -scheme Reef -destination 'platform=macOS' -only-testing:ReefTests/FrontmostAppTrackerTests` → FAIL (`FrontmostAppTracker` undefined).

- [ ] **Step 3: Implement** `Reef/UI/AppMenu/FrontmostAppTracker.swift`:

```swift
import AppKit
import Combine

@MainActor
final class FrontmostAppTracker: ObservableObject {
    @Published private(set) var frontmostSlot: Int?

    private let profileManager: ProfileManager
    private let ownBundleID: String?
    private var lastFrontmostBundleID: String?
    private var cancellables: Set<AnyCancellable> = []

    init(profileManager: ProfileManager,
         ownBundleID: String? = Bundle.main.bundleIdentifier,
         initialFrontmostBundleID: String? = NSWorkspace.shared.frontmostApplication?.bundleIdentifier) {
        self.profileManager = profileManager
        self.ownBundleID = ownBundleID

        appActivated(bundleID: initialFrontmostBundleID)

        profileManager.$currentProfileID
            .sink { [weak self] id in self?.recompute(using: id) }
            .store(in: &cancellables)
        profileManager.$profiles
            .sink { [weak self] _ in self?.recompute(using: self?.profileManager.currentProfileID) }
            .store(in: &cancellables)

        NSWorkspace.shared.notificationCenter.addObserver(
            forName: NSWorkspace.didActivateApplicationNotification, object: nil, queue: .main
        ) { [weak self] note in
            let app = note.userInfo?[NSWorkspace.applicationUserInfoKey] as? NSRunningApplication
            let bundleID = app?.bundleIdentifier
            Task { @MainActor in self?.appActivated(bundleID: bundleID) }
        }
    }

    func appActivated(bundleID: String?) {
        guard let bundleID, bundleID != ownBundleID else { return }
        lastFrontmostBundleID = bundleID
        recompute(using: profileManager.currentProfileID)
    }

    private func recompute(using profileID: UUID?) {
        let profile = profileID.flatMap { id in profileManager.profiles.first { $0.id == id } }
        frontmostSlot = Self.slot(for: lastFrontmostBundleID, in: profile)
    }

    static func slot(for bundleID: String?, in profile: Profile?) -> Int? {
        guard let bundleID, let profile else { return nil }
        return profile.slot(for: bundleID)
    }
}
```

- [ ] **Step 4: Run, verify pass** — same command → PASS (4 tests).
- [ ] **Step 5: Commit** — `git commit -m "feat: add FrontmostAppTracker for live menu-bar app number"`

---

### Task 2: `MenuBarLabel` view

**Files:**
- Create: `Reef/UI/AppMenu/MenuBarLabel.swift`

- [ ] **Step 1: Implement**

```swift
import SwiftUI

struct MenuBarLabel: View {
    @ObservedObject var profileManager: ProfileManager
    @ObservedObject var tracker: FrontmostAppTracker

    private var profileStr: String { profileManager.currentProfile?.profileNumber.map(String.init) ?? "-" }
    private var appStr: String { tracker.frontmostSlot.map(String.init) ?? "-" }

    var body: some View {
        Text("\(profileStr) | \(appStr)").monospacedDigit()
    }
}
```

- [ ] **Step 2: Commit** — `git commit -m "feat: add MenuBarLabel view"`

---

### Task 3: Wire into `ReefApp`

**Files:**
- Modify: `Reef/ReefApp.swift` (add `iconTracker` StateObject in `init`; replace the `label:` image)

- [ ] **Step 1:** Add property after line 16: `@StateObject private var iconTracker: FrontmostAppTracker`
- [ ] **Step 2:** In `init()`, after the `_profileManager` line, add:
  `_iconTracker = StateObject(wrappedValue: FrontmostAppTracker(profileManager: profileManager))`
- [ ] **Step 3:** Replace the `label:` closure body (`ReefApp.swift:45-46`):
  ```swift
  } label: {
      MenuBarLabel(profileManager: profileManager, tracker: iconTracker)
  }
  ```
- [ ] **Step 4: Build** — `xcodebuild build -scheme Reef -destination 'platform=macOS'` → BUILD SUCCEEDED
- [ ] **Step 5: Commit** — `git commit -m "feat: use dynamic MenuBarLabel in menu bar"`

---

### Task 4: Run & visually verify

- [ ] Launch the built `Reef.app`. Confirm the menu bar shows `P | A` (e.g. `1 | -`).
- [ ] Assign a profile number; confirm `P` updates. Switch profiles via `Ctrl+Option+number`; confirm `P` changes.
- [ ] Bind an app to a slot, focus it (Cmd-Tab and via Reef); confirm `A` shows the slot. Focus an unbound app; confirm `A` shows `-`.
- [ ] Open the cycle panel (`Ctrl+number`) and confirm the icon does **not** flicker to `-` while it's up.
- [ ] If text metrics look wrong in the menu bar, switch `MenuBarLabel.body` to an `ImageRenderer`-generated template `NSImage` (per spec). Re-verify.

## Verification (end-to-end)

- Unit: `xcodebuild test -scheme Reef -destination 'platform=macOS' -only-testing:ReefTests/FrontmostAppTrackerTests`
- Build: `xcodebuild build -scheme Reef -destination 'platform=macOS'`
- Manual: the Task 4 checklist.
