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

# Mutex, RWMutex Object
# Timer
# Ticker


