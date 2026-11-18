**Section 1: One paragraph System Overview**

The Telemetry Tracker Extension is a BlueJ extension developed with the `bluej.extensions2` API. It runs in the background and records how students use the IDE. This includes their editing, compiling and program execution activities, as well as changes they make to projects and classes, such as creating, renaming, modifying or deleting them. It also tracks the amount of time students spend actively typing and the time they spend idle.
Each recorded activity is converted into a timestamped `TelemetryEvent` and sent to a central `EventSink` for storage. The `FileEventSink` manages this process by keeping the events in memory and appending them to a plain-text log file. It also updates a JSON report each time a new event is received. Once the extension is closed, a PDF summary of the session is generated.
BlueJ interacts directly with the `TelemetryExtension` class, which then hands control over to `TelemetryFacade`. The facade is responsible for creating and setting up the different collectors and making sure they are properly connected. This keeps the setup process in one place and means the individual classes do not have to worry about the order in which the collectors are started.

**Section 2: Component Diagram**

```mermaid
flowchart TB
    subgraph HOST["BlueJ host (bluej.extensions2)"]
        direction LR
        B1["InvocationFinished events"]
        B2["Compile events"]
        B3["Class and Package events"]
        B4["Open JavaEditor windows"]
    end


    subgraph ENTRY["Entry and wiring"]
        EXT["TelemetryExtension"]
        FAC["TelemetryFacade"]
    end


    subgraph COLL["Collectors (BlueJ adapters)"]
        EXL["ExecutionListener"]
        CT["CompileTracker"]
        EP["EditPoller"]
        CLT["ClassTracker"]
        TL["TypingListener"]
        PT["PackageTracker"]
        LC["LifecycleCollector"]
    end


    subgraph LOGIC["Tracking logic (no BlueJ dependency)"]
        EC["EditCalculator"]
        AT["ActivityTracker"]
        PRJ["ProjectTracker"]
        PW["ProjectWatcher"]
        HELP["SourceFiles and NewProjectHeuristic"]
    end


    subgraph MODEL["Event model"]
        EVT["TelemetryEvent implementations:<br/>ExecutionEvent, EditEvent, CompileEvent,<br/>ActivityEvent, LifecycleEventAdapter"]
        LEV["LifecycleEvent and LifecycleEventType"]
    end


    subgraph OUT["Sink and reporting"]
        SINK["EventSink interface"]
        FES["FileEventSink"]
        RS["ReportStrategy interface"]
        JSON["JsonReportStrategy"]
        PDF["PdfReportStrategy"]
    end


    FILES[("telemetry-output.txt<br/>telemetry-output.json<br/>telemetry-report.pdf<br/>in user.home")]


    EXT --> FAC
    FAC -. "creates and registers" .-> COLL


    B1 --> EXL
    B2 --> CT
    B3 --> CLT
    B3 --> PT
    B3 --> LC
    B4 --> EP


    CLT --> TL --> AT
    PT --> AT
    EP --> EC
    LC --> PRJ
    LC --> PW
    PW --> PRJ
    PW --> HELP
    LC --> HELP
    PRJ --> LEV


    EXL --> EVT
    CT --> EVT
    EP --> EVT
    PT --> EVT
    PRJ -- "LifecycleSink, adapted by Facade" --> EVT


    EVT -- "record" --> SINK
    SINK -. "implemented by" .-> FES
    FES --> RS
    RS -. "implemented by" .-> JSON
    RS -. "implemented by" .-> PDF
    FES --> FILES
    JSON --> FILES
    PDF --> FILES
```
**Section 3: Component Responsibility Table**

