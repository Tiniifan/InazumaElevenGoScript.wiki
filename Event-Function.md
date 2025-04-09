**What it is**

These functions come from the file ie4_ev_main.nut, they are functions to be able to implement more easily useful stuff for the events.  
They call functions of the library. Even if these functions are only for events they can be used in another script like the match scripts without importing the script.

## CreateEvLowMdlForNumber
Creates a npc, this function needs to be stored in a variable to call it later on\
Function with 3 arguments:
- Memory
- Player Number
- Uniform
```squirrel
local Arion = CreateEvLowMdlForNumber("\x0083g\x0083L\x0083kwD", 8, 1);
```
## WaitLoading
Wait for the game to load the object (the object can be a character or an image)
```squirrel
// Character
local Axel = CreateEvLowMdlForNumber("\x0083g\x0083L\x0083kwD", 1710, 1);
WaitLoading(Axel);
// Image
local hImg = CMND_LOAD_IMAGE("\x008cx\x008d\x0090\x0094w\x008ci", "data/img/ctn01.xi");
WaitLoading(hImg);
```
## SetCharaPosAndMotName
Positions the character\
Function with 3 arguments:
- Player variable
- Pos array
  - X axis
  - Z axis
  - Y axis
  - Player direction in degrees
- Motion (in hexadecimal)
```squirrel
SetCharaPosAndMotName(Arion, [
		-6.0,
		0.30000001,
		-43.299999,
		180
	], "\x0097\x00a7\x0082\x00bf01");
```
## WaitFrame
Waits a certain number of seconds before continuing
```squirrel
WaitFrame(65);
```
## ShowTutorial2
Shows a tutorial image\
Function with 2 arguments:
- Image name
- Unknown
```squirrel
ShowTutorial2("tt1071", 1);
```
## SetGameSubPhase
Actives the story objective bar\
Function with 2 arguments:
- Phase number
- Status
  - true -> actived
  - false -> finished
```squirrel
SetGameSubPhase(10010010, true);
```
## PlayMovie
Plays a cutscene\
Functions with 5 arguments:
- Scene name
- Audio
- Unknown
- Unknown
- Unknown
- Unknown
```squirrel
PlayMovie("scene06", "a4m04a", false, false, false, EV_MOVIE_FADE_IN);
```
## ChapterTitleCall
Shows the assigned chapter image
```squirrel
ChapterTitleCall("01");
```
## AddParty
Adds a player to your party\
Function with 5 arguments:
- Player number
- PtLock (Unknown, maybe technique lock?)
- Avatar Enable
- Avatar Lock
- Level (if you don't put the fifth argument the level of the player is 1)
```squirrel
// With 4 arguments
AddParty("para_cp0008", true, true, true);
// With 5 arguments
AddParty("para_cp0008", true, true, true, 99);
```
## ResetEvLowMdlForCharaPlayer
Assigns an uniform to the added player, this function needs to be stored in a variable to call it later on
```squirrel
local Arion = ResetEvLowMdlForCharaPlayer(1);
```
## CreateSpeech
Shows text from the story
```squirrel
CreateSpeech("ev100");
```
## ReserveMapJump
Reserve functions store the action in memory and execute the action when the event is ended
Warps player to certain map and position\
Function with 5 arguments:
- Map name
- X axis
- Z axis
- Y axis
- Player direction in degrees
```squirrel
ReserveMapJump("mr02b02", [
		115.7,
		30.299999,
		-233.7,
		0
	]);
```
## RunGetItem
Give item to player\
Function with 2 arguments:
- Item number
- Quantity
```squirrel
RunGetItem("ssa0100", 1);
```
## EncountEffect
Shows encounter lightning bolt effect
```squirrel
EncountEffect();
```
## SetHiMdlPosAndMotID
Shows model when talking\
Function with 6 arguments:
- Player variable
- Position
  - EV_CHARA_POS_RIGHT -> Right
  - EV_CHARA_POS_LEFT -> Left
- Pose
  - 11 -> Normal
  - 41 -> Hand on side
  - 52 -> Hand on side with arm up movement
  - 61 -> Crossed arms
  - 71 -> Angry
  - 91 -> Hand in pocket
- Expression (based on texture)  
![expressionshow](https://github.com/user-attachments/assets/e53b53f7-bd2b-427e-a58e-9aca36a6cf36)
- Unknown 
- Player number
```squirrel
SetHiMdlPosAndMotID(Arion, EV_CHARA_POS_RIGHT, [
		61,
		2,
		3
	], "cp0008");
```
## StandEventCharaFadeWait
Fades the character model in or out\
Function with 2 arguments:
- Player variable
- Opacity
  - 0.0 -> Fade out
  - 1.0 -> Fade in
```squirrel
StandEventCharaFadeWait(Arion, 1.0);
```
## CreateEvHiMdlForNumber
Create model for talking, this function needs to be stored in a variable to call it later on\
Function with 3 arguments:
- Memory
- Player number
- Uniform
```squirrel
local Arion = CreateEvHiMdlForNumber("\x0082\x00c4\x0082\x00f1\x0082\x00dcH", 8, 1);
```
# Camera
## CamCtrlInit
Creates the camera
```squirrel
local hCam = CMND_GET_ACT_CAMERA();
CamCtrlInit(hCam);
```
## CamCtrlSetPosRef
Set the camera position during an event\
Functon with 2 arguments :
- Cam variable, usually `__hCam`
- Positions `[x_pos, z_pos, y_pos, x_ref, z_ref, y_ref]`
```squirrel
CamCtrlSetPosRef(hCam, [
		126.8,
		93.699997,
		-150.2,
		115.9,
		35.0,
		-232.0
	]);
```