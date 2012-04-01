# Windows
Windows installation 
## Windows 2000 or earlier
Unsupported
## Windows XP
Windows XP is supported in Rufus with the following limitations:
* Only XP SP2 and later
* Only target machine is expected to have only one HDD
## Windows 2003
Same limitations as Windows XP, except for SP. Windows 2003 ISOs should work from first release. Note however that we patch setupldr.bin to remove the CRC check on the 32 bit part (which we also patch), and only the stupldr.bin from 2003 SP1 was tested
## Windows Vista, Windows 7, Windows 8 Preview
These platforms should work without special considerations needed.
