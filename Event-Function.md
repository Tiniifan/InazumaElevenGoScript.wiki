**What it is**

These functions come from the file ie4_ev_main.nut, they are functions to be able to implement more easily useful stuff for the events. 
They call functions of the library. Even if these functions are only for events they can be used in another script like the match scripts without importing the script.

## CreateEvLowMdlForNumber
Creates a npc, this function needs to be stored in a variable to call it later on\
Function with 3 arguments:
- Memory
- Player
- Uniform
```squirrel
local Arion = CreateEvLowMdlForNumber("\x0083g\x0083L\x0083kwD", 0008, 1);
```
## WaitLoading
Loads the npc from the CreateEvLowMdlForNumber function
```squirrel
WaitLoading(Axel);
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
Function with 4 arguments:
- Player number
- Unknown
- Unknown
- Unknown
```squirrel
AddParty("para_cp0008", true, true, true);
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
- Unknown
```squirrel
RunGetItem("ssa0100", 1);
```