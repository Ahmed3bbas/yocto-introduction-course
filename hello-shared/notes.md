## Which NEEDED entry in hello records its dependency on your library?
```bash
aarch64-linux-readelf -d hello | grep NEEDED
```
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]

the hello program needs the libmessage and the libc.

## Where is print_message undefined, and where is it defined?
```bash
aarch64-linux-readelf -s hello | grep -E "print_message"
```
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
    75: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message


```bash
aarch64-linux-readelf -s libmessage.so | grep -E "print_message"
```
     8: 00000000000005b4    32 FUNC    GLOBAL DEFAULT   11 print_message
    63: 00000000000005b4    32 FUNC    GLOBAL DEFAULT   11 print_message


The print_message defined in the libmessage, thereby it is not defined in the hello file.

## Which library supplies the C output routine used by message.c?
```bash
aarch64-linux-readelf -d libmessage.so | grep NEEDED
```

 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
the libs.so is the supplind the c output routine to show message in the I/O device

## How will the runtime dynamic loader find libmessage.so after the two files are copied to another machine?
when compiling the hello app we put these flags `-Wl,-rpath,.` which embeds the current directory in the search path dirctly without using any enviroment variables.

