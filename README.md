# Sinclair-QL-Dev
Here you´ll find my own developments and contributions for the powerful Sinclair QL platform (BBQL, QLion, QL core).
These are zipped binaries (to preserve the XTcc field) that you can download and unzip in QDOS.<p>
Syntax is shown if you run the binary without switches.<p>

<li>RAMTOP
<li>QLRESET
<li>QLHEADER
<li>DHRYSTONE
<li>NXTPQE
<li>ESPIP_BAS
<li>QLTransfer
<li>QLConio_1.0_Lib_Developer
<li>SDL3screen.c
<li>QXLtool (python)
<li>QLRepair (python)
<li>MDVtool (python)  
<p><p>
  
| Filename  | Description | Additional information | Year |
| ------------- | ------------- | ------------- | ------------- |
| RAMTOP | Show maximum useable amount of RAM | Small utility to find out the maximum useable amount of RAM in *any* QL. Syntax: ew ramtop | 2023 |
| QLRESET | Resets QL | Small utility to soft reset QL. Useful if you´re using f.ex. HOT*REXT to map keyboard shortcuts. Syntax: ew qlreset| 2023 |
| QLHEADER | XTcc header recreator | Linux utility to recreate the XTcc header of a QL binary. The XTcc field (header) are typically lost when handling QL binaries on a Windows PC, thus won´t run on QL. To be able to run them again you can run this utility on your Linux to recreate the field before transferring the binary to QL. Syntax: ./qlheader infile outfile |2022 |
| DHRYSTONE | Benchmark program | Dhrystone  is a classic synthetic benchmark program. This is my own adaptation of Dhrystone 2.1 by Keith Thompson | 2026 |
| NXTPQE | Clock synchronisation | Sync QL clock and RTC against NXTP server, such as 'time.nxtel.org'. Syntax: ew nxtpqe;'time.nxtel.org' *OR if boot-file*: 100 ew nxtpqe,#0;'time.nxtel.org' | 2026 |
| ESPIP_BAS | Find IP information of ESP1 | SuperBasic program to find out IP information of ESP1, IP address, netmask and gateway. Syntax: lrun ESPIP_BAS | 2026 |
| QLTransfer | PC -> QL filetransfer | Software suite to transfer files from PC (Windows or Linux) to QL. Manual included in ZIP file | 2026 |
| QL Conio lib | Conio C lib | Proper Conio C library for QL. Aimed at C developers. Documentation included in ZIP file | 2026 |
| SDL3screen.c | sQLux SE kbd | Modified SDL3screen.c file, for sQLux, containing Swedish (SE) keyboard layout | 2027 |
| QXLtool_Python.zip | Manipulate QXL files | Platform independent Python script that allows for manipulating HDF images. Syntax: python qxltool_gui.py | 2026 |
| QLRepair_Python.zip | Repair XTcc field and magic header | Platform independent Python script that allows for restoring of XTcc field and magic header for QL binaries that has been unpacked/handled on a Windows machine. Syntax: python qlrepair.py | 2026 |
| MDVtool_Python.zip | Manipulate MDV files | Platform independent Python script that allows for manipulating MDV images. Syntax: python mdvtool_gui.py | 2026 |
