# PnkBstrB
Unlike PnkBstrA, this service's primary purpose is for interacting with the Operating System and the game which installed it. It is quite invasive as it runs as a SYSTEM level process and contains routines to scan the entire system's available memory. It also employs simple obfuscation techniques to hide strings and API function addresses from memory or static analysis tools. It also contains obfuscated code hidden in the .reloc section of the PnkBstrB.exe executable file.

# PnkBstrB Service Details
Unlike PnkBstrA which is completely unprotected, PnkBstrB employs many anti-debugging tricks.

## PnkBstrB Anti-Debugging Tricks

### String Obfuscation
Strings in PnkBstrB are encoded by using an xor key made up of five bytes. Each byte of this key is (seemingly?) randomly chosen for each string. The bytes for version 1036 can be found at: 00423044-0042304448.
![String Decoder Bytes](images/pnkbstrb_string_obfusc_key.png)
 
Each string is given it's own function which the application calls, then gets a pointer to the decoded string upon return. By using the below IDA script we can automate PnkDecode to load the exe as a library, and call the functions we can quickly and easily decode these strings. One thing to note, that PnkBstrB is non-relocatable so we have to ensure we load it at the base address it wants to be loaded at (0x00400000).
```python
#!/usr/bin/env python
import subprocess

import idaapi
from idautils import *
from idc import *

def decoder():
    failed = True
    loader = "C:\\<PathTo>\PnkDecoder.exe"
    filepath = GetInputFilePath()
    ea = ScreenEA()

    print "Using: %s"%filepath
    func = idaapi.get_func(ea).startEA

    #screw you non-relocatable PE file.
    for i in xrange(0, 1000):
        proc = subprocess.Popen([loader, filepath, hex(func)],
                                stdout=subprocess.PIPE, 
                                stderr=subprocess.STDOUT)
        out = proc.communicate()
        if proc.returncode == 0:
            comment = "result = %s"%out[0]
            print "Successfully decoded %s"%comment
            SetFunctionCmt(func, comment, 1)
            failed = False
            break

    if failed:
        print "Failed, please try again!"

if __name__ == '__main__':
    decoder()    
```

When done, the IDA script will automatically comment the function as seen here:
![String Decoder Bytes](images/xor_sleep.png)