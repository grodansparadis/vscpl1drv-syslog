# Build and install

The driver is built with Visual Studio from the project in the `windows`
folder. It needs [wxWidgets](https://www.wxwidgets.org) (the `WXWIN`
environment variable must point to it).

!> The project refers to the CANAL files (`canal.h`, `canal-macro.h`,
`dllist.c`) by paths in the former single vscp repository
(`..\..\..\common` and similar), so it does not build as it is. Point those
entries at a [vscp](https://github.com/grodansparadis/vscp) checkout
(`src/vscp/common` and `src/common`) first.

```bash
git clone https://github.com/grodansparadis/vscpl1drv-syslog.git
```

Copy the DLL to the drivers folder of the host (for the VSCP daemon,
`drivers\level1`).
