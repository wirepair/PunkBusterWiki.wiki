###pbcl.dll v2.304
This is the primary dll that is loaded by the BFP4F game. It only exports two functions ca and cb. The game client calls the cb function with various arguments which make up either data or commands. Initially, it tells the PnkBstrA.exe service (which is always running) to load the PnkBstrB service. After which it begins sending and receiving data over UDP to the PnkBstrB service.

Like PnkBstrB, this dll takes a number of steps to make analysis harder. However, the methods used are similar or the same as PnkBstrB. 

####Function Pointer Encoding
The method for encoding function pointers is more complex in pbcl.dll than the method used in PnkBstrB.exe. 

#####Function Pointer Table
In pbcl.dll a function that is called upon initialization of the dll creates a table of function pointers, encoding one at a time and storing them at base+0xC2B30. 

![pbcl xor function table](images/pb_xor_function.png)

#####Function Pointer Resolution
Once all the function pointers have been encoded with in the function pointer table, various methods will attempt to call them. To do this Even Balance devised a method of first xor'ing two values to get the function pointer index into the table, and then xor'ing another two values to actually return the correct address of the function pointer. 

Disassembly of the function pointer table being resolved:<br>
![pbcl xor disassembly](images/example_xor_fptr_table.png)

Pseudocode of the function pointer table being resolved:<br>
![pbcl xor pseudocode](images/pb_xor_function_pseudo.png)

To make resolving the functions easier a simple python script was created to automatically return the name of the function pointer table:
```python
# call as x((xor_idx + 0x1FF217C3) ^ (xor_idx + 0x1FF216CF)) or simply x(0x1FF217C3^0x1FF216CF)
xor_idx = 0
def x(xor_with):
    return Name(LocByName("fptr_table")+(xor_with)*4)
```


####String Obfuscation
Most strings are obfuscated in the same manner as the other executables. Functions are created to unxor each character one by one with a random selection of xor key bytes. For 2.304 these bytes are as follows:

![pbcl key](images/pbcl_string_obfusc_key.png)

It is possible to re-use the PnkDecode tool along with the IDA Python script to automatically launch the pbcl.dll and have it decode the strings for us.


####Protocol and String Encryption Algorithm
The encryption algorithm used to communicate with PnkBstrB.exe can also be found in pbcl.dll. However, it differs slightly as Even Balance decided to re-use the algorithm to encrypt various strings that are hardcoded in the dll itself. 

The difference is the fact that certain encoded strings are passed to this function with special keys, instead of simply a randomly generated session id. In total 

#####pbcl.dll encryption algorithm (in C)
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
####Hidden data and files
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