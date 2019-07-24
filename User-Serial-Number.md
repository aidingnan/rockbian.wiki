User Serial Number is a serial number derived from a hardware-based unique id. For Dingan Backus, this id is the chip id of the atecc508/608a crypto-auth IC.

This chip has a 72-bit unique id. The first two bytes are fixed as `0123` and the last byte as `ee`. The other 48-bits are random.

USN devides such 48 bits into two groups: 13-bit high group and 35 bit-low group. 

The high group are devided by 96, resulting a quotient q ranging over [0..85] and a remainder r in [0..95].

`H0` is defined as `q + 10`, resulting a two digit number in [10..95].

`H1` is defined as `r + 3`, resulting a number in [3..98]. If the value is a single-digit number, a leading zero is padded to ensure `H1` is a double digit number.

The low group are encoded using a Base32 alphabet (5 bits per char) and are translated into 7 characters.

The final USN are represented as:

`$H0$H1-E$L0$L1$L2-$L3$L4$L5$L6`

Example: `9244-EDYM-535W`

'E' is inserted to denote the id is derived from atecc chip.


98-E8-FB

