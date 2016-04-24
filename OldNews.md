## ERESI old news

This page contains older feature announcements of the ERESI project.

<p>
<dl id="eresiNews">

<dt> September 08 2009 - ERESI JTAG debugging report + Source-level debugging</dt>
<dd>
ERESI can now debug ARM/JTAG systems! Jesus Palencia completed his project and wrote a report, 
now available in the report section These improvements will go primarily into libgdbwrap and kedbg. 
</dd>

<dt> January 28 2009 - A new coder for a new project : The JTAG ERESI debugger</dt>
<dd>
We are pleased to announce that Jesus Palencia is joining the ERESI project for
his Bachelor finalization project. Jesus will work on the ERESI JTAG debugger. It
means that ERESI will soon be able to debug and analyze code running on embedded
systems. You can consult various JTAG documentation and follow his advances on
the <a href="JTAG">JTAG ERESI wiki page</a>.
</dd>

<dt> December 21 2008 - Announcing Kedbg: the Kernel ERESI Debugger</dt>
<dd>
Kedbg is a remote debugger based on the GDB serial protocol. You can connect to 
gdbserver nodes (<b>including on already running processes</b>) and have the pleasure of 
debugging directly using the ERESI language, bringing great improvements to debugging with
classic gdb scripting. Additionally, you can <b>connect to VMWare or QeMu guests</b> and debug
ring 0 software. Kedbg is based on libgdbwrap, a new component of ERESI specially
crafted to bring full compatibility between ERESI and GDB. New wiki pages will appear very soon
to illustrate those new tools. Such features were made possible by the work of Eric Bisolfati, 
greets to him!
</dd>

<dt> October 13 2008 - EKOPARTY 2008 slides now available</dt>
<dd>
You can now consult the <a href="http://s.eresi-project.org/inc/articles/EKO2008_ERESI_slides.pdf">presentation</a>
given at EKOPARTY'2008 about static binary analysis using program transformation and data-flow analysis. This work is entirely
based on the Evarista and Chevarista static analyzers. Chevarista is an aborted project whose features are progressively 
reimplemented in Evarista, directly in the domain specific language of the ERESI framework. Enjoy!
</dd>

<dt> August 28 2008 - First communication on the Evarista static analyzer</dt>
  <dd>
     We will be presenting the Evarista static analyzer (entirely implemented
     in the ERESI domain-specific language) at the <a href=http://www.ekoparty.com.ar>ekoparty</a>
     conference, happening on October 2 in Buenos Aires, Argentina. Our talk will
     focus on program transformation and data-flow analysis, and more for those who
     offer us some beers :P 
  </dd>

<dt> July 23 2008 - Control flow graphs now available for MIPS architecture</dt>
  <dd>
     We have implemented call graphs and control flow graphs for the MIPS
     processors family. Improvements in libasm and libmjollnir now provide better 
     binary program understanding on this architecture using the <b>graph</b> command.
  </dd>

<dt> July 5 2008 - New page about now packaged libetrace </dt>
  <dd>
    The newborn ERESI library <b>libetrace</b> has appeared on the Wiki. Latest
    commits improved the usability of libetrace as a stand-alone library, clarifying
    the ERESI API for scriptable embedded tracing.
  </dd>

<dt> June 27 2008 - Libasm is now complete on MIPS </dt>
  <dd>
    ERESI now features a complete libasm for the MIPS architecture (including support for 
    disassembling all FPU instructions). The MIPS disassembler has been interfaced with the 
    ERESI runtime system, allowing users to overload opcodes and operands handlers for
    static binary analysis on this new architecture directly in the ERESI language.
  </dd>

<dt> June 11 2008 - ERESI SSTIC'08 article and presentation now available </dt>
  <dd>
    We have released a new article explaining the kernel-level features of the ERESI framework. The SSTIC conference happened
    last week in the University of Rennes, France. Paper is currently only available in french. See the article page !
  </dd>

