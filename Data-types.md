# Rows and columns

Rows include `NUMBER`, `TOP`, `HOME`, `BOTTOM`, and `THUMB`. These can also be referred to using their associated numbers, which are `0`, `1`, `2`, `3`, `4` respectively.

Columns are given as integers. `0` should correspond to the first keys at the left edge of the keyboard, which on on ANSI boards means the `` ` ``, `tab`, `shift`, and `ctrl` keys. The number increases to the right.

# Fingers

Fingers are specified with two uppercase characters, the first describing the hand and the second describing the identity of the finger. A finger called `UNKNOWN` also exists, and is used for any key that is not specified in the fingermap. Each finger can alternatively be referred to using an associated number, as follows:

    LP = -5
    LR = -4
    LM = -3
    LI = -2
    LT = -1
    RT = 1
    RI = 2
    RM = 3
    RR = 4
    RP = 5
    UNKNOWN = 0

# Coordinates

Coordinates are specified by pairs of floats, which are interpreted as x and y. Whole numbers will be automatically converted to floats.

The origin point `(x=0.0, y=0.0)` is vertically aligned with the center of the leftmost key (depending on the board, this may be the `` ` `` key) and horizontally aligned with the center of the thumb row (which is assumed to be one unit high, though on some physical boards this is not the case). On an ANSI keyboard, this means the origin would be on the LCtrl key somewhere. 

`x` increases to the right, and `y` increases upward.

Keys should be specified by the coordinates of *where they are pressed*, or rough estimates thereof, whenever possible. This might not be the center of the key, especially if the key is not one square unit in size. Currently, the spacebar is assumed to be pressed with the right thumb, and its coordinates are specified accordingly. For left thumb spacing, this could be redefined or the spacebar could conceivably be coded as two separate keys. However, currently the exact coordinates of keys in the thumb row don't really affect anything.