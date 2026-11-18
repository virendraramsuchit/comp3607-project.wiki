# Overall Class Diagram

<img width="1600" height="983" alt="Overall class for wiki" src="https://github.com/user-attachments/assets/5e01ae43-cb97-46e9-8473-0460c5bffa46" />

*Figure 1: Overall class diagram of the telemetry plugin. All four patterns below appear in this diagram.*

The plugin uses four design patterns: [Facade](#facade-pattern), [Strategy](#strategy-pattern), [Adapter](#adapter-pattern) and [Observer](#observer-pattern).

# DESIGN PATTERNS

## Facade Pattern

---

## Class diagram


<img width="904" height="529" alt="WhatsApp Image 2026-11-17 at 14 01 36" src="https://github.com/user-attachments/assets/732f4c2b-1fb5-4c01-9d31-7f682f7f528d" />


*Figure 2: Facade pattern in the telemetry plugin. `TelemetryExtension` (client) talks only to `TelemetryFacade`, which builds and wires the subsystem classes.*

---

## Where it is applied

| Role | Our code |
|---|---|
| **Facade** | [`TelemetryFacade`](src/TelemetryFacade.java), with its methods [`start()`](src/TelemetryFacade.java) and [`stop()`](src/TelemetryFacade.java) |
| **Client** | [`TelemetryExtension`](src/TelemetryExtension.java): its [`startup(BlueJ)`](src/TelemetryExtension.java) and [`terminate()`](src/TelemetryExtension.java) methods only talk to the facade, through the field [`facade`](src/TelemetryExtension.java) |
| **Subsystem classes** | [`FileEventSink`](src/FileEventSink.java), [`EditPoller`](src/EditPoller.java), [`LifecycleCollector`](src/LifecycleCollector.java), [`CompileTracker`](src/CompileTracker.java), [`ClassTracker`](src/ClassTracker.java), [`PackageTracker`](src/PackageTracker.java), [`ActivityTracker`](src/ActivityTracker.java) (the seven `private final` fields of the facade), [`ExecutionListener`](src/ExecutionListener.java) (created and registered, not stored) |

---

## Annotated code

### [`TelemetryExtension`](src/TelemetryExtension.java): the whole plugin starts and stops through two calls

```java
public class TelemetryExtension extends Extension {
    private TelemetryFacade facade;                                 // (1)

    @Override
    public void startup(BlueJ bluej) {
        try {
            facade = new TelemetryFacade(bluej);                    // (2)
            facade.start();
        } catch (IOException e) {
            System.err.println("[Telemetry Tracker Extension] could not start: " + e.getMessage());
        }
    }

    @Override
    public void terminate() {
        if (facade != null) facade.stop();                          // (3)
    }
}
```

### [`TelemetryFacade`](src/TelemetryFacade.java): the facade builds and wires the subsystem

```java
public TelemetryFacade(BlueJ bluej) throws IOException {
    sink = new FileEventSink();                                     // (4)
    bluej.addInvocationFinishedListener(new ExecutionListener(sink));
    editPoller = new EditPoller(bluej, sink);
    activityTracker = new ActivityTracker();
    classTracker    = new ClassTracker(activityTracker);
    packageTracker  = new PackageTracker(activityTracker, classTracker, sink);
    compileTracker  = new CompileTracker(sink);
    bluej.addClassListener(classTracker);                           // (5)
    bluej.addPackageListener(packageTracker);
    bluej.addCompileListener(compileTracker);
    LifecycleSink lifecycleSink = event -> sink.record(new LifecycleEventAdapter(event));
    lifecycle = new LifecycleCollector(bluej, lifecycleSink);
}

public void start() {
    editPoller.start();
    lifecycle.register();
}

public void stop() {                                                // (6)
    editPoller.stop();
    lifecycle.shutdown();
    sink.exportPdf();
}
```

### What each annotation shows

1. The client holds one reference: the facade. It knows nothing about the other classes.
2. One constructor call builds the whole plugin.
3. One call shuts it all down when BlueJ closes.
4. Every subsystem object is created in one place, so the wiring is easy to read and change.
5. Registration with BlueJ is also hidden inside the facade.
6. The shutdown order matters: stop collecting edits, record the close of open projects, then write the PDF. The facade guarantees it.

---

## Benefits

- **Stable client:** `TelemetryExtension` stays at about 30 lines and never changes when a collector is added or removed.
- **Correct ordering, defined once:** startup and shutdown order live in one place, so the PDF is always written after the last lifecycle events are recorded.
- **Independent testing:** each subsystem class can be built and tested without the others (147 unit tests run without BlueJ).


## Strategy Pattern


---

## Class diagram
<img width="904" height="529" alt="StratForWiki" src="https://github.com/user-attachments/assets/ecac1908-3234-4afa-9865-8a84253e5976" />


*Figure 3: Strategy pattern in the telemetry plugin. `FileEventSink` (context) holds two `ReportStrategy` references and calls `write()` without knowing which format is produced.*

---

## Where it is applied

| Role | Our code |
|---|---|
| **Strategy interface** | [`ReportStrategy`](src/ReportStrategy.java): [`write(List<TelemetryEvent> events)`](src/ReportStrategy.java) |
| **Concrete strategies** | [`JsonReportStrategy`](src/JsonReportStrategy.java) (writes `telemetry-output.json`) and [`PdfReportStrategy`](src/PdfReportStrategy.java) (writes `telemetry-report.pdf`) |
| **Context** | [`FileEventSink`](src/FileEventSink.java): fields [`jsonStrategy`](src/FileEventSink.java) and [`pdfStrategy`](src/FileEventSink.java), used in [`record()`](src/FileEventSink.java) and [`exportPdf()`](src/FileEventSink.java) |
| **Client** | [`TelemetryFacade`](src/TelemetryFacade.java): calls `sink.exportPdf()` in `stop()`; every collector calls `sink.record()` |

---

## Annotated code

```java
public interface ReportStrategy {
    void write(List<TelemetryEvent> events);                        // (1)
}

public class FileEventSink implements EventSink {
    private final List<TelemetryEvent> events = new ArrayList<>();
    private final ReportStrategy jsonStrategy;                      // (2)
    private final ReportStrategy pdfStrategy;
    private final Path txtFile;

    public FileEventSink() {
        this.jsonStrategy = new JsonReportStrategy();               // (3)
        this.pdfStrategy  = new PdfReportStrategy();
        this.txtFile = Path.of(System.getProperty("user.home"), "telemetry-output.txt");
    }

    @Override
    public synchronized void record(TelemetryEvent event) {
        events.add(event);
        appendText(event);
        jsonStrategy.write(events);                                 // (4)
    }

    public void exportPdf() {
        pdfStrategy.write(events);                                  // (4)
    }
}
```

1. One method is the whole contract for a report format.
2. The context stores its strategies by the interface type, not the concrete class.
3. The concrete strategies are chosen in one place, the constructor. (Because `FileEventSink` creates them itself, its relationship to them is composition.)
4. The context calls `write()` without knowing whether it produces JSON or PDF.

---

## Benefits

- A new output format (CSV, HTML) is a new class implementing `ReportStrategy`; `FileEventSink`'s recording logic does not change.
- Each format is tested on its own: `JsonReportStrategyTest` (12 tests) and `PdfReportStrategyTest` (4 tests).
- JSON and PDF formatting code is kept out of the sink, which only stores events.

## Adapter Pattern


---

## Class diagram
<img width="904" height="529" alt="Adapterforwiki" src="https://github.com/user-attachments/assets/0d9b81fb-ece8-42db-a686-60cf67e51725" />



*Figure 4: Adapter pattern in the telemetry plugin. `LifecycleEventAdapter` implements `TelemetryEvent` and wraps a `LifecycleEvent`, so lifecycle events can flow through `FileEventSink`.*

---

## Where it is applied

| Role | Our code |
|---|---|
| **Target** | [`TelemetryEvent`](src/TelemetryEvent.java): [`getTimeStamp()`](src/TelemetryEvent.java) |
| **Adaptee** | [`LifecycleEvent`](src/LifecycleEvent.java): the lifecycle module's own event class, with [`getEpochMillis()`](src/LifecycleEvent.java) |
| **Adapter** | [`LifecycleEventAdapter`](src/LifecycleEventAdapter.java): field [`wrapped`](src/LifecycleEventAdapter.java), methods [`getTimeStamp()`](src/LifecycleEventAdapter.java) and [`getWrapped()`](src/LifecycleEventAdapter.java) |
| **Client** | [`FileEventSink`](src/FileEventSink.java), which stores and reports `TelemetryEvent`s; the adapter is created by the lambda in the [`TelemetryFacade`](src/TelemetryFacade.java) constructor |

---

## Annotated code

```java
public class LifecycleEventAdapter implements TelemetryEvent {      // (1)

    private final LifecycleEvent wrapped;                           // (2)
    private final long timestamp;

    public LifecycleEventAdapter(LifecycleEvent event) {
        this.wrapped = event;
        this.timestamp = event.getEpochMillis();                    // (3)
    }

    public LifecycleEvent getWrapped() { return wrapped; }          // (4)

    @Override public long getTimeStamp() { return timestamp; }

    @Override public String toString() {
        return "LIFECYCLE " + wrapped.toString();
    }
}

// In the TelemetryFacade constructor:
LifecycleSink lifecycleSink = event -> sink.record(new LifecycleEventAdapter(event));   // (5)
```

1. The adapter implements the interface the client expects.
2. It holds the adaptee it wraps.
3. It translates the adaptee's `getEpochMillis()` into the target's `getTimeStamp()`.
4. The report strategies can still reach the original event to read its type and details.
5. Every lifecycle event is wrapped as it is sent to the shared sink.

---

## Benefits

- The lifecycle module was built and tested separately (66 tests) and joined the shared event pipeline without changing `LifecycleEvent` or `FileEventSink`.
- `LifecycleEvent` stays immutable and independent of the rest of the plugin, so it can be reused or tested on its own.

## Observer Pattern



## Class diagram

<img width="904" height="529" alt="Observerforwiki" src="https://github.com/user-attachments/assets/657b06f9-c619-4a39-a565-011fe2aa5807" />


*Figure 5: Observer pattern in the telemetry plugin. `BlueJ` is the subject; our trackers implement BlueJ's listener interfaces and are registered with it.*

---

## Where it is applied

| Role | Our code |
|---|---|
| **Subject and Concrete Subject** | BlueJ (`bluej.extensions2.BlueJ`). The BlueJ API has no separate Subject interface, so the `BlueJ` class plays both roles. **Attach:** `addCompileListener()`, `addClassListener()`, `addPackageListener()`, `addInvocationFinishedListener()`. **Detach:** `removeClassListener()`, `removePackageListener()`. **Notify:** BlueJ calls the listener methods when the event happens. |
| **Observer (update interfaces)** | BlueJ's listener interfaces `CompileListener`, `ClassListener`, `PackageListener`, `InvocationFinishedListener` and the editor's `DocumentListener` |
| **Concrete Observers** | [`CompileTracker`](src/CompileTracker.java) (CompileListener), [`ExecutionListener`](src/ExecutionListener.java) (InvocationFinishedListener), [`ClassTracker`](src/ClassTracker.java) (ClassListener), [`PackageTracker`](src/PackageTracker.java) (PackageListener), [`LifecycleCollector`](src/LifecycleCollector.java) (PackageListener and ClassListener), [`TypingListener`](src/TypingListener.java) (DocumentListener, attached to each class's JavaEditor) |
| **Where observers attach** | [`TelemetryFacade`](src/TelemetryFacade.java) constructor; [`LifecycleCollector`](src/LifecycleCollector.java) `register()` and `shutdown()`; [`ClassTracker`](src/ClassTracker.java) `attach(BClass)` |

---

## Annotated code

### [`CompileTracker`](src/CompileTracker.java): a concrete observer implements the update methods of its interface

```java
public class CompileTracker implements CompileListener {            // (1)
    private final EventSink sink;
    ...
    public void compileError(bluej.extensions2.event.CompileEvent event) {   // (2)
        String fileName = (event.getFiles() != null && event.getFiles().length > 0)
                ? event.getFiles()[0].getName() : null;
        int line = event.getErrorLineNumber();
        String rawMessage = event.getErrorMessage();
        String key = errorKey(rawMessage);
        ...
        errorCounts.merge(key, 1, Integer::sum);
```

### [`LifecycleCollector`](src/LifecycleCollector.java): attaching to and detaching from the subject

```java
public void register() {
    watcher.start();
    bluej.addPackageListener(this);                                 // (3)
    bluej.addClassListener(this);
}

public void shutdown() {
    try {
        bluej.removePackageListener(this);                          // (4)
        bluej.removeClassListener(this);
    } catch (Exception ignored) {
        // the extension may already be unloaded
    }
    watcher.close();
    tracker.shutdown("session-end");
}
```

1. Implementing the BlueJ interface makes the class an observer.
2. BlueJ calls this method (notify) each time javac reports an error; the observer reads the details from the notification.
3. Attach: the observer subscribes to the subject.
4. Detach: the observer unsubscribes when the session ends.

---

## Benefits

- The plugin reacts to events as they happen instead of repeatedly checking BlueJ's state.
- Several independent observers can listen to the same subject: `ClassTracker` and `LifecycleCollector` both receive class events and do different work.
- New kinds of tracking are added by writing a new listener and registering it, with no change to BlueJ or to existing listeners.