<dt> May 23 2008 - More ERESI HOWTOS </dt>
  <dd>
    We have finally started to link ERESI testsuite entries and examples on the HOWTO page. The list of implemented features has also been completed. Enforcing and publishing the testsuite is one more step towards a stable release.
  </dd>

  <dt> May 12 2008 - Anonymous reports has been disabled temporary</dt>
  <dd>
    Due to first spam anonymous ticket creation has been temporary disabled.
    In next few days we will try to add some anti-spam countermeasures to our trac installation.
  </dd>

  <dt> Mar 28 2008 - ERESI kernel tools : build process documentation page</dt>
  <dd>
      Errors are reported about ERESI kernel tools compilation problems.
     A quick <a href="http://www.eresi-project.org/wiki/EresiKernelBuildProcess">Howto</a> was provided to get the source compiled.
      Do not hesitate to report, but give us the possibility 
      to investigate by providing the following details:<br/>
      - Running operating system : uname -r<br/>
      - Distribution/Release of your operating system.<br/>
      - How was the kernel installed : from source, packaging system, ...
  </dd>

  <dt> Feb 20 2008 - Welcome to the new ERESI trac-based website</dt>
  <dd>
      We are proud to present our new website based on the trac content manager. 
      Trac groups into one place many very useful ERESI-WEB features, such as anonymous SVN checkout, 
      online source browsing, wiki, bugtracking system, and project management facilities, 
      all accessible throught the WWW. Enjoy !
  </dd>

  <dt> Feb 18 2008 - ERESI: a kernel-level binary analysis framework </dt>
  <dd>
   The ERESI team will be giving an invited conference at SSTIC'08 entitled: ERESI: a kernel-level binary analysis framework. SSTIC happens every year at ESAT, a military 
   university concerned about information security. This edition will be next June 4, 5, 6 2008 in Rennes, France. Our last intervention at SSTIC in 2003 has led to the
   publication of many articles, features, and improvements in the ERESI code base. For the first time, we will present the kernel features of ERESI in a newly dedicated                                                                      article featuring the kernel shell (kernsh) and the kernel embedded ERESI debugger (ke2dbg).
   
   Expect things to be evolving in the next months!
  </dd>

  <dt>Dec 10 2007 - ERESI CVS mailing list now open to the public </dt>
  <dd>
    You can now subscribe and consult the archives of the (new) ERESI CVS mailing list. 
    This list is reflecting the changes on the CVS tree. The general public can now consult 
    commit messages and be informed of the codebase evolution in real time.
  </dd>

  <dt>Nov 30 2007 - ERESI reaches version 0.8a23 </dt>
  <dd>
    We have been working hard to do new improvements and factoring in the codebase. We now have two new libraries in the tree:

    <ul>
     <li> The ERESI standard library (libstderesi) is a collection of 100+ builtin commands shared between many ERESI components.</li>
     <li> The ERESI tracer library (libetrace) is a collection of generic routines to deal with program traces.</li>
    </ul>

    Those modifications introduce more modularity in libelfsh and librevm, which now only contain respectively, ELF dependent code, and the scripting interpreter. 
    We will reflect those latest changes on the website as soon as possible.
  </dd>

  <dt>Sept 18 2007 - The Kernel shell available on top of ERESI </dt>
  <dd>
  The very first version of kernsh-eresi - a version of the kernel shell entirely 
  rewritten on top of the ERESI framework is now integrated in the CVS repository. 
  It currently works only for Linux on the IA32 architecture. The web pages for 
  the kernel shell and the kernel shell library has been added to the website
  </dd>


  <dt>July 31 2007 - Inside the Evarista static analyzer</dt>
  <dd>
  We are working on the new Evarista project, a static analyzer (almost) entirely written in the ERESI domain specific language. 
  There is still no release of Evarista but we can already announce its features, mostly based on the domain specific commands of ERESI:

  <ul>
    <li> Specification of program transformations for derivation of binary programs into higher-level intermediate forms.</li>
    <li> Light-weight & modular data-flow analysis for binary programs. </li>
    <li> Reflection of the analyzed program data structures directly in the ERESI meta-language. </li>
    <li> Entire independence of debug formats or other compile-time information. </li>
  </ul>

  For more information, you can consult our article about the ancestor of the Evarista static analyzer : Chevarista.
  </dd>

 </dl>
</p>
