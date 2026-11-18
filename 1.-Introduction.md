# Welcome to the comp3607-project wiki!
## **Team Information:**<br>
**Group Number: 26** <br>
Members:<br>
* Sadiyah Babwah (816039331) <br>
* Cathreena Paul (816044137) <br>
* Virendra Ramsuchit (816039728) <br> <br>

##  **Member Roles:** <br>
Sadiyah:<br>
* Contribution: Design and built lifecycle tracking. <br>
* Classes: LifecycleCollector, ProjectTracker, ProjectWatcher, SourceFiles, NewProjectHeuristic, LifecycleSink, LifecycleEvent, LifecycleEventType. <br>
* Tests: ProjectTrackerTest, ProjectWatcherTest, SourceFilesTest, NewProjectHeuristicTest, LifecycleEventTest. <br><br>

Virendra:<br>
* Contribution: Event Storage and Report Output(JSON and PDF). <br>
* Classes:TelemetryEvent, EventSink, FileEventSink, ReportStrategy, JsonReportStrategy, PdfReportStrategy.<br>
* Integration: TelemetryExtension, TelemetryFacade and LifecycleEventAdapter.<br>

Cathreena:<br>
* Contribution: Data collection: Edits, Compilation and Execution.<br>
* Classes: EditPoller, EditCalculator, EditEvent, CompileTracker, CompileEvent, ExecutionListener, ExecutionEvent, ActivityTracker, ClassTracker, PackageTracker, TypingListener, ActivityEvent. <br>

##  **Scope Objectives:**<br>
* The plugin will:<br>
->Track the project lifecycle: record when a project is opened, closed, created or deleted, and how long it was open.<br>
->Track the class lifecycle: record when a class is created, changed, renamed or deleted, whether in BlueJ or directly in the project folder.<br>
->Track editing: check open editors once a second and record each edit with the number of characters changed. A gap of more than 10 seconds between edits counts as idle time.<br>
->Track compilation: record every compile as started, succeeded or failed. For each error, record the message, source file, line number, time and an error category worked out from the message (BlueJ does not expose javac error codes).<br>
->Track execution: record every method or constructor run with its class, method and outcome. Runs that end in a runtime exception are marked as exceptions.<br>
->Produce a JSON file: every event with its timestamp, plus a session summary: duration, active and idle time, characters edited per class, lifecycle events by type, compile successes and failures, errors by category, and runs and exceptions per class.<br>
->Produce a PDF report: a session overview, lifecycle and compilation summaries with an error breakdown, runtime statistics, and charts of run outcomes, errors by category and lifecycle events.<br>
->Stay out of the way: run inside BlueJ without changing the student's code, and do slow work (folder watching, edit checks) on background timers so BlueJ stays responsive.<br><br>
* The plugin will not:<br>
->Track UI actions such as resizing windows or clicking through menus.<br>
->Capture the type or message of runtime exceptions, or console output.<br>
->Record javac error codes, a student ID, or send data anywhere outside the student's computer.<br><br>

## **Project Purpose:**<br>
The telemetry this plugin collects and shows the process behind the output of a student's final code, it shows how often the student compiled, which kinds of errors they hit and fixed, which methods failed when run, and how their time was split between active work and idle time. The plugin collects this without changing the student's code or how they use BlueJ.<br><br>

## **Session Outputs Generated:**<br>
* telemetry-output.txt -> is written after every event with one line per event, in order.<br>
* telemetry-output.json -> is written after every event containing every event plus the session summary.<br>
* telemetry-report.pdf -> is written when blueJ closes containing the session report with tables and charts.<br>




         
