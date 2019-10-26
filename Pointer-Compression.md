Pointer version of the [[Compression]] code type.

## Format ##

<p align="center"><img src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Code-Types/Pointer-Compression.png"></p>

## Definition ##

* **7**: Code-Type Identifier
* **X**: [[Bit]]
   * `0` - 8bit
   * `1` - 16bit
   * `2` - 32bit
* **A<sup>3</sup>-A<sup>4</sup>**: [[Pointer Level]]
* **B<sup>1</sup>-B<sup>8</sup>**: Valid Memory Address
* **C<sup>1</sup>-C<sup>8</sup>**: 1<sup>st</sup> Pointer Offset
* **D<sup>1</sup>-D<sup>8</sup>**: 2<sup>nd</sup> Pointer Offset (Optional)
* **E<sup>1</sup>-E<sup>8</sup>**: Value
* **F<sup>1</sup>-F<sup>4</sup>**: Number of Compression
* **G<sup>5</sup>-G<sup>8</sup>**: Address Gap
* **H<sup>5</sup>-H<sup>8</sup>**: Value Gap (This increments the E<sup>1</sup>-E<sup>8</sup>) (Optional)
* **77**: _(Not changeable)_

**Note**: Ellipses means you can add more pointer offsets.

**Note**: I lowered the Address Gap (`G`) and Value Gap (`H`) range from <sup>1-8</sup> to <sup>5-8</sup>. I think <sup>1-8</sup> is too much and I don't think <sup>1-4</sup> really works.

## Examples ##

### Increment the Pointer Offset ###

This example will increment the pointer offset, with the value remaining static.

~~~~
_V0 Max Stats
$7203 818714E8 00000FDC
$7200 00000000 0000000C
$7200 00000000 000005DD
$7703 00000000 000003E6
$0002 00000004 00000000
~~~~

Compress the third pointer offset which is `0x05DD` with the address gap of `0x04`. Number of compression is `0x02`.

The code above is equivalent to:

~~~~
$3203 818714E8 00000FDC
$3200 00000000 0000000C
$3200 00000000 000005DD
$3300 00000000 000003E6

$3203 818714E8 00000FDC
$3200 00000000 0000000C
$3200 00000000 000005E1 #INCREMENT ADDRESS GAP: `0x05DD` + `0x04` = `0x05E1`
$3300 00000000 000003E6 #VALUE IS STATIC
~~~~

### Increment the Pointer Offset + Value ###

This example will increment the pointer offset and the value.

~~~~
_V0 Max Stats
$7203 818714E8 00000FDC
$7200 00000000 0000000C
$7200 00000000 000005DD
$7703 00000000 000003E6
$0002 00000004 00000063
~~~~

Compress the third pointer offset which is `0x05DD` with the address gap of `0x04`. Compress the value `0x03E6` with the value gap of `0x63`. Number of compression is `0x02`.

The code above is equivalent to:

~~~~
$3203 818714E8 00000FDC
$3200 00000000 0000000C
$3200 00000000 000005DD
$3300 00000000 000003E6

$3203 818714E8 00000FDC
$3200 00000000 0000000C
$3200 00000000 000005E1 #INCREMENT ADDRESS GAP: `0x05DD` + `0x04` = `0x05E1`
$3300 00000000 00000449 #INCREMENT VALUE GAP: `0x03E6` + `0x63` = `0x0449`
~~~~
