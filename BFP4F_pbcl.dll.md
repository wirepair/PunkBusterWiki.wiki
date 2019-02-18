## pbcl.dll v2.304
This is the primary dll that is loaded by the BFP4F game. It only exports two functions ca and cb. The game client calls the cb function with various arguments which make up either data or commands. Initially, it tells the PnkBstrA.exe service (which is always running) to load the PnkBstrB service. After which it begins sending and receiving data over UDP to the PnkBstrB service.

Like PnkBstrB, this dll takes a number of steps to make analysis harder. However, the methods used are similar or the same as PnkBstrB. 

Note: lc002110.htm (lc002110.so) is built using symbols and without function obfuscation.

#### Game Communications
pbcl.dll is the primary channel in which the game communicates with the PunkBuster services. It does this by calling pbcl.dll's two exported functions, ca and cb. The following typedef's describe the arguments to these functions:
```c

typedef void (__cdecl *ca)(void);

typedef int (__cdecl *cb)(void *shared_data, DWORD unk_always_13, DWORD opcode, char msg_or_data*, DWORD always_null);

```

#### ca function
This function is called throughout the life cycle of the game, at this time it's functionality is not understood. It is assumed it is some sort of polling function.

#### cb function
Of most interest is the first argument, which is a common data structure that is used by both the game executable and pbcl.dll. It is a pointer to a structure of 4096 bytes. In most cases the fields represent pointers to either in game structures or module addresses, or strings of data. When this exported function is first called it fills out various fields. Upon return from pbcl.dll additional fields are filled out by pbcl.dll. 

The cb function takes various commands for the third argument. While under observation, every call appeared to use a different command. 

