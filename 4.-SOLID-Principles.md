## SOLID Principles
<table>
  <tr>
    <th>Principle</th>
    <th>How the plugin follows it</th>
    <th>Evidence in our code</th>
  </tr>
  <tr>
    <td><b>S: Single Responsibility</b><br>A class should have only one reason to change.</td>
    <td>Each class does one job. Collecting, calculating, storing and formatting are kept in separate classes.</td>
    <td>
      <ul>
        <li><a href="API-Documentation#editcalculator">EditCalculator</a> only calculates edit distance.</li>
        <li><a href="API-Documentation#activitytracker">ActivityTracker</a> only splits time into active and idle.</li>
        <li><a href="API-Documentation#sourcefiles">SourceFiles</a> only recognises and fingerprints source files.</li>
        <li><a href="API-Documentation#projectwatcher">ProjectWatcher</a> only watches folders, while <a href="API-Documentation#projecttracker">ProjectTracker</a> decides what the changes mean.</li>
        <li><a href="API-Documentation#fileeventsink">FileEventSink</a> only stores events; formatting is done by <a href="API-Documentation#jsonreportstrategy">JsonReportStrategy</a> and <a href="API-Documentation#pdfreportstrategy">PdfReportStrategy</a>.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>O: Open/Closed</b><br>Classes should be open for extension but closed for modification.</td>
    <td>New behaviour is added by writing new classes or data, not by editing classes that already work.</td>
    <td>
      <ul>
        <li>A new report format is a new class implementing <a href="API-Documentation#reportstrategy">ReportStrategy</a> (Strategy pattern).</li>
        <li>A new kind of tracking is a new listener registered in <a href="API-Documentation#telemetryfacade">TelemetryFacade</a> (Observer pattern).</li>
        <li>A new compile-error category is one more row in the <code>PATCHES</code> table of <a href="API-Documentation#compiletracker">CompileTracker</a>; <code>errorKey()</code> does not change.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>L: Liskov Substitution</b><br>Subtypes must be usable wherever their parent type is expected.</td>
    <td>Every implementation of an interface can replace another without breaking the code that uses it.</td>
    <td>
      <ul>
        <li>All five event classes, <a href="API-Documentation#editevent">EditEvent</a>, <a href="API-Documentation#executionevent">ExecutionEvent</a>, <a href="API-Documentation#compileevent">CompileEvent</a>, <a href="API-Documentation#activityevent">ActivityEvent</a> and <a href="API-Documentation#lifecycleeventadapter">LifecycleEventAdapter</a>, can be passed to <code>EventSink.record()</code> and stored in the same list.</li>
        <li>Any <a href="API-Documentation#eventsink">EventSink</a> works with the collectors: the plugin uses <a href="API-Documentation#fileeventsink">FileEventSink</a>, and <code>CompileTracker()</code> uses a do-nothing sink.</li>
        <li>Any <a href="API-Documentation#lifecyclesink">LifecycleSink</a> works with <a href="API-Documentation#projecttracker">ProjectTracker</a>: the plugin passes a lambda and the tests pass a <code>RecordingSink</code>.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>I: Interface Segregation</b><br>Classes should not be forced to depend on methods they do not use.</td>
    <td>Our interfaces are small and focused, each with exactly one method.</td>
    <td>
      <ul>
        <li><a href="API-Documentation#telemetryevent">TelemetryEvent</a>: <code>getTimeStamp()</code></li>
        <li><a href="API-Documentation#eventsink">EventSink</a>: <code>record()</code></li>
        <li><a href="API-Documentation#reportstrategy">ReportStrategy</a>: <code>write()</code></li>
        <li><a href="API-Documentation#lifecyclesink">LifecycleSink</a>: <code>accept()</code></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>D: Dependency Inversion</b><br>Depend on abstractions, not on concrete classes.</td>
    <td>Classes receive interfaces through their constructors instead of creating or naming concrete classes.</td>
    <td>
      <ul>
        <li><a href="API-Documentation#compiletracker">CompileTracker</a>, <a href="API-Documentation#executionlistener">ExecutionListener</a>, <a href="API-Documentation#editpoller">EditPoller</a> and <a href="API-Documentation#packagetracker">PackageTracker</a> receive an <a href="API-Documentation#eventsink">EventSink</a>, not a <a href="API-Documentation#fileeventsink">FileEventSink</a>.</li>
        <li><a href="API-Documentation#projecttracker">ProjectTracker</a> receives a <a href="API-Documentation#lifecyclesink">LifecycleSink</a> and a <code>Clock</code>, so the tests can pass a <code>MutableClock</code> and control time.</li>
        <li><a href="API-Documentation#fileeventsink">FileEventSink</a> stores its strategies as <a href="API-Documentation#reportstrategy">ReportStrategy</a> fields, not as the concrete classes.</li>
      </ul>
    </td>
  </tr>
</table>

**Design trade-off:** <br>
[JsonReportStrategy](API-Documentation#jsonreportstrategy) and [PdfReportStrategy](API-Documentation#pdfreportstrategy) check each event's class with `instanceof` to decide how to report it, so adding a new event type means updating both strategies. A future improvement is to let each event describe itself, for example with a `toJson()` method on [TelemetryEvent](API-Documentation#telemetryevent), so the strategies would not need to change.