# Welcome 
This wiki documents how [PunkBuster's](http://evenbalance.com/) various components work and interact.
[Full list of wiki pages](https://github.com/wirepair/PunkBusterWiki/wiki)
# Versions
You can find a full list of versions and their respective games at [Even Balance's web site](http://evenbalance.com/).

# BFP4F PunkBuster
![PunkBuster Components](images/pb_components.png)
# Installation
The initial PunkBuster installation is done by each individual game. PunkBuster requires Administrative access for the purpose of installing two of its components as a Window's service. The installing game first extracts the PnkBstrA.exe module and installs it as a system service. The PnkBstrA service is started and told by the installer to extract the PnkBstrB.exe executable from a separate process. It then creates a secondary service called PnkBstrB. If the target system is running in Windows XP, an additional step of installing a Kernel module (PnkBtrK.sys) is also completed during the game install.

## Components
* [PnkBstrA.exe](https://github.com/wirepair/PunkBusterWiki/wiki/BFP4F_PnkBstrA.exe) - Initial loader Windows Service, binds to port 44301 and waits for commands to install and start PnkBstrB.exe.
* [PnkBstrB.exe](https://github.com/wirepair/PunkBusterWiki/wiki/BFP4F_PnkBstrB.exe---v2.304-BFP4F) - Primary PunkBuster Windows Service, binds to port 45301 receives commands from pbcl.dll.
* [pbcl.dll](https://github.com/wirepair/PunkBusterWiki/wiki/BFP4F_pbcl.dll) - Primary DLL loaded by game process.
* [pbag.dll](https://github.com/wirepair/PunkBusterWiki/wiki/BFP4F_pbag.dll) - Supporting dll for pbcl.dll
* pbsv.dll - PunkBuster Server/Service component.

## Data Files
* pbns_c.dat - ???
* pbclgame.cfg - ???
* html\wc002304.htm - List of cheat files, separated by &lt;p&gt; HTML elements, where 2304 is the version.