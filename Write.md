### WriteMemory
    WriteMemory [address] [type] [Value based on type]
### WriteMemory byte
    WriteMemory [address] byte [byte(0x00)]
ex:

    WriteMemory 0x21C14E3E byte 0xFF /pname...
### WriteMemory bytes
    WriteMemory [address] bytes [bytes(0x00 0x00...)]
ex:

    WriteMemory 0x21C14E3E bytes "0xFF 0x01 0x02" /pname...
### WriteMemory float
    WriteMemory [address] float [float(0.00)]
ex:

    WriteMemory 0x21C14E3E float 1.5 /pname...
### WriteMemory int
    WriteMemory [address] int [int(0)]
ex:

    WriteMemory 0x21C14E3E int 500 /pname...
### WriteMemory string
    WriteMemory [address] string [string(abc)]
ex:

    WriteMemory 0x21C14E3E string "This is a test" /pname...
### WriteMemory long
    WriteMemory [address] long [long(0xFFFFFFFFFFFFFFFF)]
ex:

    WriteMemory 0x21C14E3E long 0x012345678910 /pname...
### WriteMove
    WriteMove [address] [type] [Value based on type]
ex(.bat):

    set i=1
    :loop
    WriteMove 0x21C14E3E byte 0xFF %%i /pname...
    set /a i+=1
    if %i% leq 10 goto loop
### WriteBytes(Not WriteMemory bytes)
    WriteBytes [address] [bytes(000000...)]
ex:

    WriteBytes 0x21C14E3E "FF00A231BF" /pname...
### WriteBits
    WriteBits [address] [bytes(00000000)]
ex:

    WriteBits 0x21C14E3E "01001010" /pname...

Note:Please enter using the binary number system