The main issue I need to resolve is how to 'talk BridgeTalk' - that seems to be the lingua franca between ESTK and the CC apps.

Here's an idea: what about developing a JavaScript/HTML-based debugger and host it in another CC app (e.g. inside of InDesign). These CC apps are BridgeTalk nodes - so from, say, InDesign, we could probably run adjusted versions of most of the ESTK ExtendScript. The UI is done as an HTML panel, and you'd use InDesign as the host app for an 'ESTK.next'.

Might be able to do a plugin for InDesign that bridges between some 'outside party' and BridgeTalk

file:///SDKs/Adobe/InDesign/InDesignCS11/docs/html/class_i_bridge_talk_utils.html

Interesting stuff in the InDesign SDK. When I look at the SnpHelloBridgeTalk.cpp sample, I get to see:
```
        PMString bridgeTalkMessage;
	bridgeTalkMessage.Append("var bt = new BridgeTalk; bt.target = \"illustrator\"; ");
	bridgeTalkMessage.Append("if( BridgeTalk.isRunning('illustrator') ) {");
	bridgeTalkMessage.Append(" BridgeTalk.bringToFront('illustrator');");
	bridgeTalkMessage.Append("} else");
	bridgeTalkMessage.Append(" bt.body = \"app.bringToFront();\"; ");
	bridgeTalkMessage.Append("bt.send();");
	bridgeTalkMessage.SetTranslated();
        
        status = Utils<IBridgeTalkUtils>()->PostMessageToBridgeTalk(bridgeTalkMessage) ;
```

So, InDesign has some interface to BridgeTalk. But what strikes me as interesting is that this interface is 'carried' by JavaScript or ExtendScript. Which makes me think that BridgeTalk might actually be an inherent part of the ExtendScript engine(s) that are embedded in the various CC apps.

I had assumed that there would be a 'bridgetalk feature' in InDesign which knows how to 'talk BridgeTalk'. But now I think that actually none of the CC apps speak BridgeTalk natively, and they rely on their embedded ExtendScript engine to do the talking.

That would mean I won't find any BridgeTalk-specific stuff in the various CC apps, and I need to find more about the ExtendScript engines.

Here's some interesting stuff: running
```
nm -g AdobeExtendScript | c++filt
```
on the file 
```
/Applications/Adobe InDesign CC 2018/Adobe InDesign CC 2018.app/Contents/Frameworks/AdobeExtendScript.framework/Versions/A/AdobeExtendScript
```
gives a lot of interesting stuff. By the looks of it, this framework defines 'ScScript' and calls into another framework called 'ScCore'.

The most interesting entry points I see are:
```
000000000003c880 T ScScript::DebugAPI::executeXML(ScCore::XML const&, ScCore::Error&)
000000000003c7c0 T ScScript::DebugAPI::isReadOnly(ScCore::Variant const&, ScCore::String const&)
000000000003c2b0 T ScScript::DebugAPI::getProperties(ScCore::Variant const&, ScCore::THashTable<ScCore::Variant>&, bool, bool)
000000000003c2e0 T ScScript::DebugAPI::getProperties(ScCore::Variant const&, ScCore::THashTable<ScCore::Variant>&, int)
000000000003bc90 T ScScript::DebugAPI::setBreakpoints(ScCore::TSimpleArray<ScScript::BreakpointInfo> const*)
000000000003c140 T ScScript::DebugAPI::getProfilerData(ScCore::TSimpleArray<ScScript::ProfilerData>*, bool)
000000000003bc00 T ScScript::DebugAPI::setContextLevel(int)
0000000000040ae0 T ScScript::DebugAPI::executeStaticXML(ScCore::XML const&, ScCore::Error&)
000000000003b940 T ScScript::DebugAPI::isCommandEnabled(ScScript::DebugAPI::Cmd)
000000000003c0c0 T ScScript::DebugAPI::getWatchpointInfo(ScCore::Variant&, ScCore::Variant&, ScCore::Variant&)
000000000003bb90 T ScScript::DebugAPI::eval(ScCore::String const&, ScCore::Variant&)
000000000003b9d0 T ScScript::DebugAPI::command(ScScript::DebugAPI::Cmd, bool)
000000000003b890 T ScScript::DebugAPI::DebugAPI(ScScript::Engine&)
000000000003b850 T ScScript::DebugAPI::DebugAPI(ScScript::Engine&)
00000000000464e0 T ScScript::Debugger::Debugger()
0000000000046560 T ScScript::Debugger::~Debugger()
0000000000046530 T ScScript::Debugger::~Debugger()
0000000000046500 T ScScript::Debugger::~Debugger()
```

The framework AdobeScCore is what provides ScCore. Some interesting functions are shown below. I assume 'ASInterface' stands for 'Action Script Interface'.

```
000000000006efb0 T ScCore::DebugBreak()
00000000000732d0 T ScCore::ASInterface::getVersion()
0000000000073810 T ScCore::ASInterface::invalidate()
0000000000073d80 T ScCore::ASInterface::createASObject(ScCore::String const&, ScCore::Array const&, bool, ScCore::Error*)
0000000000073bf0 T ScCore::ASInterface::getASClassObject(ScCore::String const&, ScCore::Error*)
0000000000073310 T ScCore::ASInterface::getCurrentEngine()
00000000000736d0 T ScCore::ASInterface::ASInterface(long, ScCore::String const&, ScCore::LiveObject*, bool)
0000000000073520 T ScCore::ASInterface::ASInterface(long, ScCore::String const&, ScScript::Engine&, bool)
0000000000073530 T ScCore::ASInterface::ASInterface(long, ScCore::String const&, ScCore::LiveObject*, bool)
0000000000073330 T ScCore::ASInterface::ASInterface(long, ScCore::String const&, ScScript::Engine&, bool)
00000000000737b0 T ScCore::ASInterface::~ASInterface()
0000000000073790 T ScCore::ASInterface::~ASInterface()
00000000000736e0 T ScCore::ASInterface::~ASInterface()
...
00000000000042a0 T ScCore::ServiceInfo::getLanguage() const
00000000000042f0 T ScCore::ServiceInfo::getParamInfo(int) const
00000000000042d0 T ScCore::ServiceInfo::getTypeInfo2() const
00000000000042e0 T ScCore::ServiceInfo::getParamCount() const
0000000000004300 T ScCore::ServiceInfo::getSampleCode(ScCore::String&) const
0000000000004310 T ScCore::ServiceInfo::getSampleCode(ScCore::FileSpec&) const
00000000000042c0 T ScCore::ServiceInfo::getDescription(bool, ScCore::String&) const
0000000000004410 T ScCore::ServiceInfo::toXML() const
00000000000042b0 T ScCore::ServiceInfo::getState() const
...
```

Heaps and heaps more...

Next experiment: let's try to take those two frameworks and address them directly from an external app...

Ok, that seems to work. I've moved some stuff to separate pages:

https://github.com/zwettemaan/ESTK.next/wiki/Entry-Points-in-AdobeScCore-AdobeExtendScript-Frameworks  
https://github.com/zwettemaan/ESTK.next/wiki/Command-Line-Wrapper