# Suzuki SV650 SDS Wiki

Documenting everything I can find out about Suzuki Diagnostics System (SDS) for the 2nd generation SV650.


## Technical Specs
Documenting the SDS protocol

 * [Conversions](pds_file)
 * [KWP2000 Physical Layer Spec](pdfs/14230-1.pdf) (pdf)
 * [KWP2000 Data Link Layer Spec](pdfs/14230-2.pdf) (pdf)
 * [KWP2000 Implimentation Spec (1996)](pdfs/14230-3.pdf) (pdf)
 * [KWP2000 Implimentation Spec (2000, Swedish)](pdfs/14230-3-updated.pdf) (pdf)
 * [KWP2000 Requirements for emission-related systems](pdfs/14230-4.pdf) (pdf)

## Notes
A local copy of important information that I have either found online or discovered on my own.

 * [Using the ELM327 to talk to the SDS](elm327)
 * [Suzuki VStrom 650 Decode](vstrom_k8)
 * [Suzuki Diagnostics ODBII PIDS](https://docs.google.com/spreadsheets/d/1Ial3BGAuFzV7dFCPZbNT1DOzmYSOUcjwwUrS9cxr_TU/edit?usp=sharing) (Google spreadsheet)
 * [K-Line/CanBus Technical Overview](pdfs/03-proto1.pdf) (pdf)
 * [K-Line Overview](pdfs/k-line-overview.pdf) (pdf)
 * [ECU Codes](ecu_codes.txt)

## External Resources

#####  Documentation and Specs
 * [SparkFun ODB2 Overview](https://learn.sparkfun.com/tutorials/getting-started-with-obd-ii)
 * [KWP-2000](https://en.wikipedia.org/wiki/Keyword_Protocol_2000) Wikipedia
 * [ODB-II PIDS](https://en.wikipedia.org/wiki/OBD-II_PIDs)


##### ODB2 Hardware
 * [ScanTool Chips](https://www.scantool.net/development-tools/obd-chips/)
 * [ELM Chips](https://www.elmelectronics.com/products/ics/obd/)
 * [Complete Guide to Hacking Your Vehicle](https://theksmith.com/software/hack-vehicle-bus-cheap-easy-part-1/)
 * [ELM USB Commands](http://obdtester.com/elm-usb-commands)
 * [ELM327 Homepage & Manuals](http://www.elmelectronics.com/ebench.html#ELM402)


##### Related Open Source Projects
 * [KDS2Bluetooth](https://github.com/HerrRiebmann/KDS2Bluetooth) by HerrRiebmann
 * [kawiduino](https://bitbucket.org/tomnz/kawaduino/) KDS Arduino project by tomnz
 * [Datalogger](https://github.com/o5i/Datalogger) SDS/KDS Arduino Project by o5i
   * [Arduino Forums Thread](http://forum.arduino.cc/index.php?topic=236092.60)
 * [Python ODB Library](http://python-obd.readthedocs.org/en/latest/)
 

##### ECU Hacking Links
 * [KDS Protocol thread on ECUHacking](http://ecuhacking.activeboard.com/t56234221/kds-protocol/)
 * [SDS Protocol thread on ECUHacking](http://ecuhacking.activeboard.com/t22573776/sds-protocol/)
   * [ELM327 Communication](http://ecuhacking.activeboard.com/t22573776/sds-protocol/?sort=oldestFirst&page=5#comment-49610241)
   * [Conversions](http://ecuhacking.activeboard.com/t22573776/sds-protocol/?sort=oldestFirst&page=5#comment-50643196)
 * [ScanTool SDS Thread I started](https://www.scantool.net/forum/index.php?topic=12515.0)
