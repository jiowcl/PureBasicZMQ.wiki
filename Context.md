# Context

## Get and Set Context

```purebasic
IncludeFile "../Core/ZeroMQ.pbi"

Global lpszLibZmqDll.s = "libzmq.dll"

Global hLibrary = ZmqDllOpen(lpszLibZmqDll)

If hLibrary
    Context.i = ZmqCtxNew(hLibrary)
    ZmqCtxSet(hLibrary, Context, #ZMQ_MAX_SOCKETS, 16)

    Debug ZmqCtxGet(hLibrary, Context, #ZMQ_MAX_SOCKETS)

    ZmqCtxShutdown(hLibrary, Context)

    ZmqDllClose(hLibrary)
EndIf
```