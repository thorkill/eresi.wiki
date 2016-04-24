## ERESI HOW-TO

This document shows how to use ERESI either using its C API or its scripting primitives. Everything that can be done in scripting can also be done using the C API. All features present on that page are known to work. If a link is missing, no testsuite is available for this feature, but the technique is used within the ERESI code as implemented by one of our tools.

## ERESI language basics

Those features are provided by librevm, the Reverse Engineering Vector Machine, aka the interpreter of the ERESI language:

* [[Using variables and structures in ERESI|https://github.com/thorkill/eresi/blob/master/testsuite/scripting/declare.esh]]
* [[Defining constants variables and bitfields|https://github.com/thorkill/eresi/blob/master/testsuite/scripting/defines.esh]]
* [[Dynamic naming of variables|https://github.com/thorkill/eresi/blob/master/testsuite/scripting/doublevar.esh]]
* [[Using function parameters|https://github.com/thorkill/eresi/blob/master/testsuite/scripting/params2.esh]]
* [[Doing looping code|https://github.com/thorkill/eresi/blob/master/testsuite/scripting/foreach-ending.esh]]
* [[Using linked lists] and [http://www.eresi-project.org/browser/trunk/testsuite/scripting/script-tables.esh hash tables|https://github.com/thorkill/eresi/blob/master/testsuite/scripting/script-lists.esh]].
* [[Create and habitate manually defined types|https://github.com/thorkill/eresi/blob/master/testsuite/scripting/script-types.esh]]
* [[Declare and using union types|https://github.com/thorkill/eresi/blob/master/testsuite/scripting/declare-unions.esh]]
* [[Understanding variables copy-semantics with tables and loops|https://github.com/thorkill/eresi/blob/master/testsuite/scripting/foreach-reference.esh]].
* [[Understanding linearity constraints on variables within loops|https://github.com/thorkill/eresi/blob/master/testsuite/scripting/foreach-linearity.esh]].
* [[Using recursive functions|https://github.com/thorkill/eresi/blob/master/testsuite/scripting/factorial-withret.esh]]

## Static binary instrumentation

Those features are part of libelfsh used in the ELF shell:

* Load, unload, and list binary files into the framework (load and unload commands)
* Display the content (syms, relocs, sections, dynamic, interp, versions, hashs ..) of an ELF file.
* [[Redirect constructors table entries|https://github.com/thorkill/eresi/blob/master/testsuite/elf/ctors_hijack/]].
* [[Redirect destructors table entries|https://github.com/thorkill/eresi/blob/master/testsuite/elf/dtors_hijack/]].
* [[Redirect functions by modifying the Global Offset Table|https://github.com/thorkill/eresi/blob/master/testsuite/elf/got_hijack/]].
* [[Adding symbols to an executable|https://github.com/thorkill/eresi/blob/master/testsuite/elf/symtab_extend/]].
* [[Adding code sections|https://github.com/thorkill/eresi/blob/master/testsuite/elf/sct_top_injection/]] to an executable
* [[Adding data sections|https://github.com/thorkill/eresi/blob/master/testsuite/elf/sct_fillbss_injection/]] to an executable.
* [[Adding unmapped sections|https://github.com/thorkill/eresi/blob/master/testsuite/elf/sct_unmapped_injection/]] to an executable.
* [[Inject compiled C code|https://github.com/thorkill/eresi/blob/master/testsuite/elf/etrel_inject/etrel_original]] into an existing binary  (ET_REL injection technique).
* Redirect imported functions using the ALTPLT technique.
* Redirect internal functions using the CFLOW technique.
* [[Redirect access to a basic block|https://github.com/thorkill/eresi/blob/master/testsuite/static_instrumentation/flowjack/]] (flowjack command)
* [[Relinking dynamic binary programs|https://github.com/thorkill/eresi/blob/master/testsuite/elf/etrel_inject/etrel_extplt]] (EXTPLT technique)
* [[Relinking static binary programs|https://github.com/thorkill/eresi/blob/master/testsuite/elf/etrel_inject/etrel_static/]] (EXTSTATIC technique)
* [[Remove sections from a binary|https://github.com/thorkill/eresi/blob/master/testsuite/elf/sections_flush.esh]].
* [[Manipulate binary content using strings, data and arithmetic operations on ELF objects|https://github.com/thorkill/eresi/blob/master/testsuite/elf/elf-tests.esh]].
* [[Strip the section header table] (SHT) and [http://www.eresi-project.org/browser/trunk/testsuite/elf/sht_rebuild rebuild it|https://github.com/thorkill/eresi/blob/master/testsuite/elf/sht_stripping]]. 

## Static binary code analysis

Those features are part of libasm and libmjollnir used in the Evarista analyzer:

* Use the internal libasm API.
* Unstrip a missing symbol table.
* Disassemble fully resolved binary code using regular expressions.
* Plotting control flow graphs with clever color support.
* Fingerprint functions using md5. 

## Runtime embedded binary debugging

Those features are part of the Embedded ELF debugger. All those operations are implemented without the ptraceOS-level system call :

* [[Set and remove breakpoints in whole memory|https://github.com/thorkill/eresi/blob/master/testsuite/debugging/breakpoints.esh]].
* [[Execute debug commands on breakpoint|https://github.com/thorkill/eresi/blob/master/testsuite/debugging/display.esh]].
* [[See threads list and switching between threads|https://github.com/thorkill/eresi/blob/master/testsuite/debugging/threads.esh]].
* [[Backtrace monothread or multithread programs|https://github.com/thorkill/eresi/blob/master/testsuite/debugging/backtrace.esh]].
* [[Display and modify registers|https://github.com/thorkill/eresi/blob/master/testsuite/debugging/regs.esh]].
* [[Read and write memory during debug|https://github.com/thorkill/eresi/blob/master/testsuite/debugging/mem.esh]].
* [[Single-step programs without ptrace|https://github.com/thorkill/eresi/blob/master/testsuite/debugging/step.esh]].
* [[Single-step program verbosely until next event|https://github.com/thorkill/eresi/blob/master/testsuite/debugging/itrace.esh]].
* [[Show stack content during debug|https://github.com/thorkill/eresi/blob/master/testsuite/debugging/stack.esh]].
* [[Inject compiled code C directly into memory|https://github.com/thorkill/eresi/blob/master/testsuite/debugging/etrel_memory/]]. 
* [[Redirect functions directly into memory|https://github.com/thorkill/eresi/blob/master/testsuite/debugging/etrel_memory/]].
* [[Convert dwarf or stabs debug format to edfmt format|https://github.com/thorkill/eresi/blob/master/testsuite/debugging/libedfmt/]].

## Runtime embedded binary tracing

Those features are part of libetrace and used in the Embedded ELF tracer:

* [[Define sets of functions to be traced|https://github.com/thorkill/eresi/blob/master/testsuite/tracing/]]. 

## Runtime kernel instrumentation

Those features are part of libkernsh and used in the Kernel shell:

* Injecting compiled C code in the runtime kernel
* Redirect kernel functions
* [[Manipulating the syscall table|https://github.com/thorkill/eresi/blob/master/testsuite/kernel_instrumentation/print_syscalltable.esh]]
* [[Accessing the task structures|https://github.com/thorkill/eresi/blob/master/testsuite/kernel_instrumentation/kernsh-script.esh]]

## Interface builtins

Those features are part of libui and its interface in librevm/io/ :

* [[Use colors to alert on output events and dynamically change colors configuration|https://github.com/thorkill/eresi/blob/master/testsuite/interface/alert.esh]].
* [[Create workspace and switch between workspaces|https://github.com/thorkill/eresi/blob/master/testsuite/interface/workspace.esh]]. 

You can request additional examples by contacting the ERESI team (see contact page).
