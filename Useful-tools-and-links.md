This is a collection of useful tools and links to help contributors getting started.

## Useful tools:

- [imagemagick](https://imagemagick.org/index.php) command line tool for converting between image formats or compressing images with different compressions. Useful for creating test images for unit tests.
- [https://sharplab.io](https://sharplab.io) is a .NET code playground that shows intermediate steps and results of code compilation. Useful for seeing what IL code will be generated.

## PNG Format

[LibPng](https://github.com/glennrp/libpng.git) is considered the reference implementation.

Some useful links for documentation of the PNG format

- [PNG spec Overview](http://www.libpng.org/pub/png/spec/1.2/PNG-Chunks.html)
- [PNG spec](https://www.w3.org/TR/2003/REC-PNG-20031110/)
- [Extensions to the PNG 1.2 Specification, Version 1.5.0](https://ftp-osl.osuosl.org/pub/libpng/documents/pngext-1.5.0.html)
- [Png Tags](https://exiftool.org/TagNames/PNG.html#TextualData)

Useful testimages for reference: 

- [Google PNGTestSuite.wiki](https://code.google.com/archive/p/imagetestsuite/wikis/PNGTestSuite.wiki)
- [pngsuite](http://www.schaik.com/pngsuite/)

## Gif Format

Useful tools:

- [gifiddle](https://github.com/ata4/gifiddle) is a GIF viewer based on JavaScript and HTML5 that runs entirely in a browser, for detailed information and various rendering modes for analysis and optimization.

Some useful links for documentation of the GIF format

- [Gif Specification](https://www.w3.org/Graphics/GIF/spec-gif87.txt)
- [Gif Animations Basis](https://www.imagemagick.org/Usage/anim_basics/)
- [What is a Gif](http://www.matthewflickinger.com/lab/whatsinagif/bits_and_bytes.asp#trailer_block)
- [Netscape Looping Application Extension (GIF Unofficial Specification)](http://www.vurdalakov.net/misc/gif/netscape-looping-application-extension)

A useful set of gif test images
- [pygif](https://github.com/robert-ancell/pygif/tree/master/test-suite)

## Webp format

[libwebp](https://chromium.googlesource.com/webm/libwebp) is considered the reference implementation. It comes with some useful tools:

- webpinfo: Shows if a webp image is encoded correctly.
- dwebp: decodes a webp image.
- cwebp: encoed a image to webp format.

Some useful links for documentation of the webp format

- [webp introduction](https://developers.google.com/speed/webp)
- [Lossy webp specification](https://www.rfc-editor.org/rfc/rfc6386)
- [Lossless webp specification](https://developers.google.com/speed/webp/docs/webp_lossless_bitstream_specification)

webp test data:
- [libwebp-test-data](https://chromium.googlesource.com/webm/libwebp-test-data)

## Jpeg Format

[libjpeg](https://github.com/thorfdbg/libjpeg.git) is considered to be the reference implementation.

- [Overview JPEG Specification](https://jpeg.org/jpeg/index.html)
- [Jpeg spec, Part 1](https://www.w3.org/Graphics/JPEG/itu-t81.pdf)
- [Metadata in JPEG 1](https://dev.exiv2.org/projects/exiv2/wiki/The_Metadata_in_JPEG_files)
- [Metadata structure JPEG 2](https://metacpan.org/pod/Image::MetaData::JPEG::Structures)

## Tiff Format

[LibTiff](http://www.simplesystems.org/libtiff/) is considered the reference implementation.
- tiffinfo: Allow to check, if a tiff file was encoded correctly.
- tiffcp: Copy, convert, or combine TIFF files.
- tiffcmp: Compare the tags and data in two TIFF files.
- tiffdump: Display directory information from TIFF files.

#### Some useful links for documentation about the TIFF format

- [TIFF 6.0 Specification](https://www.itu.int/itudoc/itu-t/com16/tiff-fx/docs/tiff6.pdf)
- [TIFF Supplement 1](https://www.awaresystems.be/imaging/tiff/specification/TIFFPM6.pdf)
- [TIFF Supplement 2](https://www.awaresystems.be/imaging/tiff/specification/TIFFphotoshop.pdf)
- [TIFF Jpeg Notes](https://www.awaresystems.be/imaging/tiff/specification/TIFFTechNote2.txt)
- [TIFF-F/FX Extension (RFC2301)](http://www.ietf.org/rfc/rfc2301.txt)
- [TIFF/EP Extension (Wikipedia)](https://en.wikipedia.org/wiki/TIFF/EP)
- [Adobe TIFF Pages](http://partners.adobe.com/public/developer/tiff/index.html)
- [Unofficial TIFF FAQ](http://www.awaresystems.be/imaging/tiff/faq.html)
- [CCITT T.4 Compression](https://www.itu.int/rec/T-REC-T.4-198811-S/_page.print)
- [CCITT T.6 Compression](https://www.itu.int/rec/T-REC-T.6/en)

## TGA Format

Some useful links for documentation about the TGA format

- [Fileformat.info](https://www.fileformat.info/format/tga/egff.htm)
- [Tga Specification](http://www.dca.fee.unicamp.br/~martino/disciplinas/ea978/tgaffs.pdf)

## Bitmap Format

#### Some useful links for documentation about the bitmap format

- [Microsoft Windows Bitmap File](http://www.fileformat.info/format/bmp/egff.htm)
- [OS/2 Bitmap File Format Summary](http://www.fileformat.info/format/os2bmp/egff.htm)
- [Dr.Dobbs: The BMP File Format, Part 1](http://www.drdobbs.com/architecture-and-design/the-bmp-file-format-part-1/184409517)
- [Windows Bitmap File Format Specifications](ftp://ftp.nada.kth.se/pub/hacks/sgi/src/libwmf/doc/Bmpfrmat.html)

#### A set of bitmap test images, which can be used as reference for decoding

- [bmpsuite](http://entropymine.com/jason/bmpsuite/bmpsuite/html/bmpsuite.html)
- [eclecticgeek](http://eclecticgeek.com/dompdf/core_tests/image_bmp.html)

## Image Metadata

- [Exif Overview](https://www.media.mit.edu/pia/Research/deepview/exif.html)
- [EXIF 2.3 Specification](http://www.cipa.jp/std/documents/e/DC-008-2012_E.pdf)
- [Adobe XMP Pages](http://www.adobe.com/products/xmp.html)
- [Adobe XMP Developer Center](http://www.adobe.com/devnet/xmp.html)
- [IPTC Introduction](https://www.iptc.org/std/photometadata/documentation/userguide/)
- [Metadata structure JPEG](https://metacpan.org/pod/Image::MetaData::JPEG::Structures)