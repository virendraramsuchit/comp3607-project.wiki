## SOLID principles

| Principle | How the plugin follows it | Evidence in our code |
| --- | --- | --- |
| **S: Single Responsibility**<br>
A class should have only one reason to change. | Each class does one job. Collecting, calculating, storing and formatting are kept in separate classes. | [EditCalculator](API-Documentation#editcalculator) only calculates edit distance.<br>
[ActivityTracker](API-Documentation#activitytracker) only splits time into active and idle.<br>
[SourceFiles](API-Documentation#sourcefiles) only recognises and fingerprints source files.<br>
[ProjectWatcher](API-Documentation#projectwatcher) only watches folders, while [ProjectTracker](API-Documentation#projecttracker) decides what the changes mean.<br>[FileEventSink](API-Documentation#fileeventsink) only stores events; formatting is done by [JsonReportStrategy](API-Documentation#jsonreportstrategy) and [PdfReportStrategy](API-Documentation#pdfreportstrategy). |
| **O: Open/Closed**<br>
Classes should be open for extension but closed for modification. | New behaviour is added by writing new classes or data, not by editing classes that already work. | A new report format is a new class implementing [ReportStrategy](API-Documentation#reportstrategy) (Strategy pattern).<br>
A new kind of tracking is a new listener registered in [TelemetryFacade](API-Documentation#telemetryfacade) (Observer pattern).<br>
A new compile-error category is one more row in the `PATCHES` table of [CompileTracker](API-Documentation#compiletracker); `errorKey()` does not change. |
| **L: Liskov Substitution**<br>
Subtypes must be usable wherever their parent type is expected. | Every implementation of an interface can replace another without breaking the code that uses it. | All five event classes, [EditEvent](API-Documentation#editevent), [ExecutionEvent](API-Documentation#executionevent), [CompileEvent](API-Documentation#compileevent), [ActivityEvent](API-Documentation#activityevent) and [LifecycleEventAdapter](API-Documentation#lifecycleeventadapter), can be passed to `EventSink.record()` and stored in the same list.<br>
Any [EventSink](API-Documentation#eventsink) works with the collectors: the plugin uses [FileEventSink](API-Documentation#fileeventsink), and `CompileTracker()` uses a do-nothing sink.<br>
Any [LifecycleSink](API-Documentation#lifecyclesink) works with [ProjectTracker](API-Documentation#projecttracker): the plugin passes a lambda and the tests pass a `RecordingSink`. |
| **I: Interface Segregation**<br>
Classes should not be forced to depend on methods they do not use. | Our interfaces are small and focused, each with exactly one method. | [TelemetryEvent](API-Documentation#telemetryevent): `getTimeStamp()`<br>
[EventSink](API-Documentation#eventsink): `record()`<br>
[ReportStrategy](API-Documentation#reportstrategy): `write()`<br>
[LifecycleSink](API-Documentation#lifecyclesink): `accept()` |
| **D: Dependency Inversion**<br>
Depend on abstractions, not on concrete classes. | Classes receive interfaces through their constructors instead of creating or naming concrete classes. | [CompileTracker](API-Documentation#compiletracker), [ExecutionListener](API-Documentation#executionlistener), [EditPoller](API-Documentation#editpoller) and [PackageTracker](API-Documentation#packagetracker) receive an [EventSink](API-Documentation#eventsink), not a [FileEventSink](API-Documentation#fileeventsink).<br>[ProjectTracker](API-Documentation#projecttracker) receives a [LifecycleSink](API-Documentation#lifecyclesink) and a `Clock`, so the tests can pass a `MutableClock` and control time.<br>[FileEventSink](API-Documentation#fileeventsink) stores its strategies as [ReportStrategy](API-Documentation#reportstrategy) fields, not as the concrete classes. |

**Design trade-off:** <br>
[JsonReportStrategy](API-Documentation#jsonreportstrategy) and [PdfReportStrategy](API-Documentation#pdfreportstrategy) check each event's class with `instanceof` to decide how to report it, so adding a new event type means updating both strategies. A future improvement is to let each event describe itself, for example with a `toJson()` method on [TelemetryEvent](API-Documentation#telemetryevent), so the strategies would not need to change.