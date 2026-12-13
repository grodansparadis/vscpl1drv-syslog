# Configuration and flags

A host opens a CANAL driver with a **configuration string** and **flags**
(`CanalOpen(const char *pDevice, unsigned long flags)`).

## Configuration string

```
port
```

| Part | Default | Description |
| :--- | :------ | :---------- |
| `port` | 514 | The UDP port the driver receives syslog messages on. |

Let the syslog daemon that should be watched send its messages to this
computer and port.

## Flags

| Bit | Value | Description |
| :-: | :---: | :---------- |
| 0 | 1 | Also send *Incoming call with destination* (CLASS1.PHONE, type 8) when the called number is in the message. |
| 1 | 2 | Raw mode: send the start of every syslog line as an event (class 509, type 1). |

## Use it in the VSCP daemon

```json
"drivers": {
  "level1": [
    {
      "enable": true,
      "name": "syslog",
      "config": "514",
      "flags": 1,
      "translation": 0,
      "path": "C:\\vscp\\drivers\\level1\\vscpl1_syslogdrv.dll",
      "guid": "FF:FF:FF:FF:FF:FF:FF:F5:00:00:00:00:00:00:00:00"
    }
  ]
}
```
