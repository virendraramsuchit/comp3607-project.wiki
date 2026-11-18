# DESIGN PATTERNS

## Facade Pattern

---

## Class diagram


<img width="904" height="529" alt="WhatsApp Image 2026-11-17 at 14 01 36" src="https://github.com/user-attachments/assets/732f4c2b-1fb5-4c01-9d31-7f682f7f528d" />


*Figure 1: Facade pattern in the telemetry plugin. `TelemetryExtension` (client) talks only to `TelemetryFacade`, which builds and wires the subsystem classes.*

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