When Apple switches to pure 64 bit, Mac users of ExtendScript Toolkit (ESTK) might be facing some problems. ExtendScript Toolkit is still the only way you can debug ExtendScript scripts, and if it becomes unavailable, that would be a bother.

We don't know what Adobe will do, but my bet is that we'll see ESTK disappear.

As a Mac user needing ESTK you have the following options:

1) Do not upgrade Mac OS X to the 64-bit only version

2) Use Windows for debugging. As far as I know, ESTK on Windows will still work, at least for the near future. You might need to set up a virtual machine. Having a Mac with sufficient memory helps - I have 16GB RAM and allocate 8 GB to the Windows VM and that works fairly well.

3) Use a workaround. I've been working on a number of possible workarounds. Right now the ExtendScript Recompiler might be the lowest-hanging fruit.

3a) Recompiler

[ExtendScript Recompiler](https://github.com/zwettemaan/ESTK.next/tree/master/ExtendScriptRecompiler)

I am open-sourcing this project, so my work in progress is available for inspection at the above link.

The idea here is to recompile ExtendScript into instrumented ExtendScript. This instrumented ExtendScript would run 'the same-ish' as the original ExtendScript, but it would contain all kinds of hooks and callbacks that allow for breakpoints and inspection points. 

It would enhance the existing ExtendScript interpreters with the necessary 'hooks' to allow debugging without ESTK.

Currently, I have a basic tokenizer written in ExtendScript, with E4X still 'to do'. Once the tokenizer is complete, I'll do a parser and recompiler. I might hold off on E4X first, as to deliver a proof-of-concept before sinking too much effort into this.

3b) Access the internal AdobeScCore and AdobeExtendScript frameworks.

[AdobeScCore/AdobeExtendScript](https://github.com/zwettemaan/ESTK.next/wiki/Entry-Points-in-AdobeScCore-AdobeExtendScript-Frameworks)

I suspect these will be ported (or might already have been ported) to 64 bit. If not, we're in for a much bigger problem, as that would mean no more ExtendScript in 64-bit apps.

There is no documentation for these frameworks, but we know that the CC apps use them, and ESTK uses them, and they seem to hold the key to running ExtendScript scripts, and probably also contain the plumbing to run BridgeTalk.

If these could be wrapped into some glue code so we can call them from a standalone C++ program, we could re-build ESTK from scratch. 

I've been writing up header files and made some headway, but there is still a lot to be figured out and documented before this ever starts working.

3c) Forget the ExtendScript DOM and write plug-ins that provide a totally separate API, and a separate scripting DOM. 

I've started writing such plug-in for Illustrator, and it's looking good. Given the amount of effort and know-how going into this, I am not currently considering open sourcing this, and I will probably make this into a commercial product.

I am able to run and debug JavaScripts using the Chrome debugger, and these JavaScript interface directly with Illustrator via the plugin. 

They don't use or rely on ExtendScript, which would mean no more PARM/MRAP errors and suchlike.

I am also able to open up to scripting many previously closed-off areas in Illustrator: there is a large discrepancy between what the C++ API can access and what the ExtendScript DOM can access. 

My plug-in closes that gap and will offer access to many areas that were previously C++-only terrain.

If the Illustrator version pays off and works well, I am planning to tackle InDesign next - i.e. provide an alternate DOM and scripting interface, and take away the need for ExtendScript.

I envision writing an ExtendScript emulation layer on top of my DOM, and I hope that once that is done, many ExtendScript will run with minor modifications in a pure JavaScript environment.
