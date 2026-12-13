# Build and install

The driver is built with Visual Studio from the project in the `windows`
folder. It needs [wxWidgets](https://www.wxwidgets.org) (the `WXWIN`
environment variable must point to it) and the VSCP sources from the `vscp`
git submodule.

```bash
git clone --recurse-submodules https://github.com/grodansparadis/vscpl1drv-syslog.git
```

Copy the DLL to the drivers folder of the host (for the VSCP daemon,
`drivers\level1`).
