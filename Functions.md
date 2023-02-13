**What it is**

Level 5 has allocated memory to access several game functions directly in the Squirrel scripts. These functions can be used in any script

### CMND_GET_GAME_VERSION
- Return GAME_VER_SH if the game is Ligth
- Return GAME_VER_DR if the game is Shadow
```squirrel
if (CMND_GET_GAME_VERSION() == GAME_VER_SH) { 
  // Do only for Light Version
} else {
  //Do only for Shadow Version
}
```

### CMND_GET_ELASPED_FRAME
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

### CMND_SET_SYS_IFLAG
Unknown

### CMND_GET_SYS_IFLAG
Unknown

### CMND_KEY_INPUT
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

### CMND_RANDOM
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

### CMND_GET_LANGUAGE_CODE
Return the language value of the game, value can be: "de", "en", "es", "fr", "it", "jp" (only on japanese version)
```squirrel
// Generate a random number from 0 to 9
local language = CMND_GET_LANGUAGE_CODE()
if (language != "fr") {
  // you are not french
}
```