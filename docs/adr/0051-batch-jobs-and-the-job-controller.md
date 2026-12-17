# ADR-0051 — Batch jobs: a JOB_CONTROL process keeps the queues in memory, reached through MBA1:, and a job's log is a process-permanent file

Dec 17, 2026 · @Marko Mikulicic

Proposed. `JOB_CONTROL`, a detached process that `SYSTARTUP_VMS.COM`
starts, keeps the batch queues and their jobs in memory and runs each
job in a process of its own. `$SNDJBC` and `$GETQUI` write their request
to the job controller's mailbox, `MBA1:`, which the executive makes at
boot, as VMS's does, and read the answer from a temporary mailbox.
A job's process runs `LOGINOUT`, which logs the job's user in, then DCL,
which opens the log file and makes `SYS$OUTPUT` and `SYS$ERROR` name it
the way VMS's DCL does, an escape, a null and the file's IFI, so RMS,
`LIB$PUT_OUTPUT` and `$PUTMSG` write there.
`t8y:/utils/job-controller` and `t8y:/rms/ppf`.

## Context

PRD-0003's step 9 asks for batch: `JOB_CONTROL`, `$SNDJBC`, `$GETQUI`,
the queue commands, `SUBMIT`, `SHOW QUEUE`, `SYNCHRONIZE` and
`$BRKTHRU` for `/NOTIFY`, so that a procedure can be submitted and its
log typed once `SYNCHRONIZE` returns.

On VMS, programs ask for everything to do with queues with `$SNDJBC`
(make, start, stop and delete queues; submit, change and delete jobs)
and read with `$GETQUI`, each with an item list. Both are executive mode
services that send the request, with the caller's identity, to the job
controller's mailbox, `MBA1:`, and wait for the answer. Since V5.5 a
queue manager keeps the queues in `SYS$SYSTEM:QMAN$MASTER.DAT` and a
queue and journal file, and `JOB_CONTROL` on each node creates the batch
processes. A batch job's process is a detached process, mode
`JPI$K_BATCH`, that `LOGINOUT` logs in as the submitter (it asks the job
controller who that is with `SJC$_BATCH_SERVICE`). DCL then opens the
log file, `SYS$LOGIN:name.LOG` by default, defines `SYS$OUTPUT` and
`SYS$ERROR` as it, and runs `SYLOGIN.COM`, `LOGIN.COM` and the procedure
with verify on. Those logical names hold a process-permanent file: their
value starts with an escape and a null, then the IFI of the file DCL
holds open, then the file's name. An image's `$OPEN` of such a name
gets the open file, indirect access, so whatever the job writes lands in
its log. When the job's process goes, its termination message tells the
job controller, which answers `SYNCHRONIZE` and sends `/NOTIFY`'s
message.

vaxpunk had none of it. It had detached processes with termination
mailboxes, `STARTUP` running a procedure without a terminal and ending
with `job terminated`, `LOGINOUT` with `EXE$LOGIN`
([ADR-0029](0029-loginout-and-sysuaf.md)), `$BRKTHRU`, `$BINTIM`, and
files DCL keeps open across images (`PCB$L_CLIFILES`), but no logical
name for them: `SYS$OUTPUT` was always a device that programs wrote with
`$QIO`. RMS's indexed files work, but nothing yet needs the queues to
outlive a boot: the system disk is read only and the ramdisk is made
afresh each time.

## Decision

1. **The mailbox.** `MB$INIT` makes `MBA1:` before `MBA2:`, permanent,
   4096-byte messages, its UCB in `SYS$GL_JOBCTLMB`. `JOB_CONTROL` is
   its reader.
2. **The services.** `SYS$SNDJBC(W)` and `SYS$GETQUI(W)` run in the
   caller's mode, in the vector (`vecjbc.mar`). Each assigns `MBA1:`,
   answers `JBC$_JOBQUEDIS` if no one else has a channel to it, makes a
   temporary mailbox for the answer, and writes a request: the message
   type, `MSG$_SNDJBC` or `MSG$_GETQUI`, the reply mailbox's unit, the
   function, and each item's code, length and buffer: the buffer's bytes
   for an item `JOB_CONTROL` reads, zeros for one it fills in, so a
   caller's old output buffers don't land in a mailbox others can read.
   The answer is the status, which goes in the IOSB, and the items
   filled in. `JOB_CONTROL` learns who asks from the PID the mailbox
   driver keeps with each message, and their username, UIC and
   authorized privileges with `$GETJPI`, so no one can ask in another's
   name. It writes the answer only to a reply mailbox the asker made: a
   mailbox now keeps its creator's PID, which `DVI$_PID` gives. The
   other way round, `JOB_CONTROL` makes itself `MBA1:`'s owner, the
   UCB's `UCB$L_PID`, with `$CMKRNL` when it starts, and the services
   take an answer only from that PID, which `$GETDVI`'s `DVI$_PID`
   gives; another process's message in the reply mailbox is dropped. A
   request `JOB_CONTROL` can't parse is answered with `SS$_BADPARAM`.
