## Controls engineering and industrial software

I design controls for manufacturing lines, from field I/O and PLC logic to the screens operators use to troubleshoot equipment. I also write software that turns machine signals into production and quality reports.

### Manufacturing work

- **Machine controls** — I work with Allen-Bradley, Siemens, Beckhoff and Modicon PLCs. I use Ladder Logic and Structured Text for equipment sequencing and process control.
- **SCADA and MES** — I build Ignition applications for line monitoring and use Sepasoft MES to analyze OEE and downtime. I also work with AVEVA System Platform, InTouch and ProLeiT brewmaxx.
- **Production data** — I use Python and SQL Server to organize production counts and rejects by line, machine and shift. I build reports in Power BI and automate shift summaries with SharePoint and Power Automate.

### Counting production once

When a reporting job runs twice, the production total should stay the same. I built an Ignition pipeline that groups palletizer counts into five-minute intervals. In SQL Server, the line, palletizer and interval start time form a unique key. Reprocessing a count updates the existing row, so a correction changes the total without counting the interval twice.

### Personal projects

| Project | What to look at |
| --- | --- |
| [TwinCAT Industrial Controls Library](https://github.com/lopezvie/twincat-industrial-library) | A PLC diagnostics library in development. The [motor feedback specification](https://github.com/lopezvie/twincat-industrial-library/blob/main/docs/motor-feedback.md) covers startup, timeouts, lost feedback and recovery. |
| [ModernWar](https://github.com/lopezvie/ModernWar) | A turn-based strategy prototype in C++. The [17 regression tests](https://github.com/lopezvie/ModernWar/blob/master/tests/core_tests.cpp) check how transfers and turns handle invalid input, insufficient funds and overflow. |
