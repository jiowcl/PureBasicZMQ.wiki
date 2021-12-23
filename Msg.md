# Msg

## Msg Init

```purebasic
EnableExplicit

IncludeFile "../Core/ZeroMQ.pbi"

Global lpszLibZmqDll.s = "libzmq.dll"

Global hLibrary.i = ZmqDllOpen(lpszLibZmqDll)

Procedure ZmqFreeFnProc(vData.i, vHint.i)
EndProcedure

If hLibrary
  Define vMsg.ZmqMsgT
  Define *vData = AllocateMemory(7)

  PokeS(*vdata, "User-Id", 7, #PB_UTF8)
  
  ZmqMsgInit(hLibrary, vMsg)
  ZmqMsgInitData(hLibrary, vMsg, *vData, 7, @ZmqFreeFnProc(), 0)

  ZmqMsgClose(hLibrary, vMsg)
EndIf
```

## Msg Init (ZMQ Wrapper)

```purebasic
EnableExplicit

IncludeFile "../Core/ZeroMQ.pbi"
IncludeFile "../Core/ZeroMQWrapper.pbi"

UseModule ZeroMQWrapper

Global lpszLibZmqDll.s = "libzmq.dll"

Procedure ZmqFreeFnProc(vData.i, vHint.i)
EndProcedure

If DllOpen(lpszLibZmqDll)
  Define vMsg.ZmqMsgT
  Define *vData = AllocateMemory(7)

  PokeS(*vdata, "User-Id", 7, #PB_UTF8)
  
  ZmqMsg::Init(hLibrary, vMsg)
  ZmqMsg::InitData(hLibrary, vMsg, *vData, 7, @ZmqFreeFnProc(), 0)

  ZmqMsg::Close(vMsg)

  DllClose()
EndIf
```