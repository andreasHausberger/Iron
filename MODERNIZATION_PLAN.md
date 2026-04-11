# Iron Codebase Modernization Plan

## Executive Summary

Iron is a mature, production iOS/watchOS weightlifting tracker (~16,400 lines of Swift across 190 files). It was started around 2018 (originally "Rhino Fit", then "Sunrise Fit") and has accumulated significant compatibility scaffolding for iOS 13/14. The app currently ships with SwiftUI views, a Core Data persistence layer, HealthKit integration, Siri shortcuts, an Apple Watch companion, and a home screen widget.

This plan proposes a phased modernization to raise the deployment target, adopt current Swift and SwiftUI idioms, improve architecture and testability, and prepare the codebase for long-term maintainability.

---

## Current State Assessment

### Strengths
- **SwiftUI-first UI** with a clear feature-based directory layout (`Feed`, `History`, `Workout`, `Exercises`, `Settings`)
- **Shared `WorkoutDataKit` framework** cleanly separates data models from UI
- **Comprehensive backup/restore system** with versioned JSON serialization
- **Good test coverage** for data-critical paths (migrations, backup/restore, Core Data operations)
- **Multi-platform support**: iOS app, watchOS companion, widget, Siri intents

### Key Problem Areas

| Area | Issue | Impact |
|------|-------|--------|
| **Deployment target** | iOS 13 compatibility code throughout | ~30 `#available` checks, entire UIKit fallback paths |
| **App lifecycle** | `@UIApplicationMain` + `AppDelegate` + `SceneDelegate` | Outdated; prevents adopting SwiftUI App lifecycle |
| **Navigation** | `NavigationView` + `NavigationLink` (62 usages across 25 files) | Deprecated since iOS 16; no programmatic navigation |
| **Deprecated APIs** | `ActionSheet` (35 usages), `.navigationBarItems`, `.navigationBarTitle` | Will trigger warnings on modern Xcode |
| **Type erasure hacks** | `AnyView` / `.typeErased` (13 usages) | Hurts SwiftUI diffing performance |
| **Singletons everywhere** | `WorkoutDataStorage.shared`, `ExerciseStore.shared`, `SettingsStore.shared`, `RestTimerStore.shared` | Tight coupling, hard to test, prevents DI |
| **Core Data + SwiftUI friction** | Manual `objectWillChange.send()` propagation (178 lines in `WorkoutDataStorage`) | Fragile, error-prone |
| **`OrCrash` patterns** | 44 usages of `saveOrCrash`, `finishOrCrash`, `deleteOrCrash` | Silent crashes in production |
| **No CI/CD** | No GitHub Actions, no automated testing | Regressions go unnoticed |
| **Untyped Core Data collections** | Constant `compactMap { $0 as? WorkoutExercise }` casts from `NSOrderedSet` | Verbose, unsafe |

---

## Phase 1: Foundation & Build Infrastructure (Low Risk)

**Goal:** Establish CI, raise the deployment floor, remove dead code.

### 1.1 Add GitHub Actions CI
- Create a workflow that builds the `Iron` scheme and runs `IronTests` on every push/PR.
- Use `xcodebuild` with an iOS 17+ simulator.
- This gives a safety net for all subsequent refactoring.

### 1.2 Raise Minimum Deployment Target to iOS 16
The App Store shows iOS 16+ covers >95% of active devices. This unlocks:
- Native `NavigationStack` / `NavigationSplitView`
- `confirmationDialog` (replaces `ActionSheet`)
- `Label`, `InsetGroupedListStyle`, `textCase`, `redacted` without `#available`
- `@StateObject` consistently available
- Chart framework from Apple (potential `Charts` package replacement)

**Actions:**
- Update deployment target in Xcode project settings for all targets.
- Delete `SwiftUISupport.swift` entirely (all compat wrappers become unnecessary).
- Delete `UITabView.swift` and the entire iOS 13 `UIKit` tab fallback in `ContentView.swift`.
- Remove all `#available(iOS 13.3/14/15/16)` conditional checks and keep only the modern path.
- Remove `#unavailable(iOS 16.0)` tab bar appearance hack in `AppDelegate`.

