The punkbuster updating code downloads new DDLs as encoded HTML files. The name of the file indicates the DLL type, platform, and version. The first letter indicates platform 'l'inux, 'w'indows, or 'm'ac. The second letter indicates the DLL type, 's'erver, 'c'lient, or 'a'gent. The remaining digits indicate the version.

## Example File
```
<html><body>
<p>S501FA 11242C 20BC7CA1B6D03B200FA9BF3E6A41C2E6 A4D935B13283D88683FE866209631CF5 r:\_bf1942\pb\dll\lc001755.so
<p>78DAD4BD777855D5D6BEBD12081DA417413A084849E84DE9BD0502485143CA0E09A49106A1F78E12
<p>94A6540141407A477A955EA44917908E7411107E73EDE70ED944CE79DFF7BABE7F3E3C8B7B3F63B6
[...]
```

Note: Line breaks added for clarity, file contains no line breaks.

## Format

The file is broken up by HTML line breaks. The first line contains the leading character 'S', the compressed size in hex, the uncompressed size in hex, the compressed data md5sum, the compressed data md5sum starting at offset 1, and the filename.

The remainder of the file contains the compressed file contents in hex.

## Unpacking

The following bit of shell unpacks a given htm to a bin:

```
cat htm/lc001755.htm | cut -f 5- -d '>' | sed 's/<[^>]\+>//g' | xxd -p -r | zlib-flate -uncompress > dll/lc001755.so
```
## Verifying

The following bit of shell can be used to check the md5sums:

```
cat htm/lc001755.htm | cut -f 5- -d '>' | sed 's/<[^>]\+>//g' | xxd -p -r | md5sum
cat htm/lc001755.htm | cut -f 5- -d '>' | sed 's/<[^>]\+>//g' | xxd -p -r | dd bs=1 skip=1 | md5sum
```