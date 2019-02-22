pbsec.htm is a formatted database containing master servers and DLL checksums. The file is used when selecting a master server and to verify that DDLs match their checksum before use.

## Example File
```
<p> S 4 MASTER2.EVENBALANCE.COM 14567 0
<p> S 5 MASTER3.EVENBALANCE.COM 14567 0
<p> S 2 BF19421.EVENBALANCE.COM 14567 0
<p> S 3 MASTER1.EVENBALANCE.COM 14567 0
<p> M BF19422.EVENBALANCE.COM 14567
<p> F A L 1331 72F0 322A7C275A0521E2F456C58380E17FF6 90776FF97B828B8EF1BD3B28AADE7CB2 
<p> F C L 2110 DBF4C BEEDC6B977E9792C4B14341279FF2843 D66ADFD8721E3EAD48B54A55692F2BCE
<p> F A M 1331 D618 73E67BE2639E7E8336200ABC531BA4A1 B56246F403027BD666FFEE0CAE7D7193 
<p> F C M 2110 7AA74 8F30F4CBDA91A9FB1EC3938ACFDBECE6 0250AFB91EA73F4EFF369C0127A9F08B
<p> F A W 1331 9C54 A9454DB6BA8A62BE78C60EE486D96B5A E1F4DAD2F8892789D23C5AE6D9D62E76 
<p> F C W 2110 B9571 A6B21BC7D6BF1A6BCF8513E62209C52D 321F57EE5841A6288DB027782682B2C4
```

## Format

Each line begins with an html line break. There are four possible entries.

### S - New database entry

This allocates a new database entry. The entry consists of an index, hostname, port number, and a final argument that is always zero

### M - Add server to entry

Adds a server hostname/port number to an existing database entry

### F - Add file to entry

Adds a file that is available from a given database entry. The first field indicates the file type:

* S - Server DLL
* C - Client DLL
* A - Agent DLL

The second field indicates the platform:

* W - Windows
* L - Linux
* M - Mac

The third field indicates the version, the forth field the size in hex, the 5th field the md5sum of the file, and the 6th field the md5sum of the file from offset 1. File names are built via the format string:

```'%c%c%05d', file type, platform, version.```

Files are initially downloaded and stored under htm/, converted from htm format and stored under dll, and finally copied to the toplevel punkbuster directory when needed. eg:

* pb/htm/wa001331.htm
* pb/dll/wa001331.dll
* pb/pbcl.dll

### P - Assign new primary master name

This seems to have the same function as the PB_MASTER configuration parameter.
