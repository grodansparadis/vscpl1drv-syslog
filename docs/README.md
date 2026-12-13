# vscpl1drv-syslog

A VSCP Level I driver, a *CANAL driver*, that works as a small syslog server:
it receives syslog messages over UDP and turns them into VSCP events that the
host receives as frames.

* Windows. The driver is `vscpl1_syslogdrv.dll` and uses wxWidgets.
* Incoming call messages of isdn4linux (`isdn_net: call from ...`) become
  VSCP phone events (CLASS1.PHONE).
* Optionally the start of every syslog line is passed on as an event.

This is an old driver for a special use. For general logging see
[vscpl1drv-logger](https://github.com/grodansparadis/vscpl1drv-logger) and the Level II driver
[vscpl2drv-logger](https://github.com/grodansparadis/vscpl2drv-logger).

## Events

| Event | When | Data |
| :---- | :--- | :--- |
| CLASS1.PHONE (100), type 1, *Incoming call* | Every isdn4linux incoming call | byte 0 call index, byte 1 fragment index, byte 2 number of fragments, bytes 3-7 up to five characters of the caller's number |
| CLASS1.PHONE (100), type 8, *Incoming call with destination* | Flag bit 0, when the called number is known | As above, with `caller_called` as the text |
| Class 509, type 1 | Flag bit 1, for every syslog line | byte 0 index, byte 1 log level (0), byte 2 number of fragments, bytes 3-7 the first five characters |

A number longer than five characters is sent in several frames (fragments).
In the raw mode (flag bit 1) only the first frame is sent.

## Files

| File | What it is |
| :--- | :--------- |
| `windows/syslogdrv.cpp` | The exported CANAL functions. |
| `common/syslogobj.cpp` | The UDP syslog server and the events. |


Copyright (C) 2000-2026 Ake Hedman, Grodans Paradis AB. MIT license.
