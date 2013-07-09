###pbcl.dll
This is the primary dll that is loaded by the BFP4F game. It only exports two functions ca and cb. The game client calls the cb function with various arguments which make up either data or commands. Initially, it tells the PnkBstrA.exe service (which is always running) to load the PnkBstrB service. After which it begins sending and receiving data over UDP to the PnkBstrB service.

Like PnkBstrB, this dll takes a number of steps to make analysis harder. However, the methods used are similar or the same as PnkBstrB. 

####Function pointer encoding


####String Obfuscation


####Protocol and String Encryption Algorithm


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
...
do stuff with output
...
```
The locations of each file as of version 2.304:

PnkBstrA:
![PnkBstrA.exe](images/pnkbstra_encoded_data.png)

PnkBstrB:
![PnkBstrB.exe](images/pnkbstrb_encoded_data.png)

PnkBstrK:
![PnkBstrK.sys](images/pnkbstrk_encoded_data.png)

 Code for decoding these files can be found [[INSERT CODE]]. 