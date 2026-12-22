# How I make games in Batch Script, Part 3

## Introduction

This is the 3rd part of my guide to making games in Batch Script ([part1](https://github.com/thelowsunoverthemoon/BatchArticles/blob/main/HowIMakeGamesInBatchScriptP1.md), [part2](https://github.com/thelowsunoverthemoon/BatchArticles/blob/main/HowIMakeGamesInBatchScriptP2.md)) and covers everything else. Basically just the miscellaneous things that couldn't fit into a topic, and aren't that important; it's more like a bunch of tips and tricks. I was going to make this the final one, but I realize I want to do one last part for Networking.

## Music

### Beeps

The only sound Batch can make by itself is a beep. If you ECHO the BEL character (ASCII 7), the console plays the default Windows "beep" sound. You can get the character the same way as the escape character in Part 2, with ```FORFILES```. See [this](https://www.dostips.com/forum/viewtopic.php?t=3857) thread about arbitrary character generation. For example:

```Batch
FOR /F %%B in ('FORFILES /P "%~dp0." /M "%~nx0" /C "CMD /C ECHO 0x07"') DO (
    SET "bel=%%B"
)
ECHO %bel%
```

Tangentially, the beep has an interesting history. The ```Beep``` function in the Windows API used to use the speaker on the motherboard. Since a lot of PCs stopped having one, support was dropped in Windows Vista and XP 64 bit, and then in Windows 7, Beep was rewritten to play through the normal sound card instead. It's also the annoying beep ```CHOICE``` makes when you press a key that isn't in the list. 

### Simple Sounds
The only command in Batch is ```WMPLAYER``` and that opens the entire UI. So for an audio system for a game, you need to leave pure Batch. There are many ways to do this: you can use basically any language, such as Powershell, VBScript, etc. A common method you see online is to write to an external ```.vbs``` file then ```CSCRIPT``` it which is extremely ugly, and makes a temporary file. Furthermore, and this is a general tip, they typically also do 1 redirection a line, when you can use parenthesis to capture the entire ```stdout```.

```Batch
(
    ECHO HI
    ECHO Bye
    ECHO See ya
) >hello.txt
```

The cleanest way I've found is to embed a small JScript (before, I used to do VBScript, but it's being deprecated) inside the Batch file itself, and use Windows Media Player's ActiveX object, which can play a variety of music file types. You can then interpret the script itself as a [WSF](https://en.wikipedia.org/wiki/Windows_Script_File) file. Note this is an extremely interesting technique because you can even have multiple different languages in one using this method, and call it arbitrarily. See dbehnham's answer [here](https://stackoverflow.com/questions/9074476/is-it-possible-to-embed-and-execute-vbscript-within-a-batch-file-without-using-a) for more. Not only does this method avoid having an extra file, it also stops the music when the console closes since it's a child process.

For simple, not demanding music (eg. a title track and sound effects not used for a common action), you can have a very simple setup such as this, since it creates a new ```CSCRIPT``` process every time. This is what I use in [Momodora: Lunar Glow](https://github.com/thelowsunoverthemoon/MomodoraLunarGlow/blob/main/game.bat), with two string substitution macros, ```$music``` and ```$silence```. This assumes you have ```Track1``` and ```Confirm``` as mp3 files in a ```Music``` folder. The first argument of the macro is either "Track" which loops it, and anything else (but for readability I use "Effect") will make it a one time sound effect. To stop it's a very basic ```TASKKILL``` so it stops everything.

```Batch
<!-- : Begin batch script
@ECHO OFF
SET "$music=(PUSHD Music & START /B CSCRIPT //NOLOGO "%~f0?.wsf" //JOB:Music type name.mp3 & POPD)>NUL"
SET "$silence=TASKKILL /F /IM CSCRIPT.exe >NUL 2>NUL"

%$music:type name=Track Track1%
ECHO Music is playing, press any key to play a sound
PAUSE >NUL
%$music:type name=Effect Confirm%
ECHO Press any key to stop
PAUSE >NUL
%$silence%
EXIT /B

----- Begin wsf script --->
<package>
  <job id="Music">
    <script language="JScript">
        var player = new ActiveXObject("WMPlayer.OCX.7");
        player.URL = WScript.arguments(1);
        player.settings.volume = 100;
        player.settings.setMode("loop", WScript.arguments(0) == "Track");
        player.controls.play();
        while (player.playState !== 1) {
            WScript.Sleep(100);
        }
    </script>
  </job>
</package>
```

To explain the weird "Begin" lines which are essential for the method, for ```CMD```, the first line ```<!-- : Begin batch script``` is a redirection from a file called ```!--``` followed by the command ```:```. A command that starts with ```:``` is treated like a label, so the line does nothing, and the redirection never even happens (there's no file called ```!--```, but there's no error either). For Windows Script Host, ```<!--``` starts an XML comment, which ends at the ```--->```, so the whole Batch part is a comment.

Something to keep in mind is that this depends on Windows Media Player being installed. It is on normal Windows 10 and 11 installs, but not on the "N" editions of Windows (the ones sold in Europe without media features) unless the Media Feature Pack is installed. 

### Many Sounds

Due to the limitations of the method described above, many sound effects are a problem. For example, a game where each player steps makes a footstep sound. The solution is the same thing we did for input in Part 1: a separate thread that reads input. We start one ```CSCRIPT``` at the beginning of the game, which creates its players once and then waits. Whenever the game wants a sound, it writes a line to a text file, and the sound thread reads it and plays it. It's similar to the ```CONTROL``` and ```GAME``` threads, just backwards since the game is the one writing. Using the same macros:

```Batch
<!-- : Begin batch script
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
SET "sound=%TEMP%\%~n0_sound.txt"
SET "$music=>>"%sound%" ECHO type name.mp3"
SET "$silence=>>"%sound%" ECHO Silence"

TYPE NUL >"%sound%"
PUSHD Music
START /B "" CSCRIPT //NOLOGO "%~f0?.wsf" //JOB:Sound "%sound%"
POPD

%$music:type name=Track Track1%
ECHO Press A to play a sound, S for silence, Q to quit
FOR /L %%# in () DO (
    CHOICE /C:ASQ /N >NUL
    IF "!ERRORLEVEL!" == "1" (
        %$music:type name=Effect Confirm%
    ) else IF "!ERRORLEVEL!" == "2" (
        %$silence%
    ) else (
        >>"%sound%" ECHO Quit
        EXIT
    )
)

----- Begin wsf script --->
<package>
  <job id="Sound">
    <script language="JScript">
        var file = new ActiveXObject("Scripting.FileSystemObject").OpenTextFile(WScript.Arguments(0));
        var track = new ActiveXObject("WMPlayer.OCX.7");
        track.settings.volume = 100;
        track.settings.setMode("loop", true);
        var effects = [];
        for (var i = 0; i < 4; i++) {
            effects[i] = new ActiveXObject("WMPlayer.OCX.7");
            effects[i].settings.volume = 100;
        }
        var next = 0;
        while (true) {
            if (file.AtEndOfStream) {
                WScript.Sleep(10);
            } else {
                var line = file.ReadLine().split(" ");
                if (line[0] == "Track") {
                    track.URL = line[1];
                    track.controls.play();
                } else if (line[0] == "Effect") {
                    effects[next].URL = line[1];
                    effects[next].controls.play();
                    next = (next + 1) % effects.length;
                } else if (line[0] == "Silence") {
                    track.controls.stop();
                    for (var i = 0; i < effects.length; i++) {
                        effects[i].controls.stop();
                    }
                } else if (line[0] == "Quit") {
                    WScript.Quit();
                }
            }
        }
    </script>
  </job>
</package>
```

Here we just create 4 player objects and use them as like a "pool" to run sounds, but that means that you can only have 4 sounds at once. You can obviously up this number.

## Framerate
the equation and breakdown

## Hitboxes
oneon one, one to many, many to many

## Optimization Tips

### Environment Size
Explain windows internals eg rtluserprocessparams, types, how it interprets, etc.

### Variable Naming / Caching

### CALL vs. GOTO
goto searches from top fo page

### Branchless Programming
examples of math

### FOR /F
extra cmd, choicee one

### External vs Internal commands
 sometimes u need perofmrance analysis since highly abstracted lang. give the REM example

## Approximations
add math lib.
sin, cos, abs, tan (approximtions, taylor series, etc)
fixed point numbers

## Example
ANimation with WINGET

## Credits
