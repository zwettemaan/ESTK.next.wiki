# Overview

On a Mac, the app under study is located at:

/Applications/Adobe ExtendScript Toolkit CC/ExtendScript Toolkit.app

I used the following command, and then manually curated the output in a text editor, so it shows only the most interesting items.

```
cd /Applications/Adobe ExtendScript Toolkit CC/ExtendScript Toolkit.app
find .
```

```
./Contents
./Contents/_CodeSignature
./Contents/_CodeSignature/CodeResources
./Contents/Frameworks
./Contents/Frameworks/adbeape.framework
./Contents/Frameworks/adobe_caps.framework
./Contents/Frameworks/AdobeExtendScript.framework
./Contents/Frameworks/AdobeOwl.framework
./Contents/Frameworks/AdobePIP.framework
./Contents/Frameworks/AdobeScCore.framework
./Contents/Frameworks/LogSession.framework
./Contents/Info.plist
./Contents/MacOS
./Contents/MacOS/ExtendScript Toolkit
./Contents/MacOS/LogTransport2.app
./Contents/PkgInfo
./Contents/Resources
./Contents/Resources/AMT
./Contents/Resources/AMT/application.xml
./Contents/Resources/AMT/AUMProduct.cer
./Contents/Resources/AMT/estk_install_pkg.icns
./Contents/Resources/fr.lproj
./Contents/Resources/it.lproj
./Contents/Resources/de.lproj
./Contents/Resources/es.lproj
./Contents/Resources/ExtendScript Toolkit.rsrc
./Contents/Resources/ExtendScript_JSX.icns
./Contents/Resources/ExtendScript_JSXBIN.icns
./Contents/Resources/ExtendScriptToolkit.icns
./Contents/SharedSupport
./Contents/SharedSupport/Required
./Contents/SharedSupport/Required/00globals.jsx
./Contents/SharedSupport/Required/01startup.jsx
./Contents/SharedSupport/Required/02shutdown.jsx
./Contents/SharedSupport/Required/04cdicmanager.jsx
./Contents/SharedSupport/Required/05targetinfo.jsx
./Contents/SharedSupport/Required/06favorites.jsx
./Contents/SharedSupport/Required/07workspace.jsx
./Contents/SharedSupport/Required/08callback.jsx
./Contents/SharedSupport/Required/09panes.jsx
./Contents/SharedSupport/Required/100expoint.jsx
./Contents/SharedSupport/Required/10application.jsx
./Contents/SharedSupport/Required/21console.jsx
./Contents/SharedSupport/Required/22breakpoints.jsx
./Contents/SharedSupport/Required/23callstack.jsx
./Contents/SharedSupport/Required/24scripts.jsx
./Contents/SharedSupport/Required/25functionList.jsx
./Contents/SharedSupport/Required/31dataBrowser.jsx
./Contents/SharedSupport/Required/35omvData.jsx
./Contents/SharedSupport/Required/35omvUI.jsx
./Contents/SharedSupport/Required/61fileMenu.jsx
./Contents/SharedSupport/Required/62editMenu.jsx
./Contents/SharedSupport/Required/63viewMenu.jsx
./Contents/SharedSupport/Required/64debugMenu.jsx
./Contents/SharedSupport/Required/68windowMenu.jsx
./Contents/SharedSupport/Required/69helpMenu.jsx
./Contents/SharedSupport/Required/73session.jsx
./Contents/SharedSupport/Required/74sessionmodel.jsx
./Contents/SharedSupport/Required/78documentmanager.jsx
./Contents/SharedSupport/Required/79autoCompletion.jsx
./Contents/SharedSupport/Required/80document.jsx
./Contents/SharedSupport/Required/85findReplaceDialog.jsx
./Contents/SharedSupport/Required/86preferences.jsx
./Contents/SharedSupport/Required/87findResult.jsx
./Contents/SharedSupport/Required/90uiPrefs.jsx
./Contents/SharedSupport/Required/91generalPrefs.jsx
./Contents/SharedSupport/Required/92documentPrefs.jsx
./Contents/SharedSupport/Required/93fontPrefs.jsx
./Contents/SharedSupport/Required/94helpPrefs.jsx
./Contents/SharedSupport/Required/95favoritesPrefs.jsx
./Contents/SharedSupport/Required/96shortcutPrefs.jsx
./Contents/SharedSupport/Required/97debugPrefs.jsx
./Contents/SharedSupport/Required/98workspacePrefs.jsx
./Contents/SharedSupport/Required/99lang.jsx
./Contents/SharedSupport/Required/cdic
./Contents/SharedSupport/Required/cdic/01BridgeTalk.jsx
./Contents/SharedSupport/Required/cdic/11BTBackend.jsx
./Contents/SharedSupport/Required/CreditsText.utf8
./Contents/SharedSupport/Required/de_DE.dat
./Contents/SharedSupport/Required/Debugging.ws
./Contents/SharedSupport/Required/Default.ws
./Contents/SharedSupport/Required/defs.xml
./Contents/SharedSupport/Required/Development.ws
./Contents/SharedSupport/Required/Empty.ws
./Contents/SharedSupport/Required/extendscript-de_DE.dat
./Contents/SharedSupport/Required/extendscript-en_US.dat
./Contents/SharedSupport/Required/extendscript-es_ES.dat
./Contents/SharedSupport/Required/extendscript-fr_FR.dat
./Contents/SharedSupport/Required/extendscript-it_IT.dat
./Contents/SharedSupport/Required/extendscript-ja_JP.dat
./Contents/SharedSupport/Required/en_US.dat
./Contents/SharedSupport/Required/es_ES.dat
./Contents/SharedSupport/Required/fr_FR.dat
./Contents/SharedSupport/Required/it_IT.dat
./Contents/SharedSupport/Required/ja_JP.dat
./Contents/SharedSupport/Required/more
./Contents/SharedSupport/Required/more/ESTK_HTML.swf
./Contents/SharedSupport/Required/more/setupEngine.jsx
./Contents/SharedSupport/Required/Spruce.ws
```

A large part of the ESTK is written in ExtendScript - these are the scripts we see under `./Contents/SharedSupport/Required`

# Notes

## ESTK_HTML.swf
```
./Contents/SharedSupport/Required/more/ESTK_HTML.swf
```
looks like a Flash file. That probably indicates ExtendScript depends on some Flash runtime somewhere, which might pose a bit of a problem in the future when there is no more Flash support.

Will probably try to decompile it. I'll first try https://github.com/jindrapetrik/jpexs-decompiler

## setupEngine.jsx

Small file, not much code in it. Talks to BridgeTalk. 

Comment says: "This file contains code that the own engine (the engine which is visible
to the user) needs to be loaded with."

## BridgeTalk

As far as I can tell, the communication between the client app and ESTK is all done via BridgeTalk.

If we want to replace ESTK, we might need to get a good understanding of how BridgeTalk works.

Visit ./Contents/SharedSupport/Required and do a 

```
grep -n -r BridgeTalk *
```

The list of interesting files: 

```
00globals.jsx
05targetinfo.jsx
35omvData.jsx
73session.jsx
cdic/01BridgeTalk.jsx
cdic/11BTBackend.jsx
more/setupEngine.jsx
```

The lowest-level file seems to be 01BridgeTalk.jsx

Not yet sure how it works, but it sets up BridgeTalk.prototype.send, BridgeTalk.prototype.sendResult, BridgeTalk.prototype.pump.

Oddly enough it initializes these (and a whole lot of others) all to dummy, empty functions. I suspect the internal code of ESTK will replace these with native functions. 