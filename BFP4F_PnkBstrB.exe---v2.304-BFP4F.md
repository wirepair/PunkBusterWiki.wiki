# PnkBstrB
Unlike PnkBstrA, this service's primary purpose is for interacting with the Operating System and the game which installed it. The service is a single non-relocatable executable. It is quite invasive as it runs as a SYSTEM level process and contains routines to scan all 32-bit processes memory space. It employs simple obfuscation techniques to hide strings and API function addresses from memory or static analysis tools. It also contains obfuscated code hidden in the .reloc section of the executable.

## High Level View of What PnkBstrB Can and Does
- Binds to the local interface only
- Enumerate all running processes
- Enumerate all modules and memory pages of every process it can open (32-bit only)
- Extracts hard drive serial device Id's and Adapter mac addresses, only returns a custom hash of each device, not the actual device Ids themselves
- Scans all mapped memory pages of all 32-bit processes
- Extract data from any running process, and return it to calling client. (While possible, this has not been observed).
- Search for data in any running process and return it's exact location.
- Load and execute drivers that are signed with Even Balance's code signing certificate.
- Search memory of any 32-bit process for custom signatures. See the [Patterns](https://github.com/wirepair/PunkBusterWiki/wiki/BFP4F_Patterns) page for the list of current signatures.
- Update PnkBstrA.exe provided the exe is signed with Even Balance's code signing certificate.
- Stop (itself) the PnkBstrB service.
- Create custom hashes of (queried) files and send the hashes back to the client.
- Communicate with PnkBstrK.sys driver via IOCTLs (only if running in 32-bit OSs).

## What PnkBstrB Does Not Do
- Communicate directly with Even Balance's servers.
- Bind its UDP communication socket to an interface accessible to the network.
- Read files from the file system and send their contents to the client.

## PnkBstrB Service Details
Unlike PnkBstrA which is completely unprotected, PnkBstrB employs many anti-debugging tricks. Upon service start, it immediately jumps into the obfuscated code segment. PnkBstrB starts and binds a UDP socket on port 45301 and waits for commands from the client. If it does not receive commands within a limited time frame, it will exit. This UDP socket is the primary method of communication between the OS and the game client. If the system is running a 32-bit OS, it will load and an additional driver PnkBstrK.sys, create a named pipe for communications and pass certain messages from the game client to the driver via IOCTLs. 

## PnkBstrB Anti-Analysis Tricks

### Code Obfuscation
It is assumed that Even Balance implemented their own code obfuscation. A significant number of sensitive operations executed by PnkBstrB are done with in this segment of code. It is located in the .data and .reloc sections of the executable. It appears to have a custom command system where prior to calling into the obfuscated code, a specific value is pushed and then it jmp's into the obfuscated segment. 

![Obfuscated Commands](images/obfusc_jmp_commands.png)

#### Initial instructions
While the obfuscated code has not been fully analyzed, a method of logging all writes and calls to give an idea of what functionality is executed. Using this method, enough information is gleaned to understand what actions are being taken by the obfuscated blocks without fully reverse engineering them. The [Ninko](https://github.com/wirepair/Ninko) PIN tool was developed to watch for any writes to the data section, as well as any calls that are made from within the obfuscated code range, located between (0x0042E330-0x00443E78) to the outside, non-obfuscated code. 

Note that the obfuscated code 'calls' functions by pushing the address of the function to call on to the stack then uses the 'ret' instruction to transfer execution flow.

The startup process is as follows:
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
45. Call .text:00414101 - which sets registry keys for the service and generates the session key, or nonce value used in communicating with the pbcl.dll.

Finally, it enters a loop which continually calls:
GetCurrentProcess, GetPriorityClass, GetCurrentThread, GetThreadPriority, .text:004120db (which returns 1)

It will continue to loop until a command packet containing the game pid is received. If it does not receive any communications after a certain number of seconds elapse, it will delete the service and exit.

### String Obfuscation
Strings in PnkBstrB are encoded by using an xor key made up of five bytes. Each byte of this key is seemingly randomly chosen for each string. The bytes for version 2.304 can be found at: 00423044-00423048.
![String Decoder Bytes](images/pnkbstrb_string_obfusc_key.png)
 
Each string is given its own function which the application calls, then gets a pointer to the decoded string upon return. By using the below IDA script it is possible to automate [PnkDecode](https://github.com/wirepair/PnkTools) to load the exe as a library, call the functions and decode the strings. Note that PnkBstrB is non-relocatable so it must be loaded at the base address of 0x00400000 (hence the loop).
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
A significant amount of 'sensitive' functions are dynamically resolved by using LoadLibrary and GetProcAddress. Additionally, these look ups are called from with in the obfuscated code block found in the .reloc section. Every time the application starts, a random number is generated by using GetTickCount() as the seed. The result of the call from srand is stored is stored at 0x0042858C and used as the function xor key for encrypting/decrypting function pointers. After these functions are looked up, they are immediately xor'd with the key that was generated, storing the result as variables in two areas of the .data section. Prior to calling the function they are un-xor'd called, then re-xor'd. Here is an example of a call to the CloseHandle Win32API function.

![CloseHandle xor Call](images/xor_func_ptr.png)

List of obfuscated function pointers:
* .data:00428D3C     [LoadLibrary](http://msdn.microsoft.com/en-us/library/windows/desktop/ms684175(v=vs.85\).aspx)
* .data:00428D40     [GetProcAddress](http://msdn.microsoft.com/en-us/library/windows/desktop/ms683212(v=vs.85\).aspx)
* .data:00428D44     [Sleep](http://msdn.microsoft.com/en-us/library/windows/desktop/ms686298(v=vs.85\).aspx)
* .data:00428D48     [IsWow64Process](http://msdn.microsoft.com/en-us/library/windows/desktop/ms684139(v=vs.85\).aspx) 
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
Similar to PnkBstrA.exe, all commands are null terminated strings sent over UDP. However, PnkBstrB.exe utilizes a session id and is appended to the command character prior to the command arguments. An example packet dump of some commands can be seen here (note the 'e' command is the decrypted result):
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

When communications are first established between the pbcl.dll module and PnkBstrB, an initial handshake value (which changes for each version) is passed from the client to the server. For v2.304 BFP4F the initial value is b1eaeda9. This value is sent along in the 'a' command. The server then responds with a session id / nonce value which both will use for encrypting transmissions. This nonce is generated from the routine found at .text:00414101 using [Mersenne Twister](http://en.wikipedia.org/wiki/Mersenne_twister) with GetTickCount() as the seed value.

The client reads in this nonce value and runs it through the following equation: 
```c
DWORD response = 0x6EA383A * nonce - 0x270B0FC1;
```

The client will then respond to the server with the 'h' command, requesting a hash from the server using the result from the above equation. Provided the client's response is valid, it proceeds to generate a session hash. For generating the hash, the following algorithm is used:
```c
DWORD val = 0x24A7AC37 - 0x345A59E0 * nonce;
global_randop = 0x24A7AC37 - 0x345A59E0 * rand_number_session_key;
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
Even Balance elected to create custom ciphers for encrypting their UDP based communications between the pbcl.dll and the PnkBstrB.exe service. 

These ciphers use simple addition, subtraction, multiplication, and division operations which disregard overflows. All 'byte' variables shown in the below algorithms are INT8 (signed char) values. What is interesting is that the algorithm depends on the buffers size as it is xor'd with the initial key. Where they came up with this algorithm is beyond me, it is crazy.

At first it was assumed since the algorithms look different that they were calculating differently. It turns out both algorithms shown below result in the same plaintext to ciphertext translations.

#### (1) Server and Client Encryption/Decryption Routine (in C)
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

#### (2) Server and Client Encryption/Decryption Routine (in C)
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
This routine is used for encoding and decoding various s sub commands. The key is retrieved by the client by calling the 'sc' command. The response is a DWORD value that needs to be added to the length of the data to be encoded/decoded.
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
<pre>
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
</pre>
</td>
<td align="left">
<pre>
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
</pre>
</td>
</tr>
</tbody>
</table>
After doing some initial research, it appears that Even Balance has published the source to these modifications. You can find their pbmd5 source at: http://www.evenbalance.com/downloads/pbmd5.cpp. Note that certain command responses are hashed with different modifiers.

### Commands

| Major Command  | Description  | Sender | Example Command/Response  |
| :------- |:-------------| :-----| :-----|
| a        | Initial handshake | Client | Input: ab1eaeda9<br>Output: a&lt;session_id&gt; |
| a        | Nonce Challenge | Server | Input: a&lt;session_id&gt;<br>Output: h&lt;response&gt; |
| h        | Nonce response + request hash | Client | Input: h&lt;response&gt;<br>Output: h&lt;hash&gt; |
| h        | Server generated hash response | Server | Input: h&lt;hash&gt;<br>Output: e&lt;start comms&gt; |
| e        | Generic command and response command, see sub-commands | Server &amp; Client | |
| v        | Return the version information back to client as a string. | Client | Input: v<br>Output: 2304 | | L        | Attempt to load the pnkbstrk.sys driver (x86 only!) | Client | Input: L ??? |

The below table represents all minor commands, these are all encrypted and are a subset of the 'e' major command.

#### e sub-commands
| 'e' Sub-Commands | Description  | Sender | Example Command/Response  |
| :------- |:-------------| :-----| :--------------------------------------------|
| 1        | Causes PnkBstrB.exe to do ReadProcessMemory with a supplied address to a pointer. | Client | Input: 1&lt;address&gt;<br>Output: 1&lt;encoded data&gt; |
| a        | Update PnkBstrA.exe | Client | ??? |
| p        | Pattern command, parameter includes the pattern data. | Client | Input: p&lt;p&gt;...pattern data...&lt;p&gt;<br>Output: Unknown/None. |
| q        | Command sub-system, deals with initialization values and hashes. | Client &amp; Server | (see q sub-command section) |
| s        | Command sub-system, deals with memory info and searching memory. | Client | (see s sub-command section) |
| u        | Unload PnkBstrB.exe (stops/uninstalls the service)| Client |  Input: u |
| l        | Load the pnkbstrk.sys driver and install it as a service | Client | Input: l&lt;pid_base10&gt;C:\%USER%\%APPDATA%\Local\PunkBuster\BFP4F\pb\PnkBstrK.sys |

#### 1 command
This command takes an address with in the game pid and causes the PnkBstrB service to read a DWORD value from it using ReadProcessMemory. 
 
#### q sub-commands
| 'q' Sub-Commands | Description  | Sender | Example Command/Response  |
| :------- |:-------------| :-----| :--------------------------------------------|
| c | Sends game pid, address of suspected hack sigs in the game process, MT init values and more. | Client | Input: qc&lt;XX&gt; &lt;game pid_base16&gt; 599605bc 1f1340e7 45b06266 3e570e22 226f3db1 227a9658 6780 |
| h | Get a custom md5 hash of physical drives and adapter mac addresses | Client | Input: qh<br>Output: hsaXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX taXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX mXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX |
| qP | Unknown (possibly) client server heartbeat or validation. See the qqP command section for details. | Client | Input: qqP 0a55613b0d...<br>Output: q&lt;xor encrypted response&gt;&lt;4 bytes&gt; |
| qM | This command appears to create custom hashes of arbitrary modules or ranges of memory with in a module. | Client | Input: qM \FakeBFP4F.exe 1000 0<br>Output: lPLFakeBFP4F.exe 1000 0 &#x7c;813B76C85A3AC9DD17ADBD6DBF64F6A6 |

##### qc
One of the most important commands that the client sends to the PnkBstrB service. It contains a number of parameters that are used by the service directly, as well as indirectly for other commands. Of most interest is the second to last parameter which contains the address of patterns. 

The pid value sent as a parameter is also used in the Windows ServiceStatus loop, once set, it constantly polls the process by calling OpenProcess(..., game_pid) and verifying it is alive, then immediately calls CloseHandle once complete. If the process is closed, a variable containing the run state is set to signify the game is no longer running and that the service should unload itself.

The qc command also initiates scanning processes. A call from within the obfuscated code calls EnumProcesses to get a list of currently running processes. After which it loops over each pid attempting to OpenProcess it. If it succeeds, it closes the handle and continues to the next pid. After it has iterated over all processes, it begins looking into each process in more depth.

OpenProcess is called to get a handle to each previously successfully opened process. It calls EnumProcessModules and VirtualQueryEx for each process that was successfully opened. During testing it appears if these calls fail, it will move on to scanning the game process's memory. 

First it gets a handle to the game pid by calling OpenProcess, then gets an address of a page of memory by calling VirtualQueryEx. For each page of memory it is able to open, it will call ReadProcessMemory reading 4096 bytes and then jumping into obfuscated code. It continues to do this for all available memory of the game process, incrementing by 4096 bytes for each read.  
  
Given the request of:
qc45 c6c 599605bc 1f1340e7 45b06266 3e570e22 226f3db1 227a9658 6a80

* 45 - The number of patterns (base 16) that exist at 227a9658 (2nd to last parameter value). 
* c6c - Game pid in base 16
* 599605bc = Appears to be a random value for modifying various Mersenne Twister values used in the p command and potentially other areas.
* 1f1340e7 = Unknown random number generated by client.
* 45b06266 = Random number generated by client used in generating the encrypted qqP value response.
* 3e570e22 = Unknown random number generated by client.
* 226f3db1 = Unknown value, but points to the pbcl.dll .data section (initially null) of the game pid.
* 227a9658 = &lt;p&gt; ... &lt;/p&gt; signatures. This value is used in a ReadProcessMemory request as the base address parameter for copying the signatures to PnkBstrB.
* 6a80 = Size of memory to read for ReadProcessMemory request.

##### qh
The qh command is used for extracting the hard drive device ids and network interface mac addresses. Depending on the type of drive, various identifiers will be pre-pended to the hash values.
* t - ???
* s - ???
* a - Seems to occur when it is not possible to get the ID. Reproducible by running PnkBstrB.exe in VMWare. Interestingly, it will return an empty hash of: hsa000000000000000000000000000000 and ta000000000000000000000000000000

For the psuedocode of this command please see the [Hardware Hashing Routine Page.](https://github.com/wirepair/PunkBusterWiki/wiki/BFP4F_HardwareHashRoutine)
##### qqP
At this time the purpose of this command is unknown. It is hypothesized that it is used as some sort of heartbeat or client side validation that the server is legitimate. The value used in this command is a number of varying hex strings. 
<br>
qqP values seen during analysis:
- 0a329766c2df69a71c3b32ac27abd9cd2de50082202eff40ad198e29446003dce543fe59017e8b04251102835a3e0de2f5c<br>7b86bacb24dbe7f436cdbaf0f1526f643b6545410d7440e39a26de3c45760d9f5961d286c5f168f3516d50ea86166e76f4c1cdc<br>9621adf367801f708269aaf5e73b0b8805ae488362b6b1962896bedd7314e1542e4b18eb6c38f7da0ba10edbfff9e00092e8a08<br>0886e7512c0d126c5b1cfb9e2ec6b720971e2f13ab0f142d93998bd8c12190c5f91363b9c6bf594e3a39ab73484c9a4ec9e82b2<br>c33421aac93b618df0b43f5a579fde2b10f050d7
- 0abd1ad4659f2469decaf29ae39a914abe5fd63ee0f0c6006ce94ed5f620c189a503ad19b33f4bbedcd1b5402afcc9aeb28<br>788056272f15849dd2bbf56cefbcec11654142abe9a1dbbff8707a6a6f11ebc8f46eed02036b05816be89f450263a95331dc99f<br>7bbb66b30b1ae90a262968a8a709d648b46f085320766357e858a38d3dc4ab04f8f3beab2fe9b7a3d561bca1bfc4a0c052a0603<br>a4a2e2dbe8a7de085557c8f93865030a347b08f1360991a92d76b8a38dcc7c21f47e605362ac5
- 0a55613b0d1398a54df943a825d7048afe9f1780203008409d188e184460f3dce542ef59f37a8b03151100845a420ae2f7d<br>bb859a8b23bac7f325bdba91e1520f143aa445414db44113aa25ee4c44660d9e6841d275c5f06883514cc0ea76166ec6e4c1ddc<br>960fb0f3556a1f616f69a9e5e73e0988f6a748835db69f96289cd1cd8a18e15a423308fb592607c207b7eadd11e0d70085e0b07<br>7757e6f0fd0bd20c595bcc3bcd9914cf897cae34c8ced53c12baca58c38070c757d3a51

It is unknown what these values are derived from. The server, upon receiving the qqP command immediately jumps into obfuscated code and xor's the string using an unknown cipher. There are a few interesting properties of the algorithm and the resultant cipher text. 
- It uses only the last 3 bytes of the 3rd random number from the qc command as some sort of initialization to the algorithm. 
- A four byte value is appended to the end of the cipher text. This value only changes if the last few bytes of the plaintext command are different, or the length is different.
- It appears to be meant to work only within the valid ascii range. Specifying values greater than 0x7f do not encode properly.
- You can send a variable sized input string and get back the resultant ciphertext with a 'q' value prepended and a four byte trailing value.
- Modifying a byte anywhere in the input stream does **NOT** modify the next byte in the ciphertext. This property verifies that the algorithm works on each byte independently.
- If the qqP command starts with an ascii 0 (0x30) that byte will be removed in the response. This is important to know when calculating the resultant xor byte keys when re-using to decode other commands.

To determine the bytes of the key, a client was written to send input strings with various values and length. To determine that the qc command's third parameter was used, each byte of the qc command's values were changed until the ciphertext response resulted in different values.
<br>
**Example:**
```
Send: qc45 {pid} 50769e7 3c3c150f 4d423f28 782f36a0 22073db1 00C496C8 6a80
(Note only f28 of 4d423f28 value is used in initializing the xor key stream.)
Send: qqP  1111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111 

Response:
71 3E FD EC 19 69 47 47  67 52 D9 3F F4 28 3D 26 q>...iGG gR.?.(=&
1F 47 20 4B 30 4D CA 81  B3 23 F2 10 9B CE AE 87 .G.K0M.. .#......
EF 4A 65 09 55 11 3F CF  89 44 F5 F2 4A FF 2E A9 .Je.U.?. .D..J...
B1 43 9D 67 D6 B7 C0 1D  67 E4 22 B1 C9 11 50 82 .C.g.... g."...P.
DB AD F3 46 C5 88 B7 12  00 69 C6 26 1A 5F EF 32 ...F.... .i.&._.2
79 95 62 4C 15 AF 4F 9E  F7 A8 D4 76 B5 94 0F BE y.bL..O. ...v....
AD 79 EC 6F 16 CA F2 4F  AD 74 E3 42 2D DC 0D 7B .y.o...O .t.B-..{
F3 BD 15 24 B7 6E 0C 3C  29 7E 8E DA E6 B9 3F 4D ...$.n.< )~....?M
49 20 3E E7 59 6E 64 4B  1E 08 77 62 28 F9 F2 EB I.>.YndK ..wb(...
F0 A1 95 A4 85 3F FF 68  54 93 57 42 51 0B B8 C7 .....?.h T.WBQ...
2B 3E 9C BE A1 13 BE DC  80 9C F2 7D 9A 35 0C E4 +>...... ...}.5..
C9 91 33 6E 80 FE 2B E1  79 0A EA AF 23 E9 D0 D0 ..3n..+. y...#...
74 2D 8E 1E 15 61 C7 7B  B9 33 6D A5 0A EB C2 D8 t-...a.{ .3m.....
CA 18 23 05 1A F1 36 F4  6F 19 E3 8D 2C 18 3F 4E ..#...6. o...,.?N
D9 C6 E0 D6 BF 45 6B 70  F7 FE 67 A7 61 65 7F 1D .....Ekp ..g.ae..
FE 03 3B D9 29 0F 4E 50  30 CC 9C D0 F9 40 A7 EA ..;.).NP 0....@..
D8 0B A6 D8 08 79 B4 CB  04 C1 10 CB 56 D3 1B 8C .....y.. ....V...
65 73 68 F0 7B 81 7D 72  0C 04 D8 DD 89 6C 4A BC esh.{.}r .....lJ.
9F C8 15 90 3F BD C8 36  37 E2 2A D4 2F D8 2C 41 ....?..6 7.*./.,A
84 C3 12 89 D5 9F 72 D9  6A 07 B9 24 33 9C 99 7A ......r. j..$3..z
15 D6 A8 99 32 F7 DB 4B  E6 EE EB E0 1F FD 6E 75 ....2..K ......nu
12 DF 27 0F B9 1C 53 E1  0C 9B E3 0A 81 BA 73 FC ..'...S. ......s.
B6 F6 DA 72 8F 8F 62 47  9C BC 69 74 2A AD A5 E8 ...r..bG ..it*...
2D 53 1D BA 8D E9 54 61  9C 4F 66 13 0D 0F A0 CD -S....Ta .Of.....
4C 6C 1C 27 29 4A 33 22  A4               Ll.')J3" .
```

To decode the ciphertext, iterate over the output and un-xor it with the input. Take care to remove the initial 'q' (0x71) character otherwise it will not decode properly. Also note this will not handle the trailing four bytes.
```python

resp = "\x3E\xFD\xEC\x19\x69\x47\x47\x67\x52\xD9\x3F\xF4\x28\x3D\x26\x1F\x47\x20\x4B\x30\x4D\xCA\x81\xB3\x23\xF2\x10\x9B\xCE\xAE\x87\xEF\x4A\x65\x09\x55\x11\x3F\xCF\x89\x44\xF5\xF2\x4A\xFF\x2E\xA9\xB1\x43\x9D\x67\xD6\xB7\xC0\x1D\x67\xE4\x22\xB1\xC9\x11\x50\x82\xDB\xAD\xF3\x46\xC5\x88\xB7\x12\x00\x69\xC6\x26\x1A\x5F\xEF\x32\x79\x95\x62\x4C\x15\xAF\x4F\x9E\xF7\xA8\xD4\x76\xB5\x94\x0F\xBE\xAD\x79\xEC\x6F\x16\xCA\xF2\x4F\xAD\x74\xE3\x42\x2D\xDC\x0D\x7B\xF3\xBD\x15\x24\xB7\x6E\x0C\x3C\x29\x7E\x8E\xDA\xE6\xB9\x3F\x4D\x49\x20\x3E\xE7\x59\x6E\x64\x4B\x1E\x08\x77\x62\x28\xF9\xF2\xEB\xF0\xA1\x95\xA4\x85\x3F\xFF\x68\x54\x93\x57\x42\x51\x0B\xB8\xC7\x2B\x3E\x9C\xBE\xA1\x13\xBE\xDC\x80\x9C\xF2\x7D\x9A\x35\x0C\xE4\xC9\x91\x33\x6E\x80\xFE\x2B\xE1\x79\x0A\xEA\xAF\x23\xE9\xD0\xD0\x74\x2D\x8E\x1E\x15\x61\xC7\x7B\xB9\x33\x6D\xA5\x0A\xEB\xC2\xD8\xCA\x18\x23\x05\x1A\xF1\x36\xF4\x6F\x19\xE3\x8D\x2C\x18\x3F\x4E\xD9\xC6\xE0\xD6\xBF\x45\x6B\x70\xF7\xFE\x67\xA7\x61\x65\x7F\x1D\xFE\x03\x3B\xD9\x29\x0F\x4E\x50\x30\xCC\x9C\xD0\xF9\x40\xA7\xEA\xD8\x0B\xA6\xD8\x08\x79\xB4\xCB\x04\xC1\x10\xCB\x56\xD3\x1B\x8C\x65\x73\x68\xF0\x7B\x81\x7D\x72\x0C\x04\xD8\xDD\x89\x6C\x4A\xBC\x9F\xC8\x15\x90\x3F\xBD\xC8\x36\x37\xE2\x2A\xD4\x2F\xD8\x2C\x41\x84\xC3\x12\x89\xD5\x9F\x72\xD9\x6A\x07\xB9\x24\x33\x9C\x99\x7A\x15\xD6\xA8\x99\x32\xF7\xDB\x4B\xE6\xEE\xEB\xE0\x1F\xFD\x6E\x75\x12\xDF\x27\x0F\xB9\x1C\x53\xE1\x0C\x9B\xE3\x0A\x81\xBA\x73\xFC\xB6\xF6\xDA\x72\x8F\x8F\x62\x47\x9C\xBC\x69\x74\x2A\xAD\xA5\xE8\x2D\x53\x1D\xBA\x8D\xE9\x54\x61\x9C\x4F\x66\x13\x0D\x0F\xA0\xCD\x4C\x6C\x1C\x27\x29\x4A\x33\x22\xA4"
req = "qP 1111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111 \x00"
print "Request length: %d"%len(req)
print "Response length: %d"%len(resp)
keybytes = []
print "First %d bytes of key stream"%(len(resp)-1)
for i in xrange(0, len(req)):
    keybyte = ord(resp[i])^ord(req[i])
    print "%02x"%keybyte,
    keybytes.append(keybyte)

print ""
print "un-xor response with known keybytes..."
for i in xrange(0, len(resp)):
    print "%c"%(ord(resp[i])^keybytes[i]),

output:
Request length: 387
Response length: 392
First 391 bytes of key stream
4f ad cc 28 58 76 76 56 63 e8 0e c5 19 0c 17 2e 76 11 7a 01 7c fb b0 82 12 c3 21 aa ff 9f b6 de 7b 54 38 64 20 0e fe b8 75 c4 c3 7b ce 1f 98 80 72 ac 56 e7 86 f1 2c 56 d5 13 80 f8 20 61 b3 ea 9c c2 77 f4 b9 86 23 31 58 f7 17 2b 6e de 03 48 a4 53 7d 24 9e 7e af c6 99 e5 47 84 a5 3e 8f 9c 48 dd 5e 27 fb c3 7e 9c 45 d2 73 1c ed 3c 4a c2 8c 24 15 86 5f 3d 0d 18 4f bf eb d7 88 0e 7c 78 11 0f d6 68 5f 55 7a 2f 39 46 53 19 c8 c3 da c1 90 a4 95 b4 0e ce 59 65 a2 66 73 60 3a 89 f6 1a 0f ad 8f 90 22 8f ed b1 ad c3 4c ab 04 3d d5 f8 a0 02 5f b1 cf 1a d0 48 3b db 9e 12 d8 e1 e1 45 1c bf 2f 24 50 f6 4a 88 02 5c 94 3b da f3 e9 fb 29 12 34 2b c0 07 c5 5e 28 d2 bc 1d 29 0e 7f e8 f7 d1 e7 8e 74 5a 41 c6 cf 56 96 50 54 4e 2c cf 32 0a e8 18 3e 7f 61 01 fd ad e1 c8 71 96 db e9 3a 97 e9 39 48 85 fa 35 f0 21 fa 67 e2 2a bd 54 42 59 c1 4a b0 4c 43 3d 35 e9 ec b8 5d 7b 8d ae f9 24 a1 0e 8c f9 07 06 d3 1b e5 1e e9 1d 70 b5 f2 23 b8 e4 ae 43 e8 5b 36 88 15 02 ad a8 4b 24 e7 99 a8 03 c6 ea 7a d7 df da d1 2e cc 5f 44 23 ee 16 3e 88 2d 62 d0 3d aa d2 3b b0 8b 42 cd 87 c7 eb 43 be be 53 76 ad 8d 58 45 1b 9c 94 d9 1c 62 2c 8b bc d8 65 50 ad 7e 57 22 3c 3e 91 fc 7d 5d 3c 27 
un-xor response with known keybytes...
q P   1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
```

##### qqM command
This command creates hashes of arbitrary modules or ranges of memory with in a module. The response data is encrypted in the same manner as the qqP command. <br>
Example request: 
qqM * 1000 0 :<br>
Would result in the following to occur:
- Call EnumProcessModules<br>
- Call GetModuleInformation<br>
- Call ReadProcessMemory 3 times, 65536 bytes then 8208 bytes, then 760 bytes.<br>
- Creates hash of the data and sends back the response.<br>

Example request with file:
qqM \RendDX9.dll 1000 0:<br>
- Call EnumProcessModules
- Call GetModuleFileNameExA (on all modules)
- Call GetModuleInformation (on RendDX9.dll, provided it is loaded).
- Gets base address, calls ReadProcessMemory of that module, creates hash and sends back a response.

To decode the qqM data, it is possible to re-use the xor key stream from a qqP command. First send a qqP command with a long string to create a sufficient number of key bytes. Then xor each byte of the qqM response against it. It does appear however that the first three bytes of the response are an incorrect decoding. TODO: Work must be done to figure out why these bytes come back differently.
<br>
Example code to decrypt the qqM response using the keys derived from a qqP response stream:
```python
qqp_req = "qP a55613b0d1398a54df943a825d7048afe9f1780203008409d188e184460f3dce542ef59f37a8b03151100845a420ae2f7dbb859a8b23bac7f325bdba91e1520f143aa445414db44113aa25ee4c44660d9e6841d275c5f06883514cc0ea76166ec6e4c1ddc960fb0f3556a1f616f69a9e5e73e0988f6a748835db69f96289cd1cd8a18e15a423308fb592607c207b7eadd11e0d70085e0b077757e6f0fd0bd20c595bcc3bcd9914cf897cae34c8ced53c12baca58c38070c757d3a51"
qqp_resp = "\x3E\xFD\xED\x49\x6D\x43\x40\x67\x50\x8A\x3E\xA1\x28\x3F\x2E\x16\x17\x24\x4E\x65\x1A\xC2\x84\xB1\x73\xFB\x13\x9F\x9B\xA8\x86\xEA\x43\x35\x5E\x01\x19\x68\xCF\x8F\x4D\xF4\xF1\x4B\xFD\x2F\xA8\xB8\x46\x9C\x6F\x83\xB7\xC9\x14\x33\xE4\x2B\xB4\xCC\x16\x51\xD5\xD9\xF8\xA1\x12\xC1\x8D\xB4\x46\x57\x6D\xCE\x71\x18\x59\xBF\x3B\x2A\x94\x60\x4C\x11\xAF\x4F\x9F\xF6\xA1\xD1\x72\xE5\x91\x0C\xBF\xFD\x2D\xEF\x38\x10\x9F\xA1\x1C\xA4\x70\xEB\x12\x24\x8F\x0E\x79\xA0\xED\x47\x22\xE0\x6C\x0F\x38\x7A\x2B\xDD\x8A\xEE\xB9\x6B\x4D\x4D\x23\x3F\xB0\x59\x6B\x66\x1B\x4E\x0D\x72\x66\x2D\xF9\xF7\xBE\xA3\xA4\x90\xA4\x85\x3D\xAF\x38\x57\x97\x03\x16\x54\x59\xBD\xC2\x2C\x39\x9D\xEB\xA9\x47\xB9\xD5\x85\x9C\xA7\x7E\x9C\x31\x5E\xE0\x9E\x90\x34\x67\x89\xFC\x2F\xE1\x7C\x58\xB8\xAE\x77\xB9\xD6\xD7\x74\x2A\x89\x4A\x47\x66\x93\x7E\xEB\x33\x38\xF0\x58\xE3\xC5\xD9\x9D\x4B\x22\x52\x18\xF5\x32\xF3\x3F\x19\xB4\x8A\x2C\x1F\x68\x49\xD1\x96\xE8\x82\xBB\x11\x6D\x72\xA3\xFF\x6F\xAE\x68\x32\x78\x4D\xF8\x06\x32\xD0\x2B\x0B\x1B\x03\x37\xC4\xCB\xD8\xFE\x43\xAE\xE2\x8A\x5E\xA6\x8A\x5D\x70\xE4\xCB\x0D\x95\x10\xCF\x06\xD6\x18\x8E\x67\x72\x61\xA7\x28\x85\x75\x71\x0B\x05\xDE\x8F\x8A\x6D\x4C\xEF\x99\x9C\x45\xC5\x6A\xBD\xC8\x62\x36\xB7\x2C\xD5\x2E\xD1\x28\x15\x85\x90\x13\x8F\xD3\x99\x76\xDF\x3E\x00\xEE\x25\x64\xC9\x98\x29\x40\xD5\xA9\xCB\x36\xFF\xDF\x18\xB4\xBC\xE9\xB3\x4D\xA8\x66\x7D\x12\xDA\x75\x58\xB0\x14\x55\xB3\x5C\xCF\xE1\x0F\xD3\xB3\x21\xA8\xE3\xF2\xD8\x20\x8F\x8C\x31\x17\xCE\xEC\x6D\x7D\x78\xAF\xAC\xE9\x2B\x52\x4F\xBC\x89\xEF\x01\x63\xCC\x4B\x66\x02\x40\x45\xFC\x81\x7D"
qqM_req = "qM \\FakeBFP4F.exe 1000 0 \x00"
qqM_resp = "\x23\xFD\x81\x6E\x39\x1D\x13\x14\x25\xB8\x3A\x83\x37\x69\x6F\x4B\x56\x20\x4A\x31\x4C\xDB\x80\xA2\x6E\xFB\x10\x99\xBD\xA8\x80\x9D\x43\x61\x79\x57\x61\x4D\xC7\xFC\x31\xF5\xF4\x3A\x8A\x5D\xDC\xB6\x36\xEE\x10\xD1\xB2\xB7\x1A\x17\xE3\x13"
keybytes = []
for i in xrange(0, len(qqp_req)):
    keybyte = ord(qqp_req[i])^ord(qqp_resp[i])
    keybytes.append(keybyte)

decoded = ["%c"%(ord(qqM_resp[i])^keybytes[i]) for i in xrange(0, len(qqM_resp))]
print "Request: %s"%qqM_req
print "Response: %s"%("".join(decoded))
output:
Request: qM \FakeBFP4F.exe 1000 0 
Response: lPLFakeBFP4F.exe 1000 0 |813B76C85A3AC9DD17ADBD6DBF64F6A6
```


#### p sub-commands
| 'p' Sub-Commands | Description  | Sender | Example Command/Response  |
| :------- |:-------------| :-----| :--------------------------------------------|
| p | Adds a pattern to the pattern list already loaded. Also responds with any pattern matches (if a match occured, otherwise it does not respond) encrypted using Mersenne Twister with custom initialization value sent in qc command. | Client | Input: p&lt;p&gt; w 59002 1000 16 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41&lt;p&gt;<br>Output: i(MT encrypted)<pattern code if matched>-unknown identifier |

##### p command
This command can be either sent with a pattern or just the p character string. If a pattern has been found it will respond with the pattern code along with an address near the pattern. It is unknown why it does not respond with the direct address the pattern was matched at.

The function at .text:00406A73 encrypts the matched pattern response using a modified Mersenne Twister algorithm to xor each byte of the response buffer (which can be found in the eax register).

Example (with recv data decrypted), note that the pattern actually resides at 0x003D580C yet the second field (after the -) is off by +0x1cca bytes.
```
pattern: <p>Y 80555 1000 30 89 44 24 74 89 44 24 6c 89 74 24 5c 8b b 8b 41 40 56 53 ff d0 8b d * * * * 8b 11 8b 82 a8 0 0 0 8b 4d 8 57 89 41 8 ff 15 +1c52,1000 * * *<p>

send: p\0
recv: 80555 -3D74D6\0
```

#### s sub-commands
Note that all s sub-commands that contain a '?' utilize yet another cipher. Any data after the ? is to be encrypted with the 'sub-crypt' cipher detailed above.

| 's' Sub-Commands | Description  | Sender | Example Command/Response  |
| :------- |:-------------| :-----| :--------------------------------------------|
| c | Returns yet another encryption key to caller used in decrypting additional data | Client | Input: sc<br>Output: z &lt;rand dword&gt; |
| ?v | Returns various information about PnkBstrB and what it currently knows about | Client | Input: s?v<br>Output: v ac4 6 2 2 BFP4F 2304 gamepid=0x0 0 0 0 |  
| ?p | First request returns total number of processes, subsequent requests return pid, size of image and module name | Client | Input:s?p<br>Output: p pids=136 |
| ?m | First request returns total number of modules for game process, subsequent requests return module base, size, and path | Client | Input:s?m<br>Output: m 23Modules for pid 0xfd8 0 |
| ?b | Return or search all memory pages mapped by the target pid. | Client | Input: s?b 4 cc cc cc cc<br> Output: b<br>x4 cc cc cc cc<br>14. 446000(350000) a000 4 {0 0}<br> ^ 44fa18<br> |
| ?B | Return information on modules that match a provided path | Client | Input:s?B C:\path\<br>Output: 2. 400000 101000 [C:\path\pbcl.dll]... |
| ?n | Appears to be the same as s?b | Client |  |
| ?e | Returns pages mapped along with module names if they exist | Client | Input: s?e<br>Output: b<br>2. 390000 1f000 [c:\GitHub\Sync\tests\FakeBFP4F\Debug\FakeBFP4F.exe]<br>2. 390000 1000 2<br>. |
| ?c | Unknown command | Client | Input: s?c<br>Output: c |
| ?f | Dumps an arbitrary range of memory from a non-game non-pnkbstrb.exe process. | Client | Input: s?f&lt;pid_base_16&gt; 4196<br>Output: f...&lt;memory from process&gt;  |
| ?a | Returns loaded pattern data. | Client | Input: s?a<br>Output: a \x0a1/22 c7f6c05f ...pattern...<br> |
| ?s | Unknown command that appears to return data that is in the recvbuf | Client | |
| ?d | Appears to clear the data that is in the recvbuf. | Client | |

##### sc command
This command is used to extract another key value from PnkBstrB. This key is used for encoding/decoding requests and responses for the s command (and possibly others). See Sub-Crypt Routine (in C#) for more details.

##### s?v command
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
* 0 - Value of dword_428DA8 - Counter for VirtualQuery failures.
* 0 - Value of dword_428D00 TODO: Figure out what this value is
* 0 - Value of dword_428D04 TODO: Figure out what this value is

##### s?p command
The s?p command is used for gaining the entire system's list of current running PIDs. The first command is used to get the number of processes. Subsequent requests will force PnkBstrB to return various information about the process, such as the executable name, size of the image and the pid.

Request 1:<br>
Input: s?p<br>
Output: p pids=136<br>
<br>
Request 2:<br>
Input: s?p<br>
Output: p 9. pid=0x34c 63000 C:\Program Files (x86)\NVIDIA Corporation\3D Vision\nvSCPAPISvr.exe

If for some reason it can not get module information the result of a GetLastError value is used instead:<br>
Output: p 10. pid=0x378 12b 299<br>
LastErrorValue: (Win32) 0x12b (299) - Only part of a ReadProcessMemory or WriteProcessMemory request was completed.

##### s?m command
The s?m command is used by PunkBuster to enumerate all of the loaded modules in the provided pid. If the first request does not contain a pid, it uses the value of the game pid that came from the qc command or the load command. Subsequent requests will return the module number, base address, size of the module and the module path.
<br>
**Request 1:**<br>
Input: s?m<br>
Output: m 23Modules for pid 0xfd8 0 <br>
Note this pid came from a previous qc command. The 0 after the pid is the result of GetLastError (if one occurred it should be non-zero)<br>
<br>
**Request 2:**<br>
Input: s?m<br>
Output: m 0. base=0x800000 size=0x1b000 c:\tools\FakeBFP4F.exe <br>
<br>

##### s?b command
The s?b command with no parameters returns a list of all memory pages mapped by the provided pid, or the game pid that was sent during the qc or load commands. Each page is returned with various information. The address the page starts at, if it spans page boundaries (will show up enclosed in paranthesis), the page size, and the access permissions of the page.
<br>**Example responses:**<br>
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
The above demonstrates PnkBstrB will scan all memory pages, returning the memory page that had the bytes, along with the exact address that the match was found at. You'll also notice that it returns the first two bytes of the page encapsulated in brackets. A ^ &lt;address&gt; denotes the exact address the bytes searched were found at. A period denotes that all results have been returned. Note it appears the 'search' functionality only works against the game pid.

##### s?B command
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

##### s?e command
Appears to be the same as s?b command.

##### s?f command
This command has two methods of operations. Both versions of the command require that the pid passed as variable not be the game pid or the PnkBstrB.exe service pid. It takes the second parameter and multiplies it by 1024 to create an address that is used as the base address to a call to ReadProcessMemory. For example if you wish to read 1024 bytes at the base address of 0x0040000 you would pass: s?f&lt;pid&gt; 4096. 

The second method of operation allows to read multiple times from the processes main modules base address (which is acquired by a call to GetModuleInformation) incrementing by 1024 bytes each call. For this you need to pass: s?f&lt;pid&gt; :&lt;number of times to read&gt; 0x0. Note you MUST pass 0x[something] for the command to work, it is unclear if this value serves any purpose. 

Example:
```
send: 
f96C :2 0x0
recv:
66 00 00 00 00 00 08 00  00 30 78 00 4D 5A 90 00 f....... .0x.MZ..
03 00 00 00 04 00 00 00  FF FF 00 00 B8 00 00 00 ........ ........
00 00 00 00 40 00 00 00  00 00 00 00 00 00 00 00 ....@... ........
00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 ........ ........
00 00 00 00 00 00 00 00  00 01 00 00 0E 1F BA 0E ........ ........
00 B4 09 CD 21 B8 01 4C  CD 21 54 68 69 73 20 70 ....!..L .!This.p
72 6F 67 72 61 6D 20 63  61 6E 6E 6F 74 20 62 65 rogram.c annot.be
20 72 75 6E 20 69 6E 20  44 4F 53 20 6D 6F 64 65 .run.in. DOS.mode
...
recv:
66 01 00 00 00 00 08 00  00 30 78 00 2E 6B 69 64 f....... .0x..kid
61 74 61 36 00 10 00 00  00 F0 62 00 00 10 00 00 ata6.... ..b.....
...
```

##### s?a command
Once patterns have been loaded, this command can be used to iterate over all of the loaded patterns. This command takes no arguments and returns a buffer of the pattern data.<br>
after the first newline character, the current pattern out of the total (current/total) count is sent, along with a custom value generated per hash in the obfuscated code / unknown value. The rest of the data is the pattern data. For more information on pattern data, see the [Patterns](https://github.com/wirepair/PunkBusterWiki/wiki/BFP4F_Patterns) wiki page for more details. Repeatedly calling this command will return additional patterns until all patterns have been sent.

Example response:
```
61 20 0A 31 2F 32 32 20  63 37 66 36 63 30 35 66 a..1/22. c7f6c05f
2F 33 20 77 20 35 39 30  30 32 20 31 36 61 36 20 /3.w.590 02.16a6.
31 36 20 38 62 20 34 35  20 66 63 20 66 20 62 65 16.8b.45 .fc.f.be
20 38 20 38 35 20 63 39  20 37 34 20 33 64 20 38 .8.85.c9 .74.3d.8
62 20 35 35 20 38 20 66  20 62 65 20 32 20 38 62 b.55.8.f .be.2.8b
20 34 64 20 66 63 20 66  20 62 65 20 31 31 0A 32 .4d.fc.f .be.11.2
2F 32 32 20 31 32 30 63  31 62 36 2F 31 38 20 59 /22.120c 1b6/18.Y
20 38 30 35 35 35 20 31  30 30 30 20 33 30 20 38 .80555.1 000.30.8
39 20 34 34 20 32 34 20  37 34 20 38 39 20 34 34 9.44.24. 74.89.44
20 32 34 20 36 63 20 38  39 20 37 34 20 32 34 20 .24.6c.8 9.74.24.
35 63 20 38 62 20 62 20  38 62 20 34 31 20 34 30 5c.8b.b. 8b.41.40
20 35 36 20 35 33 20 66  66 20 64 30 20 38 62 20 .56.53.f f.d0.8b.
64 20 2A 20 2A 20 2A 20  2A 20 38 62 20 31 31 20 d.*.*.*. *.8b.11.
38 62 20 38 32 20 61 38  20 30 20 30 20 30 20 38 8b.82.a8 .0.0.0.8
62 20 34 64 20 38 20 35  37 20 38 39 20 34 31 20 b.4d.8.5 7.89.41.
38 20 66 66 20 31 35 20  2B 31 63 35 32 2C 31 30 8.ff.15. +1c52,10
30 30 20 2A 20 2A 20 2A  0A 33 2F 32 32 20 35 63 00.*.*.* .3/22.5c
30 33 65 64 61 30 2F 33  37 64 20 59 20 31 33 32 03eda0/3 7d.Y.132
39 30 38 20 31 30 30 30  20 35 35 20 35 35 20 38 908.1000 .55.55.8
62 20 65 63 20 38 33 20  65 63 20 38 20 38 39 20 b.ec.83. ec.8.89.
34 64 20 66 38 20 38 33  20 37 64 20 38 20 30 20 4d.f8.83 .7d.8.0.
37 35 20 39 20 38 62 20  34 35 20 66 38 20 38 33 75.9.8b. 45.f8.83
20 63 30 20 31 38 20 38  39 20 34 35 20 38 20 38 .c0.18.8 9.45.8.8
33 20 37 64 20 63 20 30  20 37 35 20 63 20 36 61 3.7d.c.0 .75.c.6a
20 64 20 66 66 20 31 35  20 2B 35 38 66 38 2C 30 .d.ff.15 .+58f8,0
20 2A 20 2A 20 2A 20 33  33 20 63 30 20 65 62 20 .*.*.*.3 3.c0.eb.
32 35 20 38 62 20 34 64  20 63 20 66 20 62 36 20 25.8b.4d .c.f.b6.
31 31 20 38 64 20 34 20  64 35 20 2A 20 2A 20 2A 11.8d.4. d5.*.*.*
20 2A 20 38 39 20 34 35  20 66 63 20 38 62 20 34 .*.89.45 .fc.8b.4
64 20 63 20 35 31 20 38  62 20 35 35 20 38 20 35 d.c.51.8 b.55.8.5
32 20 38 62 20 34 35 20  66 63 20 35 30 20 38 62 2.8b.45. fc.50.8b
20 35 35 20 66 63 20 38  62 20 34 64 20 66 38 20 .55.fc.8 b.4d.f8.
66 66 20 35 32 20 34 20  38 62 20 65 35 20 35 64 ff.52.4. 8b.e5.5d
20 63 32 20 38 20 30 0A  34 2F 32 32 20 33 64 65 .c2.8.0. 4/22.3de
32 35 66 62 2F 33 37 64  20 59 20 35 30 39 33 37 25fb/37d .Y.50937
20 31 30 30 30 20 36 36  20 35 35 20 38 62 20 65 .1000.66 .55.8b.e
63 20 38 33 20 65 34 20  63 30 20 38 31 20 65 63 c.83.e4. c0.81.ec
20 66 34 20 32 20 30 20  30 20 61 31 20 2B 65 38 .f4.2.0. 0.a1.+e8
39 64 37 2C 31 30 30 20  2A 20 2A 20 2A 20 33 33 9d7,100. *.*.*.33
20 63 34 20 38 39 20 38  34 20 32 34 20 66 30 20 .c4.89.8 4.24.f0.
32 20 30 20 30 20 35 33  20 35 36 20 33 33 20 63 2.0.0.53 .56.33.c
30 20 35 37 20 38 62 20  66 31 20 38 39 20 34 34 0.57.8b. f1.89.44
20 32 34 20 34 34 20 38  62 20 64 20 2A 20 2A 20 .24.44.8 b.d.*.*.
2A 20 2A 20 38 62 20 31  31 20 35 30 20 38 62 20 *.*.8b.1 1.50.8b.
34 32 20 32 30 20 66 66  20 64 30 20 38 62 20 66 42.20.ff .d0.8b.f
38 20 35 37 20 62 39 20  2A 20 2A 20 2A 20 2A 20 8.57.b9. *.*.*.*.
65 38 20 38 30 20 65 63  20 66 66 20 66 66 20 38 e8.80.ec .ff.ff.8
34 20 63 30 20 66 20 38  34 20 66 36 20 38 20 30 4.c0.f.8 4.f6.8.0
20 30 20 35 37 20 62 39  20 2A 20 2A 20 2A 20 2A .0.57.b9 .*.*.*.*
20 65 38 20 66 64 20 65  66 20 66 66 20 66 66 20 .e8.fd.e f.ff.ff.
64 39 20 35 63 20 32 34  20 34 30 20 35 37 20 62 d9.5c.24 .40.57.b
39 20 2A 20 2A 20 2A 20  2A 20 65 38 20 35 65 20 9.*.*.*. *.e8.5e.
65 64 20 66 66 20 66 66  20 64 39 20 65 65 20 38 ed.ff.ff .d9.ee.8
62 20 64 0A 00                        b.d..
```