#Welcome 
This wiki documents how [PunkBuster's](http://evenbalance.com/) various components work and interact.

#Versions
You can find a full list of versions and their respective games at [Even Balance's web site](http://evenbalance.com/).

# BFP4F PunkBuster
![PunkBuster Components](images/pb_components.png)

##Components
* [PnkBstrA.exe](https://github.com/wirepair/PunkBusterWiki/wiki/BFP4F_PnkBstrA.exe) - Initial loader Windows Service, binds to port 44301 and waits for commands to install and start PnkBstrB.exe.
* PnkBstrB.exe - Primary PunkBuster Windows Service, binds to port 45301 receives commands from pbcl.dll.
* pbcl.dll - Primary DLL loaded by game process.
* pbag.dll - ???
* pbsv.dll - PunkBuster Server/Service component.

##Data Files
* pbns_c.dat - ???
* pbclgame.cfg - ???
* html\wc002304.htm - List of cheat hashes. Seperated by <p> HTML elements.