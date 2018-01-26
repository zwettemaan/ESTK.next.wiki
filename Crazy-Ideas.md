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

Here's a list of what is available in those frameworks:
```
Types: 

	ScCore::Broadcaster
	ScCore::Heap
	ScCore::LiveMessage
	ScCore::Lockable
	ScCore::RegExp
	ScCore::UnitConverter
	ScScript::API
	ScScript::DebugAPI
	ScScript::EmptyNode
	ScScript::HiliteAPI
	ScScript::LiveObjectAPI
	ScScript::ParserAPI
	ScCore::Allocator
	ScCore::Array
	ScCore::ASInterface
	ScCore::ASPackage
	ScCore::BasicArray
	ScCore::Callbacks
	ScCore::ClassInfo
	ScCore::Cloneable
	ScCore::DataMessage
	ScCore::Dictionary
	ScCore::Encoder
	ScCore::File
	ScCore::FileFilter
	ScCore::FileWrapper
	ScCore::Listener
	ScCore::LiveArray
	ScCore::LiveBase
	ScCore::LiveCollection
	ScCore::LiveComponent
	ScCore::LiveObject
	ScCore::LivePropertyManager
	ScCore::Localizer
	ScCore::Message
	ScCore::ParamInfo
	ScCore::Refcountable
	ScCore::Root
	ScCore::ServiceInfo
	ScCore::Thread
	ScCore::TypeInfo
	ScCore::XML
	ScScript::BinaryNode
	ScScript::BreakpointInfo
	ScScript::Callback
	ScScript::Debugger
	ScScript::Dispatcher
	ScScript::Engine
	ScScript::ESContext
	ScScript::FileDisp
	ScScript::GlobalDialogs
	ScScript::LabelNode
	ScScript::ListNode
	ScScript::Node
	ScScript::Preprocessor
	ScScript::RuntimeError
	ScScript::ScopeInfo
	ScScript::ScopeNode
	ScScript::Script
	ScScript::ScriptContainer
	ScScript::TernaryNode
	ScScript::UnaryNode
	ScScript::ValidateData

C functions:

	_memchr16
	_ScAtomicDec
	_ScAtomicInc
	_strchr16
	_strcmp16
	_strcpy16
	_stricmp16
	_strlen16
	_strncmp16
	_strnicmp16
	_strstr16

C++ Methods:

	ScCore::Allocator::allocMem(unsigned long, char const*, int)
	ScCore::Allocator::flush()
	ScCore::Allocator::get()
	ScCore::Allocator::set(ScCore::Allocator*)

	ScCore::Array::Array()
	ScCore::Array::Array(ScCore::Array const&)
	ScCore::Array::Array(unsigned int)
	ScCore::Array::Data::create(unsigned int)
	ScCore::Array::Data::Data(ScCore::Array::Data const&, unsigned int)
	ScCore::Array::Data::Data(unsigned int)
	ScCore::Array::Data::grow(unsigned int)
	ScCore::Array::Data::~Data()
	ScCore::Array::deleteAt(unsigned int)
	ScCore::Array::get(unsigned int) const
	ScCore::Array::getData() const
	ScCore::Array::insertAt(unsigned int, unsigned int)
	ScCore::Array::isDefined(unsigned int) const
	ScCore::Array::length() const
	ScCore::Array::makeUnique()
	ScCore::Array::operator=(ScCore::Array const&)
	ScCore::Array::operator==(ScCore::Array const&) const
	ScCore::Array::operator[](unsigned int)
	ScCore::Array::parse(ScCore::String const&, int)
	ScCore::Array::removeAt(unsigned int, unsigned int)
	ScCore::Array::safeGet(unsigned int)
	ScCore::Array::setLength(unsigned int)
	ScCore::Array::unique(unsigned int)
	ScCore::Array::~Array()

	ScCore::ASInterface::ASInterface(long, ScCore::String const&, ScCore::LiveObject*, bool)
	ScCore::ASInterface::ASInterface(long, ScCore::String const&, ScScript::Engine&, bool)
	ScCore::ASInterface::createASObject(ScCore::String const&, ScCore::Array const&, bool, ScCore::Error*)
	ScCore::ASInterface::enumerate(ScCore::SimpleArray&, int) const
	ScCore::ASInterface::get(int, ScCore::Variant&, ScCore::Error*) const
	ScCore::ASInterface::getAPEPlayerRef() const
	ScCore::ASInterface::getASApplicationObject(ScCore::Error*) const
	ScCore::ASInterface::getASClassObject(ScCore::String const&, ScCore::Error*)
	ScCore::ASInterface::getASRoot(ScCore::Error*) const
	ScCore::ASInterface::getCurrentEngine()
	ScCore::ASInterface::getIDForName(ScCore::String const&, int&, ScCore::InfoType&, int) const
	ScCore::ASInterface::getPackageName() const
	ScCore::ASInterface::getRoot(ScCore::Variant&) const
	ScCore::ASInterface::getVersion()
	ScCore::ASInterface::invalidate()
	ScCore::ASInterface::~ASInterface()

	ScCore::ASPackage::ASPackage(ScCore::ASInterface&, ScCore::String const&)
	ScCore::ASPackage::enumerate(ScCore::SimpleArray&, int) const
	ScCore::ASPackage::getIDForName(ScCore::String const&, int&, ScCore::InfoType&, int) const
	ScCore::ASPackage::invalidate()
	ScCore::ASPackage::notify(ScCore::Message&)
	ScCore::ASPackage::resolve(ScCore::ASInterface&, ScCore::String const&, ScCore::String const&, ScCore::LiveObject&, int&)
	ScCore::ASPackage::~ASPackage()

	ScCore::BasicArray::BasicArray()
	ScCore::BasicArray::operator[](unsigned int) const
	ScCore::BasicArray::toString(ScCore::String&) const
	ScCore::BasicArray::~BasicArray()

	ScCore::Broadcaster::addListener(ScCore::Listener&, int)
	ScCore::Broadcaster::broadcast(int) const
	ScCore::Broadcaster::broadcast(ScCore::Message&) const
	ScCore::Broadcaster::Broadcaster()
	ScCore::Broadcaster::isListening(int) const
	ScCore::Broadcaster::removeListener(ScCore::Listener&, int)
	ScCore::Broadcaster::~Broadcaster()

	ScCore::Callbacks::Callbacks()
	ScCore::Callbacks::get()
	ScCore::Callbacks::set(ScCore::Callbacks*)
	ScCore::Callbacks::~Callbacks()

	ScCore::ClassInfo::enumerate(ScCore::SimpleArray&, int) const
	ScCore::ClassInfo::getDescription(bool, ScCore::String&) const
	ScCore::ClassInfo::getLanguage() const
	ScCore::ClassInfo::getSampleCode(ScCore::FileSpec&) const
	ScCore::ClassInfo::getSampleCode(ScCore::String&) const
	ScCore::ClassInfo::getServiceInfo(int) const
	ScCore::ClassInfo::getState() const
	ScCore::ClassInfo::getStaticServiceInfo(int) const
	ScCore::ClassInfo::getStaticServiceInfo(ScCore::String const&) const
	ScCore::ClassInfo::getSuperclass(ScCore::String&) const
	ScCore::ClassInfo::toXML() const

	ScCore::Cloneable::~Cloneable()

	ScCore::CocoaUtils::fromNSString(NSString const*)
	ScCore::CocoaUtils::toNSString(ScCore::String const&, bool)

	ScCore::Context::Context()
	ScCore::Context::get()
	ScCore::Context::~Context()

	ScCore::DataMessage::DataMessage(int)
	ScCore::DataMessage::DataMessage(int, bool)
	ScCore::DataMessage::DataMessage(int, char const*)
	ScCore::DataMessage::DataMessage(int, double)
	ScCore::DataMessage::DataMessage(int, int)
	ScCore::DataMessage::DataMessage(int, ScCore::LiveObject*)
	ScCore::DataMessage::DataMessage(int, ScCore::String const&)
	ScCore::DataMessage::DataMessage(int, ScCore::Variant const&)
	ScCore::DataMessage::DataMessage(int, unsigned short const*)
	ScCore::DataMessage::getData() const

	ScCore::DebugAlert(char const*, char const*, int)

	ScCore::DebugBreak()

	ScCore::DialogModality::DialogModality()
	ScCore::DialogModality::~DialogModality()

	ScCore::Dialogs::alert(ScCore::String const&)
	ScCore::Dialogs::alert(ScCore::String const&, ScCore::String const&)
	ScCore::Dialogs::alert(ScCore::String const&, ScCore::String const&, bool)

	ScCore::Dialogs::colorPicker(int)
	ScCore::Dialogs::confirm(ScCore::String const&, bool)
	ScCore::Dialogs::confirm(ScCore::String const&, ScCore::String const&, bool)
	ScCore::Dialogs::prompt(ScCore::String const&, ScCore::String const&, ScCore::String const&, ScCore::Variant&)
	ScCore::Dialogs::prompt(ScCore::String const&, ScCore::String const&, ScCore::Variant&)
	ScCore::Dialogs::setAppModality(bool)
	ScCore::Dialogs::setAppModalityCallback(void (*)(bool))

	ScCore::Dictionary::addSubDictionary(ScCore::Dictionary&)
	ScCore::Dictionary::addTable(ScCore::LivePropertyInfo const&, char const*, char const*)
	ScCore::Dictionary::addTables(ScCore::LivePropertyInfos const*)
	ScCore::Dictionary::Dictionary(int)
	ScCore::Dictionary::Dictionary(ScCore::String const&, bool, int)
	ScCore::Dictionary::Dictionary(ScCore::String const&, int)
	ScCore::Dictionary::get()
	ScCore::Dictionary::get(ScCore::String const&)
	ScCore::Dictionary::getAll()
	ScCore::Dictionary::getClasses(ScCore::String const&, ScCore::TSimpleArray<ScCore::String const>&)
	ScCore::Dictionary::getClassInfo(ScCore::String const&)
	ScCore::Dictionary::getClassXML(ScCore::String const&)
	ScCore::Dictionary::getDateTimeStampAsISO() const
	ScCore::Dictionary::getGroups(ScCore::TSimpleArray<ScCore::String const>&)
	ScCore::Dictionary::getName() const
	ScCore::Dictionary::isDefault() const
	ScCore::Dictionary::removeSubDictionary(ScCore::Dictionary&)
	ScCore::Dictionary::set(ScCore::Dictionary*)
	ScCore::Dictionary::toXML(ScCore::String const*)
	ScCore::Dictionary::~Dictionary()

	ScCore::Encoder::add(ScCore::Encoder const&)
	ScCore::Encoder::addAlias(char const*, char const*)
	ScCore::Encoder::addAlias(ScCore::Encoder const&, char const*)
	ScCore::Encoder::Encoder()
	ScCore::Encoder::find(ScCore::String const&) const
	ScCore::Encoder::get(char const*)
	ScCore::Encoder::get(unsigned short const*)
	ScCore::Encoder::getAscii()
	ScCore::Encoder::getBinary()
	ScCore::Encoder::getDefault()
	ScCore::Encoder::getMBCSLength(unsigned short const*, int, int&) const
	ScCore::Encoder::getSystem()
	ScCore::Encoder::getUnicodeLength(char const*, int, int&) const
	ScCore::Encoder::getUtf32()
	ScCore::Encoder::getUtf8()
	ScCore::Encoder::setDefault(ScCore::Encoder const&)
	ScCore::Encoder::toMBCS(unsigned short const*, int&, char*, int&, bool) const
	ScCore::Encoder::toUnicode(char const*, int&, unsigned short*, int&, bool) const
	ScCore::Encoder::~Encoder()

	ScCore::Error::defineError(int, ScCore::String const&, char const*)
	ScCore::Error::erase()
	ScCore::Error::Error()
	ScCore::Error::Error(int, ScCore::String const&, bool)
	ScCore::Error::Error(ScCore::Error const&)
	ScCore::Error::getErrorDefinition(int, ScCore::String&, ScCore::String&)
	ScCore::Error::getFullText(ScCore::String&) const
	ScCore::Error::isErrorClass(ScCore::String const&)
	ScCore::Error::operator=(ScCore::Error const&)
	ScCore::Error::push(int, ScCore::Cloneable const*)
	ScCore::Error::push(int, ScCore::LiveObject const&, int, bool, ScCore::Cloneable const*)
	ScCore::Error::push(int, ScCore::String const&, ScCore::Cloneable const*, bool)
	ScCore::Error::push(int, ScCore::Variant const&, ScCore::Cloneable const*)
	ScCore::Error::push(ScCore::Error const&)
	ScCore::Error::push(ScCore::ErrorInfo const&)
	ScCore::Error::setMoreInfo(ScCore::String const&, int, int, int, unsigned short)
	ScCore::Error::undefineError(int)
	ScCore::Error::unique()
	ScCore::Error::~Error()

	ScCore::ErrorInfo::ErrorInfo(int, ScCore::String const&, ScCore::Cloneable const*, bool)
	ScCore::ErrorInfo::ErrorInfo(int, ScCore::Variant const&, ScCore::Cloneable const*)
	ScCore::ErrorInfo::ErrorInfo(ScCore::ErrorInfo const&)
	ScCore::ErrorInfo::getErrorData() const
	ScCore::ErrorInfo::~ErrorInfo()

	ScCore::Event::Event()
	ScCore::Event::signal()
	ScCore::Event::wait()
	ScCore::Event::~Event()

	ScCore::File::close()
	ScCore::File::copyTo(ScCore::FileSpec const&) const
	ScCore::File::eof() const
	ScCore::File::execute()
	ScCore::File::File(ScCore::File const&)
	ScCore::File::File(ScCore::FileSpec const&)
	ScCore::File::flush()
	ScCore::File::getContent(ScCore::String&, int)
	ScCore::File::getEncoding() const
	ScCore::File::getLF() const
	ScCore::File::getSize(long long&) const
	ScCore::File::isOpen() const
	ScCore::File::open(ScCore::String const&, unsigned int, unsigned int)
	ScCore::File::operator=(ScCore::File const&)
	ScCore::File::read(long long, ScCore::String&)
	ScCore::File::readln(ScCore::String&)
	ScCore::File::seek(long long, int)
	ScCore::File::setEncoding(ScCore::String const&)
	ScCore::File::setLF(ScCore::String::CRLFEncoding)
	ScCore::File::setSize(long long)
	ScCore::File::tell() const
	ScCore::File::write(ScCore::String const&, bool)
	ScCore::File::~File()

	ScCore::FileFilter::fileAction(ScCore::FileSpec const&) const
	ScCore::FileFilter::FileFilter()
	ScCore::FileFilter::FileFilter(ScCore::String const&)
	ScCore::FileFilter::folderAction(ScCore::FileSpec const&) const
	ScCore::FileFilter::test(ScCore::FileSpec const&) const
	ScCore::FileFilter::~FileFilter()

	ScCore::FileSpec::changePath(ScCore::String const&)
	ScCore::FileSpec::chooseFile(ScCore::String const&, bool, ScCore::String const*, ScCore::FileFilter*, ScCore::Array*)
	ScCore::FileSpec::chooseFolder(ScCore::String const&)
	ScCore::FileSpec::chooseSaveFile(ScCore::String const&, ScCore::String const*, ScCore::FileFilter*)
	ScCore::FileSpec::createAlias(ScCore::String const&, bool)
	ScCore::FileSpec::FileSpec(ScCore::FileSpec const&)
	ScCore::FileSpec::FileSpec(ScCore::FileSpec const&, ScCore::String const&)
	ScCore::FileSpec::FileSpec(ScCore::SpecData*)
	ScCore::FileSpec::FileSpec(ScCore::String const&, bool)
	ScCore::FileSpec::getAbsoluteURI(bool) const
	ScCore::FileSpec::getAttributes(int*, int*) const
	ScCore::FileSpec::getCreator() const
	ScCore::FileSpec::getDisplayName() const
	ScCore::FileSpec::getExtension() const
	ScCore::FileSpec::getFSRef() const
	ScCore::FileSpec::getFSRef(FSRef&) const
	ScCore::FileSpec::getHFSPath(ScCore::String&, ScCore::FileSpec::PackageTreatment) const
	ScCore::FileSpec::getName() const
	ScCore::FileSpec::getParent() const
	ScCore::FileSpec::getParentSpec(ScCore::FileSpec&) const
	ScCore::FileSpec::getPath() const
	ScCore::FileSpec::getRelativeURI() const
	ScCore::FileSpec::getRelativeURI(ScCore::FileSpec const&) const
	ScCore::FileSpec::getResolvedPath() const
	ScCore::FileSpec::getRootName() const
	ScCore::FileSpec::getType() const
	ScCore::FileSpec::initData()
	ScCore::FileSpec::operator=(ScCore::FileSpec const&)
	ScCore::FileSpec::operator==(ScCore::FileSpec const&) const
	ScCore::FileSpec::releaseData()
	ScCore::FileSpec::resolve(ScCore::FileSpec&) const
	ScCore::FileSpec::setAttributes(short)
	ScCore::FileSpec::setFSRef(FSRef const&)
	ScCore::FileSpec::setFSRef(FSRef const&, ScCore::String const&)
	ScCore::FileSpec::setPath(ScCore::String const&, bool)
	ScCore::FileSpec::tempName()
	ScCore::FileSpec::~FileSpec()

	ScCore::FileUtils::appToFront()
	ScCore::FileUtils::getAppDataDir(ScCore::FileSpec&)
	ScCore::FileUtils::getCurrentDir(ScCore::FileSpec&)
	ScCore::FileUtils::getFileSystem()
	ScCore::FileUtils::getPathSeparator()
	ScCore::FileUtils::getSpecialDir(int, ScCore::FileSpec&)
	ScCore::FileUtils::getStartupDir(ScCore::FileSpec&)
	ScCore::FileUtils::getSystemDir(ScCore::FileSpec&)
	ScCore::FileUtils::getSystemLF()
	ScCore::FileUtils::getTempDir(ScCore::FileSpec&)
	ScCore::FileUtils::getTrashDir(ScCore::FileSpec&)
	ScCore::FileUtils::getUserDataDir(ScCore::FileSpec&)
	ScCore::FileUtils::move(ScCore::FileSpec&, ScCore::String const&)
	ScCore::FileUtils::remove(ScCore::FileSpec&)
	ScCore::FileUtils::rename(ScCore::FileSpec&, ScCore::String const&)
	ScCore::FileUtils::setCurrentDir(ScCore::FileSpec const&)

	ScCore::FileWrapper::changePath(ScCore::String const&)
	ScCore::FileWrapper::checkError(int) const
	ScCore::FileWrapper::clone(ScCore::Cloneable**, bool) const
	ScCore::FileWrapper::close()
	ScCore::FileWrapper::copy(ScCore::String const&) const
	ScCore::FileWrapper::createAlias(ScCore::String const&, bool)
	ScCore::FileWrapper::decode(ScCore::String const&, ScCore::String&)
	ScCore::FileWrapper::encode(ScCore::String const&, ScCore::String&)
	ScCore::FileWrapper::eof() const
	ScCore::FileWrapper::execute()
	ScCore::FileWrapper::FileWrapper()
	ScCore::FileWrapper::FileWrapper(ScCore::FileSpec const&)
	ScCore::FileWrapper::FileWrapper(ScCore::FileWrapper const&)
	ScCore::FileWrapper::FileWrapper(ScCore::String const&, bool)
	ScCore::FileWrapper::flush()
	ScCore::FileWrapper::getAbsoluteURI(bool) const
	ScCore::FileWrapper::getAttributes(int*, int*) const
	ScCore::FileWrapper::getCreator() const
	ScCore::FileWrapper::getCurrentDir()
	ScCore::FileWrapper::getDisplayName() const
	ScCore::FileWrapper::getEncoding() const
	ScCore::FileWrapper::getError() const
	ScCore::FileWrapper::getFiles(ScCore::TSimpleArray<ScCore::FileWrapper>&, ScCore::String const*)
	ScCore::FileWrapper::getFileSpec() const
	ScCore::FileWrapper::getFileSystem()
	ScCore::FileWrapper::getLF() const
	ScCore::FileWrapper::getPath() const
	ScCore::FileWrapper::getRelativeURI() const
	ScCore::FileWrapper::getRelativeURI(ScCore::FileWrapper const&) const
	ScCore::FileWrapper::getResolvedPath() const
	ScCore::FileWrapper::getSize() const
	ScCore::FileWrapper::getSpecialDir(int)
	ScCore::FileWrapper::getStartupDir()
	ScCore::FileWrapper::getSystemDir()
	ScCore::FileWrapper::getSystemLF()
	ScCore::FileWrapper::getTempDir()
	ScCore::FileWrapper::getTrashDir()
	ScCore::FileWrapper::getType() const
	ScCore::FileWrapper::isOpen() const
	ScCore::FileWrapper::makeDir()
	ScCore::FileWrapper::open(ScCore::String const&, ScCore::String const*, ScCore::String const*)
	ScCore::FileWrapper::operator=(ScCore::FileWrapper const&)
	ScCore::FileWrapper::read(long long, ScCore::String&)
	ScCore::FileWrapper::readch()
	ScCore::FileWrapper::readln(ScCore::String&)
	ScCore::FileWrapper::remove()
	ScCore::FileWrapper::rename(ScCore::String const&)
	ScCore::FileWrapper::seek(long long, int)
	ScCore::FileWrapper::setAttributes(int)
	ScCore::FileWrapper::setCurrentDir()
	ScCore::FileWrapper::setEncoding(ScCore::String const&)
	ScCore::FileWrapper::setError(ScCore::String const&)
	ScCore::FileWrapper::setLF(int)
	ScCore::FileWrapper::setSize(long long)
	ScCore::FileWrapper::tell() const
	ScCore::FileWrapper::toFile() const
	ScCore::FileWrapper::toFolder() const
	ScCore::FileWrapper::write(ScCore::String const&, bool)
	ScCore::FileWrapper::~FileWrapper()

	ScCore::Folder::create()
	ScCore::Folder::Folder(ScCore::FileSpec const&)
	ScCore::Folder::Folder(ScCore::Folder const&)
	ScCore::Folder::iterate(ScCore::FileFilter&, int)
	ScCore::Folder::open()
	ScCore::Folder::operator=(ScCore::Folder const&)
	ScCore::Folder::~Folder()

	ScCore::getVersion()

	ScCore::Globals::get()

	ScCore::HashTable::erase()
	ScCore::HashTable::find(ScCore::String const&, bool) const
	ScCore::HashTable::findItem(ScCore::String const&, bool) const
	ScCore::HashTable::findKey(long) const
	ScCore::HashTable::forEach(bool (*)(ScCore::String const&, long*, long), long)
	ScCore::HashTable::getData(ScCore::SimpleArray&) const
	ScCore::HashTable::getKeys(ScCore::TSimpleArray<ScCore::String const>&) const
	ScCore::HashTable::HashTable()
	ScCore::HashTable::HashTable(ScCore::HashTable const&)
	ScCore::HashTable::hasKey(ScCore::String const&, bool) const
	ScCore::HashTable::operator+=(ScCore::HashTable const&)
	ScCore::HashTable::operator=(ScCore::HashTable const&)
	ScCore::HashTable::operator==(ScCore::HashTable const&) const
	ScCore::HashTable::remove(ScCore::String const&, bool)
	ScCore::HashTable::removeData(long)
	ScCore::HashTable::set(ScCore::String const&, long, bool)
	ScCore::HashTable::smartGrow()
	ScCore::HashTable::smartShrink()
	ScCore::HashTable::~HashTable()

	ScCore::Heap::flushCache()
	ScCore::Heap::getCacheSize()
	ScCore::Heap::getMemoryStatistics(int&, int&)
	ScCore::Heap::Heap(ScCore::Heap const&)
	ScCore::Heap::operator delete(void*)
	ScCore::Heap::operator delete(void*, char const*, int)
	ScCore::Heap::operator delete[](void*)
	ScCore::Heap::operator delete[](void*, char const*, int)
	ScCore::Heap::operator new(unsigned long)
	ScCore::Heap::operator new(unsigned long, char const*, int)
	ScCore::Heap::operator new[](unsigned long)
	ScCore::Heap::operator new[](unsigned long, char const*, int)
	ScCore::Heap::operator=(ScCore::Heap const&)
	ScCore::Heap::reAlloc(void*, unsigned long)
	ScCore::Heap::setCacheSize(int)

	ScCore::InitTerm::atExit(void (*)())
	ScCore::InitTerm::enableUI(bool)
	ScCore::InitTerm::exit()
	ScCore::InitTerm::init()
	ScCore::InitTerm::isInitialized()
	ScCore::InitTerm::isMT()
	ScCore::InitTerm::isUIEnabled()
	ScCore::InitTerm::setMT()
	ScCore::InitTerm::setStartupSpec(char const*)

	ScCore::Listener::~Listener()

	ScCore::LiveArray::getAs(int)
	ScCore::LiveArray::getAs(int) const
	ScCore::LiveArray::getByIndex(unsigned int, ScCore::Variant&, ScCore::Error*) const
	ScCore::LiveArray::getLength(unsigned int&) const
	ScCore::LiveArray::LiveArray(char const*, int, bool)
	ScCore::LiveArray::LiveArray(ScCore::Array const&, char const*, int, bool)
	ScCore::LiveArray::putByIndex(unsigned int, ScCore::Variant const&, ScCore::Error*)
	ScCore::LiveArray::putLength(unsigned int)
	ScCore::LiveArray::reset()
	ScCore::LiveArray::toString(ScCore::String&) const
	ScCore::LiveArray::~LiveArray()

	ScCore::LiveBase::getAs(int)
	ScCore::LiveBase::getAs(int) const
	ScCore::LiveBase::getErrorText(ScCore::String&, int, int, bool) const
	ScCore::LiveBase::getErrorText(ScCore::String&, int, ScCore::String const*) const
	ScCore::LiveBase::getNextID()
	ScCore::LiveBase::getPropertyText(ScCore::String&, int, bool) const
	ScCore::LiveBase::invalidate()
	ScCore::LiveBase::LiveBase()
	ScCore::LiveBase::revalidate()
	ScCore::LiveBase::setError(int, int, ScCore::Error*, bool) const
	ScCore::LiveBase::~LiveBase()

	ScCore::LiveCollection::deleteByIndex(unsigned int)
	ScCore::LiveCollection::enumerate(ScCore::SimpleArray&, int) const
	ScCore::LiveCollection::get(int, ScCore::Variant&, ScCore::Error*) const
	ScCore::LiveCollection::getAs(int)
	ScCore::LiveCollection::getAs(int) const
	ScCore::LiveCollection::getByIndex(unsigned int, ScCore::Variant&, ScCore::Error*) const
	ScCore::LiveCollection::getClassName() const
	ScCore::LiveCollection::getIDForName(ScCore::String const&, int&, ScCore::InfoType&, int) const
	ScCore::LiveCollection::getLength(unsigned int&) const
	ScCore::LiveCollection::getNameForID(int, ScCore::String&, int) const
	ScCore::LiveCollection::getType(int) const
	ScCore::LiveCollection::LiveCollection(char const*, int, bool)
	ScCore::LiveCollection::put(int, ScCore::Variant const&, ScCore::Error*)
	ScCore::LiveCollection::putByIndex(unsigned int, ScCore::Variant const&, ScCore::Error*)
	ScCore::LiveCollection::putLength(unsigned int)
	ScCore::LiveCollection::~LiveCollection()

	ScCore::LiveComponent::call(ScCore::LiveObject&, int, ScCore::Array const&, ScCore::Variant&, ScCore::Error*)
	ScCore::LiveComponent::deleteByIndex(ScCore::LiveObject&, unsigned int)
	ScCore::LiveComponent::enumerate(ScCore::LiveObject const&, ScCore::SimpleArray&, int) const
	ScCore::LiveComponent::get(ScCore::LiveObject const&, int, ScCore::Variant&, ScCore::Error*) const
	ScCore::LiveComponent::getByIndex(ScCore::LiveObject const&, unsigned int, ScCore::Variant&, ScCore::Error*) const
	ScCore::LiveComponent::getIDForName(ScCore::LiveObject const&, ScCore::String const&, int&, ScCore::InfoType&, int) const
	ScCore::LiveComponent::getLength(ScCore::LiveObject const&, unsigned int&) const
	ScCore::LiveComponent::getNameForID(ScCore::LiveObject const&, int, ScCore::String&, int) const
	ScCore::LiveComponent::getServiceInfo(ScCore::LiveObject const&, int, int) const
	ScCore::LiveComponent::getType(ScCore::LiveObject const&, int) const
	ScCore::LiveComponent::hasOperators() const
	ScCore::LiveComponent::isGeneric(int) const
	ScCore::LiveComponent::isIndexable() const
	ScCore::LiveComponent::LiveComponent()
	ScCore::LiveComponent::put(ScCore::LiveObject&, int, ScCore::Variant const&, ScCore::Error*)
	ScCore::LiveComponent::putByIndex(ScCore::LiveObject&, unsigned int, ScCore::Variant const&, ScCore::Error*)
	ScCore::LiveComponent::putLength(ScCore::LiveObject&, unsigned int)
	ScCore::LiveComponent::reset()
	ScCore::LiveComponent::~LiveComponent()

	ScCore::LiveMessage::LiveMessage(ScCore::LiveObject const&, int, int, ScCore::Array const&, ScCore::Error*)
	ScCore::LiveMessage::LiveMessage(ScCore::LiveObject const&, int, int, ScCore::Error*)
	ScCore::LiveMessage::LiveMessage(ScCore::LiveObject const&, int, int, ScCore::Variant const&, ScCore::Error*)
	ScCore::LiveMessage::LiveMessage(ScCore::LiveObject const&, int, ScCore::SimpleArray&)

	ScCore::LiveObject::addComponent(ScCore::LiveComponent&)
	ScCore::LiveObject::addFactory(ScCore::LiveObject&, int)
	ScCore::LiveObject::apply(ScCore::LiveObject&, int, ScCore::Array const&, ScCore::Variant&, ScCore::Error*) const
	ScCore::LiveObject::call(int)
	ScCore::LiveObject::call(int, ScCore::Array const&)
	ScCore::LiveObject::call(int, ScCore::Array const&, ScCore::Variant&, ScCore::Error*)
	ScCore::LiveObject::call(int, ScCore::Variant&)
	ScCore::LiveObject::call(ScCore::String const&, ScCore::Array const&, ScCore::Error*)
	ScCore::LiveObject::call(ScCore::String const&, ScCore::Array const&, ScCore::Variant&, ScCore::Error*)
	ScCore::LiveObject::call(ScCore::String const&, ScCore::Error*)
	ScCore::LiveObject::call(ScCore::String const&, ScCore::Variant&, ScCore::Error*)
	ScCore::LiveObject::canInvoke(ScCore::String const&) const
	ScCore::LiveObject::clone(ScCore::LiveObject**, bool) const
	ScCore::LiveObject::cloneContent(ScCore::LiveObject&, bool) const
	ScCore::LiveObject::create(ScCore::LiveObject**, int, int)
	ScCore::LiveObject::create(ScCore::LiveObject**, ScCore::String const&, int)
	ScCore::LiveObject::createIDForName(ScCore::String const&, int&, int)
	ScCore::LiveObject::createLocal(ScCore::LiveObject**, ScCore::String const&, int)
	ScCore::LiveObject::createProperty(ScCore::String const&, int, unsigned int)
	ScCore::LiveObject::defineIDForName(ScCore::String const&, int, int)
	ScCore::LiveObject::deleteDynamicProperties(bool)
	ScCore::LiveObject::deleteID(int)
	ScCore::LiveObject::enumerate(ScCore::SimpleArray&, int) const
	ScCore::LiveObject::findProperty(int) const
	ScCore::LiveObject::get(int, ScCore::Variant&, ScCore::Error*) const
	ScCore::LiveObject::get(ScCore::String const&, ScCore::Variant&, ScCore::Error*)
	ScCore::LiveObject::getAs(int)
	ScCore::LiveObject::getAs(int) const
	ScCore::LiveObject::getClassInfo(int) const
	ScCore::LiveObject::getClassName() const
	ScCore::LiveObject::getComponent(int, ScCore::LiveComponent const*) const
	ScCore::LiveObject::getData() const
	ScCore::LiveObject::getFactory(int, int)
	ScCore::LiveObject::getFactory(ScCore::String const&, int)
	ScCore::LiveObject::getIDForName(ScCore::String const&, int&, ScCore::InfoType&, int) const
	ScCore::LiveObject::getNameForID(int, ScCore::String&, int) const
	ScCore::LiveObject::getObjectID() const
	ScCore::LiveObject::getType(int) const
	ScCore::LiveObject::hasOperators() const
	ScCore::LiveObject::initialize(ScCore::Array const&, ScCore::Error*)
	ScCore::LiveObject::invalidate()
	ScCore::LiveObject::invoke(ScCore::String const&, ScCore::Array const&, ScCore::Error*) const
	ScCore::LiveObject::invoke(ScCore::String const&, ScCore::Array const&, ScCore::Variant&, ScCore::Error*) const
	ScCore::LiveObject::invoke(ScCore::String const&, ScCore::Error*) const
	ScCore::LiveObject::invoke(ScCore::String const&, ScCore::Variant&, ScCore::Error*) const
	ScCore::LiveObject::invokeAutostore(ScCore::Error*)
	ScCore::LiveObject::LiveObject(char const*, bool)
	ScCore::LiveObject::LiveObject(ScCore::String const&, bool)
	ScCore::LiveObject::lookupComponent(int) const
	ScCore::LiveObject::lookupIndexableComponent() const
	ScCore::LiveObject::notify(ScCore::Message&)
	ScCore::LiveObject::operator==(ScCore::LiveObject const&) const
	ScCore::LiveObject::parse(ScCore::String const&, int)
	ScCore::LiveObject::parse(ScCore::String const&, ScCore::Error&, int)
	ScCore::LiveObject::parseNew(ScCore::String const&, ScCore::LiveObject*&, int)
	ScCore::LiveObject::propertyDefsChanged() const
	ScCore::LiveObject::put(int, ScCore::Variant const&, ScCore::Error*)
	ScCore::LiveObject::put(ScCore::String const&, ScCore::Variant const&, int, ScCore::Error*)
	ScCore::LiveObject::removeComponent(ScCore::LiveComponent&)
	ScCore::LiveObject::removeFactory(ScCore::String const&)
	ScCore::LiveObject::reset()
	ScCore::LiveObject::revalidate()
	ScCore::LiveObject::setAutostore(ScCore::LiveObject*, int) const
	ScCore::LiveObject::setData(ScCore::Root*)
	ScCore::LiveObject::setObjectID(int)
	ScCore::LiveObject::toString(ScCore::String&) const
	ScCore::LiveObject::valueOf(ScCore::Variant&) const
	ScCore::LiveObject::~LiveObject()

	ScCore::LivePropertyManager::enumerate(ScCore::SimpleArray&, int) const
	ScCore::LivePropertyManager::getConstructor(int) const
	ScCore::LivePropertyManager::getIDForName(ScCore::String const&, int&, ScCore::InfoType&, int) const
	ScCore::LivePropertyManager::getNameForID(int, ScCore::String&, int) const
	ScCore::LivePropertyManager::getServiceInfo(int, int) const
	ScCore::LivePropertyManager::getServiceInfo(ScCore::String const&, int) const
	ScCore::LivePropertyManager::getType(int) const
	ScCore::LivePropertyManager::hasOperators() const
	ScCore::LivePropertyManager::LivePropertyManager()
	ScCore::LivePropertyManager::LivePropertyManager(ScCore::LivePropertyInfo const*)
	ScCore::LivePropertyManager::registerProperties(ScCore::LivePropertyInfo const*)
	ScCore::LivePropertyManager::registerProperty(char const*, int, int, char const*)
	ScCore::LivePropertyManager::registerProperty(ScCore::LivePropertyInfo const&)
	ScCore::LivePropertyManager::~LivePropertyManager()

	ScCore::Localizer::caseConvert(ScCore::String const&, bool)
	ScCore::Localizer::compare(ScCore::String const&, ScCore::String const&)
	ScCore::Localizer::get()
	ScCore::Localizer::getDefault()
	ScCore::Localizer::getErrorMessage(int, ScCore::String&)
	ScCore::Localizer::getErrorMsg(int, ScCore::String&) const
	ScCore::Localizer::getLocale()
	ScCore::Localizer::getLocale(ScCore::String&) const
	ScCore::Localizer::getZString(ScCore::String&)
	ScCore::Localizer::getZString(ScCore::String&, ScCore::String const&, ScCore::String const&) const
	ScCore::Localizer::localize(ScCore::String const&, ScCore::Array const*)
	ScCore::Localizer::localizedCaseConvert(ScCore::String&, bool) const
	ScCore::Localizer::localizedCompare(ScCore::String const&, ScCore::String const&) const
	ScCore::Localizer::localizeText(ScCore::String&) const
	ScCore::Localizer::pop()
	ScCore::Localizer::push(ScCore::Localizer const&)
	ScCore::Localizer::remove(ScCore::Localizer const&)
	ScCore::Localizer::set(ScCore::Localizer const*)

	ScCore::Lock::acquire()
	ScCore::Lock::Lock()
	ScCore::Lock::release()
	ScCore::Lock::~Lock()

	ScCore::Lockable::createLock()

	ScCore::Message::getData() const

	ScCore::ParamInfo::getDescription(bool, ScCore::String&) const
	ScCore::ParamInfo::getLanguage() const
	ScCore::ParamInfo::getName(ScCore::String&) const
	ScCore::ParamInfo::getState() const

	ScCore::Point::cmp(ScCore::Point const&) const

	ScCore::Rect::cmp(ScCore::Rect const&) const
	ScCore::Rect::combine(ScCore::Rect const&, ScCore::Rect const&)
	ScCore::Rect::inset(double, double)
	ScCore::Rect::intersect(ScCore::Rect const&, ScCore::Rect const&)
	ScCore::Rect::isInside(double, double) const
	ScCore::Rect::isInside(ScCore::Rect const&) const
	ScCore::Rect::moveBy(double, double)
	ScCore::Rect::moveTo(double, double)
	ScCore::Rect::operator=(ScCore::Rect const&)
	ScCore::Rect::operator==(ScCore::Rect const&) const
	ScCore::Rect::Rect()
	ScCore::Rect::Rect(double, double, double, double)
	ScCore::Rect::Rect(ScCore::Point const&, ScCore::Point const&)
	ScCore::Rect::Rect(ScCore::Rect const&)

	ScCore::Refcountable::release() const
	ScCore::Refcountable::~Refcountable()

	ScCore::RegExp::createCaptureList() const
	ScCore::RegExp::getCaptureLength() const
	ScCore::RegExp::getFlags() const
	ScCore::RegExp::getPattern() const
	ScCore::RegExp::good() const
	ScCore::RegExp::match(ScCore::String const&, int, ScCore::Capture&) const
	ScCore::RegExp::operator=(ScCore::RegExp const&)
	ScCore::RegExp::RegExp()
	ScCore::RegExp::RegExp(ScCore::RegExp const&)
	ScCore::RegExp::RegExp(ScCore::String const&, int)
	ScCore::RegExp::~RegExp()

	ScCore::Root::~Root()

	ScCore::ServiceInfo::getDescription(bool, ScCore::String&) const
	ScCore::ServiceInfo::getLanguage() const
	ScCore::ServiceInfo::getParamCount() const
	ScCore::ServiceInfo::getParamInfo(int) const
	ScCore::ServiceInfo::getSampleCode(ScCore::FileSpec&) const
	ScCore::ServiceInfo::getSampleCode(ScCore::String&) const
	ScCore::ServiceInfo::getState() const
	ScCore::ServiceInfo::getTypeInfo2() const
	ScCore::ServiceInfo::toXML() const

	ScCore::SimpleArray::append(long)
	ScCore::SimpleArray::clear()
	ScCore::SimpleArray::copy(int, int) const
	ScCore::SimpleArray::forEach(void (*)(int, long*, long), long) const
	ScCore::SimpleArray::indexOf(long) const
	ScCore::SimpleArray::insert(long, int)
	ScCore::SimpleArray::insertGap(int, int)
	ScCore::SimpleArray::makeUnique()
	ScCore::SimpleArray::merge(ScCore::SimpleArray const&, bool)
	ScCore::SimpleArray::operator+=(ScCore::SimpleArray const&)
	ScCore::SimpleArray::operator=(ScCore::SimpleArray const&)
	ScCore::SimpleArray::operator==(ScCore::SimpleArray const&) const
	ScCore::SimpleArray::remove(long)
	ScCore::SimpleArray::removeAt(int)
	ScCore::SimpleArray::removeGap(int, int)
	ScCore::SimpleArray::setIncrement(int)
	ScCore::SimpleArray::setSize(int)
	ScCore::SimpleArray::SimpleArray()
	ScCore::SimpleArray::SimpleArray(ScCore::SimpleArray const&)
	ScCore::SimpleArray::unique()
	ScCore::SimpleArray::~SimpleArray()

	ScCore::SparseArray::erase()
	ScCore::SparseArray::find(long) const
	ScCore::SparseArray::findItem(long) const
	ScCore::SparseArray::findKey(long) const
	ScCore::SparseArray::forEach(bool (*)(long, long*, long), long)
	ScCore::SparseArray::getData(ScCore::SimpleArray&) const
	ScCore::SparseArray::getKeys(ScCore::SimpleArray&) const
	ScCore::SparseArray::hasKey(long) const
	ScCore::SparseArray::operator+=(ScCore::SparseArray const&)
	ScCore::SparseArray::operator=(ScCore::SparseArray const&)
	ScCore::SparseArray::operator==(ScCore::SparseArray const&) const
	ScCore::SparseArray::remove(long)
	ScCore::SparseArray::removeData(long)
	ScCore::SparseArray::set(long, long)
	ScCore::SparseArray::smartGrow()
	ScCore::SparseArray::smartShrink()
	ScCore::SparseArray::SparseArray()
	ScCore::SparseArray::SparseArray(ScCore::SparseArray const&)
	ScCore::SparseArray::~SparseArray()

	ScCore::String::adjust(int)
	ScCore::String::append(char const*, int)
	ScCore::String::append(unsigned short const*, int)
	ScCore::String::clear()
	ScCore::String::cmp(char const*) const
	ScCore::String::cmp(ScCore::String const&) const
	ScCore::String::cmp(unsigned short const*) const
	ScCore::String::convertLF(ScCore::String::CRLFEncoding)
	ScCore::String::decode(char const*, int, ScCore::Encoder const*)
	ScCore::String::decode(unsigned int const*)
	ScCore::String::decodeURI()
	ScCore::String::emptyString()
	ScCore::String::encode(char const*&, int&, ScCore::Encoder const*) const
	ScCore::String::encode(ScCore::Encoder const*) const
	ScCore::String::encodeURI(char const*)
	ScCore::String::encodeURI(unsigned short const*)
	ScCore::String::encodeUtf32() const
	ScCore::String::erase()
	ScCore::String::erase(int, int)
	ScCore::String::escape(bool) const
	ScCore::String::find(char const*, int, bool) const
	ScCore::String::find(ScCore::String const&, int, bool) const
	ScCore::String::find(unsigned short const*, int, bool) const
	ScCore::String::find(unsigned short, int, bool) const
	ScCore::String::findAny(char const*, int) const
	ScCore::String::findAny(ScCore::String const&, int) const
	ScCore::String::findAny(unsigned short const*, int) const
	ScCore::String::getEncodedLength()
	ScCore::String::init(int)
	ScCore::String::insert(char const*, int)
	ScCore::String::insert(ScCore::String const&, int)
	ScCore::String::insert(unsigned short const*, int)
	ScCore::String::insert(unsigned short, int)
	ScCore::String::localize(ScCore::Array const*)
	ScCore::String::makeUnique()
	ScCore::String::ncmp(char const*, int) const
	ScCore::String::ncmp(ScCore::String const&, int) const
	ScCore::String::ncmp(unsigned short const*, int) const
	ScCore::String::nucmp(char const*, int) const
	ScCore::String::nucmp(ScCore::String const&, int) const
	ScCore::String::nucmp(unsigned short const*, int) const
	ScCore::String::operator+(char const*) const
	ScCore::String::operator+(char) const
	ScCore::String::operator+(ScCore::String const&) const
	ScCore::String::operator+(unsigned short const*) const
	ScCore::String::operator+(unsigned short) const
	ScCore::String::operator+=(char const*)
	ScCore::String::operator+=(char)
	ScCore::String::operator+=(ScCore::String const&)
	ScCore::String::operator+=(unsigned short const*)
	ScCore::String::operator+=(unsigned short)
	ScCore::String::operator=(char const*)
	ScCore::String::operator=(char)
	ScCore::String::operator=(ScCore::String const&)
	ScCore::String::operator=(unsigned int const*)
	ScCore::String::operator=(unsigned short const*)
	ScCore::String::operator=(unsigned short)
	ScCore::String::operator==(ScCore::String const&) const
	ScCore::String::parse(ScCore::String&)
	ScCore::String::parse(ScCore::String&, int&) const
	ScCore::String::print(char const*, ...)
	ScCore::String::print(unsigned short const*, ...)
	ScCore::String::replace(char const*, char const*, int)
	ScCore::String::replace(char const*, ScCore::String const&, int)
	ScCore::String::replace(ScCore::String const&, char const*, int)
	ScCore::String::replace(ScCore::String const&, ScCore::String const&, int)
	ScCore::String::replace(ScCore::String const&, unsigned short const*, int)
	ScCore::String::replace(unsigned short const*, ScCore::String const&, int)
	ScCore::String::replace(unsigned short const*, unsigned short const*, int)
	ScCore::String::replace(unsigned short, unsigned short, int)
	ScCore::String::replaceAll(char const*, char const*, int)
	ScCore::String::replaceAll(char const*, ScCore::String const&, int)
	ScCore::String::replaceAll(ScCore::String const&, char const*, int)
	ScCore::String::replaceAll(ScCore::String const&, ScCore::String const&, int)
	ScCore::String::replaceAll(ScCore::String const&, unsigned short const*, int)
	ScCore::String::replaceAll(unsigned short const*, ScCore::String const&, int)
	ScCore::String::replaceAll(unsigned short const*, unsigned short const*, int)
	ScCore::String::replaceAll(unsigned short, unsigned short, int)
	ScCore::String::set(int, unsigned short)
	ScCore::String::setup(unsigned short, int)
	ScCore::String::split(char const*)
	ScCore::String::split(char)
	ScCore::String::split(ScCore::String const&)
	ScCore::String::split(unsigned short const*)
	ScCore::String::split(unsigned short)
	ScCore::String::String()
	ScCore::String::String(char const*)
	ScCore::String::String(char const*, ScCore::Encoder const*)
	ScCore::String::String(ScCore::String const&)
	ScCore::String::String(unsigned int const*, int)
	ScCore::String::String(unsigned short const*, int)
	ScCore::String::strip()
	ScCore::String::substr(int, int) const
	ScCore::String::toLower()
	ScCore::String::toMixed()
	ScCore::String::toUpper()
	ScCore::String::ucmp(char const*) const
	ScCore::String::ucmp(ScCore::String const&) const
	ScCore::String::ucmp(unsigned short const*) const
	ScCore::String::unique()
	ScCore::String::vprint(char const*, __va_list_tag*)
	ScCore::String::vprint(unsigned short const*, __va_list_tag*)
	ScCore::String::~String()

	ScCore::Thread::getCurrentID()
	ScCore::Thread::getHiResTimer()
	ScCore::Thread::sleep(unsigned int)
	ScCore::Thread::start()
	ScCore::Thread::Thread()
	ScCore::Thread::~Thread()

	ScCore::Time::getHiResTimer()
	ScCore::Time::getTicks()
	ScCore::Time::getTimeZoneOffset()
	ScCore::Time::getUTCTime()
	ScCore::Time::isDST()
	ScCore::Time::isDST(double)

	ScCore::TypeInfo::convertDataTypeToString(ScCore::VariantType)
	ScCore::TypeInfo::getDataClass(ScCore::String&) const
	ScCore::TypeInfo::getDataTypeAsString(ScCore::String&) const
	ScCore::TypeInfo::getDefaultValue(ScCore::Variant&) const
	ScCore::TypeInfo::getDescription(ScCore::String&) const
	ScCore::TypeInfo::getValidRange(double&, double&) const
	ScCore::TypeInfo::isCollection() const
	ScCore::TypeInfo::parse(ScCore::String const&, int, ScCore::String*, ScCore::String*, ScCore::String*, ScCore::TypeInfo**)

	ScCore::UnicodeUtils::isCf(unsigned short)
	ScCore::UnicodeUtils::isPd(unsigned short)
	ScCore::UnicodeUtils::isSymbolChar(unsigned short)
	ScCore::UnicodeUtils::isSymbolStart(unsigned short)
	ScCore::UnicodeUtils::iswalnum(unsigned short)
	ScCore::UnicodeUtils::iswalpha(unsigned short)
	ScCore::UnicodeUtils::iswlower(unsigned short)
	ScCore::UnicodeUtils::isWS(unsigned short)
	ScCore::UnicodeUtils::iswupper(unsigned short)
	ScCore::UnicodeUtils::towlower(unsigned short)
	ScCore::UnicodeUtils::towupper(unsigned short)
	ScCore::UnicodeUtils::watol(unsigned short const*)
	ScCore::UnicodeUtils::wcscmpmb(unsigned short const*, char const*)
	ScCore::UnicodeUtils::wcsicmpmb(unsigned short const*, char const*)
	ScCore::UnicodeUtils::wcsncmpmb(unsigned short const*, char const*, int)
	ScCore::UnicodeUtils::wcsnicmpmb(unsigned short const*, char const*, int)

	ScCore::UnitConverterTable::add(ScCore::ConversionTuple const**, unsigned int, ScCore::UnitConverter const&)
	ScCore::UnitConverterTable::convert(ScCore::UnitValue const&, unsigned int, double&, ScCore::Error*)
	ScCore::UnitConverterTable::convert(ScCore::UnitValue const&, unsigned int, ScCore::UnitValue&, ScCore::Error*)
	ScCore::UnitConverterTable::convertToBase(ScCore::UnitValue const&, ScCore::UnitValue&, ScCore::Error*)
	ScCore::UnitConverterTable::erase()
	ScCore::UnitConverterTable::findBase(unsigned int, unsigned int&)
	ScCore::UnitConverterTable::getTypeID(ScCore::String const&, unsigned int&)
	ScCore::UnitConverterTable::getTypeName(unsigned int, int, ScCore::String&)
	ScCore::UnitConverterTable::getUnitExpr(ScCore::UnitValue const&, ScCore::String&)
	ScCore::UnitConverterTable::parse(ScCore::String const&, ScCore::UnitValue&)

	ScCore::UnitValue::cmp(ScCore::UnitValue const&) const
	ScCore::UnitValue::convert(unsigned int)
	ScCore::UnitValue::convert(unsigned int, ScCore::UnitValue&) const
	ScCore::UnitValue::convertToBase()
	ScCore::UnitValue::convertToBase(ScCore::UnitValue&) const
	ScCore::UnitValue::getBaseUnit(ScCore::UnitValue&)
	ScCore::UnitValue::operator<(ScCore::UnitValue const&) const
	ScCore::UnitValue::operator=(ScCore::String const&)
	ScCore::UnitValue::operator=(ScCore::UnitValue const&)
	ScCore::UnitValue::operator==(ScCore::UnitValue const&) const
	ScCore::UnitValue::setBaseUnit(ScCore::UnitValue const&)
	ScCore::UnitValue::toString(ScCore::String&) const
	ScCore::UnitValue::UnitValue()
	ScCore::UnitValue::UnitValue(ScCore::String const&)
	ScCore::UnitValue::UnitValue(ScCore::UnitValue const&)
	ScCore::UnitValue::UnitValue(unsigned int)
	ScCore::UnitValue::UnitValue(unsigned int, double)

	ScCore::Variant::compare(ScCore::Variant const&) const
	ScCore::Variant::convert(ScCore::VariantType)
	ScCore::Variant::doErase()
	ScCore::Variant::doGetDouble() const
	ScCore::Variant::doIsFinite() const
	ScCore::Variant::doIsMinus0() const
	ScCore::Variant::doIsNaN() const
	ScCore::Variant::doSetNumAttrs() const
	ScCore::Variant::doToString(int) const
	ScCore::Variant::getArray() const
	ScCore::Variant::getArray(ScCore::Array&) const
	ScCore::Variant::getAsLiveCollection(ScCore::InterfacePtr<ScCore::LiveCollection>&) const
	ScCore::Variant::getAsLiveObject(ScCore::InterfacePtr<ScCore::LiveObject>&) const
	ScCore::Variant::getBool() const
	ScCore::Variant::getDataType() const
	ScCore::Variant::getExtendScriptEngine() const
	ScCore::Variant::getFileSpec() const
	ScCore::Variant::getInteger() const
	ScCore::Variant::getInteger(int, int) const
	ScCore::Variant::getJSObject() const
	ScCore::Variant::getLiveCollection() const
	ScCore::Variant::getLiveObject() const
	ScCore::Variant::getObjectData() const
	ScCore::Variant::getObjectProperties(ScCore::THashTable<ScCore::Variant>&, int, ScCore::Error*) const
	ScCore::Variant::getPoint() const
	ScCore::Variant::getRect() const
	ScCore::Variant::getRegExp() const
	ScCore::Variant::getString(int, int) const
	ScCore::Variant::getUnitValue() const
	ScCore::Variant::hasUnassignedObjectData() const
	ScCore::Variant::isValidObject() const
	ScCore::Variant::operator=(ScCore::Variant const&)
	ScCore::Variant::operator==(ScCore::Variant const&) const
	ScCore::Variant::scanDouble(ScCore::String const&, int, ScCore::String*)
	ScCore::Variant::scanInteger(ScCore::String const&, int, int, ScCore::String*)
	ScCore::Variant::setArray(ScCore::Array const&)
	ScCore::Variant::setBool(bool)
	ScCore::Variant::setDouble(double)
	ScCore::Variant::setFileSpec(ScCore::FileSpec const&)
	ScCore::Variant::setInteger(int)
	ScCore::Variant::setInteger(unsigned int)
	ScCore::Variant::setJSObject(ScScript::Object&)
	ScCore::Variant::setJSObject(ScScript::Object*)
	ScCore::Variant::setLiveObject(ScCore::LiveObject&, int)
	ScCore::Variant::setLiveObject(ScCore::LiveObject*, int)
	ScCore::Variant::setMinus0()
	ScCore::Variant::setNaN()
	ScCore::Variant::setNegInfinity()
	ScCore::Variant::setNull()
	ScCore::Variant::setNumAttrs() const
	ScCore::Variant::setObject(int, ScCore::String const&, ScCore::Root*)
	ScCore::Variant::setObjectData(ScCore::Root*)
	ScCore::Variant::setObjectID(int)
	ScCore::Variant::setObjectProperties(ScCore::THashTable<ScCore::Variant> const&, ScCore::Error*)
	ScCore::Variant::setPoint(ScCore::Point const&)
	ScCore::Variant::setPosInfinity()
	ScCore::Variant::setRect(ScCore::Rect const&)
	ScCore::Variant::setRegExp(ScCore::RegExp const&)
	ScCore::Variant::setString(char const*)
	ScCore::Variant::setString(char const*, ScCore::Encoder*)
	ScCore::Variant::setString(ScCore::String const&)
	ScCore::Variant::setString(unsigned short const*)
	ScCore::Variant::setUnitValue(ScCore::UnitValue const&)
	ScCore::Variant::toString() const
	ScCore::Variant::toString(ScCore::String&) const
	ScCore::Variant::validate(double, double) const
	ScCore::Variant::validate(int, int) const
	ScCore::Variant::validate(ScCore::VariantType) const
	ScCore::Variant::validate(unsigned int, unsigned int) const
	ScCore::Variant::Variant(bool)
	ScCore::Variant::Variant(char const*)
	ScCore::Variant::Variant(char const*, ScCore::Encoder*)
	ScCore::Variant::Variant(double)
	ScCore::Variant::Variant(int)
	ScCore::Variant::Variant(int, ScCore::String const&, ScCore::Root*)
	ScCore::Variant::Variant(ScCore::Array const&)
	ScCore::Variant::Variant(ScCore::FileSpec const&)
	ScCore::Variant::Variant(ScCore::LiveObject&, int)
	ScCore::Variant::Variant(ScCore::LiveObject*, int)
	ScCore::Variant::Variant(ScCore::Point const&)
	ScCore::Variant::Variant(ScCore::Rect const&)
	ScCore::Variant::Variant(ScCore::RegExp const&)
	ScCore::Variant::Variant(ScCore::String const&)
	ScCore::Variant::Variant(ScCore::UnitValue const&)
	ScCore::Variant::Variant(ScCore::Variant const&)
	ScCore::Variant::Variant(ScCore::Variant const*)
	ScCore::Variant::Variant(unsigned short const*)
	ScCore::Variant::~Variant()

	ScCore::WeakRefBase::assign(ScCore::Refcountable*)
	ScCore::WeakRefBase::release(ScCore::Refcountable const*)
	ScCore::WeakRefBase::WeakRefBase()
	ScCore::WeakRefBase::~WeakRefBase()

	ScCore::XML::add(ScCore::String const&)
	ScCore::XML::add(ScCore::String const&, ScCore::String const&)
	ScCore::XML::add(ScCore::String const&, ScCore::XML const&, bool)
	ScCore::XML::ancestors_r(bool) const
	ScCore::XML::arrayIsEqual(ScCore::TISimpleArray<ScCore::XML> const&, ScCore::TISimpleArray<ScCore::XML> const&, bool)
	ScCore::XML::asElementNode()
	ScCore::XML::asElementNode() const
	ScCore::XML::attrsAreEqual(ScCore::TISimpleArray<ScCore::XML> const&, ScCore::TISimpleArray<ScCore::XML> const&, bool)
	ScCore::XML::attrsToString(ScCore::String&, void*) const
	ScCore::XML::checkSymbolSyntax(ScCore::String const&)
	ScCore::XML::contains(ScCore::XML const&, bool) const
	ScCore::XML::copy(ScCore::XML const*, ScCore::XML const*, bool) const
	ScCore::XML::copy_r(bool) const
	ScCore::XML::copyArray(ScCore::XML const*, ScCore::TISimpleArray<ScCore::XML> const*)
	ScCore::XML::descendants_r() const
	ScCore::XML::get(int, ScCore::XML&, int) const
	ScCore::XML::get(ScCore::String const&, ScCore::XML&, ScCore::XML const*, int) const
	ScCore::XML::get_r(int, int) const
	ScCore::XML::get_r(ScCore::String const&, int) const
	ScCore::XML::getArray(int) const
	ScCore::XML::getBool(ScCore::String const&) const
	ScCore::XML::getChild(int) const
	ScCore::XML::getCurrentNamespace_r()
	ScCore::XML::getDefaultNamespace_r()
	ScCore::XML::getDefaultNamespaceURI()
	ScCore::XML::getDouble(ScCore::String const&) const
	ScCore::XML::getInteger(ScCore::String const&) const
	ScCore::XML::getNS(ScCore::String const*, ScCore::String const*, bool) const
	ScCore::XML::getNSTree(ScCore::String const*, ScCore::String const*, bool) const
	ScCore::XML::getStrippedValue() const
	ScCore::XML::getText(ScCore::String const&) const
	ScCore::XML::getTypeAsString() const
	ScCore::XML::indexOf(ScCore::String const&, bool) const
	ScCore::XML::indexOf(ScCore::XML const&, bool) const
	ScCore::XML::insert(ScCore::XML const&, int, bool)
	ScCore::XML::insertChild(ScCore::XML const&, int, bool)
	ScCore::XML::isEqual(ScCore::XML const&, bool) const
	ScCore::XML::isSimple() const
	ScCore::XML::iterate(bool (*)(ScCore::XML const&, void*), int, void*) const
	ScCore::XML::length() const
	ScCore::XML::makeXMLString(void*, bool) const
	ScCore::XML::namespaces(ScCore::XML&, bool) const
	ScCore::XML::namespaces_r() const
	ScCore::XML::nextElements_r() const
	ScCore::XML::nextSiblings_r() const
	ScCore::XML::normalize()
	ScCore::XML::nsToString(ScCore::String&, void*, bool) const
	ScCore::XML::parent_r() const
	ScCore::XML::parse(ScCore::String const&, int&, ScCore::Error&, bool, bool, bool)
	ScCore::XML::parse(ScCore::String const&, int&, ScCore::Error&, ScCore::XML const*, bool, bool, bool)
	ScCore::XML::prepareName(ScCore::String&, int&) const
	ScCore::XML::prevElements_r() const
	ScCore::XML::prevSiblings_r() const
	ScCore::XML::put(ScCore::String const&, ScCore::String const&)
	ScCore::XML::put(ScCore::String const&, ScCore::XML const&, bool)
	ScCore::XML::remove(int, int)
	ScCore::XML::remove(ScCore::String const&)
	ScCore::XML::remove(ScCore::XML&)
	ScCore::XML::removeNS(ScCore::XML const&, bool)
	ScCore::XML::root()
	ScCore::XML::root() const
	ScCore::XML::setCurrentNamespace_r(ScCore::XML const*)
	ScCore::XML::setDefaultNamespaceURI(ScCore::String const&)
	ScCore::XML::setName(ScCore::String const&)
	ScCore::XML::setNamespace(ScCore::XML const*)
	ScCore::XML::setValue(ScCore::String const&)
	ScCore::XML::testName(ScCore::String const&, ScCore::XML const*, int) const
	ScCore::XML::toString(int) const
	ScCore::XML::toXMLString(int) const
	ScCore::XML::updateNS(ScCore::XML const&, ScCore::XML const&)
	ScCore::XML::XML(int)
	ScCore::XML::XML(int, ScCore::String const&)
	ScCore::XML::XML(ScCore::String const&)
	ScCore::XML::XML(ScCore::String const&, ScCore::XML const&)
	ScCore::XML::xpath_r(ScCore::String const&, ScCore::Variant&, ScCore::Error&, ScCore::THashTable<ScCore::String> const*) const
	ScCore::XML::~XML()

	ScGetErrorMsg(int, ScCore::String&)

	ScScript::BinaryNode::BinaryNode(ScScript::ScanInfo const&, ScScript::Node*, ScScript::Node*)
	ScScript::BinaryNode::dump(ScScript::Engine&, int)
	ScScript::BinaryNode::foldConstants()
	ScScript::BinaryNode::toBinaryNode() const
	ScScript::BinaryNode::toString() const
	ScScript::BinaryNode::~BinaryNode()

	ScScript::BreakpointInfo::BreakpointInfo()
	ScScript::BreakpointInfo::BreakpointInfo(ScScript::BreakpointInfo const&)
	ScScript::BreakpointInfo::operator=(ScScript::BreakpointInfo const&)
	ScScript::BreakpointInfo::~BreakpointInfo()

	ScScript::Callback::engineNotify(ScScript::Engine&, int, long)
	ScScript::Callback::enterDebugMode(ScScript::Engine&)
	ScScript::Callback::garbageCollecting(ScScript::Engine&)
	ScScript::Callback::getClassObject(ScScript::Engine&, ScCore::String const&, unsigned int&)
	ScScript::Callback::isValidClassName(ScScript::Engine&, ScCore::String const&)
	ScScript::Callback::leaveDebugMode(ScScript::Engine&, bool)
	ScScript::Callback::running(ScScript::Engine&)
	ScScript::Callback::runtimeError(ScScript::Engine&)
	ScScript::Callback::undefinedError(ScScript::Engine&, ScCore::Variant const&, ScCore::Variant const&, ScCore::Variant&)

	ScScript::DataPool::_isInteger(int) const
	ScScript::DataPool::_isUInteger(int) const
	ScScript::DataPool::add(char const*)
	ScScript::DataPool::add(double)
	ScScript::DataPool::add(ScCore::Variant const&)
	ScScript::DataPool::add(unsigned int)
	ScScript::DataPool::add(unsigned short const*)
	ScScript::DataPool::DataPool()
	ScScript::DataPool::get()
	ScScript::DataPool::getInteger(int) const
	ScScript::DataPool::getNumber(int) const
	ScScript::DataPool::getSymbol(int) const
	ScScript::DataPool::getUInteger(int) const
	ScScript::DataPool::getValue(int, ScCore::Variant&) const
	ScScript::DataPool::isNumber(int) const
	ScScript::DataPool::~DataPool()

	ScScript::DebugAPI::command(ScScript::DebugAPI::Cmd, bool)
	ScScript::DebugAPI::DebugAPI(ScScript::Engine&)
	ScScript::DebugAPI::debugBreak(ScCore::String const&) const
	ScScript::DebugAPI::eval(ScCore::String const&, ScCore::Variant&)
	ScScript::DebugAPI::executeStaticXML(ScCore::XML const&, ScCore::Error&)
	ScScript::DebugAPI::executeXML(ScCore::XML const&, ScCore::Error&)
	ScScript::DebugAPI::getBreakpoints(ScCore::TSimpleArray<ScScript::BreakpointInfo>&) const
	ScScript::DebugAPI::getContextInfo(int, ScCore::String&, ScCore::Array&) const
	ScScript::DebugAPI::getDebugState() const
	ScScript::DebugAPI::getProfilerData(ScCore::TSimpleArray<ScScript::ProfilerData>*, bool)
	ScScript::DebugAPI::getProperties(ScCore::Variant const&, ScCore::THashTable<ScCore::Variant>&, bool, bool)
	ScScript::DebugAPI::getProperties(ScCore::Variant const&, ScCore::THashTable<ScCore::Variant>&, int)
	ScScript::DebugAPI::getScript() const
	ScScript::DebugAPI::getSource() const
	ScScript::DebugAPI::getSourceFileID() const
	ScScript::DebugAPI::getSourceLine() const
	ScScript::DebugAPI::getStackDepth() const
	ScScript::DebugAPI::getStackTrace(int, int) const
	ScScript::DebugAPI::getWatchpointInfo(ScCore::Variant&, ScCore::Variant&, ScCore::Variant&)
	ScScript::DebugAPI::isCommandEnabled(ScScript::DebugAPI::Cmd)
	ScScript::DebugAPI::isReadOnly(ScCore::Variant const&, ScCore::String const&)
	ScScript::DebugAPI::setBreakpoints(ScCore::TSimpleArray<ScScript::BreakpointInfo> const*)
	ScScript::DebugAPI::setContextLevel(int)
	ScScript::DebugAPI::watchpoint(ScCore::Variant const&, ScCore::Variant const&, ScScript::DebugAPI::WatchAction) const

	ScScript::Debugger::Debugger()
	ScScript::Debugger::~Debugger()

	ScScript::Dispatcher::addClass(char const*)
	ScScript::Dispatcher::addClass(ScCore::String const&)
	ScScript::Dispatcher::call(ScScript::Arguments&, char const*)
	ScScript::Dispatcher::call(ScScript::Arguments&, void (*)(ScScript::Arguments&))
	ScScript::Dispatcher::Dispatcher(char const*)
	ScScript::Dispatcher::findProperty(int, int, ScCore::Root*, bool, bool) const
	ScScript::Dispatcher::get(ScScript::Arguments&)
	ScScript::Dispatcher::getClass(int) const
	ScScript::Dispatcher::getClassCount() const
	ScScript::Dispatcher::getClassID(int) const
	ScScript::Dispatcher::getClassInfo(ScCore::String const&)
	ScScript::Dispatcher::getEnumerableProperties(ScCore::Variant const&, ScCore::SimpleArray&, int) const
	ScScript::Dispatcher::getEnumNames(ScCore::Variant const&, ScCore::TSimpleArray<ScCore::String>&) const
	ScScript::Dispatcher::getParent() const
	ScScript::Dispatcher::getProperties(int, int, ScCore::TSimpleArray<ScScript::PropInfo const>&) const
	ScScript::Dispatcher::getTable(int) const
	ScScript::Dispatcher::hasDotProperties(int) const
	ScScript::Dispatcher::hasOperators(int) const
	ScScript::Dispatcher::hasProperty(ScCore::Variant const&, ScCore::Variant const&, bool) const
	ScScript::Dispatcher::isClass(char const*) const
	ScScript::Dispatcher::isClass(int) const
	ScScript::Dispatcher::isClass(ScCore::String const&) const
	ScScript::Dispatcher::put(ScScript::Arguments&)
	ScScript::Dispatcher::registerProperties(int, ScScript::PropEntry const*)
	ScScript::Dispatcher::registerProperties(int, ScScript::PropEntry const*, char const*)
	ScScript::Dispatcher::registerProperties(int, ScScript::PropEntry const*, ScCore::String const&)
	ScScript::Dispatcher::subClass(ScScript::Dispatcher&)
	ScScript::Dispatcher::~Dispatcher()

	ScScript::EmptyNode::EmptyNode(ScScript::ScanInfo const&)

	ScScript::Engine::clearError()
	ScScript::Engine::clone(ScScript::Engine**) const
	ScScript::Engine::createEngine(ScScript::Engine::Type)
	ScScript::Engine::Engine()
	ScScript::Engine::findEngine(ScCore::String const&)
	ScScript::Engine::gcAll()
	ScScript::Engine::getAll(ScCore::TSimpleArray<ScScript::Engine>&)
	ScScript::Engine::getCallback() const
	ScScript::Engine::getCurrent()
	ScScript::Engine::getDictionary() const
	ScScript::Engine::getError() const
	ScScript::Engine::getErrorInfo() const
	ScScript::Engine::getID() const
	ScScript::Engine::getLocalizer() const
	ScScript::Engine::getName() const
	ScScript::Engine::getVersion()
	ScScript::Engine::invalidateClassAll(ScCore::String const&)
	ScScript::Engine::restoreError(ScCore::Error const&)
	ScScript::Engine::setCallback(ScScript::Callback*)
	ScScript::Engine::setDebugLevel(int)
	ScScript::Engine::setDictionary(ScCore::Dictionary*)
	ScScript::Engine::setError(int)
	ScScript::Engine::setError(int, ScCore::LiveObject const&, int, bool, int)
	ScScript::Engine::setError(int, ScCore::String const&, int, bool)
	ScScript::Engine::setError(ScCore::Error const&)
	ScScript::Engine::setError(ScScript::RuntimeError const&)
	ScScript::Engine::setLocalizer(ScCore::Localizer const*)
	ScScript::Engine::setName(ScCore::String const&)
	ScScript::Engine::setProfilingLevel(int)
	ScScript::Engine::~Engine()

	ScScript::ESContext::ESContext()
	ScScript::ESContext::get()
	ScScript::ESContext::~ESContext()

	ScScript::FileDisp::createFile(ScCore::Variant&, ScCore::String const&)
	ScScript::FileDisp::createFolder(ScCore::Variant&, ScCore::String const&)
	ScScript::FileDisp::FileDisp()
	ScScript::FileDisp::~FileDisp()

	ScScript::GlobalDialogs::call(ScCore::LiveObject&, int, ScCore::Array const&, ScCore::Variant&, ScCore::Error*)
	ScScript::GlobalDialogs::getPropertyTable()
	ScScript::GlobalDialogs::GlobalDialogs()

	ScScript::HiliteAPI::HiliteAPI(ScScript::Engine&)
	ScScript::HiliteAPI::next(ScScript::HiliteAPIData*, ScScript::HiliteRange&)
	ScScript::HiliteAPI::start(ScCore::String const&, int, int)
	ScScript::HiliteAPI::stop(ScScript::HiliteAPIData*)

	ScScript::InitTerm::atExit(void (*)())
	ScScript::InitTerm::exit()
	ScScript::InitTerm::init()
	ScScript::InitTerm::isInitialized()

	ScScript::LabelNode::dump(ScScript::Engine&, int)
	ScScript::LabelNode::LabelNode(ScScript::ScanInfo const&)
	ScScript::LabelNode::toLabelNode() const
	ScScript::LabelNode::toString() const
	ScScript::LabelNode::~LabelNode()

	ScScript::ListNode::dump(ScScript::Engine&, int)
	ScScript::ListNode::foldConstants()
	ScScript::ListNode::ListNode(ScScript::ScanInfo const&)
	ScScript::ListNode::toListNode() const
	ScScript::ListNode::toString() const
	ScScript::ListNode::~ListNode()

	ScScript::LiveObjectAPI::getGlobalObject() const
	ScScript::LiveObjectAPI::getXML(ScCore::Variant const&) const
	ScScript::LiveObjectAPI::LiveObjectAPI(ScScript::Engine&)
	ScScript::LiveObjectAPI::makeXMLObject(ScCore::XML const&, ScCore::Variant&) const
	ScScript::LiveObjectAPI::setGlobalObject(ScCore::LiveObject&) const

	ScScript::Node::dump(ScScript::Engine&, int)
	ScScript::Node::foldConstants()
	ScScript::Node::Node(ScScript::ScanInfo const&)
	ScScript::Node::toBinaryNode() const
	ScScript::Node::toLabelNode() const
	ScScript::Node::toListNode() const
	ScScript::Node::toScopeNode() const
	ScScript::Node::toString() const
	ScScript::Node::toTernaryNode() const
	ScScript::Node::toUnaryNode() const
	ScScript::Node::~Node()

	ScScript::ParserAPI::decompile(ScScript::ScopeNode const&) const
	ScScript::ParserAPI::enablePreProcessor(bool)
	ScScript::ParserAPI::getIncludePath() const
	ScScript::ParserAPI::parse(ScCore::String const&) const
	ScScript::ParserAPI::ParserAPI(ScScript::Engine&)
	ScScript::ParserAPI::setIncludePath(ScCore::String const&) const

	ScScript::Preprocessor::Data::Data()
	ScScript::Preprocessor::Data::~Data()
	ScScript::Preprocessor::directive(ScScript::Preprocessor::ProcData&)
	ScScript::Preprocessor::doProcess(ScScript::Preprocessor::ProcData&)
	ScScript::Preprocessor::getDirective(ScCore::String const&) const
	ScScript::Preprocessor::getIncludes() const
	ScScript::Preprocessor::Preprocessor()
	ScScript::Preprocessor::ProcData::ProcData(ScCore::String const&, ScCore::String const&, ScScript::Preprocessor::ProcData*)
	ScScript::Preprocessor::ProcData::skipWS()
	ScScript::Preprocessor::ProcData::transfer()
	ScScript::Preprocessor::process(ScCore::String const&, ScCore::String const&, ScCore::String&, ScCore::Error*)
	ScScript::Preprocessor::setIncludes(ScCore::String const&)
	ScScript::Preprocessor::~Preprocessor()

	ScScript::RuntimeError::operator=(ScScript::RuntimeError const&)
	ScScript::RuntimeError::RuntimeError()
	ScScript::RuntimeError::RuntimeError(ScScript::RuntimeError const&)
	ScScript::RuntimeError::set(ScCore::Error const&)
	ScScript::RuntimeError::~RuntimeError()

	ScScript::ScopeInfo::ScopeInfo()
	ScScript::ScopeInfo::~ScopeInfo()
	ScScript::ScopeNode::dump(ScScript::Engine&, int)
	ScScript::ScopeNode::ScopeNode(ScScript::ScanInfo const&)
	ScScript::ScopeNode::toScopeNode() const
	ScScript::ScopeNode::toString() const
	ScScript::ScopeNode::~ScopeNode()

	ScScript::Script::isValidLine(ScScript::Script const&, int)
	ScScript::Script::~Script()

	ScScript::ScriptContainer::add(ScScript::ScriptContainer const&, bool)
	ScScript::ScriptContainer::compile(ScCore::FileSpec const&, bool, bool (*)(ScCore::FileSpec const&))
	ScScript::ScriptContainer::compile(ScCore::String const&, ScCore::String const&)
	ScScript::ScriptContainer::erase()
	ScScript::ScriptContainer::errorAlert() const
	ScScript::ScriptContainer::errorAlert(ScCore::Error const&)
	ScScript::ScriptContainer::errorMessage() const
	ScScript::ScriptContainer::errorMessage(ScCore::Error const&)
	ScScript::ScriptContainer::execute(ScScript::Engine&, int)
	ScScript::ScriptContainer::getError() const
	ScScript::ScriptContainer::getScript(int) const
	ScScript::ScriptContainer::insert(ScScript::Script&, int)
	ScScript::ScriptContainer::isContinueOnError() const
	ScScript::ScriptContainer::length() const
	ScScript::ScriptContainer::load(ScScript::Engine&)
	ScScript::ScriptContainer::ScriptContainer()
	ScScript::ScriptContainer::ScriptContainer(bool)
	ScScript::ScriptContainer::~ScriptContainer()

	ScScript::TernaryNode::dump(ScScript::Engine&, int)
	ScScript::TernaryNode::foldConstants()
	ScScript::TernaryNode::TernaryNode(ScScript::ScanInfo const&, ScScript::Node*, ScScript::Node*, ScScript::Node*)
	ScScript::TernaryNode::toString() const
	ScScript::TernaryNode::toTernaryNode() const
	ScScript::TernaryNode::~TernaryNode()

	ScScript::UnaryNode::dump(ScScript::Engine&, int)
	ScScript::UnaryNode::foldConstants()
	ScScript::UnaryNode::toString() const
	ScScript::UnaryNode::toUnaryNode() const
	ScScript::UnaryNode::UnaryNode(ScScript::ScanInfo const&, ScScript::Node*)
	ScScript::UnaryNode::~UnaryNode()

	ScScript::ValidateData::createValidateVTable()
	ScScript::ValidateData::init()
	ScScript::ValidateData::test_1()
	ScScript::ValidateData::test_2()
	ScScript::ValidateData::test_3()
	ScScript::ValidateData::throwException()
	ScScript::ValidateData::~ValidateData()
```