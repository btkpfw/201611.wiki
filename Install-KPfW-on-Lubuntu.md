# Remote KPfW

## AutoInstall
* Inhalt von [KPfW.ico](https://github.com/btkpfw/201611/files/704399/kpfw.ico.zip) nach ~/tmp entpacken (b********m)
* Installscript as root starten


## Manual Version

 im Terminal
* $vi /usr/share/applications/KPfW.desktop
  * [Desktop Entry]
  * Name=KfZ Pilot
  * Name[de]=Kfz Pilot
  * GenericName=DMS
  * GenericName[de]=DMS
  * Exec=rdesktop -d BOTHE-TEAM -A "c:\Program Files (x86)\Microsoft Office\Office10\KPfWLogin.exe" -s "c:\Program Files (x86)\Microsoft Office\Office10\KPfWLogin.exe" 192.168.130.99
  * Icon=/usr/share/icons/kpfw.png
  * Terminal=false
  * Type=Application
  * StartupNotify=true
  * Categories=Office;

* $vi /usr/share/applications/WindowsTS.desktop
  * [Desktop Entry]
  * Name=Windows TS Desktop
  * Name[de]=Windows TS Arbeitsplatz
  * GenericName=RDP
  * GenericName[de]=RDP
  * Exec=rdesktop -d BOTHE-TEAM 192.168.130.99
  * Icon=/usr/share/icons/WinTS.png
  * Terminal=false
  * Type=Application
  * StartupNotify=true
  * Categories=System;

* $vi installKPfW.sh
  * #!/bin/sh
  * cp *.desktop /usr/share/applications
  * cp *.png /usr/share/icons

