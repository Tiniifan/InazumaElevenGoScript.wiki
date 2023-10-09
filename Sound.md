## Play a sound
```squirrel
local hEvSnd = CMND_SND_OPEN_BGM("[YourSoundID]");

while (CMND_SND_IS_LOADING(hEvSnd))
{
	suspend();
}
```

## Sound Resource
- "M_01" -> Dawn over Windsor Manor