| Component | Layer | Responsibility |
|---|---|---|
| TelemetryExtension | Entry | Entry point for BlueJ. Creates the facade when `startup` is called, calls `stop()` when `terminate` runs, and provides the extension's name and version. It does not handle any tracking itself. |
| TelemetryFacade | Entry | Sets up the telemetry system by creating the event sink and all collectors, then registering the necessary BlueJ listeners. It provides `start()` and `stop()` methods and uses a `LifecycleSink` lambda to convert `LifecycleEvent` objects into `TelemetryEvent` objects. |
| ExecutionListener | Collector | Listens for `InvocationFinishedEvent` and checks how the method finished running. It maps the result to `RAN NORMALLY`, `EXCEPTION` or `OTHER`, then creates an `ExecutionEvent`. |
| CompileTracker | Collector | Handles callbacks for when compilation starts, succeeds, fails, produces an error or produces a warning. It creates a `CompileEvent` for each callback, keeps track of successful and failed compilations, and sorts compiler messages into error categories (`errorKey`) using a pattern table. |
| EditPoller | Collector | Runs every second on the JavaFX thread and checks the text in each open editor. It compares the current text with the previous snapshot and creates an `EditEvent` containing the size of the change and the time since that class was last edited. |
| EditCalculator | Logic | Checks whether the text has changed and calculates the Levenshtein distance between the old and new versions. It trims the unchanged text at the beginning and end first, which helps keep calculations on large files efficient. |
| ClassTracker | Collector | Adds a `TypingListener` to each class editor, making sure it is only attached once. It also updates its list of tracked classes when a class is renamed or removed. |
| TypingListener | Collector | Listens for changes to the editor's document and records the time whenever text is replaced, sending the timestamp to the `ActivityTracker`. |
| ActivityTracker | Logic | Keeps a record of edit timestamps and uses a 10-second idle threshold to calculate how much time was spent actively editing and how much time was spent idle. |
| PackageTracker | Collector | When a package is opened, it attaches editors to its classes. When the package is closed, it collects the active and idle time and creates an `ActivityEvent`. |
| LifecycleCollector | Collector | Passes BlueJ package and class events to the `ProjectTracker`. It also manages the `ProjectWatcher` and handles the shutdown sequence that records the `session-end` event. |
| ProjectTracker | Logic | Keeps track of projects, packages and classes as they change. It determines when creation, opening, modification, closing, renaming or deletion events should be recorded, removes duplicate events, and checks BlueJ's view against the files on disk. Its operations are thread-safe. |
| ProjectWatcher | Logic | Runs in the background as a daemon thread and uses Java's `WatchService` to monitor file-system changes. It waits 500 ms to group related changes before asking `ProjectTracker` to reconcile them. This also allows it to detect changes made outside BlueJ, including deleted folders. |
| SourceFiles | Helper | Identifies `.java` and `.stride` class files and generates SHA-256 fingerprints for a package folder. |
| NewProjectHeuristic | Helper | Checks whether a newly opened project is likely to be brand new. It looks for an empty project with an unnamed package and a `package.bluej` file created within the last 10 seconds. |
| `TelemetryEvent` and implementations | Model | Defines the common `getTimeStamp()` method used by all telemetry events. Its implementations include `ExecutionEvent`, `EditEvent`, `CompileEvent`, `ActivityEvent` and `LifecycleEventAdapter`. |
| `LifecycleEvent`, `LifecycleEventType`, `LifecycleSink` | Model | Defines the immutable lifecycle event record, the enum containing its event types, and the functional interface used by the tracker to send lifecycle events. |
| EventSink | Sink | Provides the `record` method that collectors use to send telemetry events for storage. |
| FileEventSink | Sink | Keeps a synchronized list of events in memory. Whenever it receives an event, it adds it to `telemetry-output.txt` and updates the JSON report. Its `exportPdf()` method generates the final PDF report. |
| ReportStrategy | Report | Defines the `write(List<TelemetryEvent>)` method used by the different report generators. |
| JsonReportStrategy | Report | Converts all recorded events and a summary of the session into JSON and saves them to `telemetry-output.json`. |
| PdfReportStrategy | Report | Collects information from the events and uses Apache PDFBox to generate a one-page summary in `telemetry-report.pdf`. |

**Section 4: Data Flow Narrative**

**Start-up**

When BlueJ starts the extension, it calls `TelemetryExtension.startup`, which creates a `TelemetryFacade`. The facade then creates a single `FileEventSink` and passes it to each collector. It also registers the invocation, class, package and compile listeners with BlueJ. Once setup is complete, `start()` starts the edit poller and the lifecycle watcher thread.

**Steady state**

While the extension is running, each type of activity is handled by its own collector. They all send the events they collect to the same sink.

1. **Running code.** When BlueJ fires an `invocationFinished` event, `ExecutionListener` creates an `ExecutionEvent` and sends it to the sink using `sink.record`.
2. **Compiling.** BlueJ sends compile callbacks to `CompileTracker`, which creates a `CompileEvent` for each one. For compilation errors, it also assigns a normalised `errorKey` before recording the event.
3. **Editing.** Every second, `EditPoller` checks the text in each open editor. It uses `EditCalculator` to measure the changes and then records an `EditEvent` containing the results.
4. **Active and idle time.** `ClassTracker` attaches a `TypingListener` to each editor. Whenever a student types, the listener sends a timestamp to `ActivityTracker`, which keeps track of the editing activity. The totals are collected when the package closes, at which point `PackageTracker` records an `ActivityEvent`.
5. **Project and class lifecycle.** BlueJ sends package and class events to `LifecycleCollector`, which passes them to `ProjectTracker`. At the same time, `ProjectWatcher` monitors the file system for changes. After waiting for the debounce period, it calls `ProjectTracker.reconcile` with an updated `SourceFiles.snapshot`. The tracker compares this snapshot with its existing records and sends any detected lifecycle changes to its `LifecycleSink`. A lambda in the facade then wraps each `LifecycleEvent` in a `LifecycleEventAdapter` and records it.

