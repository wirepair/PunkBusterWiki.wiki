This file contains hardcoded hostname lookups for punkbuster servers. The format is binary with each entry consisting of 8 bytes. The first 4 bytes of each entry consist of bytes 9-12 of the md5sum of the hostname in lowercase. The second 4 bytes consist of the IP address XOR'd with the first 4 bytes of the above md5sum.

The following script produces a valid pbns.dat file:

```
#!/usr/bin/python

import md5
import ipaddress
import sys

s = {
    'bf19421.evenbalance.com': '159.153.234.157',
}

for key, val in s.items():
    d = [ord(n) for n in md5.new(key).digest()]
    ip = [ord(n) for n in ipaddress.IPv4Address(val).packed]
    for n in d[9:13]:
        sys.stdout.write(chr(n))
    for a, b in zip(d[0:4], ip):
        sys.stdout.write(chr(a^b))

```