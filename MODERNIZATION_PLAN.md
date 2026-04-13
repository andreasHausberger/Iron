# Modernization Plan v2: iOS 26 + Liquid Glass Rebrand

> **Status:** This supersedes the original incremental plan. The project direction has shifted to a **ground-up modernization targeting iOS 26 only**, with **Liquid Glass** as the UI paradigm, published under a **new app name / bundle identifier** as a separate App Store listing.

---

## Direction Summary

| Axis | Decision |
|------|----------|
| **Deployment target** | iOS 26.0, iPadOS 26.0, watchOS 26.0 |
| **Swift language mode** | Swift 6 (with strict concurrency) |
| **UI paradigm** | Liquid Glass (`.glassEffect`, `GlassEffectContainer`, auto-adoption in `TabView`/`NavigationStack`/toolbars) |
| **Persistence** | SwiftData (new), with one-way import from legacy Iron backups |
| **State management** | `@Observable` macro throughout; dependency injection via `@Environment` |
| **App lifecycle** | SwiftUI `App` + `WindowGroup` (no `AppDelegate`/`SceneDelegate`) |
| **App identity** | New bundle ID, new name (`[NEW_APP_NAME]` TBD), new app icon |
| **Original Iron app** | Preserved unchanged on the App Store; this is a separate listing |
| **Backward compatibility** | None — no `#available` fallbacks, no UIKit bridges for things SwiftUI now does natively |

> **Note on iOS version numbering:** Apple jumped from iOS 18 to iOS 26 at WWDC 2025 (year-based versioning aligned across all platforms). "iOS 24" mentioned in planning is interpreted as iOS 26 — the current version with Liquid Glass.

---

## Why This Is Effectively a Rewrite, Not a Refactor

The previous plan proposed 6 phases of incremental refactoring inside the existing codebase. Given the new direction, incremental refactoring is the wrong tool:

1. **The entire UI layer changes shape.** Liquid Glass is not a skin — it changes how navigation, tabs, sheets, and floating controls compose. `NavigationView`, `ActionSheet`, `AnyView`-wrapped sheet factories, manual `Binding(get:set:)` patterns, and `UITabView` fallbacks all go away.

2. **State management changes shape.** Moving from 12 `ObservableObject` singletons to `@Observable` + DI touches every view that reads state.

