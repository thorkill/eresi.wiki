## Visual

This is a good sum-up of ERESI modeling using a visual representation:

<p>
<map name="visual" id="eresi-visual">
 <area href="TheLibASM" ALT="libasm" TITLE="libasm" shape="rect" coords="551,503,640,551" />
 <area href="TheLibELFsh" ALT="libelfsh" TITLE="libelfsh" shape="rect" coords="421,403,516,453" />
 <area href="TheLibMjollnir" ALT="libmjollnir" TITLE="CFG and fingerprinting library" shape="rect" coords="579,403,697,453" />
 <area href="TheLibReVM" ALT="librevm" TITLE="Reverse Engineering Virtual Machine" shape="rect" coords="720,403,817,453" />
 <area href="TheLibEtrace" ALT="libetrace" TITLE="ERESI tracing library" shape="rect" coords="490,207,590,255" />
 <area href="TheEmbeddedELFDebugger" ALT="libe2dbg" TITLE="Embedded ELF debugger" shape="rect" coords="863,207,966,255" />
 <area href="TheLibKernsh" ALT="libkernsh" TITLE="ERESI kernel shell library" shape="rect" coords="280,305,387,355" />
 <area href="TheLibStdEresi" ALT="libstderesi" TITLE="ERESI standard io library" shape="rect" coords="655,305,772,355" />
 <area href="TheLibAspect" ALT="libaspect" TITLE="ERESI aspect library" shape="rect" coords="910,602,1015,651" />
</map>

<img alt="ERESI Framework visual overview" src="http://s.eresi-project.org/inc/images/visual.png" usemap="#visual">


<br><br>
</p>

A few explainations are necessary there. The arrow relation is indeed different if it goes from an octagon to another one (dependences between ERESI libraries) or from an octagon to a rectangle (implemented features in a given ERESI library). Additionally, dependences are sometimes ommited if a component depends on a library, which itself depends on another library. For instance, the Evarista analyzer depends on libmjollnir to perform flow analysis, but no edge links the two components, because Evarista is already marked as depending on librevm, which itself has a dependence on libmjollnir. This representation was chosen only for the purpose of clarity, and not all dependences following this rule were ommited when the graph could be kept clear enough. Dependences can also happen between features of different libraries. As an example, semantic annotations of assembly code provided by libasm is necessary for computing the control flow graph in libmjollnir.