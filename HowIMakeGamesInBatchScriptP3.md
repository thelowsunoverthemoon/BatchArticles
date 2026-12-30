# How I make games in Batch Script, Part 3

## Introduction

This is the 3rd part of my guide to making games in Batch Script ([part1](https://github.com/thelowsunoverthemoon/BatchArticles/blob/main/HowIMakeGamesInBatchScriptP1.md), [part2](https://github.com/thelowsunoverthemoon/BatchArticles/blob/main/HowIMakeGamesInBatchScriptP2.md)) and covers everything else. These are just the miscellaneous things that couldn't fit into an overarching topic but are nonetheless important for games, such as music, hitboxes, and optimization.

## Table of Contents
* [Music](#music)
    * [Beeps](#beeps)
    * [Simple Sounds](#simple-sounds)
    * [Many Sounds](#many-sounds)
    * [Sound Sequences](#sound-sequences)
 * [Framerate](#framerate)
     * [Classic Ticks](#classic-ticks)
     * [Shorter Ticks](#shorter-ticks)
     * [Ticks vs. Clock](#ticks-vs-clock)
 * [Hitboxes](#hitboxes)
     * [One to One](#one-to-one)
     * [One to Many](#one-to-many)
     * [Many to Many](#many-to-many)
 * [Micro Optimization](#micro-optimization)
     * [Environment](#environment)
     * [CALL and GOTO](#call-and-goto)
     * [Branchless Programming](#branchless-programming)
     * [FOR /F](#for-f)
     * [Commands](#commands)
  * [Math](#math)
     * [Fixed Point](#fixed-point)
     * [Approximations](#approximations)
  * [Saving](#saving)
  * [Credits](#credits)
       
## Music

### Beeps

The only sound Batch can make by itself is a beep. If you ```ECHO``` the ```BEL``` character (ASCII 7), the console plays the default Windows "beep" sound. You can get the character the same way as the escape character in Part 2, with ```FORFILES```. See [this](https://www.dostips.com/forum/viewtopic.php?t=3857) thread about arbitrary character generation. For example:

```Batch
FOR /F %%B in ('FORFILES /P "%~dp0." /M "%~nx0" /C "CMD /C ECHO 0x07"') DO (
    SET "bel=%%B"
)
ECHO %bel%
```

Tangentially, the beep has an interesting history. The ```Beep``` function in the Windows API used to use the speaker on the motherboard. Since a lot of PCs stopped having one, support was dropped in Windows Vista and XP 64 bit, and then in Windows 7, Beep was rewritten to play through the normal sound card instead. It's also the annoying beep ```CHOICE``` makes when you press a key that isn't in the list. 

### Simple Sounds

The only command in Batch that plays a music file is ```WMPLAYER``` and that opens the entire UI. So for an audio system for a game, you need to leave pure Batch. There are many ways to do this: you can use basically any language, such as Powershell, VBScript, etc. A common method you see online is to write to an external ```.vbs``` file then ```CSCRIPT``` it which is extremely ugly, and makes a temporary file. Furthermore, and this is a general tip, they typically also do 1 redirection a line, when you can use parenthesis to capture the entire ```stdout```.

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

To explain the weird "Begin" lines which are essential for the method, for ```CMD```, the first line ```<!-- : Begin batch script``` is a redirection from a file called ```!--``` followed by the command ```:```. A command that starts with ```:``` is treated like a label, so the line does nothing, and the redirection never even happens because this is following the alternate syntax for redirection, eg:

```Batch
ECHO Hi>hello.txt
```

Is the same as

```Batch
>hello.txt ECHO Hi
```

For Windows Script Host, ```<!--``` starts an XML comment, which ends at the ```--->```, so the whole Batch part is a comment. Something to keep in mind is that this depends on Windows Media Player being installed. It is on normal Windows 10 and 11 installs, but not on the "N" editions of Windows (the ones sold in Europe without media features) unless the Media Feature Pack is installed. 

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

Here we just create 4 player objects and use them as like a "pool" to run sounds, but that means that you can only have 4 sounds at once. You can obviously up this number. For a more advanced version of many sounds (eg allowing audio effects like decrescendo), please see [parsnip](https://github.com/thelowsunoverthemoon/parsnip), my lightweight audio library in Batch Script. It has a easy macro interface and uses alternate data streams to communicate. Unfortunately it's VBScript which is being deprecated but now with AI it would be really easy to port to JScript.

### Sound Sequences

A neat Terminal only feature (again) is sound sequences called DECPS. They are in the form:

```
ESC[volume;length;note,~
```

The volume is from 0 to 7, the length is in 1/32 seconds, and note 1 is C5, 2 is C#5, and so on up to 25, which is C7. The interesting part is that Terminal waits until the note is over before it shows anything that you print after it. For example, if you had one string with a note sequence and some text, if you printed it, it would play the whole sequence first then print the text. While this could potentially have interesting applications for example, in animations that animate themselves, the sequence stops the whole Terminal from printing even on separate threads. As a small example of these sequences / behaviour, see the following:

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
FOR /F %%E in ('ECHO PROMPT $E^| CMD') DO (
    SET "\e=%%E"
)

SET "volume=3"
SET "x=1"
SET "song="
FOR %%N in (1 5 8 13 8 13 17 20 25 20 17 13) DO (
    SET /A "x+=1"
    SET "song=!song!%\e%[2J%\e%[5;1H^|%\e%[5;!x!Ho%\e%[5;14H^|%\e%[%volume%;6;%%N,~"
)
ECHO %\e%[?25l!song!%\e%[?25h
PAUSE
EXIT /B
```

We create one sequence with a nice C arpeggio and each note moves a character to the left, like a progress bar.

## Framerate

### Classic Ticks

Typically our game runs in an infinite ```FOR /L``` loop. So we need some way to slow it down to a consistent speed, otherwise your game runs at a different speed on every PC. The problem is that stuff like ```TIMEOUT``` or ```PING``` or ```PATHPING``` is slow / blocking (and ```TIMEOUT``` and ```PING``` don't have less than a second) so we have to look for manual methods. In some of my older games, a common way was a busy loop, like this one from my [Google Dinosaur](https://github.com/thelowsunoverthemoon/Arcade.bat/blob/master/Scripts/GoogleDinosaur.bat):

```Batch
SET "framerate=FOR /L %%J in (1,500,1000000) DO REM"
```

The problem is that it's arbitrary based on your PC speed. The better way is to just check the clock via ```TIME``` every loop, and only do a frame when enough time has passed. This is what I use in most of my games. Credits to Dostips user einstein1969 for the code:

```Batch
FOR /F "tokens=1-4 delims=:.," %%A in ("!TIME: =0!") DO SET /A "t1=(((1%%A*60)+1%%B)*60+1%%C)*100+1%%D-36610100"

FOR /L %%# in () DO (
    FOR /F "tokens=1-4 delims=:.," %%A in ("!TIME: =0!") DO SET /A "t2=(((1%%A*60)+1%%B)*60+1%%C)*100+1%%D-36610100", "dt=t2-t1"
    IF !dt! GEQ 5 (
        SET /A "t1=t2", "frame+=1"
        TITLE Frame !frame!
    )
)
```

 ```%TIME%``` looks like ```13:05:09.27```, which is hours, minutes, seconds and hundredths of a second. The ```FOR /F``` splits it on ```:```, ```.``` and ```,``` into ```%%A``` to ```%%D```. The comma is there because in some regions, the decimal separator is a comma (```13:05:09,27```). And ```!TIME: =0!``` is there because before 10 AM, the hour has a leading space instead of a zero (``` 9:05:09.27```), which would mess up the tokens. Then we want the time in hundredths of a second since midnight, which would be:

```
((hours * 60 + minutes) * 60 + seconds) * 100 + hundredths
```

The problem is ```09```. In ```SET /A```, any number that starts with ```0``` is octal, so ```08``` and ```09``` aren't valid numbers at all, and ```SET /A "x=08"``` gives you:

```
Invalid number.  Numeric constants are either decimal (17),
hexadecimal (0x11), or octal (021).
```

That's why each part has a ```1``` in front of it: ```1%%A``` turns ```09``` into ```109```, which is a normal number. But now every part is 100 too big, so the ```36610100``` at the end takes those extra 100s back out:

```
((100 * 60 + 100) * 60 + 100) * 100 + 100 = 36610100
```

Now ```dt``` is how many hundredths of a second passed since the last frame, and ```IF !dt! GEQ 5``` means at most 20 frames a second. One thing to watch out for is midnight. At midnight, ```t2``` goes back to 0, so ```dt``` becomes hugely negative, and since it's never going to be ```GEQ 5``` again, ```t1``` never gets updated, and the game will freeze, so a simple fix is to wrap it around a day (8640000 hundredths), but this is just a very rare edge case.

```Batch
SET /A "dt=(t2 - t1 + 8640000) %% 8640000"
```

```%TIME%``` only updates every hundredth of a second, so that's the most precision you can get. Also, if your game feels sluggish with key repeat, ```MODE CON rate=31 delay=0``` sets the keyboard repeat rate to the fastest and the delay to the shortest, which makes movement with held keys feel much smoother.

### Shorter Ticks

Doing the full equation every loop is a ```FOR /F``` and a big ```SET /A```. If your frames are never more than a minute apart (and for a game, they probably aren't), you only need the seconds/hundredths:

```Batch
SET /A "last=1!TIME:~-5,2!!TIME:~-2!"
FOR /L %%# in () DO (
    SET /A "clock=1!TIME:~-5,2!!TIME:~-2!", "dt=(clock - last + 6000) %% 6000"
    IF !dt! GEQ 5 (
        SET /A "last=clock", "frame+=1"
        TITLE Frame !frame!
    )
)
```

```!TIME:~-5,2!``` is the seconds and ```!TIME:~-2!``` is the hundredths. Since we count from the end means it doesn't matter whether the hour has a leading space or not, or what the separator is. So the clock is a number from ```10000``` to ```15999```, and it goes back to the start every minute.

### Ticks vs. Clock

There are two ways to use the time. The first is fixed ticks. Every time enough time passes, you do one "tick" of game logic, and everything in the game is counted in ticks. For example, in my [Plants Vs Zombies](https://github.com/thelowsunoverthemoon/Arcade.bat/blob/master/Scripts/PlantsVsZombies.bat), a tick happens when ```dt GTR 1```, so at most 50 a second, and a zombie moves one step every so many ticks. This is what you want for game logic, since collisions and timers stay consistent. The second is driving the animation directly from the clock. In the animation from our [Example](#Example), the position in the animation is just the clock:

```Batch
SET /A "now=1!TIME:~-5,2!!TIME:~-2! %% 240"
```

So the animation loops every 2.4 seconds no matter how many frames you get. A slow PC just shows fewer frames, but the shape still turns at the same speed, whih is ideal for animations / simulations.


## Hitboxes

Batch has no objects or arrays, so hitboxes are really just comparing numbers and strings. How you do it depends on how many things are checking against how many things.

### One to One

The simplest one is when things take up one cell. Just compare the positions as a string:

```Batch
IF "!player.y!;!player.x!" == "!ghost.y!;!ghost.x!" (
    // caught
)
```

The ```;``` in between matters. Without it, ```1``` and ```12``` would be the same as ```11``` and ```2```, since both are ```112```. ```;``` is just an arbitrary delimiter, you can use anything like ```$``` or whatever is the format needed. If things are bigger or more complex than one cell, you can just use a ```SET /A``` with some bit fiddling. IcarusLives has many good examples of this [here](https://github.com/IcarusLivesHF/Batch-Script-Projects/blob/cb7e5baea3f7deecb9c397939d5aec1343f0de1f/collision_examples/collisionLineLine/sketch/lib/collision.bat). For example for a circle on circle collision:

```Batch
rem  CircleCircle c1x c1y c1r c2x c2y c2r        <rtn> !COLLISION! 0:false or 1:true
set "CircleCircle=a=c1x-c2x,b=c1y-c2y,COLLISION=((~((c1r+c2r)-!sqrt(n):n=a*a + b*b!)>>31)&1)"
```

See [Branchless Programming](#branchless-programming) for more on this topic.

### One to Many

When one thing checks against many (the player against walls or coins), you can just put them all in one string and check if your position is in it. For example:

```Batch
SET "walls= 3;4 3;5 3;6 7;10 "
IF not "!walls: %y%;%x% =!" == "!walls!" (
    // there's a wall here
)
```

String substitution removes your cell from the string. If the string changed, your cell was in it. As you can see, it's one command no matter how many walls there are. The surrounding spaces are important, for the same reason as the ```;``` above. Another method if there's not that many walls is to just set it as a variable and use it like so:

```Batch
IF defined wall.!y!.!x! (
    // there's a wall here
)
```

But if you have many walls it might not be worth it to do it this way even if it's easier to manipulate, see [Environment Size](#environment-size). This is more for like if there's a special gem in each level, or something similar.

### Many to Many

Now how about the many to many case? If you don't care who gets hit, and just want to detect that it "got" hit, you could do a simple ```FOR``` loop like above for each, and do the "One to Many" method above. So, that's a ```FOR``` loop and an ```IF```, which is pretty simple. But how about if you want know who gets hit? For example, maybe a specific projectile does double damage to zombies. The naïve way is to just do an ```n^2``` algorithm, eg a double ```FOR``` loop. But this does not scale well at all, for example, if it was a space shooter with lots of projectiles. In my [Plants vs. Zombies](https://github.com/thelowsunoverthemoon/Arcade.bat) game, here's how I did it. Each tick, every zombie adds its cells to one string, with its id:

```Batch
FOR %%G in (!zombies!) DO (
    // move the zombie
    SET "zombie.hit=!zombie.hit!+%%G*[!zombie.%%G.y!;!zombie.%%G.x!]+%%G*[!zombie.%%G.y!;!zombie.ext.x!]"
)
```

So with zombie 3 at row 8, columns 40 and 41, and zombie 7 at row 12, the string looks like this:

```
0+3*[8;40]+3*[8;41]+7*[12;20]+7*[12;21]
```

Then for each projectile:

```Batch
FOR %%R in (!proj!) DO (
    // %%1 is the projectile's row, %%X its column
    IF not "!zombie.hit!" == "!zombie.hit:[%%1;%%X]=!" (
        SET /A hit=!zombie.hit:[%%1;%%X]=1,!
        // zombie !hit! got hit
    )
)
```

The ```IF``` is the same check as in [One to Many](#one-to-many). But, in ```SET /A```, anything that isn't a number or an operator is treated as a variable name, even something like ```[8;40]```, and a variable that doesn't exist is just 0. So every zombie in the string is ```id*0```, which adds nothing. But the cell that got hit gets replaced with ```1,```:

```
SET /A hit=0+3*1,+3*[8;41]+7*[12;20]+7*[12;21]
```

So ```hit``` is ```3*1```, which is the id. The comma ends the expression, so the rest is calculated separately and doesn't affect ```hit```. Finally, at the end of the tick, ```SET /A "zombie.hit=0"``` resets the string to ```0```, which is why it starts with ```0+```. Now we can actually improve this method, because there are some weaknesses the way I implemented it: Every ```[y;x]``` in the string is a variable lookup, and as you'll see in [Environment Size](#environment-size), a lookup is a walk through the variables. So the more zombies, the slower each hit gets. Also, of the hit cell was the last one in the string, it ends in ```1,``` with nothing after it, and ```SET /A``` prints ```Missing operand.``` to ```stderr```. This is an easy fix as we can just append a ```0``` at the end. However, there's a better method:

```Batch
SET "zombie.hit=- "
FOR %%G in (!zombies!) DO (
    // move the zombie
    SET "zombie.hit=!zombie.hit![!zombie.%%G.y!;!zombie.%%G.x!]%%G [!zombie.%%G.y!;!zombie.ext.x!]%%G "
)
```

Now the id goes after the cell, and the string starts with ```- ```:

```
- [8;40]3 [8;41]3 [12;20]7 [12;21]7 
```

And for each projectile:

```Batch
FOR /F %%H in ("!zombie.hit:*[%%1;%%X]=!") DO (
    IF "%%H" == "-" (
        // missed, keep flying
    ) else (
        // zombie %%H got hit
    )
)
```

We can use a little known feature in string substitution: ```:*``` in a substitution means "everything up to and including the first match". So on a hit, ```!zombie.hit:*[8;40]=!``` cuts off everything up to the cell, and the string now starts with the id:

```
3 [8;41]3 [12;20]7 [12;21]7 
```

```FOR /F``` takes the first word, which is ```3```. But, on a miss, nothing gets cut, so the first word is ```-```.  Now if you have a LOT of SIMPLE things (like a bullet hell game), you can use this below method. In this case, you can stop storing things one by one, and store each row of the screen as a string of digits instead, eg 0 for empty, 1 for a shot and 2 for an enemy:

```Batch
SET "shots=010010000"
SET "enemies=002000200"
```

This is fundamentally different from how the previous methods did it, since they stored each shot with an x, y, etc. But in this method, the position of each digit in the string is the X coordinate, so 010010000 means there is a shot at column 1 and at column 4. For the Y coordinate, you just have one string for each row. Now if you add the two as numbers, every cell gets added at the same time. It's a lot less weird than the other methods since it's just basic math. So, a cell with both a shot and an enemy becomes 3 (this assumes enemies die in 1 hit):

```Batch
SET "shots=0!shots:~0,8!"
SET /A "t=1!shots! + 1!enemies! - 1000000000"
SET "t=!t:~1!"
IF not "!t:3=!" == "!t!" (
    // something got hit
    SET "t=!t:3=0!"
    SET "shots=!t:2=0!"
    SET "enemies=!t:1=0!"
)
```

The first line moves every shot one cell to the right, by adding a 0 at the start and cutting off the last cell. The ```1``` in front of both numbers is there because ```SET /A``` reads a number starting with ```0``` as octal, and because it keeps the zeros at the start of the result. We then subtract the extra one, and cut off the other with ```:~1```. For the example, that's ```001001000 + 002000200 = 003001200```.

After that, it's the same substitution check as in [One to Many](#one-to-many). Since a substitution changes every match in the string, ```!t:3=0!``` removes every shot and enemy that hit each other at once. You can even give the enemies health. If an enemy is an even digit (```2```, ```4```, ```6``` or ```8```), then an odd digit from 3 up means it got hit, and this takes off one health from each of them and removes the shots:

```Batch
FOR %%M in ("3=0" "5=2" "7=4" "9=6") DO (
    SET "t=!t:%%~M!"
)
```

Here the order doesn't matter, since the results are all even and we only search for odd digits. But if a result can also be searched for later on, you have to be careful, or cells get changed twice. Also, to get the shots back out of ```t```, you now have to remove all of the even digits, not just the 2s. However, it's pretty obvious the weaknesses here. There's no seperate data for the projectiles / enemies so it's hard to do special cases (eg X enemy takes more damage from Y). Also everything is on a grid so it's "computed" like a grid. For example, a sprite three cells wide is three separate digits, so a hit only removes one of them. And supporting multiple enemies in the same spot also requires more logic. So, this is best for lots of simple things on a grid, like Space Invaders because the cost is the same for 1 enemy or 50. But if you're doing Plants Vs Zombies, storing each enemy separately is better.

## Micro Optimization

Batch Script is a highly abstracted language, so it's quite hard to guess what's slow and what's now. In fact there are many times when even though something "looks" cleaner and uses less commands and logic, it's actually slower. However, here are some general tips about micro optimizing Batch. But, keep in mind, when in doubt, just time things, since a particular method may not follow these general tricks but still be faster because of the algorithm. I call these micro optimization because of many of these things can be tacked on (eg clearing environment), and have less of an effect than an optimal algorithm.

### Environment

All variables in Batch are environment variables. Every Windows process has a structure called the [PEB](https://www.geoffchappell.com/studies/windows/km/ntoskrnl/inc/api/pebteb/peb/index.htm), which points to an [RTL_USER_PROCESS_PARAMETERS](https://www.geoffchappell.com/studies/windows/km/ntoskrnl/inc/api/pebteb/rtl_user_process_parameters.htm) structure, which holds things like the command line (for an interesting use of this, see my ```CMD``` extension [radish](https://github.com/thelowsunoverthemoon/radish)), the current directory, and ```Environment```, which a pointer to one big block of text. The block looks like this, in UTF-16:

```
=C:=C:\Games\0ComSpec=C:\Windows\system32\cmd.exe\0PATH=...\0frame=12\0player.x=5\0\0
```

Every variable is one ```name=value``` string ending in a null character, and the whole block ends with an extra null. Everything is text, so for example every time ```SET /A``` uses a variable, it finds the text, turns it into a number, does the math, and turns the result back into text to store it. This is why it's faster to do string comparisons such as:

```Batch
IF "1" == "2" (

)
```

Rather than 

```Batch
IF 1 EQU 2 (

)
```

Though in practice this doesn't save much, but just something to note. What has a larger effect on performance is the way it's structured and read. ```CMD``` uses the normal Windows functions to read and write these (```GetEnvironmentVariableW``` and ```SetEnvironmentVariableW```). The block is kept in alphabetical order (you can see it in the order ```SET``` lists them), and finding a variable means walking through the block from the start until you reach the name. And since it's one continuous block, changing the length of a variable means moving everything after it. So the more variables (and the longer they are), the slower every variable lookup and ```SET``` is. For more in depth discussion on this topic, see this [thread](https://www.dostips.com/forum/viewtopic.php?t=2597). So what can you do about it?

* Clear everything you don't need at the start. For example, in my [platformer](https://github.com/thelowsunoverthemoon/MomodoraLunarGlow/blob/main/game.bat), I clear everything I don't need.
 
```Batch
SET "save=Path ComSpec TEMP SystemRoot SystemDrive save"
FOR /F "tokens=1 delims==" %%A in ('SET') DO (
    IF "%save%" == "!save:%%A=!" (
        SET "%%A="
    )
)
SET "save="
```

Note that variables like ```PATH```, ```TEMP```, ```COMSPEC``` etc are sometimes used by various commands, sometimes in nonintuitive ways, which is why I kept them since my script's commands used them. However if you were really optimizing, you could do all those commands first, and then right before the game / simulation loop, clear everything but the ```\e``` for example


* Clear the variables of things that are gone.
* Try not to store a lot of big strings, since every ```SET``` had to deal with all the variables before it. This is dependent on the algorithm, so I would just keep this in mind, not something to follow exactly
* Variables that don't exist goes through the whole environment before giving up (though an empty one like ```!!``` is fine)
* Empty constant variables inside the game loop's block. Variables in ```%%``` are expanded when the block is read, so you for example you can empty macros as the first thing in the block, which will improve the performance of ```SET``` inside the loop:

```Batch
(
    FOR %%V in (turn edges near far) DO (
        SET "%%V="
    )
    FOR /L %%# in () DO (
        SET /A "now=...%turn%"
        // still works, %turn% was expanded when the block was read
    )
)
```
* If you were really tryhard, you could rename the variables you use most to be near the top of the Environment (eg. ```!aaa!``` will be retrieved faster than ```!zzz!```) but this hurts readability so I would not recommend this unless you really want to squeeze performance. This is ideal for like simulations where variables like ```a``` or ```b``` are more commonly seen.

* If you find yourself looking up a variable a lot, just put it in a ```FOR``` variable. The reason is that ```%%X``` is replaced before the commands run so it's only looked up once, similar to the ```%%``` variables

```Batch
FOR /F "tokens=1-2" %%X in ("!zombie.%%G.x! !zombie.%%G.y!") DO (
    // use %%X and %%Y everywhere instead of !zombie.%%G.x!
)
```

### CALL and GOTO

To understand why ```CALL``` and ```GOTO``` are "slower", you have to know how ```CMD``` reads a Batch file. Instead of loading the whe whole file, it remembers where it is in the file, opens the file, reads the next line (or the next whole block, if it's in parentheses), closes it, runs it, and repeats. It's pretty interesting because that's why you can edit a Batch file while it's running and it can pick up your changes (but usually it breaks, since it's now in the middle of a different line).

So when ```CMD``` hits a ```GOTO :LABEL``` or a ```CALL :LABEL```, it has to search the file for the label. It searches forward from where it is, to the end of the file, and if it doesn't find it, it wraps around to the top. So it doesn't always search from the top, but it does mean the distance between the jump and the label matters (except for ```GOTO :EOF```, which is built in and doesn't search). Therefore, the larger the file, the longer the average time it takes to ```GOTO``` or ```LOOP``` to an arbitrary function takes.

This is why you typically see the use of macros a lot in game loops. Instead of calling a function (but still wanting to keep it readable), we can create macros instead. That topic itself is way too large for this paragraph, but a good starting point for macros with arguments is [here](https://www.dostips.com/forum/viewtopic.php?f=3&t=2518). That's also why you see ```FOR /L``` loop (despite it not being breakable by normal means) because it is way faster than a ```GOTO``` loop, because the whole block is read and parsed once, and then it just runs over and over from memory. So what can you do about it?

* Use ```FOR /L``` for your game loop, never ```GOTO```.
* Don't ```CALL``` in your game loop on every frame. It's fine for rare things though.

### Branchless Programming

Branchless programming, in terms of Batch, is basically not using ```IF``` statements and using ```SET /A``` manipulation instead. This way we can avoid potentially multiple ```IF``` statements and logic and rely on arithmetic and bit twiddling. This is a much more general topic and is seen in many programs. There are many guides online (eg bit versions of ```GEQ```, ```GTR```, etc.). Here's a classic on bit twiddling [tricks](https://graphics.stanford.edu/~seander/bithacks.html). This is also good because a ```SET /A``` can have multiple assignments in one, and can reference the ones set before. Eg:

```Batch
SET /A "a=1", "b=a+2"
```

Here's an example POC by user T3RRY with collision, HP, and damage fo a player in a single ```SET /A```, though obviously this concept can be applied at a smaller scale for checks and stuff. The main idea is to store each condition as text with a placeholder (```ID``` in the original), then use string substitution to make a copy for each enemy. Here's a simplified version of it, with ```@``` as the placeholder, see [here](https://discord.com/channels/288498150145261568/866440127320817684/1536653279751315607) for the original:

```Batch
SET "$miss=(p.x + p.w - @.x - 1 | @.x + @.w - p.x - 1 | p.y + p.h - @.y - 1 | @.y + @.h - p.y - 1)"
SET "$touch=((-@.hp & ~%$miss%) >> 31 & 1)"
```

```$miss``` is the box collision. Two boxes overlap if each one starts before the other one ends, on both axes, so there are four things to check. Each of the four parts is negative if the boxes miss on that side. Since we only care about the top bit, you can just ```|``` them together, and the result is negative if any of them is. 

```$touch``` adds "and the enemy is alive". ```-@.hp``` is only negative if the health is above 0, and ```~``` flips every bit, so ```~$miss``` is negative if the boxes do overlap. ```&``` is only negative if both are. A nice side effect is that an enemy that doesn't exist has no health variable, which ```SET /A``` reads as 0, so it counts as dead. Then, every frame:

```Batch
SET /A "a=%$touch:@=e1%, b=%$touch:@=e2%, c=%$touch:@=e3%",^
       "p.hp-=a * e1.dmg + b * e2.dmg + c * e3.dmg",^
       "e3.hp-=c * p.dmg",^
       "p.x-=(a | b | c) * 3"
```

The first line checks all three enemies. Every enemy that touches the player does its damage, enemy 3 also gets hurt, and touching any of them knocks the player back 3 cells. If you had ```p``` at ```5;15``` (5 by 5, 20 health, 2 damage) and ```e3``` at ```7;18``` (5 by 3, 3 health, 3 damage), then ```c``` is 1, so the player ends up with 17 health at ```x``` 2, and ```e3``` with 1 health.

There is actually an interesting trick he uses (but don't use this, it's slower than just a normal ```IF```, but you can also it without a variable if you just need a check, since ```SET /A "a-b"``` for example, which would theoretically be faster once your environment gets huge; but it's not worth it, just use an ```IF```). ```SET /A``` fails if you divide by 0, and ```||``` runs its block only if the command before it failed (```&&``` does the opposite). T3RRY uses it to check if the player died:

```Batch
2>NUL SET /A "p.hp-=c * e3.dmg", "1 / (-p.hp >> 31)" || (
    // player died
)
```

If the player is alive, that's ```1 / -1```, which is fine. If not, it's ```1 / 0```. Everything before the division is still saved, so you can put it at the end of a ```SET /A``` you already have. The ```2>NUL``` hides the ```Divide by zero error.``` message. So what can you do about it?

* In Batch Script, branchless is good if you're going to set variables anyway, eg counting enemies with ```IF``` is a ```SET /A``` for each one that's alive, but it's a single one with branchless, or in big calculations
  
* This one in particular you have to make sure it will actually improve performance. Don't be gung ho and just prematurely optimize, because this makes things harder read, and can also make it slower. This is because, let's say to see if an enemy is touching, an ```IF``` stops at the first condition that's false, while branchless always calculates all of it. Furthermore, the bigger your environment, the less it helps, since a longer ```SET /A``` has more variables to look up as discussed in the [Environment](#environment) section. So use with caution.

### FOR /F

```FOR /F``` with a command in single quotes runs that command in a whole new ```CMD``` process, which is relatively slow.  On the other hand, ```FOR /F``` over a string in double quotes is really fast. So what can you do about it?

* For game loops, try to avoid ```FOR /F``` with a command, if possible

### Commands

Internal commands are built into ```cmd.exe```: ```SET```, ```ECHO```, ```IF```, ```FOR```, ```REM```, ```CALL```, ```GOTO```, etc. External commands are separate programs, mostly in ```C:\Windows\System32```: ```CHOICE```, ```XCOPY```, ```FIND```, ```PING```, ```TIMEOUT```, etc, so every external command is a new process. External commands are found by searching each folder in ```%PATH%``` for the name plus each extension in ```%PATHEXT%```.

The thing is, not every internal command costs the same, and even the same command can be slower depending on how you write it. Here are three commands that do (almost) nothing, with different characters right after the name, and with the name coming from a variable (this is run on my computer, in average microseconds):

| Construction | ```REM``` | ```ECHO``` | ```BREAK``` |
| ------------- | ------------- | ------------- | ------------- |
| ```<command> x``` | 3 | 43 | 39 |
| ```<command>.x``` ```<command>\x``` ```<command>:x``` | 72 | 72 | 69 |
| ```%%A x``` or ```!command! x```, assuming %%A and !command! contains <command> | 40 | 44 | 41 |

So what can you do about it?

* ```.```, ```\``` and ```:``` make any command slower. Since they can be part of a path, so for example ```ECHO.x``` could be the name of a file. ```CMD``` checks if there is one, and only runs the internal ```ECHO``` if there isn't. It can even break your script if there's a file called ```echo``` in the current folder. This is why the classic ```ECHO.``` you see online is not good practice, just use ```ECHO(```

* Try not to use external commands in a game loop. You can see in my games it's usually just ```IF```, ```SET```, ```ECHO```, and ```FOR```.

* Side note: ```REM``` is special since it's handled when the line is parsed, so when it's time to run it, there's almost nothing left to do. For that to work, ```CMD``` has to see that it's a ```REM``` while it's parsing. If the name is in a ```FOR``` variable or a ```!variable!```, it isn't filled in yet so it's parsed now as a normal command, so you can in the table the cost is now the same as ```ECHO``` and ```BREAK```.

## Math

Batch doesn't support decimals so all math has to be using integers. This is again a very general topic in itself, and there's lots of retro games / techniques out there that deal with this. But, this section will just be a brief intro to some of the topics, from a Batch Script perspective. There is a great math library over in Dostips that you can use that includes the basic operations like sin, cos, abs [here](https://www.dostips.com/forum/viewtopic.php?f=3&t=5819) and many of them have been battle tested in various scripts.

Most math functions are implemented as macros for speed. However, keep in mind you don't have to do the whole 2 ```FOR /L``` loop macro, that's only necessary for multiple arguments or not just ```SET /A```. For example, since these are math macros, there are many simpler forms to take. For example, string substitution if you have 1 argument (you can also add spaces like ``` @ + 2``` so the ```@``` substitution can be optionally more readable):

```Batch
SET "$ex=@+2*@"
SET /A "a=%$ex:@=1%"
```

Or if the contract is more defined, eg defined return and param arguments (returns ```a```, takes in ```b``` and ```c```):

```Batch
SET "$ex=a=b+c"
SET /A "b=2, c=3, %$ex%"
```


### Fixed Point

[Fixed Point](https://en.wikipedia.org/wiki/Fixed-point_arithmetic) is just representing decimals by multiplying an integer by a constant. Eg, pick a scale like 1000, and store everything multiplied by it. For example, 1.5 is ```1500```, and 0.25 is ```250```. Adding and subtracting work like normal, but multiplying two fixed point numbers gives you an extra factor of 1000, so you divide: ```a * b / 1000```, while dividing loses one, so you multiply first: ```a * 1000 / b```. Some quirks of ```SET /A``` to keep in mind:

* Like a lot of implementations, integer division is floored (eg ```4 / 3 = 1```), so ```-7 / 2``` is ```-3```. To round instead, add half before dividing: ```(x + 500) / 1000``` for positive numbers.
* ```%``` keeps the sign of the left side, so ```-7 %% 3``` is ```-1```. If you're wrapping something around (like an angle), add the size first: ```(a + 360) %% 360```.
* There's no overflow error. ```2147483647 + 1``` is just ```-2147483648```. So ```a * b``` overflows as soon as both are above about 46,340. So sometimes the order will matter, for example you can multiply first for precision, but divide in between if the numbers get big. 

### Approximations

The classic way is to just use the Taylor series to approximate sin, cos. The more terms you use, the more accurate it is, but usually the first two are enough for small angles. Especially for Batch where a single character represents a point, so it doesn't have to be that accurate to look the same, unless you use a smaller font size. For example, here is the sin function from the math library below, but again it's overkill for most purposes (or you can just tack out some terms):

```Batch
set "SIN(x)=(a=((x*31416/180)%%62832)+(((x*31416/180)%%62832)>>31&62832), b=(a-15708^a-47124)>>31,a=(-a&b)+(a&~b)+(31416&b)+(-62832&(47123-a>>31)),a-a*a/1875*a/320000+a*a/1875*a/15625*a/16000*a/2560000-a*a/1875*a/15360*a/15625*a/15625*a/16000*a/44800000)"
```

This takes in ```x``` in degrees, and returns the sine multiplied by 10000. For example, to get the y position of something 50 pixels away at 45 degrees:

```Batch
SET /A "y=%SIN(x):x=45% * 50 / 10000"
```

If you put in an expression, make sure to surround it with brackets, eg ```%SIN(x):x=(angle + 90)%```. If you don't need that much precision, you can use Bhaskara's approximation. This gave a really good speedup when IcarusLives used it in his [rose generator](https://github.com/IcarusLivesHF/Batch-Script-Projects/blob/main/rose/Rose.bat), shown below. For example, here are IcarusLives' macros for this approximation:

```Batch
set "$p=$b=$a*(1+2*($a>>31)), $n=$a*(1800-$b), $d=4050000-$b*(1800-$b), $n*2000/$d*20+($n*2000%%$d*20+($n>>31|1)*$d/2)/$d"
set "sin=($a=1800-(x+3600000)%%3600, %$p%)"
set "cos=($a=1800-(x+3600900)%%3600, %$p%)"
```
<img width="722" height="1032" alt="image" src="https://github.com/user-attachments/assets/a119b602-c47d-4da9-855d-9d49a8230bf6" />


Both ```sin``` and ```cos``` also return the result multiplied by 10000, but they take in ```x``` in tenths of a degree, so 45 degrees is ```450```.

```Batch
SET /A "x=%cos:x=450% * 50 / 10000", "y=%sin:x=450% * 50 / 10000"
```

Square roots are also really useful. The classic way is to just do it bit by bit, eg:

```Batch
SET /A "r=0"
FOR /L %%B in (15, -1, 0) DO (
    SET /A "t=r + (1 << %%B)", "r+=(n - t * t >> 31) + 1 << %%B"
)
```

This takes in ```n```, which can be anything from 0 to 2147483647, and puts the square root in ```r```, rounded down (so 99 gives 9). However, I would recommend using Newton's method, here is IcarusLives' version:

```Batch
set "sqrt=( M=(N), q=M/11264+40, q=(M/q+q)>>1, q=(M/q+q)>>1, q=(M/q+q)>>1, q=(M/q+q)>>1, q=(M/q+q)>>1, q+=(M-q*q)>>31 )"
```

Since it's just one expression instead of a loop, and you can use it inside a ```SET /A``` along with your other expressions. It takes in ```N```, which can be a whole expression (no extra brackets needed). Eg to get the distance between two points:

```Batch
SET /A "d=%sqrt:N=dx * dx + dy * dy%"
```

## Saving

Saving is really easy. You can just ```ECHO``` into a file, then ```SET /P``` to read it. Eg:

```Batch
(
    ECHO 1
    ECHO 2
)>save.txt
```

And to read:

```Batch
(
    SET /P "hp="
    SET /P "ad="
)<save.txt
```

And you can do all sorts of fancy things to obfuscate it. Whether it's through the save format like doing a cipher, or whatever, at the end of the day it's impossible because ```CMD``` has to interpret those values and in doing so, decipher them as text. That's why none of the Batch to EXE converters work, all they do is save it on ```%TEMP%``` and execute. Other than the actual save format, some have used ```ATTRIB``` to add the hidden file attribute. However, what you can do is use [Alternate Data Streams](https://developer.ibm.com/articles/alternate-data-streams/). It's NTFS file systems only, and they aren't copied (which is honestly perfect since it's a save file) but it's a more obscure way to hide it than ```ATTRIB```. You can still read it with ```DIR /R``` though, but it's harder to write with Notepad. For example, to save it on an ADS called ```level```:

```Batch
(ECHO %level%)>"%~n0.bat:level"
```

Then to read, you can either use ```FOR /F```, ```MORE```, or ```SET /P``` since ```TYPE``` doesn't work on ADS:

```Batch
:: FOR /F
2>NUL (
    FOR /F "usebackq tokens=1,2" %%A in ("%~f0:level") DO (
        SET "level=%%A"
    )
)

:: SET /P
2>NUL (
    <"%~f0:save" (
        SET /P "level="
    )
)

:: MORE
2>NUL (
    FOR /F "delims=" %%A in ('MORE ^<"%~f0:save"') DO (
        SET "level=%%A"
    )
)
```

I have ```2>NUL``` for the case that the user doesn't have a save file yet to hide the error, so it's assumed you would have defaults in place before this.

## Credits

Credits to IcarusLives and einstein1969 for all their graphics work. Credits to dbenham, jeb, and all the other at Dostips for the various tricks and behaviours they have found over the years.