3. **Persistence can be rebuilt cleanly.** The legacy Core Data model has 4 versions of migration policies and 178 lines of manual `objectWillChange` propagation. SwiftData (with iOS 26's model inheritance) lets us model the domain natively, with a one-way importer for users who migrate from the legacy Iron app via backup file.

4. **Concurrency model changes.** Swift 6.2's "approachable concurrency" (caller-isolation by default, explicit `@concurrent`) eliminates most of the `DispatchQueue.main.async` and implicit `@MainActor` wrestling.

However, **the business domain has not changed**. Workouts, exercises, sets, plans, routines, rest timers, backup format, and HealthKit/WatchConnectivity integration all remain. Much logic is salvageable. See the Salvage Inventory below.

---

## Salvage Inventory (What to Keep)

These components are largely domain logic and can be ported with minor changes:

| Component | Location | Notes |
|-----------|----------|-------|
| Exercise database | `Iron/everkinetic-data/` | JSON + PDFs; ship as-is |
| `Exercise` value type | `WorkoutDataKit/Model/Exercise.swift` | Already a `struct`; drop `everkineticId` Int + `customEverkineticId == 10000` convention in favor of a `Source` enum |
| Muscle group/name lookup tables | `Exercise.swift` | Keep; potentially localize |
| `WeightUnit` + one-rep-max calc | `Shared/Data/Model/WeightUnit.swift` | Pure value type |
| `IronBackup` JSON schema | `Shared/Data/Model/IronBackup.swift` | Needed as import format for migrating users |
| `WorkoutExerciseChartDataGenerator` logic | `Shared/Data/WorkoutExerciseChartDataGenerator.swift` | Rewire to SwiftData + Swift Charts |
| Body-weight → HealthKit sync logic | `Iron/HealthKit/HealthManager.swift` | Port as `actor` |
| Watch `WorkoutSessionManager` HKWorkoutSession handling | `WatchIron Extension/WorkoutSessionManager.swift` | Port as `actor` |
| Quotes asset | `Iron/quotes/` | Keep |
| Test fixtures (backup files, mock data) | `IronTests/iron_backups/`, `MockWorkoutData.swift` | Keep for import/regression tests |

### What to Delete or Rebuild
- `SwiftUISupport.swift`, `UITabView.swift`, `VisualEffectView.swift`, `AnimatedImageView.swift`, `SearchField.swift`, `Refresher.swift`, `NumericKeyboard.swift`, `PlaceholderModifier.swift` — all replaced by stock SwiftUI in iOS 26
- `ChartsBarChartViewRepresentable.swift`, `ChartsLineChartViewRepresentable.swift`, `StyledBarChartView.swift`, `StyledLineChartView.swift`, `BalloonMarker.swift` — replaced by Swift Charts (and drop the `Charts` SPM dependency)
- `AppDelegate.swift`, `SceneDelegate.swift` — replaced by SwiftUI `App`
- All `*OrCrash` helpers — replaced by proper `throws` + error surfacing
- The manual `sendObjectsWillChange` Core Data propagator — SwiftData fires observations automatically
- All `#available(iOS 13/14/15/16)` branches (~30 sites) — the non-compat branch becomes the only path
- `View+TypeErased` and all `AnyView` wrappers — replaced with `@ViewBuilder` or direct `switch`
- `UITabView` UIKit wrapper — `TabView` is the only path on iOS 26

---

## Phased Delivery

Each phase lands as its own PR. Phases are ordered to keep the project compiling and the Watch + Widget + Intents targets alive at every step.

### Phase 0: Rebranding & Foundation *(this PR)*
- Write this plan
- Bump `IPHONEOS_DEPLOYMENT_TARGET` to 26.0 (all targets)
- Bump `WATCHOS_DEPLOYMENT_TARGET` to 26.0
- Bump `SWIFT_VERSION` to 6.0
- Update README Xcode requirement

*Not in this PR:* renaming targets, schemes, bundle identifiers — those happen in Phase 1 once we agree on the new name and have a build to validate against.

### Phase 1: Rename & New App Identity
- Decide on `[NEW_APP_NAME]` (open question — see bottom of document)
- Rename the primary target, scheme, and product name
- Change bundle identifier (new App Store record)
- New App Group identifier (do **not** reuse `group.com.karim.Iron.*` — that's tied to the existing Iron app)
- New iCloud container identifier
- New app icon + marketing assets
- Replace remaining `Karim Abou Zeid` copyright headers
- Keep the Xcode project file in place (preserves git history); rename inside it

### Phase 2: Kill the Compat Layer *(mechanical cleanup)*
- Delete `Iron/UI/SwiftUISupport.swift`
- Delete `Shared/UI/SwiftUI/View/UITabView.swift`
- In `ContentView.swift`, drop the `if #available(iOS 14, *)` / UITabView fallback branch — keep only the `TabView` branch
- Replace `listStyleCompat_InsetGroupedListStyle()` → `.listStyle(.insetGrouped)` in all 35 call sites
- Delete every `if #available(iOS 13.3/14/15/16)` check, keeping only the modern branch
- Delete the `#unavailable(iOS 16.0)` tab bar hack in `AppDelegate`
- Remove `@available(iOS 14.0, *)` annotations (e.g. on `WidgetKind`)

### Phase 3: SwiftUI App Lifecycle
- Replace `@UIApplicationMain AppDelegate` + `SceneDelegate` with a single SwiftUI `App` struct
- Hoist intent handling into `.onOpenURL` / `.onContinueUserActivity` / `App Intents`
- Move `applicationWillTerminate` auto-backup into `@Environment(\.scenePhase)` watcher on `.background`
- Delete `SceneDelegate.swift`; shrink `AppDelegate.swift` to only what `@UIApplicationDelegateAdaptor` still needs (likely nothing)
- Replace old `INIntent`-based handlers (`IronIntents/`) with **App Intents** (iOS 16+ framework; iOS 26 hardens it further) — this also gives us Shortcuts support for free and lets us delete the `IronIntents` target

### Phase 4: Navigation Modernization (Liquid Glass comes free here)
- Replace every `NavigationView` (62 usages / 25 files) with `NavigationStack` or `NavigationSplitView`
  - `History`, `Exercises`, `Feed`, `Settings` → `NavigationSplitView` for iPad
  - `Workout` tab → `NavigationStack` (single-column, modal sheets)
- Replace all `ActionSheet` (35 usages) with `.confirmationDialog`
- Replace `.navigationBarTitle` → `.navigationTitle`
- Replace `.navigationBarItems` → `.toolbar { ToolbarItem { ... } }`
- Add `ToolbarSpacer(.flexible)` where appropriate
- Eliminate all `AnyView` / `.typeErased` — use `@ViewBuilder`
- Replace the manual `Binding(get:set:)` TextField patterns in `CurrentWorkoutView` with `@Bindable`
- **Liquid Glass adoption:** TabView, NavigationStack, toolbars, and sheets automatically adopt Liquid Glass once compiled against the iOS 26 SDK. No explicit opt-in needed for system chrome.

### Phase 5: State & Dependencies
- Convert all stores to `@Observable`:
  - `SettingsStore`, `RestTimerStore`, `PinnedChartsStore`, `BackupFileStore`, `ExerciseStore`, `SceneState`, `BodyWeightFetcher`, `HealthManager`, `NotificationManager`, `WatchConnectionManager`, `WorkoutSessionManagerStore` (Watch), `WorkoutSessionManager` (Watch)
- Introduce an `AppEnvironment` struct with explicit dependencies; inject via `.environment()` from the root `App`
- Delete `.shared` static properties; tests get a test `AppEnvironment`
- Replace manual `objectWillChange.send()` calls (now that `@Observable` tracks mutations)
- Mark HealthKit, Watch, and HKWorkoutSession boundary classes as `actor` where appropriate; audit `Sendable` conformance
- Enable `SWIFT_STRICT_CONCURRENCY = complete` and address the fallout

### Phase 6: Persistence — Core Data → SwiftData
- Define SwiftData `@Model` types mirroring the existing entities, exploiting **model inheritance** (new in iOS 26) for shared `uuid`/`createdAt` base models
- Build a **one-way importer** that reads the legacy `IronBackup` JSON (v3) and writes into the SwiftData store — this is how existing Iron users migrate their data
- Add a "Import from Iron backup" screen to the onboarding flow
- Delete `WorkoutDataKit` framework; move models into a Swift package or into the app target directly
- Replace the manual `sendObjectsWillChange` propagator with native `@Observable` SwiftData models
- Delete all `*OrCrash` methods; surface persistence errors through an `ErrorBanner` environment value

### Phase 7: Liquid Glass Polish
- Custom floating controls use `.glassEffect()`:
  - The rest-timer banner → `.glassEffect(.regular.tint(timerColor).interactive(), in: .capsule)`
  - Floating "Finish Workout" button (if we introduce one)
- Wrap related glass views in `GlassEffectContainer` (e.g., timer banner + controls)
- Add `.tabBarMinimizeBehavior(.onScrollDown)` to the main `TabView`
- Add a `.search` role tab for the Exercises search
- Use `.tabViewBottomAccessory` for the rest-timer banner — keeps it visible across tabs
- Use `.matchedTransitionSource` + `.navigationTransition(.zoom(sourceID:in:))` for workout → detail transitions
- Use `.buttonStyle(.glassProminent)` on primary actions
- Use `ConcentricRectangle` for container-aware rounded backgrounds
- Replace the `VisualEffectView` UIKit wrapper (only where a background material is still wanted under content — glass itself never stacks on glass)

### Phase 8: Charts, Search, Sharing, Feedback
- Replace the `Charts` SPM package with **Swift Charts** for all chart views (`ExerciseChartView`, `ActivityCalendarView`, `ActivityWorkoutsPerWeekView`, `ActivitySummaryLast7DaysView`)
- Evaluate **Swift Charts 3D** for exercise progression visualizations (iOS 26 new)
- Replace the custom `SearchField` with `.searchable()` and `.searchToolbarBehavior(.minimized)`
- Replace the custom `ActivitySheet` wrapper with `ShareLink`
- Replace `UINotificationFeedbackGenerator` calls with `.sensoryFeedback(.success, trigger:)` (iOS 17+)
- Replace `AudioServicesPlaySystemSound(1103)` in workout finish with a more native pattern (or drop — `.sensoryFeedback(.success)` may suffice)

### Phase 9: Watch App Rewrite (watchOS 26)
- Port `WorkoutSessionManager` / `WorkoutSessionManagerStore` to `@Observable` + `actor`-backed HKWorkoutSession access
- Rewrite `PhoneConnectionManager` / `WatchConnectionManager` message payloads as **typed Swift structs** (`Codable`), replacing the current `[String: Any]` dictionaries keyed by `PayloadKey`
- Keep backwards payload compatibility only within the new app (no need to interop with the legacy Iron app)
- Adopt Liquid Glass on the Watch (it applies to watchOS 26 too)

### Phase 10: CI, Testing, Quality
- GitHub Actions: `xcodebuild` against iOS 26 simulator + `xcodebuild test` on every push
- Port the existing migration tests against the SwiftData importer
- Expand coverage: workout lifecycle, rest-timer state machine, Watch payload encoding/decoding
- SwiftUI previews for every major screen (with `#Preview` macro, no `#if DEBUG`)
- Address remaining deprecation warnings

### Phase 11 *(optional / speculative)*: Foundation Models
iOS 26's new **Foundation Models framework** gives on-device LLM access with structured output (`@Generable`, `@Guide`). Potential use cases for a workout app:
- Auto-generate workout titles from completed exercises (currently done with hard-coded muscle-group heuristic)
- Natural-language workout notes → structured set data
- Weekly summary generation

Gate behind a feature flag; not required for initial launch.

---

## Execution Order (Revised)

```
Phase 0 (Foundation/Bump)   ← this PR
Phase 1 (Rename)            ← needs NEW_APP_NAME decision
Phase 2 (Compat cleanup)    ← mechanical; unblocks everything else
Phase 3 (App lifecycle)
Phase 4 (Navigation / auto-Liquid-Glass)
Phase 5 (State / DI / concurrency)
Phase 6 (SwiftData + import)    ← biggest risk; heaviest test surface
Phase 7 (Explicit Liquid Glass polish)
Phase 8 (Charts / Search / Sharing)
Phase 9 (Watch rewrite)
Phase 10 (CI + tests)           ← partially concurrent throughout
Phase 11 (Foundation Models)    ← post-launch
```

---

## Open Decisions (need your input)

1. **New app name.** Placeholder `[NEW_APP_NAME]` throughout. Candidates to consider (not prescriptive): *Hoist*, *Reps*, *Barbell*, *Plated*, *Load*, *Lift*, *Anvil*, *Ingot*, *Forge*. Keep in mind the original is called *Iron* — choosing something in the same semantic neighborhood helps users find the successor.
2. **New bundle ID prefix.** Suggest `com.andreashausberger.<name>` (matching your GitHub handle).
3. **Keep WorkoutDataKit as a separate framework, or collapse into the app target?** Collapsing simplifies the project; keeping it helps modularity and test isolation. Recommendation: **collapse** — the framework split was historically about sharing with the Watch extension, but SwiftData models can be shared more simply via a Swift package or internal module.
4. **Drop `IronIntents` / `IronIntentsUI` targets in favor of App Intents?** Recommendation: **yes** — App Intents is the iOS 16+ framework that replaces `INIntent`, unifies with Shortcuts/Siri, and supports iOS 26's interactive widgets & Live Activities.
5. **Keep iPad as a first-class target?** The existing code has several iPad workarounds (`UIDevice.current.userInterfaceIdiom == .pad`). With `NavigationSplitView` this gets cleaner. Assuming **yes**.
6. **iCloud sync strategy.** Legacy app uses file-based iCloud backup. SwiftData + CloudKit (`ModelConfiguration(cloudKitDatabase: .automatic)`) gives live sync. Recommendation: **adopt CloudKit sync** from day one — it's a major UX upgrade and is well-supported in iOS 26.
7. **HealthKit as read-only or read-write?** Current app writes workouts to HealthKit. Keep that behavior.
8. **Free, paid, or freemium?** Affects whether we wire up StoreKit 2 / `SubscriptionOfferView`. Recommendation: start free, add freemium later if desired.

---

## Risk Register

| Risk | Mitigation |
|------|------------|
| Breaking user data during legacy-Iron → new-app migration | One-way JSON importer with a full regression suite against `IronTests/iron_backups/` fixtures before shipping |
| SwiftData bugs / gotchas in iOS 26 | Keep a rollback path: the importer is idempotent; we can re-import if the store is nuked |
| Liquid Glass performance on older iPhone 11-class devices | Use `GlassEffectContainer`; profile with Instruments; test on min-spec hardware |
| Watch app regressions (HKWorkoutSession is fragile) | Port watchOS last (Phase 9), after iOS is stable |
| Strict concurrency fallout ballooning scope | Enable `complete` mode only in Phase 5 after the singletons are gone; address warnings file-by-file |
| Losing existing Iron users who don't discover the new app | Ship a final update to Iron that points to the new app (requires access to the legacy App Store listing — may or may not be in scope for this fork) |