**Recording**

The `FileEventSink.record` method is synchronized so that events can be handled safely. Each time it receives an event, it adds it to the in-memory list, appends a line to `telemetry-output.txt` and calls `JsonReportStrategy.write` with the full event list. This keeps the JSON report up to date throughout the session.

**Shutdown**

When BlueJ calls `terminate`, the facade's `stop()` method handles the shutdown process. It first stops the edit poller, then calls `LifecycleCollector.shutdown()`. This unregisters the listeners, closes the watcher and records a `PROJECT_CLOSED` event with the reason `session-end` for any projects that are still open. Finally, the facade calls `sink.exportPdf()`, which uses `PdfReportStrategy` to generate the summary report.

**Section 5: Layering & Dependency Direction **

```mermaid
flowchart TB
    L1["1. Entry and composition<br/>TelemetryExtension, TelemetryFacade"]
    L2["2. Collectors<br/>listeners and pollers that talk to BlueJ"]
    L3["3. Tracking logic and helpers<br/>ProjectTracker, ProjectWatcher, ActivityTracker,<br/>EditCalculator, SourceFiles, NewProjectHeuristic"]
    L4["4. Event model<br/>TelemetryEvent, LifecycleEvent"]
    L5["5. Sink and reporting<br/>EventSink, FileEventSink, ReportStrategy"]

    L1 --> L2
    L1 --> L5
    L2 --> L3
    L2 --> L4
    L2 -- "via EventSink interface" --> L5
    L3 --> L4
    L5 --> L4
```
Dependencies flow in one direction, following a few rules:

**BlueJ is only used at the top level**. Only the entry classes and collectors import `bluej.extensions2` (with `EditPoller` also using JavaFX). The other classes, including `ProjectTracker`, `ProjectWatcher`, `ActivityTracker`, `EditCalculator`, `SourceFiles` and `NewProjectHeuristic`, rely only on the JDK. This makes them easier to unit test without needing BlueJ. `ProjectTracker` also accepts an injected `Clock`, which allows tests to control time and produce predictable results.
**Collectors use interfaces to send events**. `ExecutionListener`, `EditPoller`, `CompileTracker` and `PackageTracker` all receive an `EventSink`, while `ProjectTracker` uses a `LifecycleSink`. The concrete `FileEventSink` is only known to `TelemetryFacade`, which handles the system setup.
**The event model is independent**. Event classes simply hold data and do not depend on collectors or sinks.
**Reporting works directly with the event model**. Report strategies read events through `TelemetryEvent` and its concrete subclasses. They do not need to interact with the collectors.

**Section 6: Extension points**

| To add... | What to do | Other changes needed |
|---|---|---|
| A new type of event (for example, debugger or test-run events) | Create a class that implements `TelemetryEvent`. It should have a `getTimeStamp()` method and a `toString()` method that returns the line to be written to the text log. | Add a case for the new event in `JsonReportStrategy.serialize` and include it in the event aggregation in `PdfReportStrategy`. Otherwise, the event will only appear in the text log. |
| A new collector | Create a class that takes an `EventSink` and implements the required BlueJ listener. It should use `sink.record(...)` to send events. | Create and register the collector in `TelemetryFacade`. If it needs to be started and stopped, add it to the `start()` and `stop()` methods. |
| A new report format (CSV, HTML) | Create a class that implements `ReportStrategy.write(List<TelemetryEvent>)`. | Create an instance of it in `FileEventSink` and call it from `record` or `exportPdf`. The strategies could also be passed in through the constructor to avoid having to change `FileEventSink` each time. |
| A different event destination (database, HTTP endpoint) | Create a class that implements `EventSink.record`. | Replace `new FileEventSink()` in `TelemetryFacade` with the new implementation. The collectors can stay the same. The `exportPdf()` call in the facade would also need to be changed into a general shutdown hook. |
| New lifecycle events | Add a new value to `LifecycleEventType` and make `ProjectTracker` send that event. | No other changes are needed because `LifecycleEventAdapter` already passes any event type to the sink. |
| Changing how something behaves | Update the relevant constant. For example, the poll interval (1 s) in `EditPoller.start`, `IDLE_THRESHOLD_MS` in `ActivityTracker`, `DEFAULT_DEBOUNCE_MILLIS` in `ProjectWatcher`, or `NEW_PROJECT_WINDOW_MILLIS` in `NewProjectHeuristic`. You can also update the `PATCHES` table in `CompileTracker` to support new compiler-error categories. | No other changes are needed. |
