#pbag.dll details
pbag.dll is a supporting dll that is loaded by pbcl.dll. It contains a single export function 'a' which is called by sending various codes and parameters. The function prototype for a is:
```c
typedef int (__cdecl *fptr_a)(int *server_cli_flag, int op_code, char *ptr_or_null, int *pointer);
```

If being called by server code, the server_cli_flag parameter is set to: 0x357AFE48. It being called by client code it is set to: 0x264B8BD3. 

###op_code values 
These determine what code paths are expected to be called. It can be one of the following values:
- 83 - Returns the pointer at base+0xb048.
- 1 - clears any data that resides in two arrays at base+0xe6d8 and base+e648, both arrays of 0x90 bytes.
- 77 - Returns the version information, as of July 5th, it will return 1377.
- 82 - Returns the value located at base+0xB04C, as of July 5th, this value is 0x50.
- 84 - Sets base+0xE644 to the fourth arg (pointer), and returns the value at base+0xb044 which is 2.
- 