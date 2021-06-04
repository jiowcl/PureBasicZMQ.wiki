# Helper

## Thread Start

```purebasic
EnableExplicit

IncludeFile "../Core/ZeroMQ.pbi"

Global lpszLibZmqDll.s = "libzmq.dll"

Global hLibrary.i = ZmqDllOpen(lpszLibZmqDll)

ProcedureC TestZmqThreadRepProc(vData.i)
EndProcedure

ProcedureC TestZmqThreadReqProc(vData.i)
EndProcedure

If hLibrary
  Define threadRep.i = ZmqThreadstart(hLibrary, @TestZmqThreadRepProc(), 0)
  Define threadReq.i = ZmqThreadstart(hLibrary, @TestZmqThreadReqProc(), 0)
EndIf
```

## Thread Start (ZMQ Wrapper)

```purebasic
EnableExplicit

IncludeFile "../../Core/Enums.pbi"
IncludeFile "../../Core/ZeroMQWrapper.pbi"

Global lpszLibZmqDll.s = "libzmq.dll"

Global hLibrary.i = ZmqDllOpen(lpszLibZmqDll)

ProcedureC TestZmqThreadRepProc(vData.i)
EndProcedure

ProcedureC TestZmqThreadReqProc(vData.i)
EndProcedure

If hLibrary
  Define threadRep.i = ZmqHelper::Threadstart(hLibrary, @TestZmqThreadRepProc(), 0)
  Define threadReq.i = ZmqHelper::Threadstart(hLibrary, @TestZmqThreadReqProc(), 0)
EndIf
```