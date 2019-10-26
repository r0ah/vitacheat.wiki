This code type will copy the value from one address to another.

Put the address you want changed into **A<sup>1</sup>-A<sup>8</sup>** and the address that you want to copy from in **B<sup>1</sup>-B<sup>8</sup>**.

## Format ##

<p align="center"><img src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Code-Types/MOV.png"></p>

## Definition ##

* **5**: Code-Type Identifier
* **X**: [[Bit]]
   * `0` - 8bit
   * `1` - 16bit
   * `2` - 32bit
* **A<sup>1</sup>-A<sup>8</sup>**: Write Value to this Valid Memory Address
* **B<sup>1</sup>-B<sup>8</sup>**: Copy Value from this Valid Memory Address

## Examples ##

~~~~
_V0 Infinite Money
$5200 85E66054 850799C8
~~~~

Copy value from `0x850799C8` (32bit) and write value to `0x85E66054` (32bit).

~~~~
_V0 Infinite Special
$5200 83E70EC8 83E70ECC
~~~~

Copy value from `0x83E70ECC` (32bit) and write value to `0x83E70EC8` (32bit).
