**What it is**

Level 5 has allocated memory to access several game functions directly in the Squirrel scripts. These functions can be used in any script

## CMND_GET_GAME_VERSION
- Return GAME_VER_SH if the game is Light
- Return GAME_VER_DR if the game is Shadow
```squirrel
if (CMND_GET_GAME_VERSION() == GAME_VER_SH) { 
  // Do only for Light Version
} else {
  //Do only for Shadow Version
}
```
## CMND_GET_ELASPED_FRAME
Return the number of frames elapsed
```squirrel
WaitFrame <- function ( number )
{
  while (number > 0) 
  {
    suspend();
    number -= CMND_GET_ELASPED_FRAME();
  }
};
```
## CMND_SET_SYS_IFLAG
Unknown
## CMND_GET_SYS_IFLAG
Unknown
## CMND_KEY_INPUT
Function with 2 argument:
- The button pressed can be "A", "B", "X", "Y" "L", "R", "Start", "Select", "Touch"
- The value of the button
  - "Down" if the button is pressed
  - "Up" if the button is not pressed
```squirrel
if (CMND_KEY_INPUT("A", "Down")) { 
  // Do only if user press A button
} else if (CMND_KEY_INPUT("B", "Down")) {
  // Do only if user press B button
}
```
## CMND_RANDOM
Return a random value between 0 and the argument passed
```squirrel
// Generate a random number from 0 to 9
local random = CMND_RANDOM(10)
if (random == 0) {
  // Lucky
} else {
  // Not Lucky
}
```
## CMND_GET_LANGUAGE_CODE
Return the language value of the game, value can be: "de", "en", "es", "fr", "it", "jp" (only on japanese version)
```squirrel
// Generate a random number from 0 to 9
local language = CMND_GET_LANGUAGE_CODE()
if (language != "fr") {
  // you are not french
}
```
## CMND_GET_HASH
Return the CRC32 of the player
```squirrel
local crc32 = CMND_GET_HASH("para_cp0008")
```
## CMND_IS_EQUIPMENT_MANIP
Unknown
## CMND_CREATE_MANIP_CHARA
Unknown
## CMND_CREATE_GUEST_CHARA
Creates a character that follows the main player
Function with 3 argument:
- Character Statut
  - 0 -> Player
  - 1 -> NPC
- Character Model
- Character Uniform
```squirrel
local apnus = CMND_CREATE_GUEST_CHARA(0, 1067, 16);
local alexZabel = CMND_CREATE_GUEST_CHARA(1, 17);
```
## CMND_CREATE_CHARA
Creates a character for some animation
Function with 6 arguments:
- Unknown
- Memory
- Model Path
- Unknown
- Unknown
- Unknown
```squirrel
local hTenmaH = CMND_CREATE_CHARA(3, "\x0082\x00c4\x0082\x00f1\x0082\x00dcH", "data/chr/model/waza/ev_chr/ev_cp0008a.xc", "dmy", 2, false);
CMND_LOAD_MOTION(hTenmaH, "data/chr/motion/waza/hqev010100/hqev010100_cp0008a.xc");
```
## CMND_SYNC_EVENT_CHARA
Unknown
## CMND_LOAD_MOTION
Unknown
## CreateEvLowMdlForNumber
Creates a npc, this function needs to be stored in a variable to call it later on\
Function with 3 arguments:
- Memory
- Player
- Uniform
```squirrel
local Axel = CreateEvLowMdlForNumber("\x0083g\x0083L\x0083kwD", 1710, 1);
```
## WaitLoading
Loads the npc from the CreateEvLowMdlForNumber function
```squirrel
WaitLoading(Axel);
```
## CMND_SET_ENABLE
Enables the npc that has been created\
Function with 2 arguments:
- Player variable
- Unknown
```squirrel
CMND_SET_ENABLE(Axel, true);
```
## SetCharaPosAndMotName
Positions the player\
Function with 6 arguments:
- Player variable
- X axis
- Z axis
- Y axis
- Player direction in degrees
- Memory
```squirrel
SetCharaPosAndMotName(Axel, [
		-6.0,
		0.30000001,
		-43.299999,
		180
	], "\x0097\x00a7\x0082\x00bf01");
```
## CMND_CHR_POS_VAL_TRG
Move a character\
Function with 7 arguments:
- Player variable
- X axis
- Z axis
- Y axis
- Unknown
- Unknown
- Unknown
```squirrel
CMND_CHR_POS_VAL_TRG(Axel, [
		-40.0,
		0.30000001,
		-40.0
	], 999, 0, EV_MINI_CHARA_MOVE_SPEED_WALK);
```
## CMND_CHR_TURN_AUTO_TRG
Turns the character around\
Function with 4 arguments:
- Player variable
- Unknown
- Player direction in degrees
- Unknown
```squirrel
CMND_CHR_TURN_AUTO_TRG(Axel, 0, -90, 1);
```