3. **The job controller.** `JOBCTL.EXE`, the process `JOB_CONTROL`,
   keeps the queues and jobs in blocks of memory it takes with
   `$EXPREG`. `START/QUEUE/MANAGER` and `INITIALIZE/QUEUE/BATCH/START
   SYS$BATCH` in `SYSTARTUP_VMS.COM` set them up at each boot. A started
   queue with room under its job limit starts its pending jobs in the
   order they came: `$CREPRC` of `LOGINOUT.EXE`, `PRC$M_BATCH` and
   `PRC$M_DETACH`, named `BATCH_entry`, with the submitter's UIC,
   `SYS$INPUT` the procedure, the queue's base priority, its termination
   mailbox `MBA1:`. A job with a
   time waits for it on a `$SETIMR`. A termination message ends the job
   only if the process it is about sent it, which the mailbox's PID says,
   and that process has gone, which `$GETJPI` says, as it has once
   rundown sends the message, so a running job can't end itself early: its `SYNCHRONIZE`
   requests are answered then, with its final status, and `/NOTIFY`
   sends `Job name (queue q, entry n) completed` with `$BRKTHRU`.
4. **The process.** `$CREPRC` makes a process with `PRC$M_BATCH` mode
   `JPI$K_BATCH`; `EXE$LOGIN` leaves that mode alone without a terminal.
   `LOGINOUT` sees the mode, asks `$GETQUI` for the job's user
   (`QUI$_DISPLAY_JOB` with `QUI$M_SEARCH_THIS_JOB`), finds the record in
   `SYSUAF.DAT`, refuses it unless its UIC is the one `JOB_CONTROL` gave
   the process, and logs in with the rights identifier `BATCH`, without a
   welcome, at the queue's base priority, not the user's. A process whose
   `$GETQUI` fails ends there.
5. **The log.** DCL, in a batch process, asks `$GETQUI` for the job's
   name, flags, log file and parameters, creates the log file and
   defines `SYS$OUTPUT` and `SYS$ERROR` in the process table as escape,
   null, the IFI and the resultant name. It turns verify on and runs
   `@SYS$MANAGER:SYLOGIN`, `@SYS$LOGIN:LOGIN`, the procedure with the
   parameters as P1 to P8, and `LOGOUT`, whose `job terminated` line
   ends the log. A log file that can't be made ends the job, with the
   RMS error as its final status, before it runs anything. A job submitted with `/NOLOG_FILE` has no log: its
   `SYS$OUTPUT` and `SYS$ERROR` are the null device, `_NLA0:`, as on
   VMS. `NLA0:` is new: a driver, `nldriver.mar`, whose writes succeed
   and whose reads end with `SS$_ENDOFFILE`, of class `DC$_MAILBOX`,
   type `DT$_NULL` and with `DEV$M_MBX`, as VMS's.
6. **Indirect access in RMS.** `$OPEN` and `$CREATE` of a name that
   translates to such a value, whose IFI is one of the process's
   command interpreter files, give the caller that file: the IFI with bit
   14 set, `FAB$V_PPF`, and the file's attributes. `$CONNECT` connects to
   the stream DCL has; `$GET`, `$PUT` and the rest work on it; `$CLOSE`
   and `$DISCONNECT` leave it open. `LIB$PUT_OUTPUT` and `$PUTMSG` try
   `$ASSIGN` first, as before, and when `SYS$OUTPUT` isn't a device,
   `$PUT` to it through RMS.
7. **`$GETDVI` of a file's name** ignores what follows the colon, and
   of a process-permanent file the escape, null and IFI, as on VMS, so
   `F$GETDVI("SYS$COMMAND","DEVNAM")` in a batch job is the disk's.
8. **The commands.** `QUEMAN.EXE`, as on VMS, does `SUBMIT`,
   `SYNCHRONIZE`, `INITIALIZE/QUEUE`, `START/QUEUE`, `STOP/QUEUE`,
   `DELETE/QUEUE`, `DELETE/ENTRY`, `SET ENTRY`, `SHOW QUEUE` and `SHOW
   ENTRY` with those services, writing VMS's lines and messages. DCL does
   `SHOW TIME` and `WAIT` itself, and `F$MODE()` reads `JPI$_MODE`.

