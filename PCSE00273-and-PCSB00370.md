## Baldren Max Str/Speed/Luck/Def ##

Enable the Max Stat Codes one at a time until they max out all stats at 9999.

## Teleport to dungeon notes ##

~~~~
_V0 Instant Teleport to X Dungeons [Save first]
$0200 81FF9A60 000000XX
$A200 810A0A7C 00000003
~~~~

Will teleport you to the dungeon/map of your choice. Save your game first, as this code will load your save to initiate teleport.

#### Some locations here:
* 00 Portal
* 01 Abandoned House
* 02 Castle Temwall
* 03 Tiny Maze
* 04 Isle of Damnation
* 05 Broad Kennel
* 06 Limwar´s House
* 07 Murky´s Basement
* 08 Meneres´s House
* 09 Zrah´s Camp
* 0A Old Vault
* 0B Skull Cave
* 0C Old Basement
* 0D Great Labyrinth
* 0E Horheim
* 0F Warehouse
* 10 Dripsone Cave
* 11 Thousand Eys
* 12 Cave of the Ancestors
* 13 Mining Shaft
* 14 Endless Passage
* 15 Forgotten Peak
* 16 Iocas´s House
* 17 Stormlord´s Den
* 18 Thief Citadel
* 19 Southport Mines
***

## Arnefon NPC Behavior Notes #

~~~~
_V0 Change Arnefon NPC's behavior [Talk to NPC]
$0200 81FF9B88 00000XXX
~~~~

What happens when you talk to Arnefon can be changed by using this code and putting the modifier you desire. There's a lot of things he can give you, from leveling up to boss fights. Here's some examples.

#### Normal Behavior ID:
* 7A5 - Arnefon Default Behavior
***
#### Activate Character in party IDs:
* 0C8 - Dozeru
* 13F - Serena
* 1BC - Baldren
* 292 - Zelorus
* 096 - Gordon
***
#### Story Progression IDs:
* 222 - Level up to 150
* 1C7 - Complete Whole Game
* 1C4 - Fight with Namoris
* 202 - Fight with Namoris 2 ?
***
#### Give Item IDs:
* 0A5 - Key
* 343 - Key
* 83C - Key
* 60A - Key
* 11C - Rainbow Medal
* 46D - Armor
* 59C - Armor
* 66A - Armor
* 731 - Armor
* 3B9 - Weapon
* 47A - Weapon
* 4FA - Weapon
* 538 - Weapon
* 7D3 - Weapon
***
> **Note:** You can find more stuff between 000-999

## Change Enemies in fight
~~~~
_V0 Change Enemy in Fight
$0100 821D8AA8 0000XXYY
~~~~
XX=Number of Enemies YY=Enemy ID
#### Enemy IDs:
* 53-55 = Namoris 