### 1.3 Remove Legacy Migration Code
- The TODO `"remove in future when every user should've been migrated"` in `AppDelegate` refers to `migrateToAppGroupIfNecessary()` calls. If these migrations are old enough (pre-2020 era), gate them behind a version check or remove entirely.
- Clean up the `ExerciseWithOldId` migration path in `ExerciseStore` if no longer needed.

### 1.4 Clean Up Old Project Name References
- Update copyright headers still referencing "Rhino Fit" and "Sunrise Fit" to "Iron".

---

## Phase 2: SwiftUI App Lifecycle & Navigation Modernization (Medium Risk)

**Goal:** Adopt the modern SwiftUI app lifecycle and navigation model.

### 2.1 Migrate to SwiftUI `@main` App Lifecycle
Replace `AppDelegate` + `SceneDelegate` with a SwiftUI `App` struct:

```swift
@main
struct IronApp: App {
    @UIApplicationDelegateAdaptor(AppDelegate.self) var appDelegate

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environment(\.managedObjectContext, ...)
                .environmentObject(...)
        }
    }
}
```

- Move `SceneState` into a proper `@Observable` class (see Phase 3).
- Move scene lifecycle logic (`sceneWillEnterForeground`, etc.) into `.onReceive` modifiers on the root view or use the `@Environment(\.scenePhase)` modifier.
- Keep `@UIApplicationDelegateAdaptor` for intent handling and `applicationWillTerminate` backup logic.
- Delete `SceneDelegate.swift`.

### 2.2 Replace `NavigationView` with `NavigationStack` / `NavigationSplitView`
- **62 usages across 25 files** need migration.
- `NavigationView` + `.navigationViewStyle(StackNavigationViewStyle())` becomes `NavigationStack`.
- iPad split-view layouts (History, Exercises) become `NavigationSplitView`.
- Remove the iPad `.padding(.leading, 1)` hack (line 314 in `CurrentWorkoutView`, line 106 in `HistoryView`) -- `NavigationSplitView` handles this natively.
- Introduce a `Router` / navigation path pattern for programmatic navigation where needed.

### 2.3 Replace Deprecated Sheet/Alert APIs
- Replace all `ActionSheet` (35 usages) with `confirmationDialog`.
- Replace `.actionSheet(item:)` / `.actionSheet(isPresented:)` with `.confirmationDialog`.
- Replace `.alert(item:)` using the older API with the modern `alert(_:isPresented:actions:message:)`.
- Replace `.navigationBarTitle` with `.navigationTitle`.
- Replace `.navigationBarItems` with `.toolbar { ToolbarItem(...) }`.

### 2.4 Eliminate `AnyView` Type Erasure
- The `sheetView(type:) -> AnyView` pattern in `FeedView`, `CurrentWorkoutView`, etc. should be replaced with `@ViewBuilder` returning concrete types, or with a `switch` inside a `sheet` closure directly.
- Delete `View+TypeErased.swift`.

---

## Phase 3: Architecture & State Management (Medium-High Risk)

**Goal:** Improve testability, reduce coupling, adopt modern Swift patterns.

### 3.1 Adopt `@Observable` Macro (iOS 17)
If the deployment target is raised to iOS 17 (or when ready):
- Convert `ExerciseStore`, `SettingsStore`, `RestTimerStore`, `SceneState`, `PinnedChartsStore` from `ObservableObject` + `@Published` to `@Observable`.
- This eliminates the need for `@ObservedObject` / `@EnvironmentObject` everywhere and enables fine-grained observation (better performance).
- SwiftUI views would use `@Environment` or direct property access instead.

If staying on iOS 16 for now, this step can wait, but all new code should be written with the migration in mind.

### 3.2 Dependency Injection Over Singletons
The current pattern of `.shared` singletons makes unit testing nearly impossible:

```swift
// Current (hard to test):
WorkoutDataStorage.shared.persistentContainer.viewContext
ExerciseStore.shared
SettingsStore.shared
```