## Alternatives considered

- **Keep the queues in `QMAN$MASTER.DAT`**, an indexed file, as VMS's
  queue manager does. Queues would outlive a boot, but the system disk is
  read only, so the file would live on the ramdisk, which goes with the
  boot too. `SYSTARTUP_VMS.COM` makes `SYS$BATCH` instead, as a site's
  startup does after a new queue database. The file can come once a
  writable system disk does.
- **A queue manager and a job controller, two processes,** as V5.5 and
  later. One node has nothing to share the queue database with, and two
  processes would talk to each other for every job.
- **`$SNDJBC` in executive mode, in the executive,** as VMS's. The
  services only write a mailbox and wait for an answer, which the
  caller's mode can do; the mailbox driver already tells the reader who
  wrote, which is what the executive mode service vouches for on VMS.
- **The job controller logs the user in**, which VMS's does, with
  `LOGINOUT` asking for the details with `SJC$_BATCH_SERVICE`. vaxpunk's
  `LOGINOUT` already finds a user's record and calls `EXE$LOGIN`; asking
  `$GETQUI` for the job's username is one request, and the job controller
  never touches `SYSUAF.DAT`.
- **Make `SYS$OUTPUT` a mailbox that a process of the job controller's
  copies to the log file.** No RMS change, but a process per job, and
  `$OPEN` of `SYS$OUTPUT` would still not reach the file.
- **`$ASSIGN` of a file's name gives the disk's channel**, as VMS's
  `$ASSIGN` does by ignoring what follows the colon. `LIB$GET_INPUT` and
  others would then read a batch job's input with `$QIO` from the disk's
  blocks, so `$ASSIGN` keeps refusing a file's name until they read
  through RMS; only `$GETDVI` takes it.

## Consequences

- `SUBMIT` with `/AFTER`, `/HOLD`, `/LOG_FILE`, `/NOLOG_FILE`, `/NAME`,
  `/NOTIFY`, `/PARAMETERS` and `/QUEUE`; `SYNCHRONIZE`; `SET ENTRY`
  `/HOLD`, `/RELEASE`, `/NAME` and `/AFTER`; `DELETE/ENTRY`, which
  deletes a running job's process; `SHOW QUEUE` with `/FULL`,
  `/ALL_JOBS` and `/SUMMARY`; `SHOW ENTRY`; `INITIALIZE/QUEUE/BATCH`
  with `/START`, `/JOB_LIMIT` and `/BASE_PRIORITY`; `START`, `STOP`,
  `STOP/NEXT` and `DELETE` of a queue; the queue manager's start and
  stop; `SHOW TIME`; `WAIT`.
- Queues and jobs go when the system stops. Not yet: print, generic and
  autostart queues, forms, characteristics, retained jobs, `F$GETQUI`,
  `/USER`, delta times in `/AFTER`, the accounting lines at the end of a
  log, `TYPE` of a running job's log, which is locked while the job
  writes it, and RMS opens of `NLA0:`. A queue's owner and protection are shown, not
  checked; managing queues takes `OPER`, and changing a job its user's
  or `OPER`.
- Mailboxes have no protection mask yet (PRD-0003 tier 1 #1). Anyone
  can write to `MBA1:`, but only in their own name, and can read
  requests meant for `JOB_CONTROL`, which then go unanswered. Answers
  can't be forged, since only `MBA1:`'s owner's count, and `LOGINOUT`
  also logs in only a user whose UIC is the one `JOB_CONTROL` gave the
  process. Someone who fills `MBA1:` can make a job's termination
  message be lost, as any write to a full mailbox is: that job then
  stays executing to `JOB_CONTROL`, where VMS's ends it with
  `JBC$_INTERNALERROR`. Mailbox protection closes both.
- A process-permanent file is open for the process's life; an image
  reaches it only through RMS. Programs that write `SYS$OUTPUT` with
  `$QIO` themselves, and `LIB$GET_INPUT`, which reads `SYS$INPUT` so,
  still fail in a batch job. DCL's own `OPEN` makes no such logical name
  yet (`t8y:/rms/ppf#indirect`).
- `$GETQUI`'s search context is the job controller's, one per process
  that asks, so its `contxt` argument is ignored. A slot whose process
  has gone is reused first; with more than 16 searching at once, the
  oldest search starts again.
- `JOB_CONTROL` checks the asker's authorized privileges, read with
  `$GETJPI` when the request arrives; VMS's `$SNDJBC` sends the current
  ones with the request.
- `MBA1:` has an owner, `JOB_CONTROL`, which `$GETDVI`'s `DVI$_PID`
  shows; VMS's has none.
