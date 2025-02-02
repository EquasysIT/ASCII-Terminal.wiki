----------------
-- Memory Map --
----------------

-- 0000 to 3FFF RAM 16K

-- 4000 to BFFF Unallocated 32K

-- C000 to FFFF ROM 16K (Excludes FCE0-FCE3 and FFE0-FFE7)

-- C000 MS BASIC

-- FE00 WOZMON


-- I/O ports within memory map


-- FCE0 read ASCII value of key pressed

-- FCE1 valid key pressed status (0 = not pressed, 1 = pressed)

-- FCE2 read ASCII byte available over the UART interface (115200,8,1,N)

-- FCE3 valid byte available over the UART interface status (0 = byte not available, 1 = byte available)

-- FFE0 send byte to terminal

-- FFE1 terminal busy (0 = not busy, 1 = busy)

-- FFE2 write to LED control port

-- FFE3 Set character colour (0 = Black, 1 = Blue, 2 = Red, 3 = Magenta, 4 = Green, 5 = Cyan, 6 = Yellow, 7 = White)

-- FFE4 Set background colour

-- FFE5 Set border colour

-- FFE6 Set cursor on/off state (0 = off, 1 = on)

-- FFE7 Set screen mode (0 = 32 x 20, 1 = 64 x 40)

