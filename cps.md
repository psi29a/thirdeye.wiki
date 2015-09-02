This kind of file contains images. Usually are 320x200 pixel in size, 256 colors for PC version.
The images can be compressed with different compression method. They may or may not contain a palette. The palette in case that it exist is placed just after the header. The image data is placed after the header and the palette.

It start with an header, with is the same used for compressed file:

    struct FHeader {
        unsigned short FileSize;
        unsigned short CompressionType;
        unsigned int   UncompressedSize;
        unsigned short PaletteSize;
    }

**FileSize:**  

    <Size of file with Header> for compression method 1, 2 and 3.  
    <Size of file with Header>-02h for compression method 0 and 4.  

**Compression Type:**  
Indicate the compression method used to store the image.  
0000h uncompressed  
0001h Crunch 1  
0002h Format 2  
0003h Format 3  
0004h Format 80  

**Uncompressed size:**  
Size of uncompressed file without header.  
Usually is 64000, that is right 320x200  

**Palette size:**  
Is the size of the palette.  
0000h palette not present  
0300h 256 colors palette (Lands Of Lore)  
0040h 1 palette of 32 Colors for EOB2 AMIGA (Muli window screens CPS as ' SCOUx.CPS')  
0080h 2 palettes of 32 Colors for EOB2 AMIGA (Muli window screens CPS as ' SCOUx.CPS')  
00C0h 3 palettes of 32 Colors palettes for EOB2 AMIGA (Muli window screens CPS as ' SCOUx.CPS')  
0100h 4 palettes of 32 Colors palettes for EOB2 AMIGA (Muli window screens CPS as ' SCOUx.CPS')  

PC: Once decompressed, the image is in standard VGA format 320x200 pixel, where 1 byte is 1 pixel.

http://eob.wikispaces.com/eob.cps