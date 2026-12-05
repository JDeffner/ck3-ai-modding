# Windows dump analysis

Use this reference when text reports cannot answer the crash question and a Windows dump is available. Read the dump locally with an available debugger such as WinDbg or CDB. Do not read binary bytes as a text log or treat a strings scan as a call stack.

Open the selected dump file, not the running game process. Confirm that the executable version and exception match the selected report. Use matching symbols where available, and record missing symbols or memory. A current executable from a different CK3 build cannot supply a reliable mapping for an old dump.

In WinDbg, use the exception analysis and context commands as needed:

```text
!analyze -v
.exr -1
.ecxr
k
```

`!analyze -v` produces debugger analysis. `.exr -1` displays the exception record, `.ecxr` selects its register context, and `k` displays the stack in that context. If an operation fails because the dump lacks information, retain that limitation; do not substitute a different thread's stack without labeling it.

For `C0000005`, the first exception parameter identifies read (0), write (1), or execute (8); the second gives the target address. These parameters, when present, can establish the immediate invalid operation. They do not establish how the invalid state arose. Attribute a null-pointer interpretation only when the address and instruction context support it. See [Microsoft's access-violation guidance](https://learn.microsoft.com/en-us/shows/inside/c0000005).

System symbols can resolve operating-system frames. They do not provide private CK3 function names. Report CK3 symbols as unavailable unless suitable symbols are actually present. Even debugger wording such as a probable cause is an inference to assess alongside the report, source evidence, and reproduction.

A minidump can omit memory needed for deeper analysis. Record useful exception parameters, the relevant stack frames, module/build details available, and symbol limitations. Keep debugger output in scratch space outside the mod. If no suitable debugger is installed, complete the text analysis and state that the dump remains unread; do not make dump tooling a prerequisite for answering the user.

References: [Microsoft user-mode dump analysis](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/analyzing-a-user-mode-dump-file) explains opening dumps, symbol requirements, and minidump limits. [Microsoft !analyze documentation](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-analyze) describes the analysis command. The command sequence is documentation-based; it was not exercised against a CK3 dump during skill authoring.
