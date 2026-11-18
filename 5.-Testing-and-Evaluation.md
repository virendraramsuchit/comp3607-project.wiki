# Testing and Evaluation

All testing for the BlueJ Telemetry Plugin uses JUnit 5 (Jupiter). Coverage was measured with JaCoCo. The project goes to beyond the minimum reqiurement of 75% coverage:

Tests are in `src/test/java/com/comp3607_project/`.

---

## Main test classes

| Test Class | Area Tested |
|---|---|
| `ActivityTrackerTest` | Tracking overall user activity in a BlueJ session |
| `CompileTrackerTest` | Recording compile events and their outcomes |
| `EditCalculatorTest` | Calculating edit metrics between versions of a source file |
| `EditEventTest` | Creating edit event objects and the data they hold |
| `ExecutionEventTest` | Creating execution event objects and the data they hold |
| `ExecutionListenerTest` | Capturing code execution events from BlueJ |
| `FileEventSinkTest` | Writing telemetry events to file storage |
| `LifecycleEventAdapterTest` | Turning BlueJ project/class callbacks into lifecycle events |
| `LifecycleEventTest` | Lifecycle event objects (create, modify, delete) |
| `NewProjectHeuristicTest` | Telling a newly created project apart from an existing one being opened |
| `ProjectTrackerTest` | Tracking the projects open in BlueJ |
| `ProjectWatcherTest` | Watching a project for class/file changes |
| `SourceFilesTest` | Finding and handling a project's source files |
| `TypingListenerTest` | Capturing typing activity in the editor |

Report test classes 

| Test Class | Area Tested |
|---|---|
| `JsonReportStrategyTest` | `JsonReportStrategy`: creates `telemetry-output.json`; serialises each event type (edit, execution, compile, activity, and lifecycle via `LifecycleEventAdapter`); summary counts for edits and idle time, runs and exceptions, and compile successes, failures and error types; empty list and edits-only edge cases; unknown event types (12 tests) |
| `PdfReportStrategyTest` | `PdfReportStrategy`: creates a non-empty `telemetry-report.pdf`; handles an empty event list and a list containing every event type without crashing (4 tests) |

### Test helper classes (not test cases)

| Helper | Purpose |
|---|---|
| `MutableClock` | A clock the test controls. Timestamps are set by the test, so the results are the same on every run instead of depending on the real system time |
| `RecordingSink` | A fake event sink that stores emitted events in memory, so tests can check exactly which events were produced without writing to disk |

---

## Coverage Results

<img width="1357" height="244" alt="jacoco" src="https://github.com/user-attachments/assets/02d36668-83b2-41b4-8217-bb100abd28ea" />


*Figure 1: JaCoCo coverage report for comp3607_project.*

---

## Excluded Classes

These classes are excluded from the coverage calculation. They depend directly on the running BlueJ environment (they extend or register with BlueJ's API objects), so they can't be meaningfully unit-tested in isolation.

| Excluded Class | Reason for Exclusion |
|---|---|
| `TelemetryExtension` | BlueJ extension entry point. BlueJ creates it at runtime and passes a live `BlueJ` object to `startup(BlueJ)` |
| `TelemetryFacade` | Its constructor takes the live `BlueJ` object and registers the listeners with it, so it can't be built without BlueJ |

We tested these classes manually by loading the plugin into BlueJ and confirming that edit, compile and class events were captured.