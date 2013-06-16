# PnkBstrB
Unlike PnkBstrA, this service's primary purpose is for interacting with the Operating System and the game which installed it. It is quite invasive as it runs as a SYSTEM level process and contains routines to scan the entire system's available memory. It also employs simple obfuscation techniques to hide strings and API function addresses from memory or static analysis tools. It also contains obfuscated code hidden in the .reloc section of the PnkBstrB.exe executable file.

# PnkBstrB Service Details
Unlike PnkBstrA which is completely unprotected, PnkBstrB employs many anti-debugging tricks. Upon service start, it almost immediately jumps into the obfuscated code segment. PnkBstrB starts a binds a UDP socket on port 45301 and waits for commands from the client. If it does not receive commands within a limited time frame, it will exit. This UDP socket is the primary method of communication between the OS and the game client. If the system is not 64 bit, it will load and additional PnkBstrK.sys driver, setup a named pipe for communications and pass certain messages from the game client to the driver via IOCTLs. 

## PnkBstrB Anti-Analysis Tricks

### Code Obfuscation
It is unknown if Even Balance implemented their own code obfuscation. Most 'sensitive' operations of PnkBstrB are done with in this segment of code. It is located in the .data and .reloc sections of the executable. It appears to have a custom command system where prior to calling into the obfuscated code, a specific value is pushed and then it jmp's into the obfuscated segment. 

![Obfuscated Commands](images/obfusc_jmp_commands.png)

