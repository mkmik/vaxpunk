+++
title = "Null device"
summary = "NLA0:, NL:: writes vanish, reads see end of file at once"
aka = ["NLA0:", "NL:", "NLDRIVER", "_NLA0:", "null device"]
kind = "core"
intent = "aspiration"
research = "done"
status = "wip"

[[needs]]
on = "/exec/qio"
why = "An FDT routine that completes every request at once"
+++

`NLA0:`, usually written `NL:`, is VMS's null device. Writes succeed and
go nowhere; reads end with an end of file at once. Procedures send
output they don't want there, with `DEFINE/USER SYS$OUTPUT NL:` before a
command or `/OUTPUT=NL:`; programs open it for an empty input; `COPY
NL: file` makes an empty file; detached processes are often created
with it as their input and output. It is a record device
RMS opens like a file.

vaxpunk's is `nldriver.mar`, made for batch jobs (ADR-0051): a job
submitted with `/NOLOG_FILE` has `SYS$OUTPUT` and `SYS$ERROR` on
`_NLA0:`. `$QIO` to it works as VMS's: writes succeed and reads end
with `SS$_ENDOFFILE`. `SHOW DEVICES` lists it only when asked by name,
`SHOW DEVICES NLA0`.

Left: RMS opens only disk files and process-permanent files, so `COPY
file NL:`, `TYPE NL:` and `/OUTPUT=NL:` end with `RMS-F-DEV`.
