----------------
-- Memory Map --
----------------
-- 0000 to 3FFF RAM 16K

-- 4000 to BFFF Unallocated 32K

-- C000 to FFFF ROM 16K (Excludes FCE0-FCE3 and FFE0-FFE5)

-- C000 MS BASIC

-- FE00 WOZMON

-- I/O ports within memory map

-- FCE0 read ASCII value of key pressed

-- FCE1 valid key pressed status (1 = pressed)

-- FCE2 read ASCII byte available over the UART interface (115200,8,1,N)

-- FCE3 valid byte available over the UART interface status (1 = byte available)

-- FFE0 send byte to screen

-- FFE1 write to LED control port

-- FFE2 Set character colour (0 = Black, 1 = Blue, 2 = Red, 3 = Magenta, 4 = Green, 5 = Cyan, 6 = Yellow, 7 = White)

-- FFE3 Set background colour

-- FFE4 Set border colour

-- FFE5 Cursor on/off (0 off, 1 on)

