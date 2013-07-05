#pbag.dll details
pbag.dll is a supporting dll that is loaded by pbcl.dll. It contains a single export function 'a' which is called by sending various codes and parameters. The function prototype for a is:
```c
typedef int (__cdecl *fptr_a)(int *server_cli_flag, int op_code, char *ptr_or_null, int *pointer);
```

###op_code values 
These determine what code paths are expected to be called. It can be one of the following values:
- 83 - Returns the pointer at base+0xb048.
- 1 - clears any data that resides in two arrays at base+0xe6d8 and base+e648, both arrays of 0x90 bytes.
- 77 - Returns the version information, as of July 5th, it will return 1377.
- 82 - Returns the value located at base+0xB04C, as of July 5th, this value is 0x50.
- 81 - Sets base+0xE644 to the fourth arg (pointer), and returns 0.
- 84 - Returns the value at base+0xb044 which is 2.
- 85 - Returns the address of base+0xB050.
- 181 - Returns 30000
- 182 - Returns 20000
- 183 - Returns 5000

###server or client flag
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

For example, if calling fptr_a(