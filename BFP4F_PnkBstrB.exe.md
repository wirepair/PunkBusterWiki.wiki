# PnkBstrB
Unlike PnkBstrA, this service's primary purpose is for interacting with the Operating System and the game which installed it. It is quite invasive as it runs as a SYSTEM level process and contains routines to scan the entire system's available memory. It also employs simple obfuscation techniques to hide strings and API function addresses from memory or static analysis tools. It also contains obfuscated code hidden in the .reloc section of the PnkBstrB.exe executable file.

# PnkBstrB Service Details
The 