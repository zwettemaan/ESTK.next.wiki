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
gives:
```
                 U _Gestalt
                 U _OBJC_CLASS_$_NSScreen
                 U _ScAtomicDec
                 U _ScAtomicInc
                 U __Unwind_Resume
                 U ScCore::BasicArray::BasicArray()
                 U ScCore::BasicArray::~BasicArray()
                 U ScCore::Dictionary::getClassXML(ScCore::String const&)
                 U ScCore::Dictionary::get(ScCore::String const&)
                 U ScCore::Dictionary::get()
                 U ScCore::Dictionary::toXML(ScCore::String const*)
                 U ScCore::Dictionary::getAll()
                 U ScCore::Dictionary::addTable(ScCore::LivePropertyInfo const&, char const*, char const*)
                 U ScCore::Dictionary::addTables(ScCore::LivePropertyInfos const*)
                 U ScCore::Dictionary::Dictionary(int)
                 U ScCore::Dictionary::Dictionary(int)
                 U ScCore::Dictionary::~Dictionary()
                 U ScCore::FileFilter::FileFilter(ScCore::String const&)
                 U ScCore::FileFilter::~FileFilter()
                 U ScCore::LiveObject::addFactory(ScCore::LiveObject&, int)
                 U ScCore::LiveObject::getFactory(ScCore::String const&, int)
                 U ScCore::LiveObject::initialize(ScCore::Array const&, ScCore::Error*)
                 U ScCore::LiveObject::invalidate()
                 U ScCore::LiveObject::revalidate()
                 U ScCore::LiveObject::createLocal(ScCore::LiveObject**, ScCore::String const&, int)
                 U ScCore::LiveObject::addComponent(ScCore::LiveComponent&)
                 U ScCore::LiveObject::removeFactory(ScCore::String const&)
                 U ScCore::LiveObject::createProperty(ScCore::String const&, int, unsigned int)
                 U ScCore::LiveObject::createIDForName(ScCore::String const&, int&, int)
                 U ScCore::LiveObject::defineIDForName(ScCore::String const&, int, int)
                 U ScCore::LiveObject::removeComponent(ScCore::LiveComponent&)
                 U ScCore::LiveObject::deleteDynamicProperties(bool)
                 U ScCore::LiveObject::put(int, ScCore::Variant const&, ScCore::Error*)
                 U ScCore::LiveObject::call(ScCore::String const&, ScCore::Array const&, ScCore::Variant&, ScCore::Error*)
                 U ScCore::LiveObject::call(ScCore::String const&, ScCore::Variant&, ScCore::Error*)
                 U ScCore::LiveObject::call(int, ScCore::Array const&, ScCore::Variant&, ScCore::Error*)
                 U ScCore::LiveObject::getAs(int)
                 U ScCore::LiveObject::reset()
                 U ScCore::LiveObject::create(ScCore::LiveObject**, ScCore::String const&, int)
                 U ScCore::LiveObject::notify(ScCore::Message&)
                 U ScCore::LiveObject::setData(ScCore::Root*)
                 U ScCore::LiveObject::deleteID(int)
                 U ScCore::LiveObject::LiveObject(char const*, bool)
                 U ScCore::LiveObject::LiveObject(char const*, bool)
                 U ScCore::LiveObject::~LiveObject()
                 U ScCore::getVersion()
                 U ScCore::Broadcaster::addListener(ScCore::Listener&, int)
                 U ScCore::Broadcaster::removeListener(ScCore::Listener&, int)
                 U ScCore::Broadcaster::Broadcaster()
                 U ScCore::Broadcaster::~Broadcaster()
                 U ScCore::FileWrapper::changePath(ScCore::String const&)
                 U ScCore::FileWrapper::createAlias(ScCore::String const&, bool)
                 U ScCore::FileWrapper::setEncoding(ScCore::String const&)
                 U ScCore::FileWrapper::getCurrentDir()
                 U ScCore::FileWrapper::getSpecialDir(int)
                 U ScCore::FileWrapper::setAttributes(int)
                 U ScCore::FileWrapper::open(ScCore::String const&, ScCore::String const*, ScCore::String const*)
                 U ScCore::FileWrapper::read(long long, ScCore::String&)
                 U ScCore::FileWrapper::seek(long long, int)
                 U ScCore::FileWrapper::close()
                 U ScCore::FileWrapper::setLF(int)
                 U ScCore::FileWrapper::write(ScCore::String const&, bool)
                 U ScCore::FileWrapper::readch()
                 U ScCore::FileWrapper::readln(ScCore::String&)
                 U ScCore::FileWrapper::remove()
                 U ScCore::FileWrapper::rename(ScCore::String const&)
                 U ScCore::FileWrapper::execute()
                 U ScCore::FileWrapper::makeDir()
                 U ScCore::FileWrapper::setSize(long long)
                 U ScCore::FileWrapper::getFiles(ScCore::TSimpleArray<ScCore::FileWrapper>&, ScCore::String const*)
                 U ScCore::FileWrapper::setError(ScCore::String const&)
                 U ScCore::FileWrapper::FileWrapper(ScCore::String const&, bool)
                 U ScCore::FileWrapper::FileWrapper(ScCore::FileSpec const&)
                 U ScCore::FileWrapper::~FileWrapper()
                 U ScCore::SimpleArray::setIncrement(int)
                 U ScCore::SimpleArray::merge(ScCore::SimpleArray const&, bool)
                 U ScCore::SimpleArray::append(long)
                 U ScCore::SimpleArray::insert(long, int)
                 U ScCore::SimpleArray::remove(long)
                 U ScCore::SimpleArray::unique()
                 U ScCore::SimpleArray::setSize(int)
                 U ScCore::SimpleArray::removeAt(int)
                 U ScCore::SimpleArray::SimpleArray(ScCore::SimpleArray const&)
                 U ScCore::SimpleArray::SimpleArray()
                 U ScCore::SimpleArray::SimpleArray()
                 U ScCore::SimpleArray::~SimpleArray()
                 U ScCore::SimpleArray::~SimpleArray()
                 U ScCore::SimpleArray::operator=(ScCore::SimpleArray const&)
                 U ScCore::SimpleArray::operator+=(ScCore::SimpleArray const&)
                 U ScCore::SparseArray::set(long, long)
                 U ScCore::SparseArray::erase()
                 U ScCore::SparseArray::remove(long)
                 U ScCore::SparseArray::forEach(bool (*)(long, long*, long), long)
                 U ScCore::SparseArray::SparseArray()
                 U ScCore::SparseArray::SparseArray()
                 U ScCore::SparseArray::~SparseArray()
                 U ScCore::SparseArray::~SparseArray()
                 U ScCore::SparseArray::operator=(ScCore::SparseArray const&)
                 U ScCore::Refcountable::~Refcountable()
                 U ScCore::UnicodeUtils::wcsnicmpmb(unsigned short const*, char const*, int)
                 U ScCore::UnicodeUtils::isSymbolChar(unsigned short)
                 U ScCore::UnicodeUtils::isSymbolStart(unsigned short)
                 U ScCore::UnicodeUtils::isCf(unsigned short)
                 U ScCore::UnicodeUtils::isWS(unsigned short)
                 U ScCore::UnicodeUtils::watol(unsigned short const*)
                 U ScCore::LiveComponent::putByIndex(ScCore::LiveObject&, unsigned int, ScCore::Variant const&, ScCore::Error*)
                 U ScCore::LiveComponent::deleteByIndex(ScCore::LiveObject&, unsigned int)
                 U ScCore::LiveComponent::put(ScCore::LiveObject&, int, ScCore::Variant const&, ScCore::Error*)
                 U ScCore::LiveComponent::reset()
                 U ScCore::LiveComponent::putLength(ScCore::LiveObject&, unsigned int)
                 U ScCore::LiveComponent::LiveComponent()
                 U ScCore::LiveComponent::~LiveComponent()
                 U ScCore::LiveCollection::getAs(int)
                 U ScCore::LiveCollection::putLength(unsigned int)
                 U ScCore::LiveCollection::LiveCollection(char const*, int, bool)
                 U ScCore::LiveCollection::~LiveCollection()
                 U ScCore::LivePropertyManager::LivePropertyManager(ScCore::LivePropertyInfo const*)
                 U ScCore::LivePropertyManager::~LivePropertyManager()
                 U ScCore::XML::insertChild(ScCore::XML const&, int, bool)
                 U ScCore::XML::setNamespace(ScCore::XML const*)
                 U ScCore::XML::asElementNode()
                 U ScCore::XML::checkSymbolSyntax(ScCore::String const&)
                 U ScCore::XML::setCurrentNamespace_r(ScCore::XML const*)
                 U ScCore::XML::setDefaultNamespaceURI(ScCore::String const&)
                 U ScCore::XML::add(ScCore::String const&)
                 U ScCore::XML::add(ScCore::String const&, ScCore::XML const&, bool)
                 U ScCore::XML::add(ScCore::String const&, ScCore::String const&)
                 U ScCore::XML::put(ScCore::String const&, ScCore::XML const&, bool)
                 U ScCore::XML::put(ScCore::String const&, ScCore::String const&)
                 U ScCore::XML::parse(ScCore::String const&, int&, ScCore::Error&, bool, bool, bool)
                 U ScCore::XML::insert(ScCore::XML const&, int, bool)
                 U ScCore::XML::remove(ScCore::String const&)
                 U ScCore::XML::remove(ScCore::XML&)
                 U ScCore::XML::remove(int, int)
                 U ScCore::XML::setName(ScCore::String const&)
                 U ScCore::XML::removeNS(ScCore::XML const&, bool)
                 U ScCore::XML::setValue(ScCore::String const&)
                 U ScCore::XML::normalize()
                 U ScCore::XML::XML(ScCore::String const&)
                 U ScCore::XML::XML(int)
                 U ScCore::XML::XML(int, ScCore::String const&)
                 U ScCore::File::setEncoding(ScCore::String const&)
                 U ScCore::File::open(ScCore::String const&, unsigned int, unsigned int)
                 U ScCore::File::read(long long, ScCore::String&)
                 U ScCore::File::seek(long long, int)
                 U ScCore::File::close()
                 U ScCore::File::write(ScCore::String const&, bool)
                 U ScCore::File::File(ScCore::FileSpec const&)
                 U ScCore::File::~File()
                 U ScCore::Heap::getCacheSize()
                 U ScCore::Heap::setCacheSize(int)
                 U ScCore::Heap::operator delete[](void*)
                 U ScCore::Heap::operator delete(void*)
                 U ScCore::Heap::operator new(unsigned long)
                 U ScCore::Lock::acquire()
                 U ScCore::Lock::release()
                 U ScCore::Lock::~Lock()
                 U ScCore::Rect::Rect(double, double, double, double)
                 U ScCore::Root::~Root()
                 U ScCore::Time::getUTCTime()
                 U ScCore::Time::getHiResTimer()
                 U ScCore::Time::getTimeZoneOffset()
                 U ScCore::Time::isDST(double)
                 U ScCore::Time::getTicks()
                 U ScCore::Array::setLength(unsigned int)
                 U ScCore::Array::Array(ScCore::Array const&)
                 U ScCore::Array::Array(unsigned int)
                 U ScCore::Array::Array()
                 U ScCore::Array::~Array()
                 U ScCore::Array::operator=(ScCore::Array const&)
                 U ScCore::Array::operator[](unsigned int)
                 U ScCore::Error::setMoreInfo(ScCore::String const&, int, int, int, unsigned short)
                 U ScCore::Error::isErrorClass(ScCore::String const&)
                 U ScCore::Error::getErrorDefinition(int, ScCore::String&, ScCore::String&)
                 U ScCore::Error::push(ScCore::Error const&)
                 U ScCore::Error::push(int, ScCore::Cloneable const*)
                 U ScCore::Error::push(int, ScCore::String const&, ScCore::Cloneable const*, bool)
                 U ScCore::Error::erase()
                 U ScCore::Error::Error(ScCore::Error const&)
                 U ScCore::Error::Error(int, ScCore::String const&, bool)
                 U ScCore::Error::Error()
                 U ScCore::Error::~Error()
                 U ScCore::Error::operator=(ScCore::Error const&)
                 U ScCore::Folder::create()
                 U ScCore::Folder::iterate(ScCore::FileFilter&, int)
                 U ScCore::Folder::Folder(ScCore::FileSpec const&)
                 U ScCore::Folder::~Folder()
                 U ScCore::RegExp::RegExp(ScCore::String const&, int)
                 U ScCore::RegExp::~RegExp()
                 U ScCore::String::replaceAll(char const*, ScCore::String const&, int)
                 U ScCore::String::replaceAll(char const*, char const*, int)
                 U ScCore::String::replaceAll(unsigned short, unsigned short, int)
                 U ScCore::String::emptyString()
                 U ScCore::String::set(int, unsigned short)
                 U ScCore::String::clear()
                 U ScCore::String::erase(int, int)
                 U ScCore::String::erase()
                 U ScCore::String::parse(ScCore::String&)
                 U ScCore::String::print(char const*, ...)
                 U ScCore::String::setup(unsigned short, int)
                 U ScCore::String::split(char const*)
                 U ScCore::String::split(char)
                 U ScCore::String::strip()
                 U ScCore::String::append(unsigned short const*, int)
                 U ScCore::String::decode(char const*, int, ScCore::Encoder const*)
                 U ScCore::String::insert(char const*, int)
                 U ScCore::String::insert(ScCore::String const&, int)
                 U ScCore::String::insert(unsigned short, int)
                 U ScCore::String::replace(ScCore::String const&, ScCore::String const&, int)
                 U ScCore::String::replace(unsigned short, unsigned short, int)
                 U ScCore::String::toLower()
                 U ScCore::String::toUpper()
                 U ScCore::String::localize(ScCore::Array const*)
                 U ScCore::String::convertLF(ScCore::String::CRLFEncoding)
                 U ScCore::String::decodeURI()
                 U ScCore::String::encodeURI(char const*)
                 U ScCore::String::String(char const*)
                 U ScCore::String::String(char const*, ScCore::Encoder const*)
                 U ScCore::String::String(unsigned short const*, int)
                 U ScCore::String::String(ScCore::String const&)
                 U ScCore::String::String()
                 U ScCore::String::~String()
                 U ScCore::String::operator=(char const*)
                 U ScCore::String::operator=(unsigned short const*)
                 U ScCore::String::operator=(ScCore::String const&)
                 U ScCore::String::operator=(char)
                 U ScCore::String::operator=(unsigned short)
                 U ScCore::String::operator+=(char const*)
                 U ScCore::String::operator+=(ScCore::String const&)
                 U ScCore::String::operator+=(char)
                 U ScCore::String::operator+=(unsigned short)
                 U ScCore::Thread::getCurrentID()
                 U ScCore::Thread::getHiResTimer()
                 U ScCore::Thread::sleep(unsigned int)
                 U ScCore::Context::get()
                 U ScCore::Dialogs::colorPicker(int)
                 U ScCore::Dialogs::alert(ScCore::String const&)
                 U ScCore::Dialogs::alert(ScCore::String const&, ScCore::String const&)
                 U ScCore::Dialogs::alert(ScCore::String const&, ScCore::String const&, bool)
                 U ScCore::Dialogs::prompt(ScCore::String const&, ScCore::String const&, ScCore::String const&, ScCore::Variant&)
                 U ScCore::Dialogs::confirm(ScCore::String const&, ScCore::String const&, bool)
                 U ScCore::Dialogs::confirm(ScCore::String const&, bool)
                 U ScCore::Encoder::getDefault()
                 U ScCore::Encoder::setDefault(ScCore::Encoder const&)
                 U ScCore::Encoder::get(unsigned short const*)
                 U ScCore::Encoder::getUtf8()
                 U ScCore::Encoder::getAscii()
                 U ScCore::Encoder::getSystem()
                 U ScCore::Globals::get()
                 U ScCore::Variant::scanDouble(ScCore::String const&, int, ScCore::String*)
                 U ScCore::Variant::setInteger(int)
                 U ScCore::Variant::setInteger(unsigned int)
                 U ScCore::Variant::scanInteger(ScCore::String const&, int, int, ScCore::String*)
                 U ScCore::Variant::setFileSpec(ScCore::FileSpec const&)
                 U ScCore::Variant::setJSObject(ScScript::Object*)
                 U ScCore::Variant::setJSObject(ScScript::Object&)
                 U ScCore::Variant::setLiveObject(ScCore::LiveObject*, int)
                 U ScCore::Variant::setLiveObject(ScCore::LiveObject&, int)
                 U ScCore::Variant::setObjectData(ScCore::Root*)
                 U ScCore::Variant::setNegInfinity()
                 U ScCore::Variant::setPosInfinity()
                 U ScCore::Variant::setNaN()
                 U ScCore::Variant::convert(ScCore::VariantType)
                 U ScCore::Variant::doErase()
                 U ScCore::Variant::setBool(bool)
                 U ScCore::Variant::setNull()
                 U ScCore::Variant::setRect(ScCore::Rect const&)
                 U ScCore::Variant::setArray(ScCore::Array const&)
                 U ScCore::Variant::setDouble(double)
                 U ScCore::Variant::setMinus0()
                 U ScCore::Variant::setObject(int, ScCore::String const&, ScCore::Root*)
                 U ScCore::Variant::setRegExp(ScCore::RegExp const&)
                 U ScCore::Variant::setString(char const*)
                 U ScCore::Variant::setString(unsigned short const*)
                 U ScCore::Variant::setString(ScCore::String const&)
                 U ScCore::Variant::Variant(char const*)
                 U ScCore::Variant::Variant(ScCore::String const&)
                 U ScCore::Variant::Variant(ScCore::Variant const&)
                 U ScCore::Variant::Variant(bool)
                 U ScCore::Variant::Variant(double)
                 U ScCore::Variant::Variant(int, ScCore::String const&, ScCore::Root*)
                 U ScCore::Variant::Variant(ScCore::String const&)
                 U ScCore::Variant::Variant(ScCore::Variant const&)
                 U ScCore::Variant::Variant(double)
                 U ScCore::Variant::Variant(int)
                 U ScCore::Variant::Variant(int, ScCore::String const&, ScCore::Root*)
                 U ScCore::Variant::~Variant()
                 U ScCore::Variant::~Variant()
                 U ScCore::Variant::operator=(ScCore::Variant const&)
                 U ScCore::FileSpec::changePath(ScCore::String const&)
                 U ScCore::FileSpec::chooseFile(ScCore::String const&, bool, ScCore::String const*, ScCore::FileFilter*, ScCore::Array*)
                 U ScCore::FileSpec::chooseFolder(ScCore::String const&)
                 U ScCore::FileSpec::chooseSaveFile(ScCore::String const&, ScCore::String const*, ScCore::FileFilter*)
                 U ScCore::FileSpec::setPath(ScCore::String const&, bool)
                 U ScCore::FileSpec::initData()
                 U ScCore::FileSpec::FileSpec(ScCore::String const&, bool)
                 U ScCore::FileSpec::FileSpec(ScCore::FileSpec const&)
                 U ScCore::FileSpec::~FileSpec()
                 U ScCore::FileSpec::operator=(ScCore::FileSpec const&)
                 U ScCore::InitTerm::isUIEnabled()
                 U ScCore::InitTerm::isInitialized()
                 U ScCore::Listener::~Listener()
                 U ScCore::LiveBase::invalidate()
                 U ScCore::LiveBase::revalidate()
                 U ScCore::LiveBase::getAs(int)
                 U ScCore::TypeInfo::convertDataTypeToString(ScCore::VariantType)
                 U ScCore::TypeInfo::parse(ScCore::String const&, int, ScCore::String*, ScCore::String*, ScCore::String*, ScCore::TypeInfo**)
                 U ScCore::Allocator::get()
                 U ScCore::Callbacks::set(ScCore::Callbacks*)
                 U ScCore::Callbacks::Callbacks()
                 U ScCore::Callbacks::~Callbacks()
                 U ScCore::FileUtils::getCurrentDir(ScCore::FileSpec&)
                 U ScCore::FileUtils::getFileSystem()
                 U ScCore::FileUtils::getSpecialDir(int, ScCore::FileSpec&)
                 U ScCore::FileUtils::setCurrentDir(ScCore::FileSpec const&)
                 U ScCore::FileUtils::getPathSeparator()
                 U ScCore::HashTable::set(ScCore::String const&, long, bool)
                 U ScCore::HashTable::erase()
                 U ScCore::HashTable::forEach(bool (*)(ScCore::String const&, long*, long), long)
                 U ScCore::HashTable::HashTable()
                 U ScCore::HashTable::HashTable(ScCore::HashTable const&)
                 U ScCore::HashTable::HashTable()
                 U ScCore::HashTable::~HashTable()
                 U ScCore::HashTable::~HashTable()
                 U ScCore::Localizer::getZString(ScCore::String&)
                 U ScCore::Localizer::caseConvert(ScCore::String const&, bool)
                 U ScCore::Localizer::get()
                 U ScCore::Localizer::set(ScCore::Localizer const*)
                 U ScCore::Localizer::compare(ScCore::String const&, ScCore::String const&)
                 U ScCore::Localizer::localize(ScCore::String const&, ScCore::Array const*)
                 U ScCore::Localizer::getLocale()
00000000000253e0 T ScScript::BinaryNode::foldConstants()
0000000000026970 T ScScript::BinaryNode::dump(ScScript::Engine&, int)
0000000000024a50 T ScScript::BinaryNode::BinaryNode(ScScript::ScanInfo const&, ScScript::Node*, ScScript::Node*)
0000000000024a10 T ScScript::BinaryNode::BinaryNode(ScScript::ScanInfo const&, ScScript::Node*, ScScript::Node*)
0000000000024b20 T ScScript::BinaryNode::~BinaryNode()
0000000000024b10 T ScScript::BinaryNode::~BinaryNode()
0000000000024a90 T ScScript::BinaryNode::~BinaryNode()
000000000004ab30 T ScScript::Dispatcher::getClassInfo(ScCore::String const&)
0000000000049660 T ScScript::Dispatcher::registerProperties(int, ScScript::PropEntry const*)
0000000000049900 T ScScript::Dispatcher::registerProperties(int, ScScript::PropEntry const*, char const*)
00000000000496e0 T ScScript::Dispatcher::registerProperties(int, ScScript::PropEntry const*, ScCore::String const&)
000000000004a830 T ScScript::Dispatcher::get(ScScript::Arguments&)
000000000004a850 T ScScript::Dispatcher::put(ScScript::Arguments&)
000000000004a870 T ScScript::Dispatcher::call(ScScript::Arguments&, void (*)(ScScript::Arguments&))
000000000004a880 T ScScript::Dispatcher::call(ScScript::Arguments&, char const*)
0000000000049410 T ScScript::Dispatcher::addClass(char const*)
0000000000049460 T ScScript::Dispatcher::addClass(ScCore::String const&)
0000000000049640 T ScScript::Dispatcher::subClass(ScScript::Dispatcher&)
0000000000049270 T ScScript::Dispatcher::Dispatcher(char const*)
00000000000490f0 T ScScript::Dispatcher::Dispatcher(char const*)
00000000000493d0 T ScScript::Dispatcher::~Dispatcher()
00000000000493c0 T ScScript::Dispatcher::~Dispatcher()
0000000000049280 T ScScript::Dispatcher::~Dispatcher()
0000000000025f00 T ScScript::TernaryNode::foldConstants()
0000000000026980 T ScScript::TernaryNode::dump(ScScript::Engine&, int)
0000000000024b90 T ScScript::TernaryNode::TernaryNode(ScScript::ScanInfo const&, ScScript::Node*, ScScript::Node*, ScScript::Node*)
0000000000024b50 T ScScript::TernaryNode::TernaryNode(ScScript::ScanInfo const&, ScScript::Node*, ScScript::Node*, ScScript::Node*)
0000000000024c70 T ScScript::TernaryNode::~TernaryNode()
0000000000024c60 T ScScript::TernaryNode::~TernaryNode()
0000000000024bd0 T ScScript::TernaryNode::~TernaryNode()
0000000000064f50 T ScScript::Preprocessor::setIncludes(ScCore::String const&)
0000000000063d90 T ScScript::Preprocessor::Data::Data()
0000000000063d40 T ScScript::Preprocessor::Data::Data()
0000000000063e50 T ScScript::Preprocessor::Data::~Data()
0000000000063de0 T ScScript::Preprocessor::Data::~Data()
0000000000064240 T ScScript::Preprocessor::process(ScCore::String const&, ScCore::String const&, ScCore::String&, ScCore::Error*)
0000000000064000 T ScScript::Preprocessor::ProcData::skipWS()
0000000000064040 T ScScript::Preprocessor::ProcData::transfer()
0000000000063ff0 T ScScript::Preprocessor::ProcData::ProcData(ScCore::String const&, ScCore::String const&, ScScript::Preprocessor::ProcData*)
0000000000063e60 T ScScript::Preprocessor::ProcData::ProcData(ScCore::String const&, ScCore::String const&, ScScript::Preprocessor::ProcData*)
0000000000064640 T ScScript::Preprocessor::directive(ScScript::Preprocessor::ProcData&)
00000000000643b0 T ScScript::Preprocessor::doProcess(ScScript::Preprocessor::ProcData&)
0000000000064130 T ScScript::Preprocessor::Preprocessor()
00000000000640a0 T ScScript::Preprocessor::Preprocessor()
00000000000641e0 T ScScript::Preprocessor::~Preprocessor()
0000000000064190 T ScScript::Preprocessor::~Preprocessor()
0000000000064140 T ScScript::Preprocessor::~Preprocessor()
000000000004b020 T ScScript::RuntimeError::set(ScCore::Error const&)
000000000004b010 T ScScript::RuntimeError::RuntimeError(ScScript::RuntimeError const&)
000000000004ad00 T ScScript::RuntimeError::RuntimeError()
000000000004af80 T ScScript::RuntimeError::RuntimeError(ScScript::RuntimeError const&)
000000000004ae80 T ScScript::RuntimeError::RuntimeError()
000000000004af30 T ScScript::RuntimeError::~RuntimeError()
000000000004ad70 T ScScript::RuntimeError::~RuntimeError()
000000000004aef0 T ScScript::RuntimeError::~RuntimeError()
000000000004ae20 T ScScript::RuntimeError::operator=(ScScript::RuntimeError const&)
000000000006f3b0 T ScScript::ValidateData::throwException()
000000000006f360 T ScScript::ValidateData::createValidateVTable()
000000000006f270 T ScScript::ValidateData::init()
000000000006f420 T ScScript::ValidateData::test_1()
000000000006f430 T ScScript::ValidateData::test_2()
000000000006f440 T ScScript::ValidateData::test_3()
000000000006f410 T ScScript::ValidateData::~ValidateData()
000000000006f400 T ScScript::ValidateData::~ValidateData()
000000000006f3f0 T ScScript::ValidateData::~ValidateData()
0000000000041940 T ScScript::GlobalDialogs::getPropertyTable()
0000000000041950 T ScScript::GlobalDialogs::call(ScCore::LiveObject&, int, ScCore::Array const&, ScCore::Variant&, ScCore::Error*)
00000000000418f0 T ScScript::GlobalDialogs::GlobalDialogs()
00000000000418a0 T ScScript::GlobalDialogs::GlobalDialogs()
0000000000041830 T ScScript::LiveObjectAPI::LiveObjectAPI(ScScript::Engine&)
0000000000041810 T ScScript::LiveObjectAPI::LiveObjectAPI(ScScript::Engine&)
000000000003b700 T ScScript::BreakpointInfo::BreakpointInfo(ScScript::BreakpointInfo const&)
000000000003b650 T ScScript::BreakpointInfo::BreakpointInfo()
000000000003b6a0 T ScScript::BreakpointInfo::BreakpointInfo(ScScript::BreakpointInfo const&)
000000000003b600 T ScScript::BreakpointInfo::BreakpointInfo()
000000000003b810 T ScScript::BreakpointInfo::~BreakpointInfo()
000000000003b7e0 T ScScript::BreakpointInfo::~BreakpointInfo()
000000000003b7b0 T ScScript::BreakpointInfo::~BreakpointInfo()
000000000003b760 T ScScript::BreakpointInfo::operator=(ScScript::BreakpointInfo const&)
000000000005ef60 T ScScript::ScriptContainer::errorAlert(ScCore::Error const&)
000000000005e8d0 T ScScript::ScriptContainer::errorMessage(ScCore::Error const&)
000000000005fca0 T ScScript::ScriptContainer::add(ScScript::ScriptContainer const&, bool)
000000000005fa30 T ScScript::ScriptContainer::load(ScScript::Engine&)
000000000005e7a0 T ScScript::ScriptContainer::erase()
000000000005fc40 T ScScript::ScriptContainer::insert(ScScript::Script&, int)
000000000005f9a0 T ScScript::ScriptContainer::compile(ScCore::String const&, ScCore::String const&)
000000000005f380 T ScScript::ScriptContainer::compile(ScCore::FileSpec const&, bool, bool (*)(ScCore::FileSpec const&))
000000000005fb20 T ScScript::ScriptContainer::execute(ScScript::Engine&, int)
000000000005e6a0 T ScScript::ScriptContainer::ScriptContainer(bool)
000000000005e620 T ScScript::ScriptContainer::ScriptContainer()
000000000005e630 T ScScript::ScriptContainer::ScriptContainer(bool)
000000000005e570 T ScScript::ScriptContainer::ScriptContainer()
000000000005e840 T ScScript::ScriptContainer::~ScriptContainer()
000000000005e830 T ScScript::ScriptContainer::~ScriptContainer()
000000000005e6b0 T ScScript::ScriptContainer::~ScriptContainer()
00000000000247b0 T ScScript::Node::foldConstants()
0000000000026950 T ScScript::Node::dump(ScScript::Engine&, int)
00000000000246a0 T ScScript::Node::Node(ScScript::ScanInfo const&)
0000000000024560 T ScScript::Node::Node(ScScript::ScanInfo const&)
0000000000024750 T ScScript::Node::~Node()
0000000000024700 T ScScript::Node::~Node()
00000000000246b0 T ScScript::Node::~Node()
000000000004b7c0 T ScScript::Engine::clearError()
000000000004b110 T ScScript::Engine::findEngine(ScCore::String const&)
000000000004b0c0 T ScScript::Engine::getCurrent()
000000000004b0b0 T ScScript::Engine::getVersion()
000000000004b700 T ScScript::Engine::setCallback(ScScript::Callback*)
000000000004b0d0 T ScScript::Engine::createEngine(ScScript::Engine::Type)
000000000004ba50 T ScScript::Engine::restoreError(ScCore::Error const&)
000000000004b6c0 T ScScript::Engine::setLocalizer(ScCore::Localizer const*)
000000000004b650 T ScScript::Engine::setDebugLevel(int)
000000000004b6e0 T ScScript::Engine::setDictionary(ScCore::Dictionary*)
000000000004b680 T ScScript::Engine::setProfilingLevel(int)
000000000004b2c0 T ScScript::Engine::invalidateClassAll(ScCore::String const&)
000000000004b1f0 T ScScript::Engine::gcAll()
000000000004b1d0 T ScScript::Engine::getAll(ScCore::TSimpleArray<ScScript::Engine>&)
000000000004b610 T ScScript::Engine::setName(ScCore::String const&)
000000000004b7d0 T ScScript::Engine::setError(ScCore::Error const&)
000000000004bce0 T ScScript::Engine::setError(ScScript::RuntimeError const&)
000000000004ba60 T ScScript::Engine::setError(int)
000000000004bad0 T ScScript::Engine::setError(int, ScCore::LiveObject const&, int, bool, int)
000000000004bb80 T ScScript::Engine::setError(int, ScCore::String const&, int, bool)
000000000004b350 T ScScript::Engine::Engine()
000000000004b500 T ScScript::Engine::~Engine()
000000000004b4f0 T ScScript::Engine::~Engine()
000000000004b440 T ScScript::Engine::~Engine()
0000000000039790 T ScScript::Script::isValidLine(ScScript::Script const&, int)
000000000004abd0 T ScScript::Script::~Script()
000000000004abc0 T ScScript::Script::~Script()
000000000004abb0 T ScScript::Script::~Script()
0000000000042390 T ScScript::Callback::engineNotify(ScScript::Engine&, int, long)
0000000000042330 T ScScript::Callback::runtimeError(ScScript::Engine&)
0000000000042340 T ScScript::Callback::enterDebugMode(ScScript::Engine&)
0000000000042370 T ScScript::Callback::getClassObject(ScScript::Engine&, ScCore::String const&, unsigned int&)
0000000000042350 T ScScript::Callback::leaveDebugMode(ScScript::Engine&, bool)
0000000000042360 T ScScript::Callback::undefinedError(ScScript::Engine&, ScCore::Variant const&, ScCore::Variant const&, ScCore::Variant&)
0000000000042380 T ScScript::Callback::isValidClassName(ScScript::Engine&, ScCore::String const&)
0000000000042320 T ScScript::Callback::garbageCollecting(ScScript::Engine&)
0000000000042310 T ScScript::Callback::running(ScScript::Engine&)
0000000000045260 T ScScript::DataPool::add(char const*)
00000000000453c0 T ScScript::DataPool::add(unsigned short const*)
0000000000045710 T ScScript::DataPool::add(ScCore::Variant const&)
00000000000454f0 T ScScript::DataPool::add(double)
00000000000455a0 T ScScript::DataPool::add(unsigned int)
0000000000045050 T ScScript::DataPool::get()
00000000000449c0 T ScScript::DataPool::DataPool()
0000000000045060 T ScScript::DataPool::DataPool()
00000000000449d0 T ScScript::DataPool::~DataPool()
0000000000045200 T ScScript::DataPool::~DataPool()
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
0000000000001420 T ScScript::FileDisp::createFile(ScCore::Variant&, ScCore::String const&)
0000000000001370 T ScScript::FileDisp::createFolder(ScCore::Variant&, ScCore::String const&)
0000000000001310 T ScScript::FileDisp::FileDisp()
0000000000001250 T ScScript::FileDisp::FileDisp()
0000000000001340 T ScScript::FileDisp::~FileDisp()
0000000000001330 T ScScript::FileDisp::~FileDisp()
0000000000001320 T ScScript::FileDisp::~FileDisp()
000000000004cba0 T ScScript::InitTerm::isInitialized()
000000000004caa0 T ScScript::InitTerm::exit()
000000000004c990 T ScScript::InitTerm::init()
000000000004cbc0 T ScScript::InitTerm::atExit(void (*)())
0000000000025f60 T ScScript::ListNode::foldConstants()
0000000000026990 T ScScript::ListNode::dump(ScScript::Engine&, int)
0000000000024d70 T ScScript::ListNode::ListNode(ScScript::ScanInfo const&)
0000000000024ca0 T ScScript::ListNode::ListNode(ScScript::ScanInfo const&)
0000000000024e80 T ScScript::ListNode::~ListNode()
0000000000024e70 T ScScript::ListNode::~ListNode()
0000000000024d80 T ScScript::ListNode::~ListNode()
000000000004c040 T ScScript::ESContext::get()
000000000004bf80 T ScScript::ESContext::ESContext()
000000000004bec0 T ScScript::ESContext::ESContext()
000000000004c010 T ScScript::ESContext::~ESContext()
000000000004c000 T ScScript::ESContext::~ESContext()
000000000004bf90 T ScScript::ESContext::~ESContext()
00000000000248c0 T ScScript::EmptyNode::EmptyNode(ScScript::ScanInfo const&)
0000000000024880 T ScScript::EmptyNode::EmptyNode(ScScript::ScanInfo const&)
0000000000041600 T ScScript::HiliteAPI::next(ScScript::HiliteAPIData*, ScScript::HiliteRange&)
00000000000415c0 T ScScript::HiliteAPI::stop(ScScript::HiliteAPIData*)
00000000000414d0 T ScScript::HiliteAPI::start(ScCore::String const&, int, int)
00000000000414b0 T ScScript::HiliteAPI::HiliteAPI(ScScript::Engine&)
0000000000041490 T ScScript::HiliteAPI::HiliteAPI(ScScript::Engine&)
00000000000269a0 T ScScript::LabelNode::dump(ScScript::Engine&, int)
0000000000024f40 T ScScript::LabelNode::LabelNode(ScScript::ScanInfo const&)
0000000000024eb0 T ScScript::LabelNode::LabelNode(ScScript::ScanInfo const&)
0000000000024fd0 T ScScript::LabelNode::~LabelNode()
0000000000024fc0 T ScScript::LabelNode::~LabelNode()
0000000000024f50 T ScScript::LabelNode::~LabelNode()
0000000000041c80 T ScScript::ParserAPI::enablePreProcessor(bool)
0000000000041c60 T ScScript::ParserAPI::ParserAPI(ScScript::Engine&)
0000000000041c40 T ScScript::ParserAPI::ParserAPI(ScScript::Engine&)
000000000005e300 T ScScript::ScopeInfo::ScopeInfo()
000000000005e260 T ScScript::ScopeInfo::ScopeInfo()
000000000005e420 T ScScript::ScopeInfo::~ScopeInfo()
000000000005e3e0 T ScScript::ScopeInfo::~ScopeInfo()
000000000005e3a0 T ScScript::ScopeInfo::~ScopeInfo()
00000000000269b0 T ScScript::ScopeNode::dump(ScScript::Engine&, int)
00000000000250d0 T ScScript::ScopeNode::ScopeNode(ScScript::ScanInfo const&)
0000000000025000 T ScScript::ScopeNode::ScopeNode(ScScript::ScanInfo const&)
0000000000025170 T ScScript::ScopeNode::~ScopeNode()
0000000000025160 T ScScript::ScopeNode::~ScopeNode()
00000000000250e0 T ScScript::ScopeNode::~ScopeNode()
00000000000251a0 T ScScript::UnaryNode::foldConstants()
0000000000026960 T ScScript::UnaryNode::dump(ScScript::Engine&, int)
0000000000024930 T ScScript::UnaryNode::UnaryNode(ScScript::ScanInfo const&, ScScript::Node*)
0000000000024900 T ScScript::UnaryNode::UnaryNode(ScScript::ScanInfo const&, ScScript::Node*)
00000000000249e0 T ScScript::UnaryNode::~UnaryNode()
00000000000249d0 T ScScript::UnaryNode::~UnaryNode()
0000000000024960 T ScScript::UnaryNode::~UnaryNode()
                 U ScCore::BasicArray::operator[](unsigned int) const
                 U ScCore::Dictionary::getDateTimeStampAsISO() const
                 U ScCore::Dictionary::isDefault() const
                 U ScCore::FileFilter::fileAction(ScCore::FileSpec const&) const
                 U ScCore::FileFilter::folderAction(ScCore::FileSpec const&) const
                 U ScCore::FileFilter::test(ScCore::FileSpec const&) const
                 U ScCore::LiveObject::getClassInfo(int) const
                 U ScCore::LiveObject::getClassName() const
                 U ScCore::LiveObject::getIDForName(ScCore::String const&, int&, ScCore::InfoType&, int) const
                 U ScCore::LiveObject::getNameForID(int, ScCore::String&, int) const
                 U ScCore::LiveObject::hasOperators() const
                 U ScCore::LiveObject::setAutostore(ScCore::LiveObject*, int) const
                 U ScCore::LiveObject::get(int, ScCore::Variant&, ScCore::Error*) const
                 U ScCore::LiveObject::apply(ScCore::LiveObject&, int, ScCore::Array const&, ScCore::Variant&, ScCore::Error*) const
                 U ScCore::LiveObject::clone(ScCore::LiveObject**, bool) const
                 U ScCore::LiveObject::getAs(int) const
                 U ScCore::LiveObject::getData() const
                 U ScCore::LiveObject::getType(int) const
                 U ScCore::LiveObject::valueOf(ScCore::Variant&) const
                 U ScCore::LiveObject::enumerate(ScCore::SimpleArray&, int) const
                 U ScCore::LiveObject::operator==(ScCore::LiveObject const&) const
                 U ScCore::Broadcaster::broadcast(int) const
                 U ScCore::FileWrapper::getCreator() const
                 U ScCore::FileWrapper::getEncoding() const
                 U ScCore::FileWrapper::getFileSpec() const
                 U ScCore::FileWrapper::getAttributes(int*, int*) const
                 U ScCore::FileWrapper::getAbsoluteURI(bool) const
                 U ScCore::FileWrapper::getDisplayName() const
                 U ScCore::FileWrapper::getRelativeURI(ScCore::FileWrapper const&) const
                 U ScCore::FileWrapper::getRelativeURI() const
                 U ScCore::FileWrapper::eof() const
                 U ScCore::FileWrapper::copy(ScCore::String const&) const
                 U ScCore::FileWrapper::tell() const
                 U ScCore::FileWrapper::getLF() const
                 U ScCore::FileWrapper::getPath() const
                 U ScCore::FileWrapper::getSize() const
                 U ScCore::FileWrapper::getType() const
                 U ScCore::FileWrapper::getError() const
                 U ScCore::ServiceInfo::getTypeInfo2() const
                 U ScCore::ServiceInfo::getSampleCode(ScCore::String&) const
                 U ScCore::ServiceInfo::getSampleCode(ScCore::FileSpec&) const
                 U ScCore::ServiceInfo::getDescription(bool, ScCore::String&) const
                 U ScCore::SimpleArray::indexOf(long) const
                 U ScCore::SparseArray::find(long) const
                 U ScCore::SparseArray::findKey(long) const
                 U ScCore::SparseArray::getData(ScCore::SimpleArray&) const
                 U ScCore::SparseArray::getKeys(ScCore::SimpleArray&) const
                 U ScCore::Refcountable::release() const
                 U ScCore::LiveComponent::getByIndex(ScCore::LiveObject const&, unsigned int, ScCore::Variant&, ScCore::Error*) const
                 U ScCore::LiveComponent::isIndexable() const
                 U ScCore::LiveComponent::getIDForName(ScCore::LiveObject const&, ScCore::String const&, int&, ScCore::InfoType&, int) const
                 U ScCore::LiveComponent::getNameForID(ScCore::LiveObject const&, int, ScCore::String&, int) const
                 U ScCore::LiveComponent::hasOperators() const
                 U ScCore::LiveComponent::getServiceInfo(ScCore::LiveObject const&, int, int) const
                 U ScCore::LiveComponent::get(ScCore::LiveObject const&, int, ScCore::Variant&, ScCore::Error*) const
                 U ScCore::LiveComponent::getType(ScCore::LiveObject const&, int) const
                 U ScCore::LiveComponent::enumerate(ScCore::LiveObject const&, ScCore::SimpleArray&, int) const
                 U ScCore::LiveComponent::getLength(ScCore::LiveObject const&, unsigned int&) const
                 U ScCore::LiveComponent::isGeneric(int) const
                 U ScCore::LiveCollection::getClassName() const
                 U ScCore::LiveCollection::getIDForName(ScCore::String const&, int&, ScCore::InfoType&, int) const
                 U ScCore::LiveCollection::getNameForID(int, ScCore::String&, int) const
                 U ScCore::LiveCollection::getAs(int) const
                 U ScCore::LiveCollection::getType(int) const
                 U ScCore::LiveCollection::enumerate(ScCore::SimpleArray&, int) const
                 U ScCore::XML::getInteger(ScCore::String const&) const
                 U ScCore::XML::toXMLString(int) const
                 U ScCore::XML::namespaces_r() const
                 U ScCore::XML::descendants_r() const
                 U ScCore::XML::getTypeAsString() const
                 U ScCore::XML::getNS(ScCore::String const*, ScCore::String const*, bool) const
                 U ScCore::XML::get_r(ScCore::String const&, int) const
                 U ScCore::XML::get_r(int, int) const
                 U ScCore::XML::copy_r(bool) const
                 U ScCore::XML::length() const
                 U ScCore::XML::getBool(ScCore::String const&) const
                 U ScCore::XML::getText(ScCore::String const&) const
                 U ScCore::XML::indexOf(ScCore::String const&, bool) const
                 U ScCore::XML::indexOf(ScCore::XML const&, bool) const
                 U ScCore::XML::isEqual(ScCore::XML const&, bool) const
                 U ScCore::XML::xpath_r(ScCore::String const&, ScCore::Variant&, ScCore::Error&, ScCore::THashTable<ScCore::String> const*) const
                 U ScCore::XML::contains(ScCore::XML const&, bool) const
                 U ScCore::XML::getChild(int) const
                 U ScCore::XML::isSimple() const
                 U ScCore::XML::toString(int) const
                 U ScCore::File::getEncoding() const
                 U ScCore::File::tell() const
                 U ScCore::Array::get(unsigned int) const
                 U ScCore::Array::length() const
                 U ScCore::Error::getFullText(ScCore::String&) const
                 U ScCore::RegExp::getPattern() const
                 U ScCore::RegExp::getCaptureLength() const
                 U ScCore::RegExp::createCaptureList() const
                 U ScCore::RegExp::good() const
                 U ScCore::RegExp::match(ScCore::String const&, int, ScCore::Capture&) const
                 U ScCore::RegExp::getFlags() const
                 U ScCore::String::cmp(char const*) const
                 U ScCore::String::cmp(ScCore::String const&) const
                 U ScCore::String::find(char const*, int, bool) const
                 U ScCore::String::find(ScCore::String const&, int, bool) const
                 U ScCore::String::find(unsigned short, int, bool) const
                 U ScCore::String::ncmp(char const*, int) const
                 U ScCore::String::ucmp(char const*) const
                 U ScCore::String::nucmp(char const*, int) const
                 U ScCore::String::encode(ScCore::Encoder const*) const
                 U ScCore::String::encode(char const*&, int&, ScCore::Encoder const*) const
                 U ScCore::String::escape(bool) const
                 U ScCore::String::substr(int, int) const
                 U ScCore::String::findAny(char const*, int) const
                 U ScCore::String::operator==(ScCore::String const&) const
                 U ScCore::Variant::doIsFinite() const
                 U ScCore::Variant::doIsMinus0() const
                 U ScCore::Variant::doToString(int) const
                 U ScCore::Variant::getInteger(int, int) const
                 U ScCore::Variant::getInteger() const
                 U ScCore::Variant::doGetDouble() const
                 U ScCore::Variant::getFileSpec() const
                 U ScCore::Variant::setNumAttrs() const
                 U ScCore::Variant::doSetNumAttrs() const
                 U ScCore::Variant::getLiveObject() const
                 U ScCore::Variant::getObjectData() const
                 U ScCore::Variant::isValidObject() const
                 U ScCore::Variant::hasUnassignedObjectData() const
                 U ScCore::Variant::compare(ScCore::Variant const&) const
                 U ScCore::Variant::doIsNaN() const
                 U ScCore::Variant::getBool() const
                 U ScCore::Variant::getRect() const
                 U ScCore::Variant::getArray() const
                 U ScCore::Variant::getPoint() const
                 U ScCore::Variant::toString(ScCore::String&) const
                 U ScCore::Variant::toString() const
                 U ScCore::Variant::getRegExp() const
                 U ScCore::Variant::getString(int, int) const
                 U ScCore::Variant::operator==(ScCore::Variant const&) const
                 U ScCore::FileSpec::getExtension() const
                 U ScCore::FileSpec::getAttributes(int*, int*) const
                 U ScCore::FileSpec::getParentSpec(ScCore::FileSpec&) const
                 U ScCore::FileSpec::getAbsoluteURI(bool) const
                 U ScCore::FileSpec::getName() const
                 U ScCore::FileSpec::getPath() const
                 U ScCore::FileSpec::resolve(ScCore::FileSpec&) const
                 U ScCore::LiveBase::getErrorText(ScCore::String&, int, ScCore::String const*) const
                 U ScCore::LiveBase::getErrorText(ScCore::String&, int, int, bool) const
                 U ScCore::LiveBase::getAs(int) const
                 U ScCore::LiveBase::setError(int, int, ScCore::Error*, bool) const
                 U ScCore::TypeInfo::isCollection() const
                 U ScCore::TypeInfo::getValidRange(double&, double&) const
                 U ScCore::TypeInfo::getDescription(ScCore::String&) const
                 U ScCore::TypeInfo::getDefaultValue(ScCore::Variant&) const
                 U ScCore::TypeInfo::getDataTypeAsString(ScCore::String&) const
                 U ScCore::ClassInfo::getSampleCode(ScCore::String&) const
                 U ScCore::ClassInfo::getSampleCode(ScCore::FileSpec&) const
                 U ScCore::ClassInfo::getDescription(bool, ScCore::String&) const
                 U ScCore::ClassInfo::toXML() const
                 U ScCore::ErrorInfo::getErrorData() const
                 U ScCore::HashTable::find(ScCore::String const&, bool) const
                 U ScCore::HashTable::hasKey(ScCore::String const&, bool) const
                 U ScCore::HashTable::getKeys(ScCore::TSimpleArray<ScCore::String const>&) const
                 U ScCore::ParamInfo::getDescription(bool, ScCore::String&) const
0000000000024830 T ScScript::BinaryNode::toBinaryNode() const
00000000000262c0 T ScScript::BinaryNode::toString() const
00000000000495e0 T ScScript::Dispatcher::getClassID(int) const
000000000004a810 T ScScript::Dispatcher::hasProperty(ScCore::Variant const&, ScCore::Variant const&, bool) const
000000000004a4d0 T ScScript::Dispatcher::findProperty(int, int, ScCore::Root*, bool, bool) const
000000000004a820 T ScScript::Dispatcher::getEnumNames(ScCore::Variant const&, ScCore::TSimpleArray<ScCore::String>&) const
0000000000049b20 T ScScript::Dispatcher::hasOperators(int) const
0000000000048f10 T ScScript::Dispatcher::getClassCount() const
0000000000049c20 T ScScript::Dispatcher::getProperties(int, int, ScCore::TSimpleArray<ScScript::PropInfo const>&) const
0000000000049a20 T ScScript::Dispatcher::hasDotProperties(int) const
0000000000049f20 T ScScript::Dispatcher::getEnumerableProperties(ScCore::Variant const&, ScCore::SimpleArray&, int) const
0000000000049510 T ScScript::Dispatcher::isClass(char const*) const
0000000000049580 T ScScript::Dispatcher::isClass(ScCore::String const&) const
00000000000495c0 T ScScript::Dispatcher::isClass(int) const
0000000000048f30 T ScScript::Dispatcher::getClass(int) const
0000000000049960 T ScScript::Dispatcher::getTable(int) const
0000000000049400 T ScScript::Dispatcher::getParent() const
0000000000024840 T ScScript::TernaryNode::toTernaryNode() const
00000000000263a0 T ScScript::TernaryNode::toString() const
0000000000064f40 T ScScript::Preprocessor::getIncludes() const
0000000000064f70 T ScScript::Preprocessor::getDirective(ScCore::String const&) const
0000000000041890 T ScScript::LiveObjectAPI::makeXMLObject(ScCore::XML const&, ScCore::Variant&) const
0000000000041850 T ScScript::LiveObjectAPI::getGlobalObject() const
0000000000041860 T ScScript::LiveObjectAPI::setGlobalObject(ScCore::LiveObject&) const
0000000000041870 T ScScript::LiveObjectAPI::getXML(ScCore::Variant const&) const
000000000005ef00 T ScScript::ScriptContainer::errorAlert() const
000000000005e8b0 T ScScript::ScriptContainer::errorMessage() const
000000000005e870 T ScScript::ScriptContainer::isContinueOnError() const
000000000005e880 T ScScript::ScriptContainer::length() const
000000000005e8a0 T ScScript::ScriptContainer::getError() const
000000000005efc0 T ScScript::ScriptContainer::getScript(int) const
00000000000247f0 T ScScript::Node::toListNode() const
0000000000024800 T ScScript::Node::toLabelNode() const
0000000000024810 T ScScript::Node::toScopeNode() const
00000000000247c0 T ScScript::Node::toUnaryNode() const
00000000000247d0 T ScScript::Node::toBinaryNode() const
00000000000247e0 T ScScript::Node::toTernaryNode() const
0000000000026060 T ScScript::Node::toString() const
000000000004b6f0 T ScScript::Engine::getCallback() const
000000000004b710 T ScScript::Engine::getErrorInfo() const
000000000004b6b0 T ScScript::Engine::getLocalizer() const
000000000004b6d0 T ScScript::Engine::getDictionary() const
000000000004b520 T ScScript::Engine::clone(ScScript::Engine**) const
000000000004b600 T ScScript::Engine::getID() const
000000000004b1c0 T ScScript::Engine::getName() const
000000000004b7b0 T ScScript::Engine::getError() const
0000000000045a30 T ScScript::DataPool::_isInteger(int) const
00000000000463e0 T ScScript::DataPool::getInteger(int) const
0000000000045bc0 T ScScript::DataPool::_isUInteger(int) const
0000000000046460 T ScScript::DataPool::getUInteger(int) const
0000000000045ed0 T ScScript::DataPool::getValue(int, ScCore::Variant&) const
0000000000045850 T ScScript::DataPool::isNumber(int) const
0000000000045d50 T ScScript::DataPool::getNumber(int) const
00000000000461b0 T ScScript::DataPool::getSymbol(int) const
000000000003b920 T ScScript::DebugAPI::debugBreak(ScCore::String const&) const
000000000003bf20 T ScScript::DebugAPI::watchpoint(ScCore::Variant const&, ScCore::Variant const&, ScScript::DebugAPI::WatchAction) const
000000000003b8d0 T ScScript::DebugAPI::getDebugState() const
000000000003bd70 T ScScript::DebugAPI::getSourceLine() const
000000000003bef0 T ScScript::DebugAPI::getStackDepth() const
000000000003bdc0 T ScScript::DebugAPI::getStackTrace(int, int) const
000000000003bc80 T ScScript::DebugAPI::getBreakpoints(ScCore::TSimpleArray<ScScript::BreakpointInfo>&) const
000000000003be90 T ScScript::DebugAPI::getContextInfo(int, ScCore::String&, ScCore::Array&) const
000000000003bd30 T ScScript::DebugAPI::getSourceFileID() const
000000000003bc10 T ScScript::DebugAPI::getScript() const
000000000003bca0 T ScScript::DebugAPI::getSource() const
0000000000024850 T ScScript::ListNode::toListNode() const
00000000000264c0 T ScScript::ListNode::toString() const
0000000000024860 T ScScript::LabelNode::toLabelNode() const
0000000000026600 T ScScript::LabelNode::toString() const
0000000000041ca0 T ScScript::ParserAPI::getIncludePath() const
0000000000041cb0 T ScScript::ParserAPI::setIncludePath(ScCore::String const&) const
0000000000041d30 T ScScript::ParserAPI::parse(ScCore::String const&) const
0000000000041de0 T ScScript::ParserAPI::decompile(ScScript::ScopeNode const&) const
0000000000024870 T ScScript::ScopeNode::toScopeNode() const
0000000000026710 T ScScript::ScopeNode::toString() const
0000000000024820 T ScScript::UnaryNode::toUnaryNode() const
0000000000026230 T ScScript::UnaryNode::toString() const
                 U std::bad_alloc::bad_alloc()
                 U std::bad_alloc::~bad_alloc()
                 U std::terminate()
                 U typeinfo for ScCore::BasicArray
                 U typeinfo for ScCore::Dictionary
                 U typeinfo for ScCore::FileFilter
                 U typeinfo for ScCore::LiveObject
00000000000a79e0 D typeinfo for ScCore::Broadcaster
                 U typeinfo for ScCore::ServiceInfo
                 U typeinfo for ScCore::Refcountable
                 U typeinfo for ScCore::LiveComponent
                 U typeinfo for ScCore::LiveCollection
00000000000a7a38 D typeinfo for ScCore::Heap
                 U typeinfo for ScCore::Root
00000000000a7a50 D typeinfo for ScCore::RegExp
                 U typeinfo for ScCore::Listener
00000000000a79d0 D typeinfo for ScCore::Lockable
                 U typeinfo for ScCore::TypeInfo
                 U typeinfo for ScCore::Callbacks
                 U typeinfo for ScCore::ClassInfo
                 U typeinfo for ScCore::ParamInfo
00000000000a1750 S typeinfo for ScScript::BinaryNode
00000000000a42c0 S typeinfo for ScScript::Dispatcher
00000000000a1770 S typeinfo for ScScript::TernaryNode
00000000000a52d0 S typeinfo for ScScript::Preprocessor
00000000000a4550 S typeinfo for ScScript::RuntimeError
00000000000a6840 S typeinfo for ScScript::ValidateData
00000000000a2dd0 S typeinfo for ScScript::GlobalDialogs
00000000000a7900 D typeinfo for ScScript::LiveObjectAPI
00000000000a2c00 S typeinfo for ScScript::BreakpointInfo
00000000000a5000 S typeinfo for ScScript::ScriptContainer
00000000000a7630 D typeinfo for ScScript::API
00000000000a1710 S typeinfo for ScScript::Node
00000000000a4570 S typeinfo for ScScript::Engine
00000000000a4530 S typeinfo for ScScript::Script
00000000000a3050 S typeinfo for ScScript::Callback
00000000000a7650 D typeinfo for ScScript::DebugAPI
00000000000a39c0 S typeinfo for ScScript::Debugger
000000000009e890 S typeinfo for ScScript::FileDisp
00000000000a1790 S typeinfo for ScScript::ListNode
00000000000a45d0 S typeinfo for ScScript::ESContext
00000000000a7300 D typeinfo for ScScript::EmptyNode
00000000000a7880 D typeinfo for ScScript::HiliteAPI
00000000000a17b0 S typeinfo for ScScript::LabelNode
00000000000a7940 D typeinfo for ScScript::ParserAPI
00000000000a4f80 S typeinfo for ScScript::ScopeInfo
00000000000a17d0 S typeinfo for ScScript::ScopeNode
00000000000a1730 S typeinfo for ScScript::UnaryNode
                 U typeinfo for std::bad_alloc
                 U typeinfo for std::exception
                 U typeinfo for int
0000000000092960 S typeinfo name for ScCore::Broadcaster
0000000000092ae1 S typeinfo name for ScCore::Heap
0000000000092ad0 S typeinfo name for ScCore::RegExp
0000000000092830 S typeinfo name for ScCore::Lockable
0000000000092330 S typeinfo name for ScScript::BinaryNode
00000000000928e0 S typeinfo name for ScScript::Dispatcher
0000000000092350 S typeinfo name for ScScript::TernaryNode
0000000000092c70 S typeinfo name for ScScript::Preprocessor
0000000000092920 S typeinfo name for ScScript::RuntimeError
0000000000092df0 S typeinfo name for ScScript::ValidateData
0000000000092670 S typeinfo name for ScScript::GlobalDialogs
0000000000092690 S typeinfo name for ScScript::LiveObjectAPI
00000000000925c0 S typeinfo name for ScScript::BreakpointInfo
0000000000092bb0 S typeinfo name for ScScript::ScriptContainer
0000000000092616 S typeinfo name for ScScript::API
00000000000922f0 S typeinfo name for ScScript::Node
0000000000092940 S typeinfo name for ScScript::Engine
0000000000092900 S typeinfo name for ScScript::Script
00000000000926f0 S typeinfo name for ScScript::Callback
00000000000925e0 S typeinfo name for ScScript::DebugAPI
0000000000092810 S typeinfo name for ScScript::Debugger
0000000000091dc0 S typeinfo name for ScScript::FileDisp
0000000000092370 S typeinfo name for ScScript::ListNode
00000000000929a0 S typeinfo name for ScScript::ESContext
00000000000923d0 S typeinfo name for ScScript::EmptyNode
0000000000092600 S typeinfo name for ScScript::HiliteAPI
0000000000092390 S typeinfo name for ScScript::LabelNode
00000000000926b0 S typeinfo name for ScScript::ParserAPI
0000000000092b90 S typeinfo name for ScScript::ScopeInfo
00000000000923b0 S typeinfo name for ScScript::ScopeNode
0000000000092310 S typeinfo name for ScScript::UnaryNode
                 U vtable for __cxxabiv1::__class_type_info
                 U vtable for __cxxabiv1::__si_class_type_info
                 U vtable for __cxxabiv1::__vmi_class_type_info
                 U vtable for ScCore::Message
00000000000a1500 S vtable for ScScript::BinaryNode
00000000000a41f0 S vtable for ScScript::Dispatcher
00000000000a1568 S vtable for ScScript::TernaryNode
00000000000a52b0 S vtable for ScScript::Preprocessor
00000000000a4300 S vtable for ScScript::RuntimeError
00000000000a6808 S vtable for ScScript::ValidateData
00000000000a2c90 S vtable for ScScript::GlobalDialogs
00000000000a2be0 S vtable for ScScript::BreakpointInfo
00000000000a4fa0 S vtable for ScScript::ScriptContainer
00000000000a1430 S vtable for ScScript::Node
00000000000a4320 S vtable for ScScript::Engine
00000000000a44d0 S vtable for ScScript::Script
00000000000a2fe0 S vtable for ScScript::Callback
00000000000a3970 S vtable for ScScript::Debugger
000000000009df00 S vtable for ScScript::FileDisp
00000000000a15d0 S vtable for ScScript::ListNode
00000000000a45b0 S vtable for ScScript::ESContext
00000000000a1638 S vtable for ScScript::LabelNode
00000000000a4f60 S vtable for ScScript::ScopeInfo
00000000000a16a0 S vtable for ScScript::ScopeNode
00000000000a1498 S vtable for ScScript::UnaryNode
                 U vtable for std::bad_alloc
                 U non-virtual thunk to ScCore::LiveObject::notify(ScCore::Message&)
                 U operator delete(void*)
                 U operator new[](unsigned long)
                 U operator new(unsigned long)
                 U ___bzero
                 U ___cxa_allocate_exception
                 U ___cxa_begin_catch
                 U ___cxa_end_catch
                 U ___cxa_get_exception_ptr
                 U ___cxa_pure_virtual
                 U ___cxa_rethrow
                 U ___cxa_throw
                 U ___dynamic_cast
                 U ___gxx_personality_v0
                 U ___stack_chk_fail
                 U ___stack_chk_guard
                 U _acos
                 U _asin
                 U _atan
                 U _atan2
                 U _ceil
                 U _cos
                 U _ctime
                 U _exp
                 U _floor
                 U _fmod
                 U _getenv
                 U _log
                 U _log10
                 U _memcpy
                 U _objc_msgSend
                 U _objc_msgSend_stret
                 U _pow
                 U _rand
                 U _setenv
                 U _sin
                 U _srand
                 U _strcmp16
                 U _strcpy
                 U _strlen
                 U _strlen16
                 U _tan
                 U _time
                 U dyld_stub_binder
```