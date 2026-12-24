# How I make games in Batch Script, Part 2

## Introduction
This is the second part of my guide to making games in Batch Script ([part 1](https://github.com/thelowsunoverthemoon/BatchArticles/blob/main/HowIMakeGamesInBatchScriptP1.md)), and covers graphics: how to get colourful graphics in your games. However, some of these methods only apply to Windows 10+ as they rely on VT100 escape sequence support (specifically Windows 10 version 1511+. Note that 1511 didn't support true 24 bit RGB colours but still accepted the sequences, Conhost just rounded the colours to the original 16 colour palette; 24 bit "True Colour" support was added in 1703), but they would still work if using a terminal emulator that supports those sequences.

## Table of Contents
* [Font](#font)
* [VT100 Escape Sequences](#vt100-escape-sequences)
  * [Before VT100](#before-vt100)
  * [Prerequisites](#prerequisites)
  * [Using Sequences](#using-sequences)
  * [Clearing](#clearing)
  * [Colours](#colours)
  * [Positioning](#positioning)
* [Sixels](#sixels)
  * [Sprites](#sprites)
  * [Custom Font](#custom-font)
* [Code Pages](#code-pages)
* [Credits](#credits)
  
## Font

Changing the font can be useful when you have a custom font with sprites, for example. Font changing can be done by using the [REG](https://ss64.com/nt/reg.html) family of commands. These commands edit the registry, which contains configurations for the operating system, applications, and user preferences. Tangentially, these commands are quite useful for many of the annoying things in Windows. For example, disabling Cortana in Windows 10:

```Batch
REG ADD "HKLM\SOFTWARE\Policies\Microsoft\Windows\Windows Search" /V "AllowCortana" /T REG_DWORD /D "0" /F
```

There are requirements for the font used. For example, in Conhost, there are a list of requirements such as being monospace (full list [here]( https://renenyffenegger.ch/notes/Windows/dirs/Windows/System32/conhost_exe)). The overall technique is to add a ```Console``` registry key with the console title (in the example, it's GameEngine), start the process again with a parameter (so it gets the new font and skips creating the reg key) then delete the reg key so it doesn't affect other scripts if they have the same title. The specification for the key can be found [here](https://renenyffenegger.ch/notes/Windows/registry/tree/HKEY_CURRENT_USER/console/index). 

```Batch
@ECHO OFF
IF "%1" == "" (
    >NUL REG ADD HKCU\Console\GameEngine /v FaceName /t reg_sz /d "Lucida Console" /f
    START "GameEngine" "%~0" 1
    EXIT
) else ( >NUL REG DELETE HKCU\Console\GameEngine /f )

ECHO Hello, I'm in a different font^!
PAUSE
EXIT
```

In the code above, I only change the FaceName (the font family) to Lucida Console, a preinstalled console font, but you can also change aspects such as the font size. For example, IcarusLives made it into a function with more parameters ([source](https://github.com/IcarusLivesHF/Batch-Script-Projects/blob/cb7e5baea3f7deecb9c397939d5aec1343f0de1f/atom/atom.bat#L4)):

```Batch
:Set_Font FontName FontSize max/nomax dummy
if "%4"=="" (
  for /f "tokens=1,2 delims=x" %%a in ("%~2") do if "%%b"=="" (set /a "FontSize=%~2*65536") else set /a "FontSize=%%a+%%b*65536"
  reg add "HKCU\Console\%~nx0" /v FontSize /t reg_dword /d !FontSize! /f
  reg add "HKCU\Console\%~nx0" /v FaceName /t reg_sz /d "%~1" /f
  set "m=" & if /I "%~3"=="max" set "m=/max"
  start "%~nx0" !m! "%ComSpec%" /c "%~f0" _
  exit /b 1
) else ( >nul reg delete "HKCU\Console\%~nx0" /f )
goto:eof
```

You can also combine this with the multithreading techniques I showed in part 1. For example, in [Pacman](https://github.com/thelowsunoverthemoon/Arcade.bat/blob/master/Scripts/Pacman.bat), I use a specialized version of this. Instead of returning ```1``` I return ```Font```, so the other processes (```GAME``` and ```CONTROLLER```) won't go through the font setting.

```Batch
IF "%1" == "" (
    >NUL REG ADD HKCU\Console\PacMan /v FaceName /t REG_SZ /d "Lucida Console" /f
    START "PacMan" "%~0" Font
    EXIT
) else IF "%1" == "Font" (
    >NUL REG DELETE HKCU\Console\PacMan /f
) else (
    GOTO :%1
)
```

<img src="img/pacman.gif" >

A fun example of this technique is in a Matrix animation script by neorobin [here](https://www.dostips.com/forum/viewtopic.php?f=3&t=3381&p=21402&hilit=matrix#p21402), without VT100 escape sequences. To compare, here's a Matrix script by [IcarusLives](https://github.com/IcarusLivesHF), using VT100 escape sequences:


```Batch
@echo off & setlocal enableDelayedExpansion
set /a "hei=wid=50"
mode %wid%,%hei%

<nul set /p "=[?25l"

set "streaks=15"
set "ascii_str=#$'*+,-./0123456789:;=?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]_`abcdefghijklmnopqrstuvwxyz{}~"

for /l %%i in (0,1,%streaks%) do (
	set /a "this[%%i].x=!random! %% wid + 1"
	set /a "this[%%i].y=(!random! %% hei) * -1"
	set /a "rndLength=!random! %% 10 + 10"
	for /l %%j in (0,!rndLength!,255) do (
		set /a "rndChr=!random! %% 84"
		for %%r in (!rndChr!) do (
			set "this[%%i].ch=!this[%%i].ch![38;2;0;%%j;0m!ascii_str:~%%r,1![B[D"
		)
	)
	set "this[%%i].ch=!this[%%i].ch![0m"
)

for /l %%# in () do (
	
	for /l %%i in (0,1,%streaks%) do (
		
		if !this[%%i].y! lss %hei% (
			set /a "this[%%i].y+=1"
		) else (
			set /a "this[%%i].x=!random! %% wid + 1", "this[%%i].y=(!random! %% hei) * -1"
		)
		
		if !this[%%i].x! geq 0 if !this[%%i].x! leq %wid% if !this[%%i].y! geq 0 if !this[%%i].y! leq %hei% (
			set "screen=!screen![!this[%%i].y!;!this[%%i].x!H!this[%%i].ch!"
		)
	)
	echo [2J!screen!
	set "screen="
)
```

<img src="img/matrix.gif" >

We can combine this font trick with mouse input (via ```WINGET``` method) in [part 1](https://github.com/thelowsunoverthemoon/BatchArticles/blob/main/HowIMakeGamesInBatchScriptP1.md) to really make the console feel like a GUI. This is a Tic Tac Toe script, but note it's for Conhost only since it resizes the console / font. Here, I also use the QuickEdit registry key so that clicking won't freeze the script. I'm not sure why the gif is stuttering so much, but it's actually very smooth on my end.

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
SET "cfg=%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\LocalState\settings.json"
IF "%~1" == "" (
    >NUL REG ADD HKCU\Console\TicTacToe /v FaceName /t REG_SZ /d "Consolas" /f
    >NUL REG ADD HKCU\Console\TicTacToe /v FontSize /t REG_DWORD /d 0x480000 /f
    >NUL REG ADD HKCU\Console\TicTacToe /v QuickEdit /t REG_DWORD /d 0 /f
    START "TicTacToe" "%~0" Font
    EXIT
) else IF "%~1" == "Font" (
    >NUL REG DELETE HKCU\Console\TicTacToe /f
) else (
    GOTO :%~1
)

MODE 11, 5
CHCP 65001 >NUL
TITLE Loading...

FOR /F %%E in ('ECHO PROMPT $E^| CMD') DO (
    SET "\e=%%E"
)
ECHO %\e%[40;30m%\e%[2J%\e%[?25l

REN "%cfg%" settings.json.bak 2>NUL
>"%cfg%" ECHO {"visual":{"enableSixels":true}}

START /B "" COMP >NUL 2>NUL
START /B "" WINGET --info
PING -n 3 127.0.0.1 >NUL
START /B "" CMD /C CALL "%~F0" MAIN

EXIT

:MAIN
TASKKILL /F /IM comp.exe /IM winget.exe >NUL
DEL "%cfg%"
REN "%cfg%.bak" settings.json 2>NUL

ECHO %\e%[97m%\e%[?1000h%\e%[?1006h
XCOPY /P /L "%~F0" "%TEMP%\" >"%TEMP%\%~n0.txt" | "%~F0" GAME <"%TEMP%\%~n0.txt"
EXIT

:GAME
CALL :NEW
FOR /L %%# in () DO (
    SET "key="
    SET /P "key="
    SET "key=!key:~-1!"
    IF "!key!" == "<" (
        SET "report="
    ) else IF "!key!" == "M" (
        FOR /F "tokens=2,3 delims=;" %%A in ("!report!") DO (
            SET /A "row=%%B / 2 + 1", "col=%%A / 4 + 1"
            CALL :TURN !row! !col!
        )
    ) else IF not "!key!" == " " (
        SET "report=!report!!key!"
    )
)

:TURN
IF defined over (
    GOTO :NEW
) else IF defined c%1.%2 (
    GOTO :EOF
)

SET "c%1.%2=%turn%"
SET /A "moves+=1", "y=%1 * 2 - 1", "x=%2 * 4 - 2"
<NUL SET /P "=%\e%[%y%;%x%H%turn%"

IF "%moves%" == "9" (
    SET "over=Draw"
)
FOR %%W in ("%1.1 %1.2 %1.3" "1.%2 2.%2 3.%2" "1.1 2.2 3.3" "1.3 2.2 3.1") DO (
    FOR /F "tokens=1-3" %%A in (%%W) DO (
        IF "!c%%A!!c%%B!!c%%C!" == "%turn%%turn%%turn%" (
            SET "over=%turn% wins"
        )
    )
)
IF defined over (
    TITLE %over%
    GOTO :EOF
)

IF "%turn%" == "X" (
    SET "turn=O"
) else (
    SET "turn=X"
)
TITLE %turn%'s turn
GOTO :EOF

:NEW
SET "over="
SET "moves=0"
SET "turn=X"
FOR %%C in (1.1 1.2 1.3 2.1 2.2 2.3 3.1 3.2 3.3) DO (
    SET "c%%C="
)
TITLE %turn%'s turn
<NUL SET /P "=%\e%[2J%\e%[H   │   │%\e%[E───┼───┼───%\e%[E   │   │%\e%[E───┼───┼───%\e%[E   │   │"
GOTO :EOF
```

<img src="img/tic.gif" >

## VT100 Escape Sequences

VT100 escape sequence support allows for easy colour graphics in Batch Script: mainly, allowing for arbitrary cursor positioning and multiple colours in one console. Of course, there were ways to do this before VT100 support, but they were cumbersome and obscure.

### Before VT100

For example, the ```FINDSTR``` trick is famous for allowing multiple colours (see the answer by user jeb [here](https://stackoverflow.com/questions/4339649/how-to-have-multiple-colors-in-a-windows-batch-file)). The basic idea works by using the ```/A``` switch in ```FINDSTR``` which displays a filename in the same format as the ```COLOR``` command. The original idea created the file with the text as the filename with a single backspace character inside, so when you use ```FINDSTR``` to search for any non-empty lines, the colon character from the command output is erased with the backspace. For example, the below function by user ```jeb```

```Batch
:ColorText
echo off
<nul set /p ".=%DEL%" > "%~2"
findstr /v /a:%1 /R "^$" "%~2" nul
del "%~2" > nul 2>&1
goto :eof
```

To support all characters / sequences, there are various other improvements to this technique. For example, we can cleverly utilize ```\..\``` in the file created. Due to the file parsing rules, this means that the prefix is removed before being parsed as a filename so that means we don't have to create a new file everytime since it's always going to become ```X```, and also that we can support all characters since the prefix will be removed (so we can have non-filename characters). Since the file path afterwards is a constant we can backspace everything except the string we want. See the below function, also by ```jeb```.

Creating the file:
```Batch
<nul > X set /p ".=."
```

The function:

```Batch
:color
set "param=^%~2" !
set "param=!param:"=\"!"
findstr /p /A:%1 "." "!param!\..\X" nul
<nul set /p ".=%DEL%%DEL%%DEL%%DEL%%DEL%%DEL%%DEL%"
exit /b
```

The downside to the ```FINDSTR``` technique is that it is quite slow and creates a temporary file, so a real time game with many colours at once would not work using this. Tangentially, the file name rules come in handy from time to time. For example, in [radish](https://github.com/thelowsunoverthemoon/radish), to allocate the ```CMDCMDLINE``` buffer to an arbitrary size, I use ```%COMSPEC%\\##############\\..\\..\\cmd.exe /k file.bat ```. Since the ```###``` is removed, I can add as many ```#``` as I want. 

For arbitrary cursor positioning, you could whip something up quickly by manipulating spaces and newlines. Not hard per say, but annoying since you would effectively be writing a 2D renderer. There are many examples of these traditional renderers online and they are all very impressive: for example [Grub4E](https://github.com/Grub4K/Grub4E.bat) by Grub4K. However, an interesting technique for arbitrary (but relative) cursor positioning involves exploiting the behaviour of tab and backspace sequences (see [here](https://www.dostips.com/forum/viewtopic.php?t=7898)). Here's an image of a demo game from Grub4E:

<img src="img/grub.png" >

### Prerequisites

Going back to VT100 escape sequences, in earlier versions of Windows 10 you had to enable ```VirtualTerminalLevel``` to 1 in ```HKEY_CURRENT_USER\CONSOLE```. This would involve the same ```REG``` technique that we saw in the [Font](#Font) section. The basic format of a sequence is just having the escape character as a prefix, followed by some sequence of characters. 

The first part is actually getting the escape character. There are many ways to do it. You can either do it "literally", as in you just copy and paste the escape character. In Notepad++ it typically shows up as a empty box character. However, the downside compared to doing it programmatically is that it may get lost when sharing through different file formats and modes, and it can get annoying to keep copy pasting every time. An easier way is to just derive it programmatically. One of the earlier ways to do it was:

```Batch
FOR /F "tokens=1,2 delims=#" %%A in ('"PROMPT #H#E# & ECHO ON & FOR %%B in (1) DO REM"') DO (
    SET "\e=%%B"
) 
```

```PROMPT``` changes the text that you see before every line on a normal command prompt. Ie, the default is the path followed by >. So, in the ```PROMPT``` command, you are setting it to ```#(backspace)#(escape character)#```. Normally, you have ```ECHO OFF```, so you don't see this text before every command. That's why in the next command you set ```ECHO ON```, so you can see the text you just set with ```PROMPT``` (and parse it using ```FOR /F```). Now, the ```FOR %%B in (1) DO REM``` is pretty clever. You need to do a command to trigger the ```PROMPT``` text, which has no output with newlines. Thus, you can use ```REM```, which is for comments. But why the ```FOR```? That's because anything after ```REM``` will be treated as a comment (which would cause an error left alone). The ```FOR``` "implies" parenthesis that is functionally equivalent to

```Batch
FOR %%B in (1) DO (
    REM
)
```

Tangentially, that ```REM``` behavior can be exploited when you want to get everything up to the first delimiter in the string. For example:

```Batch
SET "head=%str:x=" & REM."%"
```

By inserting a ```REM``` in place of the delimiter, the rest of the string is treated as a comment and isn't ```SET```, since percent variable expansion is done first before interpreting the commands. For more information on the parser, read [this](https://stackoverflow.com/questions/4094699/how-does-the-windows-command-interpreter-cmd-exe-parse-scripts). Finally, we use ```FOR /F``` to parse the generated text ```PROMPT``` text through the ```REM``` command. So why did we use ```#H#E#``` instead of ```#E```? Actually, you could have. But in this case, now you can also get the backspace character (the chars are separated by #) if you put

```Batch
SET "\b=%%A"
```

inside the loop. User Aacini refined this to just 

```Batch
FOR /F %%A in ('ECHO PROMPT $E^| CMD') DO SET "\e=%%A"
```

By passing in ```PROMPT $E``` to ```CMD``` we start a new CMD session and run the ```PROMPT``` command. ```CMD``` defaults with ```ECHO ON``` and so it becomes the same thing as before. The reason the previous text isn't detected for both those techniques (eg. the text of the ```PROMPT``` command) is because a newline is also a delimiter so it at first sets ```\e``` to those strings, and in the final loop sets it to the correct escape character.


### Using Sequences

To use the sequences, all you have to do is print to ```stdout```, for example using ```ECHO``` or ```<NUL SET /P```. Explaining all of the sequences would be pretty useless since they are quite straightforward. A good guide to all of them is in the Microsoft [documentation](https://learn.microsoft.com/en-us/windows/console/console-virtual-terminal-sequences). So, I'll only go through some of the most important ones and some tips / tricks, and refer to them by their name in the "Description" column. For common sequences, I typically use macros so I don't have to type the full sequence all over again. For example, I'll typically have a ```MACROS``` function I call at the beginning of the script which sets macros. However, this is completely optional, it just saves typing.

```Batch
SET "col=%\e%[38;2;cm"
SET "bcl=%\e%[48;2;cm"
SET "up=%\e%[nA"
SET "dn=%\e%[nB"
SET "bk=%\e%[nD"
SET "nx=%\e%[nC"
```

To use, just use string substitution. For example, setting the colour to ```46;40;36```:

```Batch
%col:c=46;40;36%
```

Just remember that these sequences are literally just text. In fact, everything in Batch Script is interpreted as text (strings), which is useful when examining some of the more interesting tricks in Batch Script such as [Command Substitution](https://www.dostips.com/forum/viewtopic.php?f=3&t=6429). Thus, a "sprite" is just saving these sequences into a variable; and this extends very naturally into creating animations, character movement, etc. For example, here is a sprite of the first frame of an idle Peashooter from my Plants vs Zombies [clone](https://github.com/thelowsunoverthemoon/Arcade.bat/blob/master/Scripts/PlantsVsZombies.bat).

```Batch
SET "peashoot#0=%col:c=130;221;99%%bk:n=1%_│_%up:n=1%%bk:n=2%│%up:n=1%%bk:n=1%%bcl:c=153;224;150%%col:c=0;0;0%•%\e%[0m%col:c=130;221;99%▄"
```

<img src="img/pea.png" >
    
### Clearing

Clearing the screen can be achieved using the ```Erase Character```, ```Erase in Line```, and ```Erase in Display``` sequences. The other ones insert or delete lines / spaces, which can be used for some neat text effects, but not too useful otherwise. For example, ```Insert Line``` can be used to create a Star Wars intro text effect. The important thing to remember for the erase sequences is that they basically overwrite the specified area with spaces. Thus, instead of always doing

```Batch
%\e%[2J
```

For larger screens on slower computers, this can cause a noticeable flicker as the spaces are written. To counteract this, you can 1) use the ```MODE``` command to control how big the console is. However, note this is not currently supported in Terminal, only Conhost. and 2) only erase the sections you need. For example, in a platformer game, you might have user stats at the bottom, and the actual game at the top. You can then do a partial clear, eg if the actual game ends at position ```11, 11```:

```Batch
%\e%[11;11H%\e%[1J
```

And just overwrite the user stats when they actually change. This technique can be found in my platformer, [Momodora: Lunar Glow](https://github.com/thelowsunoverthemoon/MomodoraLunarGlow/blob/main/game.bat). The below code prints a title screen, while the bottom contains a separate process that prints an animated border.

```Batch
ECHO %\e%[21;60H%\e%[1J ^
             !par.disp! ^
             %\e%[2;4HLowsun 2025 ^
             %\e%[10;23H┳┳┓        ┓%\e%[1B%\e%[12D┃┃┃┏┓┏┳┓┏┓┏┫┏┓┏┓┏┓%\e%[1B%\e%[18D┛ ┗┗┛┛┗┗┗┛┗┻┗┛┛ ┗┻ ^
             %\e%[1B%\e%[30D%\e%[38;2;129;197;240m♦︎%\e%[0m%\e%[1m Lunar Glow %\e%[0m%\e%[38;2;129;197;240m♦︎%\e%[0m ^
             %\e%[15;27HSelect (A^)
```

<img src="img/menu.gif" >

Sometimes it's just easier to just overwrite characters. For example, in my game [Rainy Day Teeko](https://github.com/thelowsunoverthemoon/Games.bat/blob/main/RainyDayTeeko/RainyDayTeeko.bat), my rain animation just overwrites the previous position with a space. Technically, I could also use the "Erase Character" sequence but that would be unnecessary since it's only 1 character. If for example the particles were really wide than using that sequence could save on string size. It's in a compact macro form because I use it in many places in that game:

```Batch
SET $rain=SET "rain.cpy=^!rain.par^!" ^& SET "rain.par=" ^& SET "rain=" ^& FOR %%R in (^^!rain.cpy^^!) DO (FOR /F "tokens=1-3" %%1 in ("%%~R") DO (SET /A "rain.y=%%2 + 1" ^& SET "rain=^!rain^!%\e%[%%2;%%1H%up:n=1% " ^& IF not "^!rain.y^!" == "39" (SET "rain=^!rain^!%\e%[%%2;%%1H%%3" ^& SET rain.par=^^^!rain.par^^^! "%%1 ^!rain.y^! %%3")))
```

It works by returning a rain sprite into ```rain```. ```rain.par``` contains a list of rain particles with positions, and for each of them we increase the y position and use the positioning sequences write a space character at the previous position. If the rain particle is still valid, we then write the rain sprite. That way we don't have to use any more ```SET /A``` statements. Using it would then be something like this:

```Batch
SET /A "add.rain=frame %% 9"
ECHO.!rain!
%$rain%
IF "!add.rain!" == "0" (
    SET /A "rain.x=!RANDOM! %% 70"
    SET "rain.par=!rain.par! "!rain.x! 1 %col:c=108;128;148%^│""
)
```

Here's the rain animation in action during the game.

<img src="img/teeko.gif" >
	
Finally, this is only somewhat related to erasing, but I like the hide the cursor in games so that you don't see the cursor bouncing around all the time. I usually just ```ECHO``` the "Text Cursor Enable Mode Hide" sequence.

```Batch
ECHO %\e%[?25l
```

### Colours

The colour sequences are very straightforward. The sequences under [Text Formatting](https://learn.microsoft.com/en-us/windows/console/console-virtual-terminal-sequences#text-formatting) are based on the original 16 colour palette. The [Extended Colour](https://learn.microsoft.com/en-us/windows/console/console-virtual-terminal-sequences#extended-colors) let you give RGB colours / backgrounds to the text. Note that the colours / backgrounds persist until a new colour / background is set. So, if you set the background colour for a certain sprite, you typically want to do a ```%\e%[0m``` to reset the background back to normal. Something nice is that you can even have 2 "pixels" in a single character by setting the background / foreground on a ```▄``` character. 

The more interesting sequences are the "Modify Screen Colour" sequences. They change what a colour looks like, including text that's already on the screen. So you can draw something once, and then animate it by only changing its colours. How it works is that the console has a palette, which is a numbered list of colours. You can see the first 16 in the settings. For example, in Conhost:


<img width="511" height="335" alt="image" src="https://github.com/user-attachments/assets/4d2d2eb5-3126-4ec3-8c95-175f98a86e86" />

When you use the non RGB color sequences, each of those colours map to one of the original 16 colour palettes. For example, ```ESC[91m```maps to palette colour 9, which is bright red by default. This below sequence changes colour 9 to green, and all the text with ```ESC[91m``` turns green too:

```Batch
ECHO %\e%[91mHello
PAUSE
ECHO %\e%]4;9;rgb:00/ff/00%\e%\
```

Here's the full mapping for the original 16 colours:

| Palette number | Text | Background |
| ------------- | ------------- | ------------- |
| 0 to 7 | ```30``` to ```37``` | ```40``` to ```47``` |
| 8 to 15 | ```90``` to ```97``` | ```100``` to ```107``` |


Now, you might ask why this is useful? Well, this provides an alternative way of rendering. Setting those sequences retroactively updates all the text drawn with palette colours. Therefore, by rendering this way, you might only need to "render once" by having sequences shifting colours instead of writing characters. This can potentially save on sprite size, and also make certain effects much easier (eg fractals, but there you can also use string susbtitution too). To use a palette colour, use the sequences ```38;5;n``` and ```48;5;n``` (in Conhost the full behaviour works from 0 to 15. Anything above that, it still draws the colour based on the xterm 256 colour values, it just doesn't update them retroactively because they don't point to any palette) or the original 16 colour sequences. Something to keep in mind is that Conhost only supports the original 16 colour palette as described above. Terminal, however also lets you use palette colours up to 255. For example, a shifting background script / video by user [Grub4k](https://github.com/Grub4K) (on Terminal only since it uses palettes above 15):

```Batch
@echo off
setlocal enableDelayedExpansion

set "LINE_WIDTH=10"
set "COLUMNS=2"
set "LINES=40"
set "DELAY=5"
set "COLOR_MAP=a:ff/ff/cc b:bb/ff/cc c:dd/ff/ff d:cc/cc/ff e:ff/cc/ff f:ff/bb/bb g:ff/bb/aa"

for /f "delims=" %%E in (
	'forfiles /p "%~dp0." /m "%~nx0" /c "cmd /c echo(0x1B"'
) do set "\e=%%E"
set ^"\n=^
%= leave =%
^" unchanged

set "colors=0"
for %%. in (!COLOR_MAP!) do set /a "colors+=1"
set /a "totalWidth=colors * LINE_WIDTH"

set "#shiftPalette="
set "#updatePalette="
set "#initialPalette="
set "index=10"
for %%A in (!COLOR_MAP!) do (
	for /f "tokens=1,2 delims=:" %%a in ("%%A") do (
		set "#shiftPalette=!#shiftPalette!, %%a=(%%a-9) %% !totalWidth! + 10"
		set "#updatePalette=!#updatePalette!!\e!]4;^!%%a^!;rgb:%%b!\e!\"
		set /a "end=index + LINE_WIDTH - 1"
		for /l %%i in (!index! 1 !end!) do (
			set "#initialPalette=!#initialPalette!!\e!]4;%%i;rgb:%%b!\e!\"
		)
		set /a "index=end + 1, %%a=end"
	)
)
set "#shiftPalette=!#shiftPalette:~2!"

set "part="
set "line="
set /a "end=index-1"
for /l %%i in (10 1 !end!) do set "part=!part!!\e![48;5;%%im "
for /l %%. in (1 1 !COLUMNS!) do set "line=!line!!part!"

:: Render once
<nul set /p "=!#initialPalette!"
for /l %%. in (0 1 !LINES!) do (
	echo !line!
	set "line=!line:~22!!line:~,22!"
)
<nul set /p "=!\e![0m"

:: Apply effect in loop
for /f "tokens=1-4 delims=:.," %%a in ("!time: =0!") do set /a "t1=(((1%%a*60)+1%%b)*60+1%%c)*100+1%%d-36610100"
for /l %%. in (infinite) do (
	for /f "tokens=1-4 delims=:.," %%a in ("!time: =0!") do (
		set /a "t2=(((1%%a*60)+1%%b)*60+1%%c)*100+1%%d-36610100, tDiff+=t2-t1, tDiff+=((~(tDiff&(1<<31))>>31)+1)*8640000, t1=t2"
	)
	if !tDiff! geq %DELAY% (
		set /a "tDiff=tDiff %% %DELAY%"
		set /a "%#shiftPalette%"
		<nul set /p "=%#updatePalette%"
	)
)
```

<img src="img/screen_table.gif" >

This is an awesome script that shows off many of the unique aspects of Batch Script such as macros and the use of code generation, since everything is text. It also uses the ```FORFILES``` method of generating the escape character. This is an all purpose method to generate any character by hex - see [this thread](https://www.dostips.com/forum/viewtopic.php?t=3857). Another reason why this technique is great is because it doesn't output any characters (so it doesn't move the cursor) so commands like ```SET /P``` still work. For example, see below (this also works in Conhost since it only uses palettes from 8-13):

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
FOR /F %%E in ('ECHO PROMPT $E^| CMD') DO (
    SET "\e=%%E"
)
IF "%~1" == "ANIMATE" (
    GOTO :ANIMATE
)

>"%TEMP%\%~n0.running%" ECHO 1
START /B "" CMD /D /C ""%~f0" ANIMATE"

CLS
ECHO(
FOR /L %%Y in (0, 1, 7) DO (
    SET "line="
    FOR /L %%X in (0, 1, 23) DO (
        SET /A "colour=100 + (%%X + %%Y * 2) %% 6"
        SET "line=!line!%\e%[!colour!m  "
    )
    ECHO   !line!%\e%[0m
)
SET /P "name=Type Stuff^! "
DEL /F /Q "%TEMP%\%~n0.running"
EXIT /B

:ANIMATE
SET "shades=40 68 90 B8 90 68 "
FOR /L %%# in () DO (
    IF not exist "%TEMP%\%~n0.running" (
        EXIT
    )
    SET "shades=!shades:~3!!shades:~0,3!"
    SET "palette="
    SET "index=8"
    FOR %%S in (!shades!) DO (
        SET "palette=!palette!%\e%]4;!index!;rgb:00/%%S/ff%\e%\"
        SET /A "index+=1"
    )
    <NUL SET /P "=!palette!"
    PATHPING 127.0.0.1 -n -q 1 -p 50 >NUL
)
```

This is a simple script that just starts a separate threads that animates the water through palette shifting. If we were to just use normal colour sequences + characters, it would make your ```SET /P``` input go all over the place, and we would need to redraw a sprite everytime. With this, all we need to do is use one escape sequence without any cursor positioning.

<img src="img/water.gif" >

### Positioning

The most common position sequence you will use is probably the "Cursor Position" sequence, which gives absolute coordinate positioning. This is useful for sprite placement for example. The relative position sequences such as "Cursor Up" are useful for creating the actual sprites. The "Save Cursor" and "Restore Cursor" sequences can also come in handy. For example, if you want to align some sort of table, you can save and restore the previous sequence without knowing the exact string length. In [PrismSong](https://github.com/thelowsunoverthemoon/Games.bat/blob/main/PrismSong/PrismSong.bat):

```Batch
ECHO %\e%[2J%col:c=70;175;227%%\e%[3;64H(1 - 3) Select Avatar%\e%[4;64H(4) - Confirm%\e%[5;64HSelected : %col:c=160;198;219%None%\e%[1;1H
FOR %%L in (Hilda Sugotho il-sanqe) DO (
    SET /A "d[num]+=1"
    SET "char[!d[num]!]=%%L"
    FOR /F "tokens=1,5-6 delims=$" %%A in ("!char[%%L]!") DO (
        ECHO %dn:n=1%%\e%[6G%%C (!d[num]!^)%dn:n=2%%\e%[11G%up:n=1%%\e%[s%dn:n=2%%\e%[6G%%A%\e%[0m
        FOR %%Q in (%%B) DO (
            ECHO %\e%[u%dn:n=1%%\e%[s- %%~Q
        )
    )
)
```

<img width="722" height="432" alt="image" src="https://github.com/user-attachments/assets/feea74c2-022b-41b7-8f38-c0d3c1017670" />

Sometimes the scrolling sequences also come in handy since you can just scroll part of the screen. For example the "Set Scrolling Region" sequence, makes only specific rows scroll. So for example in an RPG game you can have a text log with normal ```ECHO```s, and the stats above it never have to be redrawn:

```Batch
ECHO %\e%[2J%\e%[HSome Stats
ECHO ------------------%\e%[3;11r%\e%[3;1H
FOR /L %%C in (1, 1, 40) DO (
    ECHO Item %%C
)
```

Use ```ESC[r``` to make the scrolling normal again.


## Sixels

### Sprites

Sixels are a new addition to Terminal only, not Conhost. I haven't used Sixels extensively, but there are a lot of [cool effects you can do](https://github.com/microsoft/terminal/pull/17421#issuecomment-2177165191). However, I have used it for actual "sprites" in [Momodora: Lunar Glow](https://github.com/thelowsunoverthemoon/MomodoraLunarGlow). I would say the biggest issue is that you reach the line limit quickly since Sixel sprites are quite long. Hence, why in that game I chose to combine both normal characters and sprites.

<img src="img/momo.gif" >

To create these sprites, I used sprites from one of my favourite games, [Momodora: Reverie Under the Moonlight](https://store.steampowered.com/app/428550/Momodora_Reverie_Under_The_Moonlight/) and converted them to Sixel format using [chafa](https://github.com/hpjansson/chafa). The basic I function I used to read a single ```.sixel``` file is:

```Batch
:: | ASSUMES DISABLE DELAYED EXPANSION |
:READ_SPRITE <file> <name>
CALL SET "index=%%%2.max%%"
FOR /F "tokens=* delims=" %%? in (%~1) DO (
    SET "%2.%index%=%%?"
    GOTO :EOF
)
GOTO :EOF
```

The reason we assume disabled delayed expansion is because the Sixel format contains many special characters like ```!``` or ```^```. During delayed expansion, the parsing of these characters gets quite complicated, and since this step is done during the initialization process, it's easier to read the sprites without delayed expansion. Hence, why we use ```CALL SET```. The reason I use a ```FOR``` loop is because chafa outputs another line with a single erase cursor sequence, so I want to break out of the loop in the first line. I'm sure there's a configuration for that in chafa, but I couldn't find it. Tangentially, a ```FOR /L``` loop technically "doesn't" break out of the loop because the loop is expanded all the way first. So if you ever run into that situation, see some of the ideas [here](https://stackoverflow.com/questions/6728798/exiting-out-of-a-for-loop-in-a-batch-file).

### Custom Font

You can change the whole font with the registry (see [Font](#font)), but the player needs to have it installed. Like Sixels however, this is for Terminal only. You can send it your own characters while the script is running, and nothing gets installed or saved. These are called soft fonts, or DRCS, and they were [added](https://github.com/microsoft/terminal/pull/10011) for [Terminal 1.17](https://devblogs.microsoft.com/commandline/windows-terminal-preview-1-17-release/). There are two sequences. The first one is DECDLD, which stores the characters. The second one switches to them:

```Batch
ECHO %\e%P1;33;1;8;0;2;16;0{ @w{{ww{{w/BN~~~~NB/???BB???%\e%\
ECHO Lives: %\e%( @%\e%[91mAAA%\e%[90mAA%\e%[0m%\e%(B
```

This turns ```A``` into a heart, and prints three red ones and two gray ones. ```ESC( @``` (with a space) switches to your font, and ```ESC(B``` switches back to the normal one. You need to switch back, or the rest of your text gets drawn with your font too. Any character you didn't define shows up as a backwards question mark, except for the space, which is always just a space. As for all the numbers in the first line:

| Part | Meaning |
| ------------- | ------------- |
| ```1``` | The font number. Terminal only has one font. |
| ```33``` | The first character to replace, counting from ```!``` as 1. So 33 is ```A```, 34 is ```B```, etc. |
| ```1``` | Only replace the characters you send. With ```0```, all the others get erased first. |
| ```8``` | Width in pixels. |
| ```0``` | The screen size the font is for (this is a normal 80 column one). |
| ```2``` | The shape fills the whole cell, so tiles touch each other. |
| ```16``` | Height in pixels. |
| ```0``` | The font has 94 characters, ```!``` to ```~```. |
| ```{``` | This is what makes it DECDLD. With a ```q```, it would be a Sixel image. |
| ``` @``` | The name of the font, a space and an ```@```. It's the same one you use to switch to it. |

The pixels come in the same format as Sixels. Each character is a column of 6 pixels. Add up the pixels that are on (1 for the top one, then 2, 4, 8, 16, and 32 for the bottom one), and take that many steps from ```?```. So ```?``` is an empty column, ```@``` is only the top pixel, and ```~``` is all six. After 8 columns, a ```/``` starts the next 6 rows. For more than one character, put a ```;``` between them, and they go to ```A```, ```B```, ```C``` and so on.

If this is the same format as Sixels, why not just use Sixels? A Sixel is an image, and to draw it again you have to send all of it again. This is literally a font. Once it's loaded, a sprite is one or two characters long, so you don't hit the line limit, and everything that works on strings works on it. Eg colour it, cut a map with ```!map:~5,20!```, and swap tiles with ```!map:A=B!```. The downside is that each character only has one colour and one background, and you only get 94 of them. So Sixels are better for big colourful images, and custom characters are better for tiles and small sprites. You can go up to 16 by 32 pixels for each character.

Here, we create a font with Pacman ghost sprites, made up of 2 characters:

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
FOR /F %%E in ('ECHO PROMPT $E^| CMD') DO (
    SET "\e=%%E"
)
SET "sixel=?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_`abcdefghijklmnopqrstuvwxyz{|}~"

SET "rows="
FOR %%R in (
    ................
    .....######.....
    ...##########...
    ..############..
    ..############..
    .###..####..###.
    .##....##....##.
    .##..#.##..#.##.
    .##..#.##..#.##.
    .###..####..###.
    .##############.
    .##############.
    .##############.
    .##############.
    .###.##..##.###.
    ..#...#..#...#..
) DO (
    SET "rows=!rows!%%R"
)

SET "shape="
FOR %%H in (0 8) DO (
    FOR %%B in (0 6 12) DO (
        FOR /L %%X in (0, 1, 7) DO (
            SET "value=0"
            FOR /L %%Y in (0, 1, 5) DO (
                SET /A "at=(%%B + %%Y) * 16 + %%H + %%X"
                FOR %%A in (!at!) DO (
                    IF "!rows:~%%A,1!" == "#" (
                        SET /A "value+=1 << %%Y"
                    )
                )
            )
            FOR %%V in (!value!) DO (
                SET "shape=!shape!!sixel:~%%V,1!"
            )
        )
        SET "shape=!shape!/"
    )
    SET "shape=!shape:~0,-1!;"
)

ECHO %\e%P1;33;1;8;0;2;16;0{ @!shape:~0,-1!%\e%\%\e%( @
ECHO %\e%[91mAB %\e%[96mAB %\e%[95mAB %\e%[93mAB%\e%[0m%\e%(B
PAUSE
EXIT /B
```

<img width="470" height="89" alt="image" src="https://github.com/user-attachments/assets/e876b770-1f19-4dfb-aa85-1eb00addaae9" />

Furthermore, if you send a character again, every copy that's already on the screen changes too. So you can animate all your tiles at once, without drawing anything. For example, here's a row of coins, and I animate it by just updating the "B" character entry of the font we made.

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
FOR /F %%E in ('ECHO PROMPT $E^| CMD') DO (
    SET "\e=%%E"
)
SET "coin0=ow[kk[wo/~~_^^n~~/?@BBBB@?"
SET "coin1=??wKKw??/??~?N~??/??@BB@??"
SET "coin2=???{{???/???~~???/???BB???"
SET "coin3=!coin1!"

<NUL SET /P "=%\e%[?25l%\e%[2J%\e%[H%\e%P1;33;1;8;0;2;16;0{ @!coin0!%\e%\%\e%( @%\e%[93mBBBBBBBB"

FOR /L %%# in () DO (
    SET /A "now=1!TIME:~-5,2!!TIME:~-2!, passed=(now - last + 6000) %% 6000"
    IF !passed! GEQ 12 (
        SET /A "last=now, frame=(frame + 1) %% 4"
        SET "water=!water:~1,7!!water:~0,1!/!water:~10,7!!water:~9,1!/!water:~19,7!!water:~18,1!"
        FOR %%F in (!frame!) DO (
            <NUL SET /P "=%\e%P1;34;1;8;0;2;16;0{ @!coin%%F!%\e%\"
        )
    )
)
```

<img src="img/coins.gif" >

## Code Pages

Showing Unicode characters is always good for these text based games. However, to actually use Unicode characters in Batch, a couple things have to be done:

* The file is saved in UTF-8 format. This is because, obviously, you are writing Unicode characters to the file.
* Set the code page to 65001 (the UTF-8 code page) via ```CHCP 65001 >NUL```
* The font you are using has to have those characters

The reason being is that the code page sits in between the bytes in your file and the font. Windows takes the bytes ```CMD``` reads from your Batch file and maps those bytes into code points (like "this is a C") based on the code page (it tells it how to decode the bytes), then the font maps those code points to the actual glyphs. The default code page for United States English is 437, which is the legacy, 1 byte per code point code page; hence, why you need to change it (Side note something interesting about the Windows API is that everything is UTF-16 under the hood. So the ```W``` functions like CreateFileW take UTF-16 directly, with no code page involved. But the ```A``` functions like CreateFileA take bytes, convert them to UTF-16 with the program's code page, then call the ```W``` version).

If you just want boxes, you can also use the Line Drawing Mode sequences. Honestly, pretty useless, but I guess if you don't want to set the code page or save in UTF-8 you can use these. If you use ```ESC(0```, it turns some of the lower case letters into box characters, and ```ESC(B``` turns them back:

```Batch
ECHO %\e%(0lqqqwqqqk%\e%(B
ECHO %\e%(0x   x   x%\e%(B
ECHO %\e%(0tqqqnqqqu%\e%(B
ECHO %\e%(0mqqqvqqqj%\e%(B
```

| Letters | Characters |
| ------------- | ------------- |
| ```l k m j``` | ```┌ ┐ └ ┘``` |
| ```t u w v n``` | ```├ ┤ ┬ ┴ ┼``` |
| ```q x``` | ```─ │``` |
| ```a``` and ````` ` ````` | ```▒ ♦``` |

## Credits

Credits to [IcarusLives](https://github.com/IcarusLivesHF) and [einstein1969](https://www.dostips.com/forum/memberlist.php?mode=viewprofile&u=3864&sid=9f0ed3feb17c20f8ac1d8cedff98eb98) for making awesome graphics in Batch, and the Dostips community for Batch Script discoveries. Would recommend checking out both their posts for very interesting graphics posts.
