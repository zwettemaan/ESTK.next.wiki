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

