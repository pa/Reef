# Dynamic Menu-Bar Icon (`profile | app`)

**Date:** 2026-06-13
**Branch:** `feat/dynamic-menubar-icon`
**Status:** Approved design

## Goal

Replace Reef's static menu-bar glyph with a live indicator showing the current
profile number and the bound slot of the frontmost application, in the form
`P | A` (e.g. `1 | 3`).

## Behavior

- The menu bar renders `P | A` where:
  - `P` = the current profile's `profileNumber` (0–9), or `-` if the profile has
    no number assigned.
  - `A` = the bound slot (0–9) of the **frontmost application**, or `-` if the
    frontmost app is not bound in the current profile.
- `A` updates on **any** app activation — Reef's cycle panel, Cmd-Tab, the Dock,
  Spotlight, etc. It is driven purely by which app is frontmost, not by how the
  switch happened.
- `P` updates whenever the user switches profiles (menu, or `Ctrl+Option+number`).
- Examples: `1 | 3`, `- | 3`, `1 | -`, `- | -`.

## Components

### 1. `FrontmostAppTracker` (new `ObservableObject`)

Owns the live "app number."

- Holds a reference to the shared `ProfileManager`.
- Subscribes to `NSWorkspace.shared.notificationCenter` for
  `didActivateApplicationNotification`.
- On activation, reads the activated app's `bundleIdentifier`, maps it to a slot
  via the current profile's existing `Profile.slot(for:)`, and publishes
  `@Published var frontmostSlot: Int?`.
- **Ignores activations of Reef itself** (`bundleIdentifier == Bundle.main.bundleIdentifier`)
  so the icon does not flicker to `-` while the cycle panel is frontmost. The
  previously computed slot is retained in that case.
- Recomputes the slot when the active profile or its bindings change, by
  subscribing to `profileManager.$currentProfileID` and `profileManager.$profiles`
  (the same frontmost app can map to a different slot under a different profile).
- Computes an initial value on init from the current frontmost app.

The pure mapping — `(bundleIdentifier, Profile) -> Int?` — is factored into a
testable function/helper. The existing `Profile.slot(for:)` already provides this;
the tracker just needs the current frontmost app's bundle id and the current
profile.

### 2. `MenuBarLabel` (new `View`)

- `@ObservedObject var profileManager: ProfileManager`
- `@ObservedObject var tracker: FrontmostAppTracker`
- Renders `Text("\(profileStr) | \(appStr)")` with `.monospacedDigit()`.
  - `profileStr` = `profileManager.currentProfile?.profileNumber` as string, else `-`.
  - `appStr` = `tracker.frontmostSlot` as string, else `-`.

### 3. `ReefApp.swift` edit

- Construct the tracker as a `@StateObject` in `init`, built from the
  `profileManager` instance (mirroring the existing `profileManager` setup).
- Replace the static label:
  ```swift
  } label: {
      Image("menu_placeholder").renderingMode(.template)
  }
  ```
  with `MenuBarLabel(profileManager: profileManager, tracker: iconTracker)`.

### No change to `ShortcutController`

Because the app number reflects the *frontmost* app live, Reef-initiated focus
changes flow through the same `NSWorkspace` notification as every other app
switch. There is one uniform code path; `handleActivate` / `handleProfile` are
untouched.

## Rendering

Start with SwiftUI `Text` — the menu bar auto-applies the correct monochrome /
menu color (equivalent to the current `.renderingMode(.template)` image). If the
text metrics look wrong in the menu bar (vertical centering, width), fall back to
an `ImageRenderer`-generated template `NSImage`. Verified visually in the running
app before completion.

Numbers only (`1 | 3`) — no Reef glyph prefix.

## Testing

- Unit tests in `ReefTests` for the slot-mapping logic:
  - bound app → its slot
  - unbound app → `nil`
  - profile switch recomputes the slot for the same app
  - Reef's own bundle id is ignored (retains prior slot)
- `NSWorkspace` wiring is integration-verified by running the app and observing
  the menu bar while switching apps and profiles.

## Out of scope (separate follow-ups)

- **Stale-windows bug** in the cycle panel — needs a real reproduction; debugged
  separately.
- Optional preference toggle ("show numbers vs. logo") — omitted (YAGNI) unless
  requested.
