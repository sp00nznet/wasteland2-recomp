# Building and running Wasteland 2 (Classic)

## Step by step

1. Get netrecomp, branch `wasteland2`, next to this repo (`..\netrecomp-wl2` or `..\netrecomp`).
2. Copy `Wasteland 2\Build` somewhere writable, e.g. `game\steam-classic\`.
3. Recompile the managed code:
   ```
   dotnet build -c Release ..\netrecomp-wl2\tools\netrecomp
   dotnet ..\netrecomp-wl2\tools\netrecomp\bin\Release\net8.0\netrecomp.dll lift game\steam-classic\WL2_Data\Managed -o work\steam-classic\gen
   ```
   Expected: `lifted 158278/158289 methods (4824 icalls, 1180/1191 pinvokes)`
4. Compile `mono.dll`:
   ```
   py -3 ..\netrecomp-wl2\tools\build.py --gen work\steam-classic\gen --out work\steam-classic\mono.dll
   ```
5. Replace `game\steam-classic\WL2_Data\Mono\mono.dll` with it (keep the original).

## Usage

```
WL2.exe                         normal run (from game\<version>\)
set NR_DEBUG=1                  print every managed throw and fault with a native stack
set NR_INPUT=input.txt          play from a command file (click X Y, key VK, wait MS, shot PATH)
set NR_MUTE=1                   mute the game's own audio
set NR_DATA_DIR=dir             saves, settings and every special folder go under dir
```

### Test runs on a hidden desktop

`tools\hiddenrun.py` runs the copy on a private desktop (nothing appears on your screens and
focus is never taken), muted, with scripted input, and has the game save screenshots itself:

```
py -3 tools\hiddenrun.py --secs 300 --script tools\newgame-input.txt --out work\ng -- game\steam-classic\WL2.exe -force-d3d11
```

Your own data is left alone: `NR_DATA_DIR` (default `work\data`) takes the saves that
would go to `Documents\My Games\Wasteland2`, and the PlayerPrefs key
`HKCU\Software\inXile\Wasteland2` is exported before the run and put back exactly
afterwards (deleted if it wasn't there). The test runs keep their own prefs in
`work\data_prefs.reg`. `tap X Y` in a script hovers before clicking, which the game's
buttons need. The script needs `work\data_prefs.reg` set to 1280x720 windowed with the
first-run brightness and graphics prompts done.

## Runtime notes

Runtime work it needed (netrecomp branch `wasteland2`):
- two Unity 4.5 liveness exports (`mono_unity_liveness_mark_classes_for_intptr_scanning`,
  `_has_parent_class`); without them the player says "Failed to load mono";
- closed generic base classes of game types are compiled whole, because Unity calls
  `MonoBehaviourSingleton<Game>::Awake` by name;
- class records carry their open generic definition, so `Type.GetGenericTypeDefinition`
  works (XmlSerializer needs it to read the pre-made rangers);
- `CompareInfo.assign_sortkey` (ordinal keys);
- `NR_DATA_DIR` covers `Environment.GetFolderPath` too: the game keeps its saves in
  `My Documents\My Games\Wasteland2`.

The 11 methods that don't lift are P/Invokes whose parameters netrecomp doesn't marshal yet
(`StringBuilder` in four, Console structs, one Steamworks UGC struct).

Known gaps (the game carries on past each): Unity logs "A script behaviour has a different
serialization layout when loading" for five behaviours (netrecomp's field list is 28 bytes
longer than the data). Combat, saving and the rest of the game have not been tried.