To aid in visualizing how the game communicated with pbcl.dll, a custom hook definition file for [API Monitor 2.0](http://www.rohitab.com/) was written. Note however, that this tool is detected as a PBHOOK since it hooks functions monitored by pbcl.dll's anti-hooking functionality.

```xml

<ApiMonitor>
    <Include Filename="Headers\windows.h.xml" />
    <Include Filename="Headers\sockets.h.xml" />
    <Module Name="pbcl.dll" CallingConvention="CDECL" ErrorFunc="errno" Category="Game Hacking">
        <Variable Name="unk_table *"   Type="Array" Base="LPVOID" Count="324"/>
        <Variable Name="cmd"           Type="Alias" Base="DWORD" />
        <Variable Name="unk_flag"      Type="Alias" Base="DWORD" />
        <Variable Name="unk_string"    Type="Alias" Base="LPTSTR" />
        <Variable Name="unk_flag2"     Type="Alias" Base="DWORD" />

        <Api Name="cb">
            <Category Name="Game Hacking" />
            <Param Type="unk_table *" Name="lpTable" />
            <Param Type="cmd"         Name="dwCmd" />
            <Param Type="unk_flag"    Name="dwFlags1" />
            <Param Type="unk_string"  Name="lpzUnkStr" />
            <Param Type="unk_flag2"   Name="dwFlags2" />
            <Return Type="DWORD" />
        </Api>
        
        <Api Name="ca">
            <Category Name="Game Hacking" />
            <Return Type="VOID"/>
        </Api>
        
    </Module>
</ApiMonitor>

```

Using this definition and closing our game client before the hook detection code is called results in a easy to consume view of how the game is calling pbcl.dll:

![pbcl cb hook](images/pbcl.cb.apimon.png)

### Anti-Analysis Functionality
This section outlines the various obfuscation and anti-debugging/static analysis functionality implemented by pbcl.dll

#### Function Pointer Encoding
The method for encoding function pointers is more complex in pbcl.dll than the method used in PnkBstrB.exe. 

##### Function Pointer Table
In pbcl.dll a function that is called upon initialization of the dll creates a table of function pointers, encoding one at a time and storing them at base+0xC2B30. 

![pbcl xor function table](images/pb_xor_function.png)

##### Function Pointer Resolution
Once all the function pointers have been encoded with in the function pointer table, various functions will attempt to call them. To do this Even Balance devised a method of first xor'ing two values to get the function pointer index into the table, and then xor'ing another two values to actually return the correct address of the function pointer. 

Disassembly of the function pointer table being resolved:<br>
![pbcl xor disassembly](images/example_xor_fptr_table.png)

Pseudocode of the function pointer table being resolved:<br>
![pbcl xor pseudocode](images/pb_xor_function_pseudo.png)

To make resolving the functions easier, simple python scripts were created to automatically return the name of the function pointer table:
```python
# call as x((xor_idx + 0x1FF217C3) ^ (xor_idx + 0x1FF216CF)) or simply x(0x1FF217C3^0x1FF216CF)
# for pseudocode
xor_idx = 0
def x(xor_with):
    return Name(LocByName("fptr_table")+(xor_with)*4)
```

```python
# for assembly view, simply select a single, or multiple fields that contain the xor encoded lookup.
from idaapi import *
from idc import *


start = SelStart()
end = SelEnd()
xor_list = []
xor_lines = {}
def unxor(xor_with):
    return Name(LocByName("fptr_table")+(xor_with)*4)

for i in Heads(start, end):
    try:
        if GetMnem(i) == "lea" and "fptr_table" not in GetOpnd(i, 1) and "ebp" not in GetOpnd(i, 1) and "+" in GetDisasm(i) and GetOperandValue(i, 1) > 0xFFFFF:
            print GetOperandValue(i, 1)
            xor_list.append(GetOperandValue(i, 1))
            xor_lines[GetOperandValue(i, 1)] = i
    except:
        pass
xor_list.sort()
print "----"
if ( len(xor_list) % 2 != 0):
    print "List isn't divisible by two"
else:
    for i in xrange(0, len(xor_list), 2):
        function_name = unxor(xor_list[i]^xor_list[i+1])
        if (xor_lines[xor_list[i+1]] > xor_lines[xor_list[i]]):
            MakeRptCmt(xor_lines[xor_list[i+1]], function_name)
        else:
            MakeRptCmt(xor_lines[xor_list[i]], function_name)
```

#### String Obfuscation
Most strings are obfuscated in the same manner as the other executables. Functions are created to unxor each character one by one with a random selection of xor key bytes. For 2.304 these bytes are as follows:

![pbcl key](images/pbcl_string_obfusc_key.png)

It is possible to re-use the [PnkDecode](https://github.com/wirepair/PnkTools) tool along with the IDA Python script to automatically launch the pbcl.dll and have it decode the strings for us.


#### Protocol and String Encryption Algorithm
The encryption algorithm used to communicate with PnkBstrB.exe can also be found in pbcl.dll. However, it differs slightly as Even Balance decided to re-use the algorithm to encrypt various strings that are hardcoded in the dll itself. 

The difference is the fact that certain encoded strings are passed to this function with special keys, instead of only a randomly generated session id.

##### pbcl.dll to pnkbstrb.exe encryption algorithm (in C)
```c
char * pbcl_decode(char *outbuf, int buf_len, char *in_buf, int key_or_sessid)
{
	WORD randop;
	int i;
	int new_randop;
	char prev_char;
	char result_char; 
	int buf_len_minus_one;

	randop = key_or_sessid ^ 0x4a38;
	buf_len_minus_one = buf_len-1;
	for (i = 0; i < buf_len_minus_one; ++i)
	{
		if ( i || randop != key_or_sessid )
		{
			new_randop = 9421 * randop + 1;
		}
		else
		{
			new_randop = randop ^ 0x5B866694;
		}
		prev_char = key_or_sessid;
		randop = new_randop;
		if ( i )
		{
			prev_char = outbuf[i-1];
		}
		result_char = in_buf[i] - prev_char * ((unsigned int)new_randop >> 2);
		outbuf[i] = result_char;
		if (!result_char)
		{
			break;
		}
	}
	outbuf[i] = 0;
	return outbuf;
}
```

##### pbcl.dll to Even Balance server encryption
How this  algorithm is used is still currently being investigated. The function at base+0x3B4DE builds a buffer that is sent to the Even Balance servers. This buffer also contains the encryption (decryption as well?) key which is stored at: base+0xB9CFB. It is believed that this key is created by using a call to _rand() and a simple algorithm shown below.
![create master key](images/pbcl_create_master_key.png)


##### Unknown data decoding function
Yet another function, currently found at base+0xD559 is called through out the life cycle of the game with various data encoded using a 1500 byte buffer filled with rand() generated fields. While still under investigation, it is presumed this data is encoded by the game itself and sent over using the shared data structure between the game client and pbcl.dll. What is interesting is that this decoding routine was found to decode the qqP command buffers detailed [here](https://github.com/wirepair/PunkBusterWiki/wiki/BFP4F_PnkBstrB.exe---v2.304-BFP4F#qqp).

```c
char *__cdecl pb_unknown_decode(char *buf, int len)
{
  int i; // esi@2
  char *result; // eax@3

  if ( dword_base_plus_B3F35 )
  {
    for ( i = 0; i < len; ++i )
    {
      result = (char *)dwRandBuffPtr + i;
      buf[i] ^= *((_BYTE *)dwRandBuffPtr + i + 1) ^ *((_BYTE *)dwRandBuffPtr + i + 2);
    }
    dword_base_plus_B3F35 = 0;
  }
  return result;
}
```

The dwRandBuffPtr pointer is allocated at base+0x2518B using malloc(1500). It loops over the allocated pointer buffer and calls rand(), assigning a random byte value to each index into the array. dwRandBuffPtr is currently located at base+0xB3DE5. Since this random buffer is allocated each time the game is run, there is no way the data sent to this decoding routine could be pre-encoded. Hence, this is why it is currently assumed the game executable encodes this data prior to sending it to the decoding routine.

The decoding routine itself is called from the obfuscated code resident in pbcl.dll's .reloc section. Looking at the call stack (which admittedly could be modified by the obfuscated code) the function which jumped to the obfuscated code comes from base+0x1DC80.

To determine what strings were being decoded using this function, a set of [pykd](https://pykd.codeplex.com/) python scripts were written and breakpoints on the start and end of the function were set to call them.

```python
#start.py use as: "bp base+0xd559 "!py C:\\tools\\end.py;g"
from pykd import *

dbgCommand("k")
length = ptrDWord(reg("esp")+0x8)
print "len: %d\n"%length
addr = ptrDWord(reg("esp")+4)
data = loadBytes(addr, length)
print "0x%x: "%addr,
for d in data:
    if (d > 0x7F or d < 0x20):
        print ".",
    else:
        print "%c "%d,
print
print "0x%x: "%addr,
for d in data:
        print "%02x"%d,
print
```

```python
#end.py use as: "bp base+0x0D58F "!py C:\\tools\\end.py;g"
from pykd import *
print '---'
length = reg("edi")
addr = reg("esi")
data = loadBytes(addr, length)
print "0x%x: "%addr,
for d in data:
    if (d > 0x7F or d in ['\n','\r','\t']):
        print ".",
    else:
        print "%c "%d,
print
print "0x%x: "%addr,
for d in data:
    print "%02x"%d,
print
```

###### Sampling of decoded strings:
```
cP 0a329766c2df69a71c3b32ac27abd9cd2de50082202eff40ad198e29446003dce543fe59017e8b04251102835a3e0de2f5c7b86bacb24dbe7f436cdbaf0f1526f643b6545410d7440e39a26de3c45760d9f5961d286c5f168f3516d50ea86166e76f4c1cdc9621adf367801f708269aaf5e73b0b8805ae488362b6b1962896bedd7314e1542e4b18eb6c38f7da0ba10edbfff9e00092e8a080886e7512c0d126c5b1cfb9e2ec6b720971e2f13ab0f142d93998bd8c12190c5f91363b9c6bf594e3a39ab73484c9a4ec9e82b2c33421aac93b618df0b43f5a579fde2b10f050d7

N"P4F_4.dll" 02048

cP 0abd1ad4659f2469decaf29ae39a914abe5fd63ee0f0c6006ce94ed5f620c189a503ad19b33f4bbedcd1b5402afcc9aeb28788056272f15849dd2bbf56cefbcec11654142abe9a1dbbff8707a6a6f11ebc8f46eed02036b05816be89f450263a95331dc99f7bbb66b30b1ae90a262968a8a709d648b46f085320766357e858a38d3dc4ab04f8f3beab2fe9b7a3d561bca1bfc4a0c052a0603a4a2e2dbe8a7de085557c8f93865030a347b08f1360991a92d76b8a38dcc7c21f47e605362ac5

N"TheAwesome.dll" 02048

N"MMOhaxCDS.exe" 02048

N"Daavid's Visuals2.0.dll" 02048
```

Be aware that using a debugger on the game will result in a IsBadReadPtr exception being thrown (most likely an anti-debug check that has yet to be investigated) so use the above python scripts at your descretion.


#### Hidden data and files
pbcl.dll contains PnkBstrA.exe, PnkBstrB.exe and PnkBstrK.sys inside of the dll's .data section as an encoded and zlib compressed character array. By knowing the location of the encoded data it is possible to decode and extract PnkBstrA.exe or PnkBstrB.exe. These files are encoded using a key of "2304" (the version of punkbuster and the following algorithm):
```c
char *key = "2304";
int idx = 0;
int key_len = strlen(key);
for (; idx < size; ++idx)
{
    data[idx] ^= key[idx%key_len];
}
// at this point data is the decoded zlib compressed data which you can pass to zlib's uncompress function
uncompress((Bytef *)output, (uLongf *)&output_size, (Bytef *)data, size);
// ...
// do stuff with output
// ...
```
The locations of each file as of version 2.304:

PnkBstrA:<br>
![PnkBstrA.exe](images/pnkbstra_encoded_data.png)

PnkBstrB:<br>
![PnkBstrB.exe](images/pnkbstrb_encoded_data.png)

PnkBstrK:<br>
![PnkBstrK.sys](images/pnkbstrk_encoded_data.png)

Code for decoding and extracting these files can be found [[INSERT CODE]]. 

##### PB Hooks
Many functions throughout pbcl.dll contain calls to numerous 'memcpy' functions which appear to be used to copy the first N bytes of various functions. Most only copy the first 8-9 bytes of a function. Almost all of these functions have a jump statement into some bit of invalid code. It is not assumed these jumps will ever be taken but are for fooling static analysis tools. Please note this is the current hypothesis and by no means 100% certain.

Example function memcpy:
![pb_memcpy_hook](images/pb_hook.png)


###### Hard drive IDs and Adapter Information
It should be noted that the functions to extract hard drive device IDs and Ethernet adapter addresses also exist in in pbcl.dll at base+0x37D6D and base+0x43338 respectively.

###### Miscellaneous anti-cheating functions
Note these function names were given human readable names:

| Human readable name  | Address | Description  | 
| :------- |:------| :------------| 
| pb_take_screenshot | base+0x3E947 | Used for taking screenshots of the client's screen | 
| pb_call_ReadProcessMemory | base+0x1329B | Reads in patterns, calls ReadProcessMemory |
| pb_call_ReadProcessMemory_0 | base+2C065 | calls ReadProcessMemory and then pattern checking functions |
| pb_call_VirtualQuery_also_MZ_check_maybe | base+0x371EA | calls VirtualQuery then does a memcmp for MZ (start of an PECOFF file).
| pb_call_createtoolhelp32_currentprocess | base+0x37037 | get's current process, iterates over Process32First/Process32Next |
| pb_check_cvars_in_range | base+0x39EA6 | does a number of checks on cvars to see if they are equal, not equal to, in or out of range. | 
| pb_changed_cvar_found | base+0x229A6 | reports a Cvar that has been modified. |

TODO: Add more or export ida MAP.