This code type is useful when you want your code to be activated based on the button input.

## Format ##

<p align="center"><img src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Code-Types/Button-PAD.png"></p>

## Definition ##

* **C**: Code-Type Identifier
* **X**: [[Bit]]
   * `2` - (32bit) _(Not changeable)_
* **A<sup>3</sup>-A<sup>4</sup>**: [Related Lines](https://github.com/r0ah/vitacheat/wiki/Related-Lines#button-pad)
* **B<sup>5</sup>-B<sup>8</sup>**: Button Type
   * `0000` - Undefined
   * `0001` - Vita (Default)
   * `0002` - PSTV
   * `0004` - DualShock 3
   * `0008` - DualShock 4
* **C<sup>1</sup>-C<sup>8</sup>**: Buttons
   * `00000001` - ![psvita-select](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-select.png)
   * `00000008` - ![psvita-start](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-start.png)
   * `00000010` - ![psvita-up](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-up.png)
   * `00000020` - ![psvita-right](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-right.png)
   * `00000040` - ![psvita-down](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-down.png)
   * `00000080` - ![psvita-left](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-left.png)
   * `00000100` - ![psvita-l](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-l.png)
   * `00000200` - ![psvita-r](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-r.png)
   * `00001000` - ![psvita-triangle](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-triangle.png)
   * `00002000` - ![psvita-circle](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-circle.png)
   * `00004000` - ![psvita-cross](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-cross.png)
   * `00008000` - ![psvita-square](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-square.png)
   * `00000000` - null

## Examples ##

~~~~
_V0 Button PAD
$C201 00000001 00000300
$0200 8xxxxxxx xxxxxxxx
~~~~

Pressing the ![psvita-l](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-l.png) + ![psvita-r](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-r.png) will execute the  following `0x01` related lines of code `$0200 8xxxxxxx xxxxxxxx`.

### Button Combo ###

![psvita-square](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-square.png) + ![psvita-select](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-select.png):

~~~~
_V0 Button PAD
$C201 00000001 00008001
$0200 8xxxxxxx xxxxxxxx
~~~~

![psvita-r](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-r.png) + ![psvita-down](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-down.png):

~~~~
_V0 Button PAD
$C201 00000001 00000240
$0200 8xxxxxxx xxxxxxxx
~~~~
