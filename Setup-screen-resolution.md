### Linux
If your are running your test on Linux based system, please use [XVFB](https://www.x.org/archive/X11R7.6/doc/man/man1/Xvfb.1.xhtml) to manage screen resolution for your tests.


### Windows

Before you setup screen resolution you have to ensure the following:
1) Build server agent service has checked option **"Allow service to interact with desktop"**
   ![](https://github.com/cezarypiatek/Tellurium/raw/master/Doc/agent_service_properties.jpg)
2) Registry key HKLM\SYSTEM\CurrentControlSet\Control\Windows\NoInteractiveServices has value set to **0**
3) "Interactive Service Detection" service is running
```shell
sc config UI0Detect start= auto
sc start UI0Detect
```

**Disclaimer: this behavior is not documented, but I use this approach successfully to setup screen resolution in session 0 for my both test servers (Windows 2008 R2 and Windows Server 2012).**

In order to setup screen resolution in session 0 follow this steps
1) Run your UT Tests
2) Run "Remote desktop connection" settings and go to Display tab. Set the resolution and click "Connect"

   ![](https://github.com/cezarypiatek/Tellurium/raw/master/Doc/remotedesktopscreen.jpg)
3) You should get notification from "Interactive Service Detection". Click "View message" option.
      ![](https://github.com/cezarypiatek/Tellurium/raw/master/Doc/ui0detect-popup.png)

   If you don't  get this notification run the following command from command line
```shell
rundll32 winsta.dll,WinStationSwitchToServicesSession
```
4) If everything went right, you should see browser run by selenium in session 0. Now close the Remote desktop window. Session 0 should take in selected screen resolution until the next server reboot.