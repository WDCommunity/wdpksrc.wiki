WD packages come in apkg format. 

An apkg package is tar archive with a 200 byte header. This header contains the product ID, which means an apkg package can only be installed on a specific type of WD My Cloud products.

The archive contains a single directory with the package name.

### Unpack

    dd if=package.bin of=package.tar bs=200 skip=1 | tar -x

### Show the header

    dd if=package.bin bs=200 count=1 | xxd
    
### mksapkg tool

The mksapkg tool signs the package, adds it to an archive and adds a platform specific header.

### Header fields

TODO

## Creating an APKG package

See the [example](https://github.com/WDCommunity/wdpksrc/tree/master/wdpk/sample)
