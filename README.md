# CPU Scheduling Simulator | Operating Systems

A Java simulator comparing process scheduling policies under arrival times, burst lengths, priorities, context switching and dynamic time quanta.

## What it implements

- Preemptive shortest-job-first (shortest remaining time), Round Robin and preemptive priority with aging.
- AG scheduling combines a quantum-based initial phase, priority and shortest-job phases; records quantum history.
- Report execution order, waiting time, turnaround time and aggregate metrics.
- JSON fixture-based runner compares simulated outputs with expected results.

## Source layout

- [`Process.java`](Process.java) — Process state and metrics.
- [`SJFScheduler.java`](SJFScheduler.java) — Preemptive SJF.
- [`RRScheduler.java`](RRScheduler.java) — Round Robin.
- [`Priority_Scheduler.java`](Priority_Scheduler.java) — Preemptive priority and aging.
- [`AGScheduler.java`](AGScheduler.java) — Adaptive AG scheduling.
- [`UnifiedTestRunner.java`](UnifiedTestRunner.java) — JSON parser and interactive validation runner.
- [`test_1.json`](test_1.json) — Example input/expected-output fixture.
- [`AG_test1.json`](AG_test1.json) — AG-specific test fixture.

## Getting started

Install a JDK and add the Gson JAR to your classpath (the test runner imports `com.google.gson`). From the repository root on Linux/macOS, replacing the JAR path:

```bash
javac -cp /path/to/gson.jar *.java
java -cp .:/path/to/gson.jar UnifiedTestRunner
```

Use `;` instead of `:` on Windows. Choose a scheduler or all tests from the menu.

## Scope and limitations

This is a discrete-time educational simulation, not an operating-system kernel. The repository includes expected outputs, but the documentation does not claim a fresh passing test run.
