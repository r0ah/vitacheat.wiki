Write value to a specific static memory address.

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
