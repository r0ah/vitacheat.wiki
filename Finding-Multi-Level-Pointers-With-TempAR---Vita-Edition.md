TempAR - Vita Edition is a new version of TempAR's Pointer searcher program made by Yohoki. It is brand new and does not yet have a tutorial. So, for now, familiarize yourself with the normal TempAR method of finding pointers below until we can make a new one!
***
Before reading this section it is important that you have experience in finding level 1 pointers. Refer to the requirements section for details.

This would not be possible without the various contributions from eighthdayregret and Smoker1. This is a community effort. See [credits](https://github.com/r0ah/vitacheat/wiki/Finding-Multi-Level-Pointers-With-TempAR#Credits).

## Difficulty ##

Hard (tedious actually), must have experience in finding level 1 pointers.

## Requirements ##

[[Finding Pointers With TempAR]]

## Tutorial ##

In this tutorial I'm going to use the game Ar Nosurge Plus - Ode to an Unborn Star (USA) (NoNpDrm) as an example.

### Step 1: Get Code Reference and Dump the Memory ###

[Finding Pointers With TempAR: Step 1 - Get Code Reference and Dump the Memory](https://github.com/r0ah/vitacheat/wiki/Finding-Pointers-With-TempAR#step-1-get-code-reference-and-dump-the-memory)

My code reference is for the experience which have a value of `14 (0x0000000E)` (8-bit).

<p align="center"><img width="450" src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Multi-Level-Pointers-With-TempAR/Ar_Nosurge_Plus.png"></p>

### Step 2: Get the Pointer Code with TempAR ###

By following the steps above you should now have two memory dumps:

* `PCSE00707_0x81000000_0x8A000000_0.bin`

* `PCSE00707_0x81000000_0x8A000000_1.bin`

And two of my code reference:

* `0x8170B3B8`

* `0x8170BE78`

***	

Now here's the hard part. In order to get the multi-level pointer codes you'll have to go deep. Depending on the game you might have to go 2-3 levels. In the case of Ar Nosurge Plus the pointer code is level 2 so I only have to open each results one time.

This process will really test your patience as not only you have to go deep but you'll have to test each green results that you'll see. It's a tedious work.

***	

Launch TempAR and follow the settings below:

| Name | Values | 
| ------------- | ------------- | 
| **Memory Dump** | `PCSE00707_0x81000000_0x8A000000_0.bin` | 
| **Address** | `8170B3B8` | 
| **Memory Dump** | `PCSE00707_0x81000000_0x8A000000_1.bin` | 
| **Address** | `8170BE78` | 
| **Mode** | Other... | 
| **Base Address** | `0x81000000` | 
| **Maximum Offset** | `0x9000` | 
| **Value** | `0x0000000E` | 
| **8-bit** | Checked | 
| **Only Display the Optimal Pointer Paths** | Checked | 
| **RAW Code** | Unchecked | 
| **Include Negatives** | Unchecked<br>	_Check this if positive pointers yield no results_ | 
| **Real Addresses** | Checked | 
| **CWCheat** | Checked | 

<p align="center"><img src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Multi-Level-Pointers-With-TempAR/TempAR_Window.png"></p>

What we're going to do at this point is to expand each results until we see our multi-level pointer code. See [TempAR Tips: Expanding the Search Results](https://github.com/r0ah/vitacheat/wiki/Pointer-Search-Tips#expanding-the-search-results).

Since Ar Nosurge Plus is level 2 deep I only need to expand each results once.

First address `0x810E215C` yields no green results:

<p align="center"><img width="600" src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Multi-Level-Pointers-With-TempAR/TempAR_Results_01.png"></p>

Second one `0x811B67F0` is the same:

<p align="center"><img width="600" src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Multi-Level-Pointers-With-TempAR/TempAR_Results_02.png"></p>

Third one `0x815E68E0`? Nope:

<p align="center"><img width="600" src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Multi-Level-Pointers-With-TempAR/TempAR_Results_03.png"></p>

> **Note**: There are non-working green results in this segment.	

And the fourth address `0x815E68F0`:

<p align="center"><img width="600" src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Multi-Level-Pointers-With-TempAR/TempAR_Results_04.png"></p>

We scroll down and...

<p align="center"><img width="600" src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Multi-Level-Pointers-With-TempAR/TempAR_Results_05.png"></p>

Now we have the pointer code which is `0x89035F94`!

> **Note**: If you get multiple green results always prioritize the first result and if that didn't work continue testing each green results until you get the pointer code.	

> **Note**: Now if there's no green result then use the `Include Negatives` or increase the `Maximum Offset` (see [TempAR Tips: Extending the Base Address & Maximum Offsets](https://github.com/r0ah/vitacheat/wiki/Pointer-Search-Tips#extending-the-base-address--maximum-offsets)). If there's still no green results then you're either using wrong code reference or the wrong value.	

### Step 3: Converting CWCheat Code to VitaCheat ###

Now that we have our level 2 pointer code the next step is to convert the CWCheat code to VitaCheat format (see [TempAR Tips: Levels](https://github.com/r0ah/vitacheat/wiki/Pointer-Search-Tips#levels)).

~~~~
_C0 Generated Code
_L 0x68035F94 0x0000000E
_L 0x00000002 0x00003128
_L 0x20001680 0x00000000
~~~~

~~~~
_V0 Max Experience
$3202 89035F94 00001680
$3200 00000000 00003128
$3300 00000000 000F423F
~~~~

~~~~
[[[0x89035F94]+0x1680]+0x3128] = 0x000F423F (32-bit)	
~~~~

***	

<p align="center"><img src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Multi-Level-Pointers-With-TempAR/Pointer_Write.png"></p>

* **$3XZZ**: 

   * **$3** is the identifier for the pointer write

   * **X** is the bits (8-bit/16-bit/32-bit)

   * **ZZ** The tie level. In this case it's level 2 so `02`.

* **$3300**: This the default value for the pointer write

* **89035F94**: The pointer code. Follow the green result because that's the real address (see [TempAR Tips: Real Address](https://github.com/r0ah/vitacheat/wiki/Pointer-Search-Tips#real-address)).

   * **00001680**: The first pointer value

   * **00003128**: The second pointer value

* **000F423F**: The cheat value. It can be whatever you want.

Refer to the [Cheatfile manual: Pointer Write](https://github.com/r0ah/vitacheat/wiki/Finding-Pointers-With-TempAR#vitacheat-manuals) to learn more about the VitaCheat's identifiers.

## Credits ##

Thanks to you guys for the information you have shared with me.

* **Yohoki** Creator of TempAR - Vita Edition
* **eighthdayregret**
* **Smoker1**
* **xJam.es** - The author of the MaxConsole [article](https://www.maxconsole.com/threads/finding-pointer-codes-with-gateway-ram-dump.40383/)
* **raing3** - The creator of TempAR
* **FINALCHEAT** - The creator of VitaCheat