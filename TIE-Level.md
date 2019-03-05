The pointer write use TIE Level instead of [[Related Lines]].

TIE Level refers to the number of pointer codes. The default is level 1 but most pointers are level 2 or 3. There are pointers that can go as high as level 6.

To better illustrate, refer to the examples below.

## TIE Level 1 Pointer Code ##

~~~~
_V0 Level 1 Pointer Code
$3101 823009C4 000009E4 #TIE LEVEL 1
$3300 00000000 000003E7 #THE VALUE (16bit)
~~~~

## TIE Level 2 Pointer Code ##

~~~~
_V0 Level 2 Pointer Code
$3102 823009C4 000009E4 #TIE LEVEL 1
$3100 00000000 0000084C #TIE LEVEL 2
$3300 00000000 000003E7 #THE VALUE (16bit)
~~~~

## TIE Level 3 Pointer Code ##

~~~~
_V0 Level 3 Pointer Code
$3103 823009C4 000009E4 #TIE LEVEL 1
$3100 00000000 0000084C #TIE LEVEL 2
$3100 00000000 000002D0 #TIE LEVEL 3
$3300 00000000 000003E7 #THE VALUE (16bit)
~~~~

## TIE Level 4 Pointer Code ##

~~~~
_V0 Level 4 Pointer Code
$3104 823009C4 000009E4 #TIE LEVEL 1
$3100 00000000 0000084C #TIE LEVEL 2
$3100 00000000 000002D0 #TIE LEVEL 3
$3100 00000000 00000F64 #TIE LEVEL 4
$3300 00000000 000003E7 #THE VALUE (16bit)
~~~~

And so on…
