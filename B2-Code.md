This code type basically makes all address into relative. For example, the absolute address `0x816652E0` becomes a relative address `0x000652E0` and the _base_ (segX) `0x816` is automatically obtained by VitaCheat. To view the `segX` information, browse the memory then press the <kdb>R-Stick + Up</kdb> button. In the example screenshot below, it has the following info: `seg0:810xxxxx` and `seg1:81Cxxxxx`.

<p align="center"><img width="500" src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Code-Types/B2-Code-Screenshot.png"></p>

This solves the situation where the _base_ of different version occurs.

> **Note**: The $B2 Code type does not function on Firmware 3.60. You must be using z05 or z06 (preferably) on 3.65 or VitaCheat will crash when used.

## Format ##

<p align="center"><img src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Code-Types/B2-Code.png"></p>

## Definition ##

* **B2**: Code-Type Identifier
* **A<sup>3</sup>-A<sup>4</sup>**: Module Serial Number (The number can be found in a text file `PCSE00000.txt` when dumping the memory)
* **B<sup>8</sup>**:
   * `0` - seg0
   * `1` - seg1

## Examples ##

For example: the mai version of the [PCSH00181](https://github.com/r0ah/vitacheat/blob/master/PCSH00181.psv) Ys: Memories of Celceta has a different offset from the vitamin version.

~~~~
# PCSH00181 伊苏树海-1.00-MAI5 by dask

_V0 Money MAX
$A100 810C6872 0000BF00
Seg0:81000000-811F9188

# PCSH00181 伊苏树海-1.00-vitamin by dask

_V0 Money MAX
$A100 810C68D2 0000BF00
Seg0:81000060-811F91E8
~~~~

You can solve this problem with the `B` format code.

~~~~
# PCSH00181 伊苏树海-1.00 by dask

_V0 Money MAX
$B200 00000000 00000000
$A100 000C6872 0000BF00
~~~~

The above is an example of `seg0`. The application of `seg1` can try Ninja Dragon Sword 2+ on its own. With `$B200`, it can be used in the European version (PCSB00294) and Hong Kong version (PCSG00157).
