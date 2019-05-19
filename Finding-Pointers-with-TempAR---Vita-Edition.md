TempAR - Vita Edition is a new version of TempAR's Pointer searcher program made by Yohoki. It is brand new and does not yet have a tutorial. So, for now, familiarize yourself with the normal TempAR method of finding pointers below until we can make a new one!
***
This is a quick and simple guide on how to search for pointers for games with DMA that VitaCheat can use. The Vita games are notorious in using DMA (Dynamic Memory Allocation). One example is Stardew Valley. Let say you search for code reference in Stardew Valley and you've found some references and they work. Then you close the game. The next time you launch game the code reference that you have previously searched doesn't work anymore because code reference have shifted. This is why we need pointers.

This would not be possible without the various contributions from the people mentioned in the [credits](https://github.com/r0ah/vitacheat/wiki/Finding-Pointers-With-TempAR#credits). This is a community effort.

This guide is based on xJam.es's (raing3) guide from [MaxConsole](https://www.maxconsole.com/threads/finding-pointer-codes-with-gateway-ram-dump.40383/).

## VitaCheat Manuals ##

* [Users & CheatFile manual](https://github.com/r0ah/vitacheat/raw/master/plugin/manual/)

> Password is `psvitacheat`	

## Difficulty ##

Moderate, must have experience on how to use VitaCheat.

## Requirements ##

* [TempAR](http://raing3.gshi.org/files/psp/tools/pointer_searcher.zip) or [TempAR - Vita Edition](https://github.com/Yohoki/TempAR-Vita/releases)

* [VitaCheat](https://github.com/r0ah/vitacheat/raw/master/plugin/)

## Tutorial ##

We'll be using the game Stardew Valley (1.02 Comp Pack) as an example and we'll be searching for the stamina which is a floating point value. Make sure you have enough space on your memory card.

> **Note**: Stardew Valley have DMA (obviously) but just to make it clear, the code reference that you see in this guide is not necessarily your code reference. If you follow this tutorial you should get the same pointer code.	

### Step 1: Get Code Reference and Dump the Memory ###

We need two code references and two memory dumps so you'll have to do this step two times.

1. Launch the game and start by searching code reference for the stamina. The default stamina value is `270` in floating point.

<p align="center"><img width="450" src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Pointers-With-TempAR/43682637-35b7d0f8-98ad-11e8-9006-54970ee1115f.png"></p>

2. Open the VitaCheat by pressing ![psvita-l](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-l.png) + ![psvita-r](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-r.png) + ![psvita-up](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-up.png) and go to the `Go Search` menu. Select the value field and press ![psvita-square](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-square.png) to switch the value type to float. Enter `270`, type `32-bit` and set the range to `0x81000000 - 0x89000000` then press the `First Search`.

> **Note**: Floating point values are always 32-bit.	

<p align="center"><img width="450" src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Pointers-With-TempAR/43682638-3665c0d2-98ad-11e8-975e-45b6d0670b95.png"></p>

3. Once search is done, we get 11 suspicious results. Quit VitaCheat to return to the game and use the pickaxe to lower your stamina to `268`. The hex value of `268 (Float)` is `0x43860000` ([converter](https://gregstoll.dyndns.org/~gregstoll/floattohex/)), remember this <a name="step-3-value">value</a> because we need it later.

4. Open VitaCheat and go back to the `Go Search` menu. Press the ![psvita-triangle](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-triangle.png) and you'll see the address which value have changed or updated. In my case, I got `0x852E877C`. Write it down.

<p align="center"><img width="450" src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Pointers-With-TempAR/43683979-a4b29bca-98c9-11e8-8acb-255625a5f13b.png"></p>

> **Note**: Since the result is only 11 in this case it's better to browse for the code reference manually by pressing the ![psvita-triangle](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-triangle.png). But if you get hundreds or thousands of results then you need to update the stamina/money/item value by using the pickaxe in this case or by buying items or using items, etc. Once the value is updated enter the updated value and then press the `Search Again`. This will eliminate useless results. Refer to the [User's manual](https://github.com/r0ah/vitacheat/wiki/Finding-Pointers-With-TempAR#vitacheat-manuals) for details.	

5. Now that we have our reference we can now dump the memory. Go to the `Cross-Memory` menu and Choose `Export Memory Safe Mode`. Set range to `0x81000000 - 0x86000000` and press the start button to begin dumping. Once done you'll get `PCSE01235_0x81000000_0x86000000_0.bin` under `ux0:vitacheat/mem/`. Sometimes memory dump fails (see [TempAR Tips: Corrupted Memory Dump](https://github.com/r0ah/vitacheat/wiki/Pointer-Search-Tips#corrupted-memory-dump)).

<p align="center"><img width="450" src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Pointers-With-TempAR/43682640-373bb8c2-98ad-11e8-9bb1-0e30b4469370.png"></p>

> **Note**: My code reference starts at `0x85` so my range is `0x81000000 - 0x86000000`.	

6. Once done quit the game to reshuffle the memory locations then repeat the whole process again to get the second code reference and memory dump.

### Step 2: Get the Pointer Code with TempAR ###

By following the steps above you should now have two memory dumps:

* `PCSE01235_0x81000000_0x86000000_0.bin`

* `PCSE01235_0x81000000_0x86000000_1.bin`

And two of my code reference:

* `0x852E877C`

* `0x85392CCC`

***	

Launch TempAR and follow the settings below:

| Name | Values | 
| ------------- | ------------- | 
| **Memory Dump** | `PCSE01235_0x81000000_0x86000000_0.bin` | 
| **Address** | `852E877C` | 
| **Memory Dump** | `PCSE01235_0x81000000_0x86000000_1.bin` | 
| **Address** | `85392CCC` | 
| **Mode** | Other... | 
| **Base Address** | `0x81000000` | 
| **Maximum Offset** | `0x1000` | 
| **Value** | `0x43860000` <br>	_Remember the hex value from [Step 1-3](#step-3-value)? Enter it here._<br>	<br>	<p align="center"><img width="300" src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Pointers-With-TempAR/43683452-9f81bcea-98be-11e8-8613-3ad96a34bb8b.png"></p> | 
| **32-bit** | Checked<br>	_Because our value is a floating point_ | 
| **Only Display the Optimal Pointer Paths** | Checked | 
| **RAW Code** | Unchecked | 
| **Include Negatives** | Unchecked<br>	_Check this if positive pointers yield no results_ | 
| **Real Addresses** | Checked | 
| **CWCheat** | Checked | 

<p align="center"><img src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Pointers-With-TempAR/43683929-91447bf4-98c8-11e8-9ee5-91d98a1c7166.png"></p>

And now we have the pointer code which is `0x849FFB30`! If you followed this tutorial then you should get the same pointer code.

> **Note**: If you get multiple green results always prioritize the first result and if that didn't work continue testing each green results until you get the pointer code.	

> **Note**: Now if there's no green result then use the `Include Negatives` or increase the `Maximum Offset` (see [TempAR Tips: Extending the Base Address & Maximum Offsets](https://github.com/r0ah/vitacheat/wiki/Pointer-Search-Tips#extending-the-base-address--maximum-offsets)). If there's still no green results then you're either using wrong code reference, the wrong value or the game you're trying to crack have multi-level pointers. Refer to [[Finding Multi-Level Pointers With TempAR]].	

### Step 3: Converting CWCheat Code to VitaCheat ###

Now that we have our level 1 pointer code the next step is to convert the CWCheat code to VitaCheat format (see [TempAR Tips: Levels](https://github.com/r0ah/vitacheat/wiki/Pointer-Search-Tips#levels)).

~~~~
_C0 Generated Code
_L 0x639FFB30 0x43860000
_L 0x00020001 0x0000022C
~~~~
	
~~~~
_V0 Infinite Stamina
$3201 849FFB30 0000022C
$3300 00000000 44098000
~~~~

<p align="center"><img width="600" src="https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/Finding-Pointers-With-TempAR/43683930-919b8ae8-98c8-11e8-8f13-623d26d8cec7.png"></p>

* **_V0 Infinite Stamina**: Is the code description

* **$3201**: `$3` is the identifier for the pointer code

* **849FFB30**: The level 1 pointer code. Follow the green result because that's the real address (see [TempAR Tips: Real Address](https://github.com/r0ah/vitacheat/wiki/Pointer-Search-Tips#real-address)).

* **0000022C**: The level 1 pointer value	

* **44098000**: The cheat value. It can be 999 (float) which is `0X4479C000` or whatever value you want.

Refer to the [Cheatfile manual: Pointer Write](https://github.com/r0ah/vitacheat/wiki/Finding-Pointers-With-TempAR#vitacheat-manuals) to learn more about the VitaCheat's identifiers.

## Credits ##

* **AnalogMan** & **0x3000027E** - For [suggesting](https://gbatemp.net/threads/vitacheat-finalcheat-database.485343/page-27#post-7893046) that TempAR can be used for the VitaCheat's memory dump 
* **Smoker1** - For giving me the heads up about eighthdayregret's findings
* **eighthdayregret** - For proving that TempAR actually worked with VitaCheat and for providing the **correct information** of VitaCheat's [values](https://gbatemp.net/threads/finding-pointers-in-psvitacheat-possible.512660/#post-8181683) that can be used for TempAR
* **xJam.es** - The author of the MaxConsole [article](https://www.maxconsole.com/threads/finding-pointer-codes-with-gateway-ram-dump.40383/)
* **raing3** - The creator of TempAR
* **FINALCHEAT** - The creator of VitaCheat
