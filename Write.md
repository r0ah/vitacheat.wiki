Write value to a specific static memory address.

Put the desired address in the **A<sup>1</sup>-A<sup>8</sup>** and put your desired value in the **B<sup>1</sup>-B<sup>8</sup>**.

## Format ##

<p align="center"><img src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Code-Types/Write.png"></p>

## Definition ##

* **0**: Code-Type Identifier
* **X**: [[Bit]]
   * `0` - 8bit
   * `1` - 16bit
   * `2` - 32bit
* **A<sup>1</sup>-A<sup>8</sup>**: Valid Memory Address
* **B<sup>1</sup>-B<sup>8</sup>**: Value

## Examples ##

~~~~
_V0 Infinite Money
$0200 81000000 3B9AC9FF
~~~~

Write the value of `0x3B9AC9FF` (32bit) to the valid memory address `0x81000000`.

### Detailed Example ###

To lock your HP at 100, we need to put our HP's address (I'll use `0x83001337`) into **A<sup>1</sup>-A<sup>8</sup>** and `0x64` (100) into **B<sup>1</sup>-B<sup>8</sup>**.

~~~~
_V0 100 HP
$0200 83001337 00000064
~~~~
