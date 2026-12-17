+++
title = "Job controller and queues"
summary = "JOB_CONTROL and the queue manager: SUBMIT, PRINT, batch and print queues"
aka = ["JOB_CONTROL", "QUEUE_MANAGER", "QMAN$MASTER.DAT", "SYS$QUEUE_MANAGER", "$SNDJBC", "$GETQUI", "F$GETQUI", "SUBMIT", "PRINT", "SHOW QUEUE", "SYNCHRONIZE", "SYS$BATCH", "SYS$PRINT", "INITIALIZE/QUEUE", "START/QUEUE/MANAGER", "batch"]
kind = "core"
intent = "goal"
research = "outline"
refs = ["docs/prd/0003-multi-user-vms.md", "docs/adr/0051-batch-jobs-and-the-job-controller.md", "docs/adr/0029-loginout-and-sysuaf.md", "docs/prd/0008-rms-record-and-indexed-files.md", "vms/sysexe/jobctl.mar", "vms/exec/vecjbc.mar", "vms/sysexe/queman.mar"]

[[feature]]
id = "job-control"
title = "A JOB_CONTROL process that keeps the queues, reached through MBA1:"
status = "done"
milestone = "m1"
needs = ["/exec/mailboxes"]
note = "ADR-0051: jobctl.mar, the queues and jobs in memory, SYSTARTUP_VMS.COM starts it"

[[feature]]
id = "qman-master"
title = "The queues kept in SYS$SYSTEM:QMAN$MASTER.DAT from one boot to the next"
status = "todo"
needs = ["/rms/indexed", "#job-control"]
note = "ADR-0051 ponytail: in memory, so SYSTARTUP_VMS.COM makes SYS$BATCH at each boot; waits for a writable system disk"

[[feature]]
id = "sndjbc"
title = "$SNDJBC and $GETQUI"
status = "done"
milestone = "m1"
needs = ["/exec/system-services"]
note = "ADR-0051: vecjbc.mar, in the caller's mode, a request to MBA1: and the answer from a temporary mailbox"

[[feature]]
id = "f-getqui"
title = "F$GETQUI"
status = "todo"
needs = ["#sndjbc"]

[[feature]]
id = "queue-commands"
title = "INITIALIZE/QUEUE/BATCH, START/QUEUE, STOP/QUEUE, DELETE/QUEUE, SHOW QUEUE"
status = "done"
milestone = "m1"
needs = ["/dcl/cld"]
note = "QUEMAN.EXE, queue.cld; START/QUEUE/MANAGER, STOP/QUEUE/NEXT, SHOW QUEUE/FULL/ALL_JOBS/SUMMARY, SHOW ENTRY. Owner and protection shown, not checked"

[[feature]]
id = "submit"
title = "SUBMIT runs a procedure in a batch process as the submitter, with a log file"
status = "done"
milestone = "m1"
needs = ["/utils/loginout#batch", "/exec/processes", "/rms/ppf#log-file"]
note = "ADR-0051: /AFTER, /HOLD, /LOG_FILE, /NAME, /NOTIFY, /PARAMETERS, /QUEUE; /NOLOG_FILE sends the output to NLA0:; no /USER"

[[feature]]
id = "after"
title = "/AFTER and the time in the log: $BINTIM, SHOW TIME"
status = "done"
milestone = "m1"
needs = ["/exec/time-conversion#bintim", "/exec/timers"]
note = "A time, TODAY or TOMORROW; no delta times"

[[feature]]
id = "entries"
title = "DELETE/ENTRY, SET ENTRY, SYNCHRONIZE"
status = "done"
milestone = "m1"
note = "ADR-0051: SYNCHRONIZE answered at the job's end, with its final status"

[[feature]]
id = "notify"
title = "/NOTIFY: a broadcast to the submitter when the job ends"
status = "done"
milestone = "m1"
needs = ["/drivers/terminal#brkthru"]
note = "$BRKTHRU to the username with BRK$C_QUEUE"