**Proposed approach:**
- Create an `AppDependencies` container (or use SwiftUI's `@Environment`):
  ```swift
  struct AppDependencies {
      let workoutStorage: WorkoutDataStorage
      let exerciseStore: ExerciseStore
      let settingsStore: SettingsStore
      let restTimerStore: RestTimerStore
  }
  ```
- Inject via `@Environment` / `@EnvironmentObject` from the app root.
- Keep the `.shared` static properties as conveniences for the production app, but all views/logic should receive dependencies via injection.
- This enables proper test isolation without global mutable state.

### 3.3 Refactor Core Data `objectWillChange` Propagation
The 178-line `sendObjectsWillChange` method in `WorkoutDataStorage.swift` manually walks the entire Core Data object graph to notify SwiftUI of changes. This is fragile and error-prone.

**Options:**
- Use `@FetchRequest` more extensively instead of `@ObservedObject` on individual managed objects.
- Use `NSManagedObjectContext.automaticallyMergesChangesFromParent` with proper child contexts.
- If on iOS 17+, use SwiftData or at minimum the improved Core Data + SwiftUI integration.

### 3.4 Replace `OrCrash` Patterns with Proper Error Handling
The 44 usages of `saveOrCrash`, `finishOrCrash`, `deleteOrCrash`, `cancelOrCrash` will crash in production when unexpected states occur.

- Replace with `do/catch` blocks that surface errors to the UI via alerts or banners.
- At minimum, log the error and fail gracefully rather than crashing.

### 3.5 Type-Safe Core Data Collections
Throughout the codebase, `NSOrderedSet` is cast with `compactMap { $0 as? WorkoutExercise }`. Create typed accessor extensions:

```swift
extension Workout {
    var typedWorkoutExercises: [WorkoutExercise] {
        workoutExercises?.array as? [WorkoutExercise] ?? []
    }
}
```

Apply this to all Core Data relationships to eliminate repetitive casting.

---

## Phase 4: UI & UX Modernization (Medium Risk)

**Goal:** Adopt modern SwiftUI components and improve the user experience.

### 4.1 Replace Third-Party Charts with Swift Charts
- The app uses the `Charts` SPM package (DGCharts/ChartsLineChartViewRepresentable) for exercise history charts.
- Apple's Swift Charts framework (iOS 16+) provides native, SwiftUI-first charting.
- Replace `StyledLineChartView`, `StyledBarChartView`, `ChartsLineChartViewRepresentable`, `ChartsBarChartViewRepresentable`, and `BalloonMarker` with native Swift Charts views.
- This removes a third-party dependency and UIKit bridging overhead.

### 4.2 Modernize Shared UI Components
- Replace `VisualEffectView` (UIKit wrapper) with SwiftUI's `.background(.ultraThinMaterial)`.
- Replace `AnimatedImageView` (UIKit `UIImageView`) with SwiftUI animation APIs.
- Replace custom `SearchField` with SwiftUI's `.searchable()` modifier.
- Replace custom `Refresher` with `.refreshable()`.
- Replace `NumericKeyboard` UIKit wrapper with SwiftUI's keyboard type modifiers.

### 4.3 Adopt Modern SwiftUI Idioms
- Use `@Bindable` (iOS 17) or `@Binding` more effectively instead of the manual `Binding(get:set:)` pattern seen in `CurrentWorkoutView` (lines 90-98, 109-118).
- Use `LabeledContent` for settings rows.
- Use `.sensoryFeedback()` (iOS 17) instead of direct `UINotificationFeedbackGenerator` calls.
- Use `ShareLink` instead of custom `ActivitySheet` wrapper.

---

## Phase 5: Data Layer Improvements (High Risk -- Requires Careful Migration)

**Goal:** Modernize persistence, improve data safety.

### 5.1 Evaluate SwiftData Migration
For iOS 17+, SwiftData could replace Core Data for new entities. However, given:
- 4 existing Core Data model versions with migration policies
- Complex `Codable` conformance on `NSManagedObject` subclasses
- Watch connectivity depending on Core Data

A full SwiftData migration is **not recommended** in the near term. Instead:
- Keep Core Data but adopt `NSPersistentContainer` with CloudKit (`NSPersistentCloudKitContainer`) if iCloud sync is desired beyond file-based backup.
- Use `@FetchRequest` and `@SectionedFetchRequest` more effectively.

### 5.2 Improve Backup System
- The current backup system silently swallows errors in `createCustomExercise`, `updateCustomExercise`, `deleteCustomExercise` (empty `catch` blocks that just `return`).
- Add proper error propagation and user-facing error messages.
- Consider adding UUID uniqueness validation (currently skipped with a comment about performance).

### 5.3 Strengthen Core Data Validation
- The `validateConsistency()` method has a TODO about combining errors with `super`.
- Implement proper `NSValidationMultipleErrorsError` aggregation.

---

## Phase 6: Testing & Quality (Ongoing)

### 6.1 Expand Test Coverage
Current tests cover: data migration, backup/restore, Core Data operations, exercise loading.

**Missing coverage:**
- ViewModel/Store logic tests (exercise filtering, chart data generation, settings)
- Workout lifecycle tests (start -> add exercises -> complete sets -> finish)
- Watch connectivity message encoding/decoding
- UI snapshot tests for key screens

### 6.2 Add SwiftUI Previews
- Many previews reference `MockWorkoutData` but are gated behind `#if DEBUG`.
- Ensure all major views have working previews with representative data.
- Consider Xcode Preview assets for consistent testing.

### 6.3 Static Analysis
- Enable strict concurrency checking (`SWIFT_STRICT_CONCURRENCY = complete`).
- Address any `Sendable` warnings in the Core Data and Watch connectivity layers.
- Enable and address all SwiftUI deprecation warnings.

---

## Recommended Execution Order

```
Phase 1 (Foundation)          ~1-2 weeks    Low risk
  |
  v
Phase 2 (Lifecycle/Nav)       ~2-3 weeks    Medium risk
  |
  v
Phase 4 (UI Modernization)    ~2-3 weeks    Medium risk (can partially overlap with Phase 2)
  |
  v
Phase 3 (Architecture)        ~3-4 weeks    Medium-high risk
  |
  v
Phase 6 (Testing)             Ongoing       Low risk
  |
  v
Phase 5 (Data Layer)          ~2-4 weeks    High risk (do last, with comprehensive tests in place)
```

## Migration Checklist Summary

- [ ] **Phase 1.1** - GitHub Actions CI pipeline
- [ ] **Phase 1.2** - Raise deployment target to iOS 16, delete compat code
- [ ] **Phase 1.3** - Remove legacy migration code
- [ ] **Phase 1.4** - Clean up old project name references
- [ ] **Phase 2.1** - SwiftUI `@main` App lifecycle
- [ ] **Phase 2.2** - `NavigationStack` / `NavigationSplitView`
- [ ] **Phase 2.3** - Replace deprecated sheet/alert/toolbar APIs
- [ ] **Phase 2.4** - Eliminate `AnyView` type erasure
- [ ] **Phase 3.1** - Adopt `@Observable` macro
- [ ] **Phase 3.2** - Dependency injection container
- [ ] **Phase 3.3** - Refactor Core Data change propagation
- [ ] **Phase 3.4** - Replace `OrCrash` with proper error handling
- [ ] **Phase 3.5** - Type-safe Core Data collections
- [ ] **Phase 4.1** - Replace third-party Charts with Swift Charts
- [ ] **Phase 4.2** - Modernize shared UI components
- [ ] **Phase 4.3** - Adopt modern SwiftUI idioms
- [ ] **Phase 5.1** - Evaluate SwiftData (deferred)
- [ ] **Phase 5.2** - Improve backup system error handling
- [ ] **Phase 5.3** - Strengthen Core Data validation
- [ ] **Phase 6.1** - Expand test coverage
- [ ] **Phase 6.2** - SwiftUI previews
- [ ] **Phase 6.3** - Strict concurrency checking

---

## Risk Mitigation

1. **Every phase should be a separate PR** with thorough testing before merge.
2. **Phase 2.2 (Navigation)** is the highest-churn change -- do it in sub-PRs per feature area (Workout, History, Exercises, Feed, Settings).
3. **Keep the Watch extension working** at every step -- it has its own lifecycle and connectivity assumptions.
4. **Core Data model changes** (Phase 5) must include a new model version and tested migration policy.
5. **Run the full test suite and manually test on-device** after each phase, especially the workout start/finish flow, backup/restore, and Watch companion.
