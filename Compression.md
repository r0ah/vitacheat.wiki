Is an advanced code type that applies the [[Write]] several times in different places in an ordered manner.

Type the first address is in the **B<sup>1</sup>-B<sup>8</sup>** and the desired value in **C<sup>1</sup>-C<sup>8</sup>**. To find out how far away the second address is, you can use a hex Calculator to subtract these two. Place that offset into the **E<sup>1</sup>-E<sup>8</sup>**.

If you would like to have the value increased each time the code is applied, use **F<sup>1</sup>-F<sup>8</sup>** to increase it.

## Format ##

<p align="center"><img src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Code-Types/Compression.png"></p>

## Definition ##

* **4**: Code-Type Identifier
* **X**: [[Bit]]
   * `0` - 8bit
   * `1` - 16bit
   * `2` - 32bit
* **A<sup>3</sup>-A<sup>4</sup>**: [Related Lines](https://github.com/r0ah/vitacheat/wiki/Related-Lines#compression)
   * `01` _(Not changeable)_
* **B<sup>1</sup>-B<sup>8</sup>**: Valid Memory Address
* **C<sup>1</sup>-C<sup>8</sup>**: Value
* **D<sup>1</sup>-D<sup>4</sup>**: Number of Compression
* **E<sup>1</sup>-E<sup>8</sup>**: Address Gap
* **F<sup>1</sup>-F<sup>8</sup>**: Value Gap (This increments the **C<sup>1</sup>-C<sup>8</sup>**) (Optional)

## Examples ##

### Increment the Valid Memory Address ###

This example will increment the valid memory address, with the value remaining static.

~~~~
_V0 Max All Items
$4001 81000000 00000063
$000A 00000004 00000000
~~~~

Compress the valid memory address `0x81000000` with the address gap of `0x04`. Number of compression is `0x0A`.

The code above is equivalent to:

~~~~
$0000 81000000 00000063 #CODE 1
$0000 81000004 00000063 #CODE 2
$0000 81000008 00000063 #CODE 3
$0000 8100000C 00000063 #CODE 4
$0000 81000010 00000063 #CODE 5
$0000 81000014 00000063 #CODE 6
$0000 81000018 00000063 #CODE 7
$0000 8100001C 00000063 #CODE 8
$0000 81000020 00000063 #CODE 9
$0000 81000024 00000063 #CODE 10
~~~~

### Increment the Valid Memory Address + Value ###

This example will increment the valid memory address and the value.

~~~~
_V0 Have All Items
$4001 81000000 00000063
$000A 00000004 00000001
~~~~

Compress the valid memory address `0x81000000` with the address gap of `0x04`. Compress the value `0x63` with the value gap of `0x01`. Number of compression is `0x0A`.

The code above is equivalent to:

~~~~
$0000 81000000 00000063 #CODE 1
$0000 81000004 00000064 #CODE 2
$0000 81000008 00000065 #CODE 3
$0000 8100000C 00000066 #CODE 4
$0000 81000010 00000067 #CODE 5
$0000 81000014 00000068 #CODE 6
$0000 81000018 00000069 #CODE 7
$0000 8100001C 0000006A #CODE 8
$0000 81000020 0000006B #CODE 9
$0000 81000024 0000006C #CODE 10
~~~~
