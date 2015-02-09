# Core

print(...) : void

error(errMessage:string) : void, error(fmt:string, ...) : void

pcall(f:Func, ...) true,...|false, error

require(scriptName) : void

# Go

go.run(f:Func) : void -- create a goroutine and execute func

go.defer(f:Func) : void | go.defer(obj:ClosableObject) : void

go.cleanDefer(f:Func) : void | go.cleanDefer(obj:ClosableObject) void -- call defer on GoLua shutdown

go.chan(size:int, closeOnShutdown:bool=false) : chan[?]

go.write(ch:chan[?], v) : bool

go.read(ch:chan[?], timeoutMS:int=5000) : (value:?, isTimeout:bool=false)

go.read(ch:list[chan[?]], timeoutMS:int=5000) : (idx:int, value:?, isTimeout:bool=false)

go.select(ch:chan[?]) : (ok:bool, value:?)

go.close(obj:ClosableObject) : void

go.mutex(readWriteMutex:bool=false) : Mutex|RWMutex

go.sleep(timeMS:int) : void

go.timer(timeMS:int, f : Func) : Timer

go.ticker(timeMS:int, f : Func) : Ticker

go.exec(scriptName:string , locals:map[string:?]=nil) : ...

go.debug|info|warn(tag:string, fmtString:string, ....) : void

go.setGlobal(name:string, v:?) : void

go.getGlobal(name:string) : ?

go.new(name:string) : Object -- create a go-level Object

go.invoke(self:Object, f:Func, ...) : ...

go.yield() : void

go.lookup(name : string) : ... -- find a var on call stack and global

go.breakpoint(name:string) : void -- for DEBUG, create a breakpoint

go.annoHas(v:?, name:string) : bool -- check data annotations

go.annoGet(v:?, name:string) : string

go.annoList(v:?, name:string) list[string]

go.annoAll(v:?) map[string,?]

# Types

types.name(v:?, extInfo:bool=false) : (typeName:string, ext:String) -- query v's type name

types.int32|int64|float|string|bool(v:?, def:?)

types.isEmpty(v:?) : bool

# Table

table.clone(v:?) : ?

table.concat(array:list[?], sep:string="",  start:int=0, end:int=len(array)) : string

table.insert(array:list[?], pos:int=len(array), value:?) : void

table.remove(table:map|list, pos:int|string)

table.sub(table:list[?] , start:int=0, length:int=-1) : list[?]

table.newArray(...) : list[?]

table.sort(table:list[?], f:Func(v1, v2): isLess:bool) : list[?]

# Strings

strings.contains(s:string, substr:string) : bool

strings.hasPrefix(s:string, prefix:string) : bool

strings.hasSuffix(s:string, ss:string) : bool

strings.index(s:string, sep:string) : int

strings.lastIndex(s:string, sep:string) : int

strings.replace(s:string, old:string, new:string string, n:int=-1) : string

strings.split(s:string, sep:string, n:int=-1) : list[string]

strings.toLower(s:string) : string

strings.toUpper(s:string) : string

strings.trim(s:string, cutset:string="") : string

strings.trimLeft(s:string, cutset:string]) : string

strings.trimRight(s:string, cutset:string) : string

strings.trimPrefix(s:string, cutset:string) : string

strings.trimSuffix(s:string, cutset:string) : string

strings.substr(s:string , start:int=0 , length:int=-1) : string

strings.format(s:string , ... ) : string

strings.formata(fmtStr:string , array:list[?] ) : string

strings.parsef(fmtStr:string , ... ) : string

strings.md5(s:string) : string

strings.runeAt(s:string, pos:int) : int

# Time

time.parseDuration(s:string) : string

time.date(year:int, month:int, day:int, hour:int, min:int, sec int, loc:string="") : Time

time.now() : Time

time.parse(layout:string, value:string) Time

time.unix(v:int64) Time

# Config

config.set(name:string, v:?)

config.get(name:string) : ?

config.query(name:string, defv:?) : ?

config.parse(v:string) : string

config.asTable(prexName:string) : table

# Filepath

filepath.base(s:string) : string

filepath.clean(s:string) : string

filepath.dir(s:string) : string

filepath.ext(s:string) : string

filepath.isAbs(s:string) : bool

filepath.join(s:string ...) : string

filepath.match(pattern:string, name:string) : bool

filepath.abs(s:string) : (absName:string, canAbs:bool)

filepath.rel(basepath:string, targpath:string) : (relName:string, calRel:bool)

filepath.changeExt(fn:string, ext:string) : string

filepath.appWork(fn:string, create:bool=false) : string

filepath.appTemp(fn:string="", create:bool=false) : string

# OS

os.mkdir(dir:string, all:bool=false) : bool

os.delete(name:string, all:bool=false) : bool

os.rename(name:string, newName:string) : bool

os.createFile(name:string) : File

os.openFile(name:string) : File

os.fileExists(name:string) : bool

# Mutex, RWMutex Object

Mutex is ClosableObject

Mutex.Lock() : void

Mutex.Unlock() : void

Mutex.Sync(f:Func, ...) : ...

RWMutex is ClosableObject

RWMutex.Lock() : void -- write lock

RWMutex.Unlock() : void -- write unlock

RWMutex.Sync(f:Func, ...) : ... -- write sync

RWMutex.RLocker() : ReadLocker

ReadLocker is ClosableObject

ReadLocker.Lock() : void

ReadLocker.Unlock() : void

ReadLocker.Sync(f:Func, ...) : ...

# Timer Object

Timer.Reset(timeMS:int) : void

Timer.Stop() : void

# Ticker Object

Ticker.Stop() : void

# Time Object

Time.Year|YearDay|Month|Day|Weekday|Hour|Minute|Nanosecond|Second() : int

Time.String() : string

Time.ToMap() : map[string,?]

Time.Clock() : (hour:int, min:int, sec:int)

Time.Date() : (year:int, month:int, day:int)

Time.Locate() : string

Time.Add(du:DurationLike) : Time

Time.AddDate(year:int, month:int, day:int) : Time

Time.After|Before|Equals(tm:Time) : bool

Time.Format(fmtStr:string) : string

Time.In(loc:string) : Time

Time.Local() : Time

Time.Round(du:DurationLike) : Time

Time.Sub(tm:Time) : Duration

Time.Truncate(du:DurationLike) : Time

Time.UTC() : Time

Time.Unix() : int64

# Duration Object

DurationLike - string: 5s, int: millisecond, DurationObject

Duration.Hours|Minutes|Nanoseconds|Seconds() : int

Duration.String() : string

# File Object

File is ClosableObject

File.Read(n:int) : Bytes

File.ReadAll() : Bytes

File.Write(bs:BytesLike) : int

File.Close() : void

# Bytes Object

BytesLike - []byte, string ,BytesObject

Bytes.Length : int

Bytes.Size|Len() : int

Bytes.String() : string

# ByteBuffer Object

- go.new("ByteBuffer")

ByteBuffer.Bytes() : Bytes

ByteBuffer.Grow(n:int) : void

ByteBuffer.Size|Len() : int

ByteBuffer.Next|Read(n:int) : Bytes

ByteBuffer.ReadByte() : byte

ByteBuffer.ReadRune() : int

ByteBuffer.Reset() : void

ByteBuffer.String() : string

ByteBuffer.Truncate(n:int) : void

ByteBuffer.UnreadByte() : void

ByteBuffer.UnreadRune() : void

ByteBuffer.Write(bs:BytesLike) : int

ByteBuffer.WriteByte(b:byte) : int

ByteBuffer.WriteRune(b:int) : int