#### Initial instructions
While the obfuscated code has not been fully analyzed, a method of logging writes and calls was used instead. This gives us enough information to understand what actions are being taken by the obfuscated blocks without fully understanding them. The [Ninko](https://github.com/wirepair/Ninko) PIN tool was developed to watch for any writes to the data section, as well as any calls that are made from within the obfuscated code range, located between (0x0042E330-0x00443E78) to the outside, non-obfuscated code. 

Note that the obfuscated code 'calls' functions by pushing the address of the function to call on to the stack and then uses the 'ret' instruction to transfer execution flow.

1. Call GetTickCount()
2. Call srand()
  1. This will be the function pointer xor key.
3. Call SetServiceStatus()
4. unxor the psapi.dll string
5. Call LoadLibrary(psapi.dll)
6. Call GetProcAddress(EnumProcesses)
7. Call GetProcAddress(GetModuleFileNameExA)
8. Call GetProcAddress(GetModuleInformation)
9. unxor the iphlpapi.dll string
10. Call LoadLibrary(iphlpapi.dll)
11. unxor the GetAdaptersInfo string
12. Call GetProcAddress(GetAdaptersInfo)
13. unxor the kernel32.dll string
14. Call LoadLibrary(kernel32.dll)
15. unxor the IsWow64Process string
16. Call GetProcAddress(IsWow64Process)
17. unxor the OpenProcess string
18. Call GetProcAddress(OpenProcess)
19. unxor the CloseHandle string
20. Call GetProcAddress(CloseHandle)
21. unxor the VirtualQueryEx string
22. Call GetProcAddress(VirtualQueryEx)
23. unxor the DeviceIoControl string
24. Call GetProcAddress(DeviceIoControl)
25. unxor the CreateFileA string
26. Call GetProcAddress(CreateFileA)
27. unxor the ReadProcessMemory string
28. Call GetProcAddress(ReadProcessMemory)
29. unxor the Sleep string
30. Call GetProcAddress(Sleep)
31. Call LoadLibrary(ntdll.dll)
32. Call GetProcAddress(NtGetContextThread)
33. Call .text:00407826 - which adjusts its privilege level by setting:
  1. SeDebugPrivilege
  2. SeLoadDriverPrivilege
  3. SeSecurityPrivilege
  4. SeProfileSingleProcessPrivilege
  5. SeSystemEnvironmentPrivilege
34. Call .text:0041470D - This opens %SYSTEMPATH%\LogFiles\PunkBuster\PnkBstrB.log for writing.
35. Call GetCurrentProcess
36. Call IsWow64Process
37. Call .text:00411F35 - which is another 'ret' instruction to .data:0043F604 (this pushes a 'command' on the stack and jmps back into obfuscated code)
38. Call .text:0040A7A7 - which sets the 'dwLastRecvTickCount' variable with the result of GetTickCount().
39. Call .text:0040114E - which does WSAStartup
40. Call .text:00415636 - which does setsockopt
41. Call .text:00415600 - which does htons()
42. Call .text:00415606 - which does inet_addr()
43. Call .text:00415630 - which does bind()
44. Call .text:0040112b - which sets ioctlsocket
45. Call .text:00414101 - which sets registry keys for the service and generates the session key, or nonce for pbcl communications.

Enter Loop which continuely calls:
GetCurrentProcess, GetPriorityClass, GetCurrentThread, GetThreadPriority, .text:004120db (which returns 1)

It will continue to loop until a command packet is received. If it does not receive any communications after a certain number of seconds elapse, it will delete the service and exit.

### String Obfuscation
Strings in PnkBstrB are encoded by using an xor key made up of five bytes. Each byte of this key is (seemingly?) randomly chosen for each string. The bytes for version 1036 can be found at: 00423044-00423048.
![String Decoder Bytes](images/pnkbstrb_string_obfusc_key.png)
 
Each string is given it's own function which the application calls, then gets a pointer to the decoded string upon return. By using the below IDA script it is possible to automate PnkDecode to load the exe as a library, call the functions and decode the strings. Note that PnkBstrB is non-relocatable so it must be loaded at the base address of 0x00400000.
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

### Function Pointer Obfuscation
A significant amount of 'sensitive' functions are dynamically resolved by using LoadLibrary and GetProcAddress. Additionally, these look ups are called from with in the obfuscated code block found in the .reloc section. Every time the application starts, a random number is generated by using GetTickCount() as the seed. The result of a call from srand is stored is stored at 0x0042858C and used as the function xor key for encrypting/decrypting function pointers. After these functions are looked up, they are immediately xor'd with the key that was generated, storing the result as variables in two areas of the .data section. Prior to calling the function they are un-xor'd called, then re-xor'd. Here is an example of a call to the CloseHandle Win32API function.

![CloseHandle xor Call](images/xor_func_ptr.png)

List of obfuscated function pointers:
* .data:00428D3C     [LoadLibrary](http://msdn.microsoft.com/en-us/library/windows/desktop/ms684175(v=vs.85\).aspx)
* .data:00428D40     [GetProcAddress](http://msdn.microsoft.com/en-us/library/windows/desktop/ms683212(v=vs.85\).aspx)
* .data:00428D44     [Sleep](http://msdn.microsoft.com/en-us/library/windows/desktop/ms686298(v=vs.85\).aspx)
* .data:00428D48     [IsWow64Process](http://msdn.microsoft.com/en-us/library/windows/desktop/ms684139(v=vs.85\).aspx) - Only called from obfuscated code
* .data:00428D4C     [VirtualQueryEx](http://msdn.microsoft.com/en-us/library/windows/desktop/aa366907(v=vs.85\).aspx)
* .data:00428D50     [CloseHandle](http://msdn.microsoft.com/en-us/library/windows/desktop/ms724211(v=vs.85\).aspx)
* .data:00428D54     [OpenProcess](http://msdn.microsoft.com/en-us/library/windows/desktop/ms684320(v=vs.85\).aspx)
* .data:00428D58     [EnumProcesses](http://msdn.microsoft.com/en-us/library/windows/desktop/ms682629(v=vs.85\).aspx)
* .data:00428D5C     [EnumProcessModules](http://msdn.microsoft.com/en-us/library/windows/desktop/ms682631(v=vs.85\).aspx)
* .data:00428D60     [GetModuleFileNameExA](http://msdn.microsoft.com/en-us/library/windows/desktop/ms683198(v=vs.85\).aspx)
* .data:00428D64     [GetModuleInformation](http://msdn.microsoft.com/en-us/library/windows/desktop/ms683201(v=vs.85\).aspx)
* .data:00428D68     [OpenProcessToken](http://msdn.microsoft.com/en-us/library/windows/desktop/aa379295(v=vs.85\).aspx)
* .data:00428D6C     [LookupPrivilegeValueA](http://msdn.microsoft.com/en-us/library/windows/desktop/aa379180(v=vs.85\).aspx)
* .data:00428D70     [AdjustTokenPrivileges](http://msdn.microsoft.com/en-us/library/windows/desktop/aa375202(v=vs.85\).aspx)
* .data:00428D74     [ReadProcessMemory](http://msdn.microsoft.com/en-us/library/windows/desktop/ms680553(v=vs.85\).aspx)
* .data:00428D78     [DeviceIoControl](http://msdn.microsoft.com/en-us/library/windows/desktop/aa363216(v=vs.85\).aspx)
* .data:00428D7C     [CreateFile](http://msdn.microsoft.com/en-us/library/windows/desktop/aa363858(v=vs.85\).aspx)
* .data:00428D80     [ZwGetContextThread](http://msdn.microsoft.com/en-us/library/windows/desktop/ms679362(v=vs.85\).aspx)
* .data:00428D84     [GetAdaptersInfo](http://msdn.microsoft.com/en-us/library/windows/desktop/aa365917(v=vs.85\).aspx)
* .data:0042E05C     [GetModuleInformation](http://msdn.microsoft.com/en-us/library/windows/desktop/ms683201(v=vs.85\).aspx)

### Protocol Communication 
Similar to PnkBstrA.exe, all commands are null terminated strings. However, PnkBstrB.exe utilizes a session id and is appended to the command character prior to the command arguments. An example packet dump of some commands can be seen here (note the 'e' command is the decrypted result):
```
====client.0====
61 62 31 65 61 65 64 61  39 00             ab1eaeda 9.

====server.0====
61 65 37 65 65 64 38 61  38 00             ae7eed8a 8.

====client.1====
68 39 65 30 36 63 36 34  66 00             h9e06c64 f.

====server.1====
68 46 45 33 36 45 42 34  36 41 37 45 31 32 35 31 hFE36EB4 6A7E1251
41 42 35 45 39 46 39 35  31 31 44 44 44 45 34 33 AB5E9F95 11DDDE43
34 00                              4.

====client.2====
65 65 37 65 65 64 38 61  38 20 6C 36 30 30 20 43 ee7eed8a 8.l600.C
3A 5C 55 73 65 72 73 5C  64 6F 6E 6B 73 5C 41 70 :\Users\ donks\Ap
70 44 61 74 61 5C 4C 6F  63 61 6C 5C 50 75 6E 6B pData\Lo cal\Punk
42 75 73 74 65 72 5C 42  46 50 34 46 5C 70 62 5C Buster\B FP4F\pb\
50 6E 6B 42 73 74 72 4B  2E 73 79 73 00       PnkBstrK .sys.
```

When communications are first established between the pbcl.dll module and PnkBstrB an initial handshake value (which changes for each version) is passed from the client to the server. For v2.304 BFP4F the initial value is b1eaeda9. This value is sent along in the 'a' command. The server then responds with a session id / nonce value which both will use for encrypting transmissions. This nonce is generated from the routine found at .text:00414101 using [Mersenne Twister](http://en.wikipedia.org/wiki/Mersenne_twister) with GetTickCount() as the seed value.

The client reads in this nonce value and runs it through the following equation: 
```c
DWORD response = 0x6EA383A * nonce - 0x270B0FC1;
```

The client will then respond to the server with the 'h' command, requesting a hash from the server using the result from the above equation. Provided the client's response is valid, it proceeds to generate a hash. For generating the hash, the following algorithm is used:
```c
DWORD val = 0x24A7AC37 - 0x345A59E0 * *(_DWORD *)nonce;
global_randop = 0x24A7AC37 - 0x345A59E0 * *(_DWORD *)rand_number_session_key;
pb_strcpy_with_itoa(&buf, 200, 0xCBA5A620);
pb_strcpy_with_itoa(&buf, 200, val);
pb_strcpy_with_itoa(&buf, 200, 0x24A7AC37);
pb_memcpy(&buf, 200, "BFP4F");
pb_strcpy_with_itoa(&buf, 200, 0xA148F6AA);
pb_strcpy_with_itoa(&buf, 200, rand_number_session_key);
pb_strcpy_with_itoa(&buf, 200, 0x1989A54D);
pb_strcpy_with_itoa(&buf, 200, 0xB1EAEDA9);
pb_strcpy_with_itoa(&buf, 200, 0xD8F4F03F);
return buf;
...
md5sum(&buf); // run md5sum on the generated buffer
pb_sendto_buf(s, &buf, ...); // send the 'h' command response 
```
This results in a hash that looks something like: hFE36EB46A7E1251AB5E9F9511DDDE434.

From this point forward, the 'e' command is used for the majority of communications. The 'e' command is in the following format: e&lt;nonce&gt; &lt;encrypted_communications&gt;.

#### Protocol Encryption
Even Balance elected to create custom stream ciphers for encrypting their UDP based communications between the pbcl.dll and the PnkBstrB.exe service. Client to Server uses one algorithm, and Server to Client uses another. 

Both are simple addition/subtraction operations which disregard overflows. All 'byte' variables shown in the below algorithms are INT8 (signed char) values. What is interesting is that the algorithm depends on the buffers size as it is xor'd with the initial key. Where they came up with this algorithm is beyond me, it is crazy.

#### Client To Server Encryption/Decryption Routine (in C)
```c
rand_number_session_key = MT(GetTickCount());
gRandop = 0x24A7AC37 - 0x345A59E0 * rand_number_session_key;
iv_key = gRandop ^ (unsigned int)buf_len;
key = iv_key;
for (idx = 0; idx < buf_len; idx++)
{
	key = (key * 0x24cd) + 1;
	sub_byte = LOBYTE(key >> 2);
	sub_byte = (13 * sub_byte);
	add_byte = LOBYTE(idx) + 0x43;
	add_byte = (0xef * add_byte);

	if (encrypt_decrypt_flag == ENCRYPT)
	{
		buf[idx] = buf[idx] - (add_byte - sub_byte);
	}
	else
	{
		buf[idx] = buf[idx] + (add_byte - sub_byte);
	}
}
```

#### Server To Client Encryption/Decryption Routine (in C)
```c
rand_number_session_key = MT(GetTickCount());
gRandop = 0x24A7AC37 - 0x345A59E0 * rand_number_session_key;
iv_key = gRandop ^ (unsigned int)buf_len;
key = iv_key;

for (idx = 0; idx < buf_len; idx++)
{
	key = (key * 0x24cd) + 1;
	sub_byte = LOBYTE(key >> 2);
	sub_byte = (13 * sub_byte);

	add_byte = LOBYTE(idx);
	add_byte = (0x11 * add_byte);
	add_byte = sub_byte + add_byte;
	if (encrypt_decrypt_flag == ENCRYPT)
	{
		buf[idx] = buf[idx] + (add_byte + 0x73);
	}
	else
	{
		buf[idx] = buf[idx] - (add_byte + 0x73);
	}
}
```

#### Sub-Crypt Routine (in C#)
This routine is used for encoding and decoding various s sub commands (and possibly others). That's right, PunkBuster encapsulates commands in two different encryption algorithms. The key is retrieved by the client by calling the 'sc' command. The response is a DWORD value that needs to be added to the length of the data to be encoded/decoded.
```C#
        protected UInt32 sub_key = ...sc command response dword...
        public byte[] sub_crypt(byte[] input, int length)
        {
            int idx = 0;
            int i = 0;
            byte new_val;
            for (i = (int)sub_key + length; idx < length; ++idx)
            {
                i = 0x24CD * i + 1;
                new_val = input[idx];
                new_val += (byte)(i >> 2);
                input[idx] = new_val;
            }
            return input;
        }
```

#### MD5 Initialization Constants Modification
PunkBuster slightly modified how the MD5 initialization constants are initialized, which can drastically change the resultant hash value. When hashing data, certain functions will pass a 'modifier' value to the MD5Init() function. Here is an example of normal MD5 Initialization versus PunkBusters modified one.

<table>
<thead>
<tr>
<th align="left">Original MD5Init</th>
<th align="left">PunkBusters MD5Init</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">

```c
void MD5Init (MD5_CTX *mdContext)
{
	mdContext->i[0] = mdContext->i[1] = (UINT4)0;

	/* Load magic initialization constants.
	*/
	mdContext->buf[0] = (UINT4)0x67452301;
	mdContext->buf[1] = (UINT4)0xefcdab89;
	mdContext->buf[2] = (UINT4)0x98badcfe;
	mdContext->buf[3] = (UINT4)0x10325476;
}
```

</td>
<td align="left">

```c
void CustomMD5Init(MD5_CTX *mdContext, int modifier)
{
	mdContext->i[0] = mdContext->i[1] = (UINT4)0;

        /* Load magic initialization constants.
	*/
	mdContext->buf[0] = 11 * modifier + (UINT4)0x67452301;
	mdContext->buf[1] = 71 * modifier + (UINT4)0xefcdab89;
	mdContext->buf[2] = 37 * modifier + (UINT4)0x98badcfe;
	mdContext->buf[3] = 97 * modifier + (UINT4)0x10325476;
}
```

</td>
</tr>
</tbody>
</table>

### Commands

| Major Command  | Description  | Sender | Example Command/Response  |
| :------- |:-------------| :-----| :-----|
| a        | Initial handshake | Client | Input: ab1eaeda9<br>Output: a&lt;session_id&gt; |
| a        | Nonce Challenge | Server | Input: a&lt;session_id&gt;<br>Output: h&lt;response&gt; |
| h        | Nonce response + request hash | Client | Input: h&lt;response&gt;<br>Output: h&lt;hash&gt; |
| h        | Server generated hash response | Server | Input: h&lt;hash&gt;<br>Output: e&lt;start comms&gt; |
| e        | Generic command and response command, see sub-commands | Server &amp; Client | |
| v        | Return the version information back to client as a string. | Client | Input: v<br>Output: 2304 | L        | Attempt to load the pnkbstrk.sys driver (x86 only!) | Client | Input: L ??? |

The below table represents all minor commands, these are all encrypted and are a subset of the 'e' major command.

#### e sub-commands
| 'e' Sub-Commands | Description  | Sender | Example Command/Response  |
| :------- |:-------------| :-----| :--------------------------------------------|
| 1        | ??? | Client | ??? |
| a        | Update PnkBstrA.exe | Client | ??? |
| p        | ??? | Client | ... |
| q        | Another command sub-system | Client &amp; Server | ... |
| s        | Another command sub-system | Client | ... |
| u        | Unload PnkBstrB.exe (stops/uninstalls the service)| Client |  Input: u |
| l        | Load the pnkbstrk.sys driver and install it as a service | Client | Input: l&lt;pid_base10&gt;C:\%USER%\%APPDATA%\Local\PunkBuster\BFP4F\pb\PnkBstrK.sys |

####q sub-commands
| 'q' Sub-Commands | Description  | Sender | Example Command/Response  |
| :------- |:-------------| :-----| :--------------------------------------------|
| c | Sends game pid, address of suspected hack sigs in the game process, MT init values and more. | Client | Input: qc4&lt;X&gt; &lt;game pid_base16&gt; 599605bc 1f1340e7 45b06266 3e570e22 226f3db1 227a9658 6780 |
| h | Get a custom md5 hash of physical drives and adapter mac addresses | Client | Input: qh<br>Output: hsaXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX taXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX mXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX |
| qP | ??? | Client | ??? |
| qM | ??? | Client | ??? |

#####qc
One of the more important commands that the client sends to the PnkBstrB service. It contains a number of parameters that are used by the service as well as for use in other commands. Of most interest is the second to last parameter which contains the address of the ???. These patterns appear to be changed/updated on a regular basis. The pid parameter sent as a parameter is also used in the Windows ServiceStatus loop, once set, it constantly polls the process by calling OpenProcess(..., game_pid) and verifying it is alive, then immediately calls close handle once complete. If it is closed a variable containing the run state is set to signify the game is no longer running.

This command also initiates scanning processes. A call from with in the obfuscated code calls EnumProcesses to get a list of currently running processes. After which it loops over each pid attempting to OpenProcess it. If it succeeds, it closes the handle and continues to the next pid. After it has iterated over all processes, it begins looking into each process in more depth.

OpenProcess is called to get a handle to each previously successfully opened process. It calls EnumProcessModules and VirtualQueryEx for each process that was successfully opened. During testing it appears if these calls fail, it will move on to scanning the game process's memory. 

First it gets a handle to the game pid, then gets an address of a page of memory by calling VirtualQueryEx. For each page of memory it is able to open, it will call ReadProcessMemory reading 4096 bytes and then jumps into obfuscated code. It continues to do this for all available memory of the game process, incrementing by 4096 bytes for each read. TODO: Document what it does after it reads. 


    
Given the request of:
qc45 c6c 599605bc 1f1340e7 45b06266 3e570e22 226f3db1 227a9658 6a80

* 45 - Possibly the version of patterns, seems to update/change when the patterns are updated. 
* c6c - Game pid in base 16
* 599605bc = Appears to be a random value for modifying various Mersenne Twister values.
* 1f1340e7 = 1F1340E7  0B980C90  .˜ (easyweb?))) 0B980C90 = (shader info?)
* 45b06266 = 45B06266  00000000  ..
* 3e570e22 = 3E570E22  36CE36CE  㛎㛎 (???)
* 226f3db1 = pbcl.dll .data section (initially null)
* 227a9658 = &lt;p&gt; ... &lt;/p&gt; suspected hack signatures? Value is used in a ReadProcessMemory request as the base address parameter for copying the hack signatures to PnkBstrB.
* 6780 = Size of memory to read for ReadProcessMemory request. This is used in other commands such as the '1' command. As well as reading the suspected hack signatures.

#####qh
The qh command is used for grabbing the hard drive device ids and network interface mac addresses. Depending on the type of drive, various identifiers will be prepended to the hash values.
* t - ???
* s - ???
* a - Seems to occur when it is not possible to get the ID. Reproducible by running PnkBstrB.exe in VMWare. Interestingly, it will return an empty hash of: hsa000000000000000000000000000000 and ta000000000000000000000000000000

TODO: Explain modification of md5 hashing algorithm to use a modifier.

#####qqP
This command 

####p sub-commands
| 'p' Sub-Commands | Description  | Sender | Example Command/Response  |
| :------- |:-------------| :-----| :--------------------------------------------|
| ??? | ??? | Client | ??? |

####s sub-commands
Note that all s sub-commands that contain a '?' utilize yet another cipher. Any data after the ? is to be encrypted with the 'sub-crypt' cipher detailed here TODO PUT HERE.

| 's' Sub-Commands | Description  | Sender | Example Command/Response  |
| :------- |:-------------| :-----| :--------------------------------------------|
| c | Returns yet another encryption key to caller used in decrypting additional data | Client | Input: sc<br>Output: z &lt;rand dword&gt; |
| ?v | Returns various information about PnkBstrB and what it currently knows about | Client | Input: s?v<br>Output: v ac4 6 2 2 BFP4F 2304 gamepid=0x0 0 0 0 |  
| ?p | First request returns total number of processes, subsequent requests return pid, size of image and module name | Client | Input:s?p<br>Output: p pids=136 |
| ?m | First request returns total number of modules for game process, subsequent requests return module base, size, and path | Client | Input:s?m<br>Output: m 23Modules for pid 0xfd8 0 |
| ?b | Return or search all memory pages mapped by the target pid. | Client | Input: s?b 4 cc cc cc cc<br>
Output: b<br>
x4 cc cc cc cc<br>
14. 446000(350000) a000 4 {0 0}<br>
 ^ 44fa18<br> |
| ?B | Return information on modules that match a provided path | Client | Input:s?B C:\path\<br>Output: 2. 400000 101000 [C:\path\pbcl.dll]... |
| ?n | Unknown command | Client | Input: s?e &lt;unk&gt; &lt;unk&gt; &lt;len&gt; &lt;bytes to match?&gt;<br>Output: b<br>x1 cc<br>
. |
| ?e | Unknown command | Client | Input: s?e &lt;unk&gt; &lt;unk&gt; &lt;len&gt; &lt;bytes to match?&gt;<br>Output: b<br>x1 cc<br>
. |
| ?c | Unknown command | Client | Input: s?c<br>Output: c |
| ?f | ???? | Client | |
| ?a | ???? | Client | |
| ?s | ???? | Client | |
| ?d | ???? | Client | |

#####sc command
This command is used to extract another key value from PnkBstrB. This key is used for encoding/decoding requests and responses for the s command (and possibly others). See Sub-Crypt Routine (in C#) for more details.

#####s?v command
This command is used to gather information about the current running PnkBstrB service and various properties and values. Example response:<br>
v 1590 6 2 2 BFP4F 2304 gamepid=0x0 0 0 0
* v - the start of the response data
* 1590 - PnkBstr pid
* 6 - VersionInformation.dwMajorVersion
* 2 - VersionInformation.dwMinorVersion
* 2 - VersionInformation.dwPlatformId
* BFP4F - The game that is PnkBstrB is servicing
* 2304 - The version of PnkBstrB running
* gamepid=0x&lt;pid&gt; - The pid of the game. This is usually given to the PnkBstrB service from the client using various commands
* 0 - Value of dword_428DA8 TODO: Figure out what this value is
* 0 - Value of dword_428D00 TODO: Figure out what this value is
* 0 - Value of dword_428D04 TODO: Figure out what this value is

#####s?p command
The s?p command is used for gaining the entire system's list of current running PIDs. The first command is used to get the number of processes. Subsequent requests will force PnkBstrB to return various information about the process, such as the executable name, size of the image and the pid.

Request 1:<br>
Input: s?p<br>
Output: p pids=136<br>
<br>
Request 2:<br>
Input: s?p<br>
Output: p 9. pid=0x34c 63000 C:\Program Files (x86)\NVIDIA Corporation\3D Vision\nvSCPAPISvr.exe

If for some reason it can not get module information the result of a GetLastError value is used instead:
Output: p 10. pid=0x378 12b 299<br>
LastErrorValue: (Win32) 0x12b (299) - Only part of a ReadProcessMemory or WriteProcessMemory request was completed.

#####s?m command
The s?m command is used by PunkBuster to enumerate all of the loaded modules in the provided pid. If the first request does not contain a pid, it uses the value of the game pid that came from the qc command or the load command. Subsequent requests will return the module number, base address, size of the module and the module path.
<br>
Request 1:<br>
Input: s?m<br>
Output: m 23Modules for pid 0xfd8 0 <br>
Note this pid came from a previous qc command. The 0 after the pid is the result of GetLastError (if one occurred it should be non-zero)<br>
<br>
Request 2:<br>
Input: s?m<br>
Output: m 0. base=0x800000 size=0x1b000 c:\tools\FakeBFP4F.exe <br>
<br>

#####s?b command
The s?b command with no parameters returns a list of all memory pages mapped by the provided pid, or the game pid that was sent during the qc or load commands. Each page is returned with various information. The address the page starts at, if it spans page boundaries (will show up enclosed in paranthesis), the page size, and the access permissions of the page.
<br>Example responses:<br>
```
35. 760000 101000 [C:\GitHub\Sync\idbs\pbcl.dll]
35. 760000 1000 2
36. 761000(760000) 5d000 20
37. 7be000(760000) 5000 2
38. 7c3000(760000) 1000 4
39. 7c4000(760000) 48000 8
40. 80c000(760000) 3000 4
41. 80f000(760000) 2000 8
42. 811000(760000) 15000 4
43. 826000(760000) 3b000 80
45. 880000 1b000 [c:\GitHub\Sync\tests\FakeBFP4F\Debug\FakeBFP4F.exe]
```
From index 35, we have two responses, one is contains the base address, size and module name. The second is base address of the page (PE header in this case) and page access permissions. Values for permissions are as follows:<br>
- 2 = Read<br>
- 4 = Read Write<br>
- 8 = RW CopyOnWrite<br>
- 20 = Read Executable<br>
- 80 = RWE CopyOnWrite<br>
- 104 = Guarded page<br>

Passing parameters to the s?b command allows you to search for specific bytes in memory. It follows the format: s?b <len> <byte1> <byte2> <byte3>. It is assumed that this is done for pattern matching.

Request:<br>
```
Input: s?b 4 cc cc cc cc
Output: b
x4 cc cc cc cc
14. 446000(350000) a000 4 {0 0}
 ^ 44fa18
36. 760000 101000 [C:\GitHub\Sync\idbs\pbcl.dll]
36. 761000(760000) 5d000 20 {56 8b}
 ^ 7ae712
38. 7c3000(760000) 63000 4 {0 0}
 ^ 80e763
43. 880000 1b000 [c:\GitHub\Sync\tests\FakeBFP4F\Debug\FakeBFP4F.exe]
43. 891000(880000) 4000 20 {cc cc}
 ^ 891000
71. 63710000 123000 [C:\Windows\WinSxS\x86_microsoft.vc90.debugcrt_1fc8b3b9a1e18
e3b_9.0.21022.8_none_96748342450f6aa2\MSVCR90D.dll]
71. 63711000(63710000) 110000 20 {a2 4b}
 ^ 6374aa8f
72. 63821000(63710000) 7000 4 {94 26}
 ^ 6382474b
76. 63840000 d6000 [C:\Windows\WinSxS\x86_microsoft.vc90.debugcrt_1fc8b3b9a1e18e
3b_9.0.21022.8_none_96748342450f6aa2\MSVCP90D.dll]
76. 63841000(63840000) ca000 20 {8f 4e}
 ^ 638472ec
106. 74ac0000 1c000 [C:\Windows\SYSTEM32\SspiCli.dll]
106. 74ac1000(74ac0000) 15000 20 {0 0}
 ^ 74ac321c
111. 74af0000 ac000 [C:\Windows\SYSTEM32\RPCRT4.dll]
111. 74af1000(74af0000) 9c000 20 {90 90}
 ^ 74b09ced
.
```
The above demonstrates PnkBstrB will scan all memory pages, returning the memory page that had the bytes, along with the exact address that the match was found at. You'll also notice that it returns the first two bytes of the page encapsulated in brackets. A ^ &lt;address&gt; denotes the exact address the bytes searched were found at. A period denotes that all results have been returned.

#####s?B command
This command is similar to the sb command but allows you to only return information for modules that match a path.
```
Input: s?B C:\GitHub\
Output: b
2. 400000 101000 [C:\GitHub\Sync\idbs\pbcl.dll]
2. 400000 1000 2
3. 401000(400000) 5d000 20
4. 45e000(400000) 5000 2
5. 463000(400000) 49000 8
6. 4ac000(400000) 3000 4
7. 4af000(400000) 2000 8
8. 4b1000(400000) 15000 4
9. 4c6000(400000) 3b000 80
55. 1330000 1b000 [C:\GitHub\Sync\tests\FakeBFP4F\Debug\FakeBFP4F.exe]
55. 1330000 1000 2
56. 1331000(1330000) 10000 40
57. 1341000(1330000) 4000 20
58. 1345000(1330000) 2000 2
59. 1347000(1330000) 2000 4
60. 1349000(1330000) 2000 2
.
```

#####s?e command
Unknown command In the format: s?e &lt;unk&gt; &lt;unk&gt; &lt;len&gt; &lt;bytes to match?&gt;