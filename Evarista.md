# The Evarista program transformer

Evarista is an experimental program analysis tool written entirely in the ERESI language. As such, this page will
contain information about both the language and the program analyser which are tightly coupled.

The analysis framework has the following features:

- Structural reflection of data structures used for assembly instructions and operand for all supported architectures.
- ELIR: Definition of an extensible Intermediate Representation in the ERESI datatype specification engine
- Pattern matching inspired from Ocaml's match primitive and adapted to the reverse engineering domain
- Program rewriting primitives supporting transformations between low level assembly code and ELIR
- Working back-end for the SPARC architecture and partial back-end for the x86 architecture
- Ability to display CFG in assembly or IR form

We are currently working on adding the following features:

- Architecture independent representation of control flags and their bindings in the ERESI language
- Compute data flow DEF/USE chains for IR code
- Translate IR code to SSA-like form for eased analysis.
- Ability to understand First Order Logic formulae and label formulae to program objects
- Decision procedures/oracles for static and runtime program analysis.

# Example

A sample transformation on Linux/SPARC binary looks like this:
[sparc func](http://www.eresi-project.org/attachment/wiki/Evarista/sparc-func.png)
[ir func](http://www.eresi-project.org/attachment/wiki/Evarista/ir-func.png)

Similar graphs can be generated for x86 binaries and from other UNIX OS based on ELF.

(Download .png files as Trac does not allow display of such large images)

# Latest News

This is what is changing in Evarista these days:
- Feb 11 2013 - Evarista now has a Trac page.

# Portability

Evarista has been developed on the Linux OS targeting x86 and SPARC binaries.

Additional support for ARM or MIPS based on existing semantic attribute system is possible though unsupported.

# Dependencies

The ELF shell depends on other components from the ERESI framework :

* libmjollnir: the control flow analysis library, so that Evarista can walk on the code graphs and transform code.
* libelfsh : the binary manipulation library, to obtain pointers on code sections and read code from program.
* libasm : the disassembly engine, for full disassembly and semantic attribute systems used to transform to IR.
* librevm : the Reverse Engineering Vector Machine, for being a dedicated interpreter of the ERESI scripting language.
* libaspect : the types specification library, a lower-level component necessary for the interpreter. 

# Articles about Evarista

There is currently no article available about Evarista. If you want to read draft specifications, contact the [team](mailto:team@eresi-project.org).
