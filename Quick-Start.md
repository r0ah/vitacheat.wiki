## How to Install the Plugin ##

> **Note**: Make sure your tai config is on `ur0:tai`.

1. Download the latest VitaCheat from the plugin [directory](https://github.com/r0ah/vitacheat/blob/master/plugin/).
2. Extract the downloaded archive file and copy the contents to your PSVita.
   * Copy `vitacheat.skprx` to `ur0:vitacheat`
   * Copy `vitacheat.suprx` to `ux0:vitacheat`
   * Copy `font.dat` to `ux0:vitacheat/font`.
3. Edit your tai `config.txt` and add:

~~~~
*KERNEL
ur0:vitacheat/vitacheat.skprx
~~~~

4. Reboot your Vita.

To initiate the plugin, press the ![psvita-l](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-l.png) + ![psvita-right](https://raw.githubusercontent.com/wiki/r0ah/vitacheat/images/PSVita-Buttons/psvita-right.png) while playing a game.

## How to Add PSV Files to the VitaCheat DB ##

1. Download the repo manually by clicking on this [link](https://github.com/r0ah/vitacheat/archive/master.zip). You can also clone the repo by [HTTPS](https://github.com/r0ah/vitacheat.git) or [SSH](git@github.com:r0ah/vitacheat.git).
2. Extract the downloaded archive file and copy the contents to your PSVita:
   * Copy the `db` folder to `ux0:vitacheat/`.