[[feature]]
id = "print-queues"
title = "PRINT to a print queue that a symbiont serves"
status = "todo"
milestone = "m1"
note = "PRD-0003 step 10, if its open question says yes. The queue manager starts t8y:/utils/print-symbiont and sends it jobs; the need runs from the symbiont to here"

[[feature]]
id = "generic-queues"
title = "Generic queues (SYS$BATCH, SYS$PRINT) feeding execution queues"
status = "todo"

[[feature]]
id = "forms-characteristics"
title = "Forms, characteristics, job limits, priorities, retention"
status = "todo"

[[feature]]
id = "autostart"
title = "Autostart queues, ENABLE AUTOSTART, and the queue manager restarting with the system"
status = "todo"
note = "Started from the startup procedure (t8y:/utils/startup-shutdown)"

[[feature]]
id = "accounting"
title = "Writes the accounting file: process, image, print and batch records"
status = "todo"
note = "What t8y:/utils/accounting reports on"

[[feature]]
id = "unsolicited-login"
title = "Starts LOGINOUT on a terminal when a key is pressed there"
status = "todo"
needs = ["/drivers/terminal"]
note = "ADR-0029: the swapper creates the console's at once instead (exec.mar ponytail, PRD-0003 tier 1 #2)"

[[feature]]
id = "clusterwide"
title = "One queue database and queue manager for a cluster, with failover"
status = "todo"
note = "PRD-0003 non-goal: clusters (t8y:/exec/cluster)"

[[needs]]
on = "/utils/loginout"
why = "A batch job's process logs in through LOGINOUT, which runs its procedure"

[[needs]]
on = "/exec/processes"
why = "Creates the batch processes and symbionts with $CREPRC"

[[needs]]
on = "/rms/indexed"
why = "QMAN$MASTER.DAT and the queue and journal files are RMS indexed files"

[[needs]]
on = "/exec/mailboxes"
why = "Requests and termination messages reach it through mailboxes"

[[needs]]
on = "/exec/uic-protection"
why = "Queues have an owner and a protection mask; jobs run under their user"

[[needs]]
on = "/exec/mailboxes#attention-asts"
why = "Wakes on a request in its mailbox instead of polling"
soft = true

[[needs]]
on = "/exec/cluster"
why = "Queues shared across a cluster"
soft = true
+++

VMS's batch and print system is a set of queues and the processes that
work them. Programs ask for everything with `$SNDJBC` (make, start and
stop queues; submit, hold and delete jobs) and read with `$GETQUI`;
DCL's `SUBMIT`, `PRINT`, `SHOW QUEUE`, `SYNCHRONIZE` and
`INITIALIZE/QUEUE` are thin layers on those. Early VMS had one process,
`JOB_CONTROL`, for all of it. From V5.5 a queue manager, started with
`START/QUEUE/MANAGER` and on later versions a process of its own,
`QUEUE_MANAGER`, keeps the cluster-wide queue database:
`QMAN$MASTER.DAT` and a queue and journal file per manager.
`JOB_CONTROL` on each node creates batch processes, starts symbionts,
starts `LOGINOUT` on a terminal at its first key and writes the
accounting file. Generic queues such as `SYS$BATCH`
and `SYS$PRINT` hold nothing themselves and pass each job to an
execution queue. A batch job is a detached process that logs in as the
submitter, runs the procedure with `SYS$OUTPUT` a log file, and logs
out.

vaxpunk has batch queues
([ADR-0051](../../adr/0051-batch-jobs-and-the-job-controller.md)): one
process, `JOB_CONTROL`, does the job controller's and the queue
manager's work, keeps the queues and jobs in memory, and reads its
requests from `MBA1:`, where `$SNDJBC` and `$GETQUI` write them.
`SYSTARTUP_VMS.COM` starts it, the queue manager and `SYS$BATCH` at each
boot. A job's process runs `LOGINOUT`, which logs the submitter in, then
DCL, which opens the log file, `SYS$LOGIN:name.LOG` by default, as a
process-permanent file (`t8y:/rms/ppf#log-file`). `QUEMAN.EXE` does the
queue commands. Print is PRD-0003's step 10, if the open question "Is
`PRINT` worth doing without a printer?" says so.
