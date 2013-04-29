# Battlefield Play 4 Free PnkBstrA.exe
As of April 29th, 2013, BFP4F uses version 1036 of PnkBstrA. It is PunkBuster's initial loader service which, upon receiving a command will attempt to extract the latest version of PnkBstrB from the game process, install and start it. Upon receiving an unload command, it will stop and uninstall the PnkBstrB service.

## PnkBstrA.exe Service Installation and Start Up Procedure
PnkBstrA.exe is installed as a windows service from a game that packages PunkBuster. It is configured to start automatically. 


## Interfaces
This service binds a UDP socket to localhost on port 44301 UDP and awaits communications initiated by the pbcl.dll. 

## Communication Protocol
Communications are done using a custom string based protocol. Version 1036 supports  

## Protections
