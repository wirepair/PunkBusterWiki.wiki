###pbcl.dll
This is the primary dll that is loaded by the BFP4F game. It only exports two functions ca and cb. The game client calls the cb function with various arguments which make up either data or commands. Initially, it tells the PnkBstrA.exe service (which is always running) to load the PnkBstrB service. After which it begins sending and receiving data over UDP to the PnkBstrB service.

Like PnkBstrB, this dll takes a number of steps to make analysis harder. However, the methods used are similar or the same as PnkBstrB. 