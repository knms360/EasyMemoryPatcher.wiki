### ReadBytes
    ReadBytes [address] [get length]
ex:

    MemoryPatcher ReadBytes 0x21C14E3E 4 /pname...
### ReadFloat
    ReadFloat [address]
ex:

    MemoryPatcher ReadFloat 0x21C14E3E /pname...
### ReadDouble
    ReadDouble [address]
ex:

    MemoryPatcher ReadDouble 0x21C14E3E /pname...
### ReadInt
    ReadInt [address]
ex:

    MemoryPatcher ReadInt 0x21C14E3E /pname...
### ReadLong
    ReadLong [address]
ex:

    MemoryPatcher ReadLong 0x21C14E3E /pname...
### ReadUInt
    ReadUInt [address]
ex:

    MemoryPatcher ReadUInt 0x21C14E3E /pname...
### Read2ByteMove
    Read2ByteMove [address] [move length]
ex(.bat):

    set i=1
    :loop
    MemoryPatcher Read2ByteMove 0x21C14E3E %%i /pname...
    set /a i+=2
    if %i% leq 10 goto loop
### ReadIntMove
    ReadIntMove [address] [move length]
ex(.bat):

    set i=1
    :loop
    MemoryPatcher ReadIntMove 0x21C14E3E %%i /pname...
    set /a i+=4
    if %i% leq 10 goto loop
### ReadUIntMove
    ReadUIntMove [address] [move length]
ex(.bat):

    set i=1
    :loop
    MemoryPatcher ReadUIntMove 0x21C14E3E %%i /pname...
    set /a i+=4
    if %i% leq 10 goto loop
### Read2Byte
    Read2Byte [address]
ex:

    MemoryPatcher Read2Byte 0x21C14E3E /pname...
### ReadBits
    ReadBits [address]
ex:

    MemoryPatcher ReadBits 0x21C14E3E /pname...