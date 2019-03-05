Pointer version of the [[Write]] code-type.

Some games has DMA (Dynamic Memory Allocation) and to beat it we use pointer code-types. See [[Finding Pointers With TempAR]] for details.

## Format ##

<p align="center"><img src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Code-Types/Pointer-Write.png"></p>

## Definition ##

* **3**: Code-Type Identifier
* **X**: [[Bit]]
   * `0` - 8bit
   * `1` - 16bit
   * `2` - 32bit
* **A<sup>3</sup>-A<sup>4</sup>**: [[TIE Level]]
* **B<sup>1</sup>-B<sup>8</sup>**: Valid Memory Address
* **C<sup>1</sup>-C<sup>8</sup>**: 1<sup>st</sup> Pointer Offset _(You can add more pointer offsets/TIE Level)_
* **D<sup>1</sup>-D<sup>8</sup>**: Value

## Examples ##

Example of a level 1 pointer:

~~~~
_V0 Max Gold
$3201 81000000 000005ED #TIE LEVEL 1
$3300 00000000 3B9AC9FF #THE VALUE (32bit)
~~~~

## TIE Level ##

It is important to learn more about the pointer TIE Level. Refer to [this](https://github.com/r0ah/vitacheat/wiki/TIE-Level) page for details.
