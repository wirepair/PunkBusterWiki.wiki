# pbag.dll details
pbag.dll is a supporting dll that is loaded by pbcl.dll. It contains a single export function 'a' which is called by sending various codes and parameters. The function prototype for a is:
```c
typedef int (__cdecl *fptr_a)(int *server_cli_flag, int op_code, char *ptr_or_null, void *pointer);
```

### pattern data in pbag
While analyzing pbcl.dll a function which calls pbag.dlls 'a' export was found to be extracting pattern data from the pbag.dll. op_code 85's result is an address which contains xor encoded zlib compressed data. The below c code can be used to decode and decompress the pattern data:
```c
#include <windows.h>
#include <winbase.h>
#include "zlib.h"

typedef int (__cdecl *fptr_a)(int *server_cli_flag, int op_code, char *ptr_or_null, void *pointer);
int main(int argc, char **argv)
{
    HMODULE pbagz = LoadLibrary(L"C:\\GitHub\\Sync\\idbs\\pbag.dll");
    fptr_a pbag_a;

    pbag_a = (fptr_a)GetProcAddress(pbagz, "a");
	
    unk = (char *)pbag_a(0, 84, 0, 0); // ret = 2
    source_len = pbag_a(0, 82, 0, 0); // ret = 80

    uncompressed_size = pbag_a(0, 83, 0, 0);       // ret = 94
    pbag_zlib_data = (char *)pbag_a(0, 85, 0, 0); // ret = base+0xb050 (zlib data)
	
    encoded_zlib_data = (char *)malloc(source_len+1);
    memset(encoded_zlib_data, 0, source_len);
    key_and_uncompressed_data = (char *)malloc(uncompressed_size+1);
    memset(key_and_uncompressed_data, 0, uncompressed_size);

    memcpy(encoded_zlib_data, pbag_zlib_data, source_len);
	
    strncpy(key_and_uncompressed_data, "bfp4f", 0x40);
    len = strlen(key_and_uncompressed_data);
    for (int idx = 0; idx < source_len; ++idx)
    {
        encoded_zlib_data[idx] ^= key_and_uncompressed_data[idx%len];
    }

    printf("Uncompressing...\r\n");
    int err = uncompress((Bytef *)key_and_uncompressed_data, (uLongf *)&uncompressed_size, (const Bytef *)encoded_zlib_data, source_len);
    printf("err: %d\r\n", err);
    printf("\r\n");
    for (int i = 0; i < uncompressed_size; i++)
    {
        printf("%c", (BYTE)key_and_uncompressed_data[i]);
    }
    return 0;
}
output:
Uncompressing...
err: 0

<p> s 0 0 1 0
<p> w 59002 16a6 16 8b 45 fc f be 8 85 c9 74 3d 8b 55 8 f be 2 8b 4d fc f be 11
```

As you can see, the 59002 pattern data is returned.

### op_code values 
These determine what code paths are expected to be called. It can be one of the following values:
- 1 - clears any data that resides in two arrays at base+0xe6d8 and base+e648, both arrays of 0x90 bytes
- 77 - Returns the version information, as of July 5th, it will return 1377
- 81 - Sets base+0xE644 to the fourth arg (pointer), and returns 0.
- 82 - Returns the value located at base+0xB04C, as of July 5th, this value is 0x50. This is the source length of the zlib encoded data.
- 83 - Returns the pointer at base+0xb048 which contains the size what the encoded data at base+0xB04C will be once uncompressed.
- 84 - Returns the value at base+0xb044 which is 2
- 85 - Returns the address of base+0xB050, this is xor encoded (with bfp4f as the key) zlib compressed pattern data.
- 181 - Returns 30000
- 182 - Returns 20000
- 183 - Returns 5000
- 0x2712 - Calls additional functions (see op_code 0x2712 section for more details)
- 0x2711 - Calls additional functions (see op_code 0x2711 section for more details)

### server or client flag
If being called by server code, the server_cli_flag parameter is set to: 0x357AFE48. It being called by client code, it is set to: 0x264B8BD3. These values come from verifying the supplied value xor'd with 0x98757E4B for server equals 0xAD0F8003 and 0x1357F880 for client equals 0x351C7353. If either of these do not match an error (INVALID_PARAMETER) string is returned.

```c
pseudocode:
is_server_or_client = 0;
if ( server_cli_flag ^ 0x98757E4B) == 0xAD0F8003 )
    is_server_or_client = 1; // 0x357AFE48 ^ 0x98757E4B = 0xAD0F8003 (server is calling)
if ( server_cli_flag ^ 0x1357F880) == 0x351C7353 )
    is_server_or_client = 2; // 0x264B8BD3 ^ 0x1357F880 = 0x351C7353 (client is calling)
if ( !is_server_or_client )                   
    return (signed int)xor_invalid_parameter(); // INVALID PARAMETER
```

These values are important as they will determine which additional functions will be called and which parameters are necessary or not.

Only 'server' commands take the third argument (ptr_or_null). If an attempt is made to call this export with the client flag set and with ptr data it will return a string of "INVALID_PARAMETER (CL)". If the server flag is set and called without the ptr set, it will return a string of "INVALID_PARAMETER (SV)".

## op_code 0x2712
If this op_code is called with the server_cli_flag set to the server, that means the ptr_or_null must also be set. In which case the ptr_or_null will be set to "FINISHED", in which case the export will return "FINISHED", otherwise it will return "10003".

If called with the client flag set, it will call an additional function which it generates a string, calculates an offset from the stack and calls it.

The string created depends on the fourth parameter that was passed. if 'w' or 'W' was passed, it will create the string: "PB_A10002 FINISHED". Then attempt to call the address from the stack with the parameters of (len_of_str, string). 

if 'w' is not passed, then the string will equal: "PB_A10002 V10007 FINISHED", again conducting the same calculation.

At this time it is not known what this address from the stack should be.

## op_code 0x2711
This op_code calls a function which generates a string value from two arguments, an input value of 0x97B7AD25 and a divisor of 5. An algorithm takes these values to create the string of: "2569EB6F7B4B".
Much like 0x2712, if the client flag is set with the fourth argument set (when calling the a export), it proceeds to generate a string, this time appending the "2569EB6F7B4B" to the result. If the fourth argument is not a 'w', then it will create the string of "PB_A10001 V10007 2569EB6F7B4B".

If it is 'w' then it will create the string of "PB_A10001 2569EB6F7B4B" and call an address from the stack.

At this time it is not known what this address from the stack should be.

## op_code (unknown)
Finally if any other opcode is called there appears to be a default function called which will attempt to open a process (unknown) and call ReadProcessMemory).

For this function to be called successfully, a call with opcode 81 must first be done. In opcode 81, the fourth argument must be set to a value that contains an unknown structure that contains address of pid's.
It calls the same string generation function as opcode 0x2711, but passes the arguments of (0x98757E4B, 4). This ends up generating the string value of: "4BE47E5775879809"

After the string is generated it will attempt to call OpenProcess on the pid from the structure, then it will call ReadProcessMemory with a hardcoded base address of 0x405000 returning the results in a local buffer which is never used. It will iterate over all pids attempting to read data from this 0x405000 address. Once it is able to finally read from this address, it will call the same function which calculates an address from the stack and calls it with the generated PB_A... string value.

Again, the purpose of this is unknown. But since the PnkBstrB service is non-relocatable and should technically be readable using the base address of 0x405000 it is presumed this function is for attempting to access the PnkBstrB service, but this is all speculation at this time.
