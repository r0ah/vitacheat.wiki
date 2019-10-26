Pointer version of the [[Write]] code type.

Pointers are advanced codes that write to addresses that move around.

Sometimes developers move blocks of RAM around. To keep track of this movement, a specific address keeps track of that block's starting point. The location of an address within that block is called an Offset and is the distance from the start of the block to the desired location. Often, that location is another pointer, leading to a new movable block. To follow a second, third or more pointers, use the pointer level.

Put the pointer's address into the **B<sup>1</sup>-B<sup>8</sup>** and the value you would like in the **D<sup>1</sup>-D<sup>8</sup>**.

Select how many pointers you need to follow in the **A<sup>3</sup>-A<sup>4</sup>** and put each of their offsets into an subsequent **C<sup>1</sup>-C<sup>8</sup>**. You can create up to 5 levels. The first offset is at the top, and the last offset is at the bottom.

## Format ##

<p align="center"><img src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Code-Types/Pointer-Write.png"></p>

## Definition ##

* **3**: Code-Type Identifier
* **X**: [[Bit]]
   * `0` - 8bit
   * `1` - 16bit
   * `2` - 32bit
* **A<sup>3</sup>-A<sup>4</sup>**: [[Pointer Level]]
* **B<sup>1</sup>-B<sup>8</sup>**: Valid Memory Address
* **C<sup>1</sup>-C<sup>8</sup>**: 1<sup>st</sup> Pointer Offset _(You can add more pointer offsets)_
* **D<sup>1</sup>-D<sup>8</sup>**: Value

## Examples ##

Example of a level 1 pointer:

~~~~
_V0 Max Gold
$3201 81000000 000005ED #POINTER LEVEL 1
$3300 00000000 3B9AC9FF #THE VALUE (32bit)
~~~~

## Pointer Level ##

It is important to learn more about the pointer pointer level. Refer to [this](https://github.com/r0ah/vitacheat/wiki/Pointer-Level) page for details.
