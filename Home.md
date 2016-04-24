# Presentation

The ERESI Reverse Engineering Software Interface is a multi-architecture binary analysis framework with a domain-specific language tailored to reverse engineering and program manipulation.

* Feature both user-mode and kernel-mode support for instrumentation, debugging and program analysis
* Handle INTEL and SPARC machine programs (partial support for ARM, MIPS and ALPHA processors).
* Designed for analysis of Operating Systems based on the Executable & Linking Format (ELF) in particular on the Linux OS.
* Support many features on *BSD, Solaris, HP-UX, IRIX and BeOS.
* Trace into any OS in a virtual machine or emulator using the GDB serial protocol.
* Construct and display program graphs in native code as well as Intermediate Representation (IR) code
* Does not need symbols or debug info to operate most of its features (but will use them if available in ELF/DWARF/STABS)
* Inject or debug code that runs without executable data segment (PaX, Openwall, etc)
* Prone modularity and reuse of code.

***Want to help? See the <a href=http://www.eresi-project.org/wiki/Community>features in progress</a>***
Contact: team@eresi-project.org

Here are the main programs that compose the ERESI framework:

* [[elfsh|TheELFsh]] : An interactive and scriptable static program instrumentation tool for ELF binary files.
* [[kernsh|TheKernelShell]]: An interactive and scriptable runtime kernel instrumentation tool for live code injection, modification and redirection.
* [[e2dbg|TheEmbeddedELFDebugger]] : An interactive and scriptable high-performance process debugger that works without standard OS debug API (without ptrace).
* [[etrace|TheEmbeddedELFtracer]] : A scriptable runtime process tracer working at full frequency of execution without generating traps.
* [[kedbg|Kedbg]]: An interactive and scriptable OS-wide debugger interfaced with the GDB server, __VMware__, __Qemu__, __Boches__ and __OpenOCD__ ([[JTAG|JTAG]]) via the GDB serial protocol.
* [[Evarista|Evarista]]: A work-in-progress static binary program transformer entirely implemented in the ERESI language.

Beside those top-level components, ERESI contains various libraries that can be used from one of the previously mentioned tools, or in a standalone third-party program:

* [[libelfsh|TheLibELFsh]] : the binary manipulation library used by ELFsh, Kernsh, E2dbg, and Etrace.
* [[libe2dbg|TheEmbeddedELFDebugger]] : the embedded debugger library operating within the debuggee program.
* [[libasm|TheLibASM]] : the smart disassembling engine (x86, sparc, mips, arm) that gives both syntactic and semantic attributes to instructions and their operands.
* [[libmjollnir|TheLibMjollnir]] : the control flow analysis and fingerprinting library.
* [[librevm|TheLibReVM]] : the Runtime ERESI virtual machine, that contains the central runtime environment implementation of the framework.
* [[libstderesi|TheLibStdEresi]] : the standard ERESI library containing more than 100 built-in analysis commands.
* [[libaspect|TheLibAspect]] : the aspect library brings its API to reflect code and data structures in the ERESI language.
* [[libedfmt|TheLibEdFmt]] : the ERESI debug format library which can convert dwarf and stabs debug formats to the ERESI debug format.
* [[libetrace|TheLibEtrace]] : the ERESI tracer library, on which Etrace is based.
* [[libkernsh|TheLibKernsh]] : the Kernel shell library is the kernel accessibility library on which Kernsh is based.
* [[libgdbwrap|TheLibGdbWrap]] : The GDB serial protocol library, for compatibility between ERESI and GDB/VMware/Boches/QeMu/OpenOCD.

You can take a look at our [[visual overview|EresiVisualOverview]] of ERESI.

Download the entire source code repository using git :
```
$> git clone https://github.com/thorkill/eresi
```

You can read [[technical articles|EresiArticles]] if you are interested in the internals of ERESI. A list of [[all technical reports|EresiReports]] is also available.

Find more resources and API reference for each component on their individual page in the top-level menu.

For older news about ERESI, consult the [[news page|OldNews]].

Share and enjoy.

The ERESI team

