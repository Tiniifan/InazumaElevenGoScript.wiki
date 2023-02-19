**What it is**

Level 5 has allocated memory to access several game functions directly in the Squirrel scripts. 
These functions start with "CMND and can be used in any script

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
## CMND_SET_ENABLE
Enables a function that has been created\
Function with 2 arguments:
- Variable
- Unknown
```squirrel
CMND_SET_ENABLE(Arion, true);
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
CMND_CHR_POS_VAL_TRG(Arion, [
		-40.0,
		0.30000001,
		-40.0
	], 999, 0, EV_MINI_CHARA_MOVE_SPEED_WALK);
```
## CMND_CHR_TURN_AUTO_TRG
Turns the character around\
Function with 4 arguments:
- Player variable
- Turn to player
 - 0 -> Standard
 - Player variable -> Turns to player
- Player direction in degrees (keep it as 0 if the 2nd argument is a player variable)
- Unknown
```squirrel
CMND_CHR_TURN_AUTO_TRG(Arion, 0, -90, 1);
```
## CMND_SET_MOTION
Allows a character to a gesture\
There are a couple different gestures based on the memory\
Function with 3 arguments:
- Player variable
- Memory
  - \x0097\x00a7\x0082\x00bf07\x0089\x00ef\x0098b01 -> Nod
  - \x0097\x00a7\x0082\x00bf07 -> Wave
  - \x0097\x00a7\x0082\x00bf07\x0089\x00ef\x0098b03 -> Hands together
  - \x0097\x00a7\x0082\x00bf01\x0089\x00ef\x0098b03 -> Fired up
  - \x0097\x00a7\x0082\x00bf01\x0089\x00ef\x0098b02 -> Hand forward
  - \x0097\x00a7\x0082\x00bf07\x0089\x00ef\x0098b02 -> Give
-Unknown
```squirrel
CMND_SET_MOTION(Arion, "\x0097\x00a7\x0082\x00bf07\x0089\x00ef\x0098b01", 2);
```
## CMND_SET_ICON_TO_CHARA
Shows an icon above the player's head\
There are a couple different icons based on the memory\
Functions with 2 arguments:
- Player variable
- Memory
  - \x0083r\x0083b\x0083N\x0083\x008a01 -> Exclamation mark
  - \x0083n\x0083b\x0082\x00c6\x0082\x00b7\x0082\x00e901 -> Cheer
```squirrel
CMND_SET_ICON_TO_CHARA(Arion, "\x0083r\x0083b\x0083N\x0083\x008a01");
```
## CMND_LOAD_IMAGE
Loads an image, this function needs to be stored in a variable to call it later on\
Function with 2 arguments:
- Memory
- Image location
```squirrel
local hImg = CMND_LOAD_IMAGE("\x008cx\x008d\x0090\x0094w\x008ci", "data/img/ctn01.xi");
```
## CMND_DELETE_IMAGE
Deletes created image\
Function with 1 argument:
- Image name
```squirrel
CMND_DELETE_IMAGE(hImg);
```
## CMND_TEAM_GP_RECV_ALL
Recovers all GP/FP from your team
```squirrel
CMND_TEAM_GP_RECV_ALL();
```
## CMND_TEAM_TP_RECV_ALL
Recovers all TP from your team
```squirrel
CMND_TEAM_TP_RECV_ALL();
```
## CMND_SOCCER_BATTLE
Start a football battle\
Function with 3 arguments:
- Battle map
- Battle script
- Unknown
```squirrel
CMND_SOCCER_BATTLE("mf15b03", "btl0304", true);
```
## CMND_BTL_ADD_MEMBER
Adds a player to your battle party\
Function with 4 arguments:
- Unknown
- Player number
- Unknown
- Unknown
```squirrel
CMND_BTL_ADD_MEMBER(0, "para_cp0308", 1, 2);
```
## CMND_BTL_CHANGR_MEMBER_POS
Changes the position of a player in your battle team\
Function with 3 arguments:
- Unknown
- Player number
- Position
  - 1 to 5
```squirrel
CMND_BTL_CHANGR_MEMBER_POS(0, "para_cp0032", 1);
```
## CMND_BTL_SET_TEAM_NAME
Set your team name for battles\
Function with 3 arguments:
- Unknown
- Unknown
- Team name
```squirrel
CMND_BTL_SET_TEAM_NAME(0, 1, "name_te0997");
```
## CMND_BTL_CHANGE_UNIFORM
Changes your player uniform for battles\
Function with 4 arguments:
- Unknown
- Player number
- Uniform
- Home/Away
  - 0 -> Home
  - 1 -> Away
```squirrel
CMND_BTL_CHANGE_UNIFORM(0, "para_cp0005", 1, 1);
```
## CMND_BTL_SET_TIMER
Set the time for battles\
Function with 2 arguments:
- Type
- Seconds
```squirrel
CMND_BTL_SET_TIMER("timer", 300);
```