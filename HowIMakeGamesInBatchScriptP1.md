# How I make games in Batch Script

## Introduction
I've created many games in Batch Script in many genres like platformer games, puzzle games, clones of famous games, and in these tutorials I'm going to go over some techniques that I use to create them. The reason is that no easily accessible tutorial that exists for this sort of thing, so I don't want the knowledge to be lost.

<img src="img/prism.gif" >
<img src="img/neocircuit.gif" >

The 3 main topics I want to cover are multithreading: which gives us non blocking input, so you're not limited to turn based games, colour graphics: using VT100 escape sequences and Sixels, and everything else: music, hitboxes, etc. This tutorial will cover multithreading.

## Table of Contents
* [Basic Multithreading](#basic-multithreading)
* [Input Functions](#input-functions)
* [Quitting](#quitting)
* [Variations](#variations)
  * [Arbitrary Threads](#arbitrary-threads)
  * [Same Thread](#same-thread)
* [Arrow Keys and Mouse](#arrow-keys-and-mouse)
  * [Chimeras](#chimeras)
  * [DISPDIAG method](#dispdiag-method)
  * [VT input method](#vt-input-method)
  * [Click Only](#click-only)
* [Credits](#credits)


## Basic Multithreading

Most games in Batch are turn based. This is because all the conventional ways of getting input, such as ```CHOICE``` or ```SET /P``` stop the program. That's fine for turn based games where nothing really happens in between turns. But how about something like Pacman. Without real time capabilities, that means the game only runs when you input something. The ghosts don't chase you until you move. So then how do I create programs such as this?

<img src="img/pacman.gif" >

There's animations happening while I'm playing the game. The core idea is multithreading. We want two threads happening at once. One thread continually polls for user input from ```stdin```, and outputs it to ```stdout```. A game logic thread then reads that from it's ```stdin```. This other thread is non blocking, so things can happen in between inputs. A typical setup is to start two new threads like below. This program continually updates the window title from 1 to 3. While it does, you can enter A, B, C, or E to show the input on the console. Pressing E will quit the program. You many notice that you have to press one of the keys again to exit the script. There will be more on that in the [Quitting](#Quitting) section.

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
IF NOT "%~1" == "" (
    GOTO :%~1
)
IF exist "%~dpn0.quit" (
    DEL /F /Q "%~dpn0.quit"
)
COPY NUL "%TEMP%\%~n0_signal.txt" >NUL

:MAIN
ECHO Press A, B, or C. Press E to exit.

"%~F0" CONTROL >"%TEMP%\%~n0_signal.txt" | "%~F0" GAME <"%TEMP%\%~n0_signal.txt"

ECHO Game End
EXIT /B

:GAME
FOR /L %%# in () DO (
    SET /P "input="
    IF defined input (
        ECHO You pressed !input!
        IF "!input!" == "E" (
            ECHO Press (E^) again to exit
            COPY NUL "%~dpn0.quit" >NUL
            EXIT
        )
        SET "input="
    )
    SET /A "number=(number + 1) %% 3"
    TITLE Number !number!
    
)

:CONTROL
FOR /L %%C in () DO (
    IF exist "%~dpn0.quit" (
        EXIT
    )
    FOR /F "tokens=*" %%A in ('CHOICE /C:ABCE /N') DO (
        <NUL SET /P ".=%%A"
    )
)
GOTO :EOF
```

The ```CONTROL``` thread is the ```INPUT```. The ```GAME```  thread is our game logic. The ```%~F0``` means we want to start the same Batch file but with ```CONTROL``` or ```GAME``` as an argument. At the start of the file we have this:

```Batch
IF not "%~1" == "" (
    GOTO :%~1
)
```

This means that if the first argument isn't empty, then we go to that label. So in this case, each of the threads go to ```CONTROL``` and ```GAME``` respectively. Technically this is just to keep the logic inside one file. One could also start separate files containing those threads as well.

You may ask, why are we redirecting to a file if we are also using a pipe? Doesn't the ```stdout``` get redirected to a file?
The answer is that we want to block the main thread from exiting since we want to return to it afterward. Consider the situation where the game ends. For example, you want to go back to a menu. A pipe starts separate ```CMD``` processes for each of it's children in the same window, and since ```%~F0``` starts the batch file in the same process (Note: it does not return to the same process afterwards), using a pipe means that that whole command doesn't return until all the threads have exited. Thus, you can see from this example, we return to ```ECHO Game End``` and do whatever we want there.

You may also ask why are we redirecting the file and not just utilizing the pipe to read ```stdin```? The reason being is that if we do that, the game goes back to being turn based. Since ```SET /P``` is blocking. However if we redirect a file into it, ```SET /P``` becomes non blocking since when redirected it will read the next unread line, and if there isn't one, it returns straight away with nothing. Therefore, we redirect the ```CONTROL``` ```stdout``` into a file, and redirect that file as ```stdin``` into ```GAME```, so we can continuously read and input at the same time. However, in this structure, if you press keys faster than your game loop runs, the inputs can clump up (eg ```AAA```) since the "the next unread line" is everything written since the last read. Tangentially, some interesting behaviour is that ```SET /P``` also reads at most 1023 characters at once, so if your game is insanely slow, the keys come in chunks of 1023 (but the next read carries on where the last one stopped, so none are lost).

An alternative setup is to use ```START /B``` and ```CMD /C```. ```START /B``` starts  a process in the same window but is non blocking. In this setup, the last thread has to be a blocking one to get the same blocking behaviour. Yet, in ```CONTROL``` we typically have an infinite ```FOR``` loop to get input. We need to use the ```EXIT``` command, but that also exits out of the whole window. So we need a blocking command that also starts a new process so we can ```EXIT``` out, which is ```CMD /C```. However, syntactically this is much uglier. Now, ```GAME``` and ```CONTROL``` are reversed. This actually depends on what sort of input method you're using. In the typical setup of using ```CHOICE```, I reverse it because ```CHOICE``` is blocking, so we need one more input to unblock it to ```EXIT``` so ```CONTROL``` is guaranteed to still be alive after ```GAME``` dies. Whichever process outlives the other has to be the one the parent blocks on, or else the ```MAIN``` process commands start executing.

```Batch
(START /B "" "%~F0" GAME <"%temp%\%~n0_signal.txt")
CMD /C ""%~F0" CONTROL >"%temp%\%~n0_signal.txt""
```

## Input Functions

Moving on to the actual input functions. Typically, you can use ```CHOICE```. You can also use ```XCOPY /W``` but that's a bit more complex. The pro of that method is that it can read a much wider range of characters since ```CHOICE``` only accepts these characters: a-z, A-Z, 0-9 and ASCII values of 128 to 254. For example, it can't capture spaces. Another advantage is that it won't have an annoying beep sound when you input a key that's not used in your game. ```CHOICE``` typically suits most needs. This is a pretty simple function:


```Batch
:CONTROL
FOR /L %%C in () DO (
    IF exist "%~dpn0.quit" (
        EXIT
    )
    FOR /F "tokens=*" %%A in ('CHOICE /C:ABCE /N') DO (
        <NUL SET /P ".=%%A"
    )
)
GOTO :EOF
```

We continually loop over the output of the ```CHOICE``` command. We'll get to that IF statement later but that's to quit the process once the game ends and return to ```MAIN```. And we use ```<NUL SET /P``` to get the input into ```stdout```. Another variation for ```CHOICE``` is to use the ```%ERRORLEVEL%``` it outputs, and it's actually faster since we don't to create a separate ```CMD``` process from ```FOR /F ```. For example:

```Batch
SET "keys=_ABCE"
FOR /L %%C in () DO (
    IF exist "%~dpn0.quit" (
        EXIT
    )
    CHOICE /C:ABCE /N >NUL
    FOR %%E in (!ERRORLEVEL!) DO (
        <NUL SET /P ".=!keys:~%%E,1!"
    )
)
```

Moving on, how ```XCOPY /W``` works is that the ```/W``` argument makes it take in one character, and outputs it in the same line. For example, here I ran the ```XCOPY /W``` command and I inputted letter ```a```:

```
Press any key when ready to begin copying file(s)a
```

Therefore we can read the last character to get the user input. Here is the equivalent function as above using ```XCOPY /W```. It is similar, but a bit more complex.

```Batch
:CONTROL
FOR /L %%C in () do (
    IF exist "%~dpn0.quit" (
        EXIT
    )
    FOR /F "delims=" %%A in ('XCOPY /W "%~F0" "%~F0" 2^>nul') DO (
        SET "key=%%A"
        SET "key=!key:~-1!"
        IF /I "!key!" == "A" (
            <NUL SET /P ".=A"
        ) else IF /I "!key!" == "B" (
            <NUL SET /P ".=B"
        ) else IF /I "!key!" == "C" (
            <NUL SET /P ".=C"
        ) else IF /I "!key!" == "E" (
            <NUL SET /P ".=E"
        )
    )
)
GOTO :EOF
```

Reading this is simple in the ```GAME``` process. Just use ```SET /P``` to read from ```stdin```.

```Batch
 FOR /L %%$ in () DO (
    SET /P "input="
    IF defined input (
        IF "!input!" == "A" (
            ECHO Pressed A
        )
        SET "input="
    )
)
```

The disadvantage of this is that ```CHOICE``` or ```XCOPY /W``` can only read one key at a time, and can't read special keys like arrow keys or mouse input. For those situations, an option is to use ```POWERSHELL```, or any of the languages with Windows API access (e.g. C# via ```csc```). For example, if you need more than one key (written in macro format):

```Powershell
SET $input=POWERSHELL ^
Add-Type -AssemblyName PresentationCore; ^
While ($true) { ^
    if ([System.IO.File]::Exists('%~dpn0.quit')) { ^
        Exit ^
    } ^
    $keys = ''; ^
    if ([System.Windows.Input.Keyboard]::IsKeyDown([System.Windows.Input.Key]::W)){ ^
        $keys += 'W' ^
    } ^
    if ([System.Windows.Input.Keyboard]::IsKeyDown([System.Windows.Input.Key]::A)){ ^
        $keys += 'A' ^
    } ^
    if ([System.Windows.Input.Keyboard]::IsKeyDown([System.Windows.Input.Key]::D)){ ^
        $keys += 'D' ^
    } ^
    if ($keys -ne '') { ^
        Write-Host $keys ^
    } ^
    Start-Sleep -Milliseconds 50 ^
}
%$input% > "%TEMP%\%~n0_sig.txt" | "%~F0" GAME < "%TEMP%\%~n0_sig.txt"
```

The caret syntax is a line continuation character, so it tells ```CMD``` that this is not the end of the line, and to read the next line as a continuation. So, with this method, you have to write the Powershell command as if it's just one line. But again, you don't have to do this, you can use a separate file. Just an aside, using the caret is very useful if you have for example a long ```SET /A```, you can easily separate it into readable chunks.

```Batch
SET /A "a=1",^
       "b=3",^
       "c=5"

```

While this means your program won't be pure Batch, and some environments block Powershell, this is a clean way to do multi character / special character inputs and mouse input. I go into this more detail in [Chimeras](#chimeras). Using this logic, we can get combinations of inputs and parse it using string substitution for example.

```Batch
IF defined input (
    IF not "!input:A=!" == "!input!" (
        ECHO Contains A
    )
    SET "input="
)
```

## Quitting

Since there are multiple processes at once, we need all to close or they will keep running in the background (so it'll prevent ```EXIT /B``` from actually exiting the script). So we need a method to communicate with all the processes that the game ended. So we can create an empty "quit" file in ```GAME``` for example.

```Batch
COPY NUL "%~dpn0.quit" >NUL
```

And for all the processes if we detect it, then exit.

```Batch
IF exist "%~dpn0.quit" (
    EXIT
)
```

Make sure to delete this file at the start of your Batch file or the next time you run it the threads will end immediately. After it exits, we logically return back to the ```MAIN``` thread. Now there is an interesting hitch when you use a blocking function as your input method such as ```CHOICE``` or ```XCOPY /W```. Since those are blocking, that means even if we do create that file, you will be blocked at the command since the ```IF``` statement is gated by it. So you need the user to input one more input to exit (this doesn't apply to using a ```POWERSHELL``` loop I showed since it's non blocking).

An interesting, pure Batch way around this is to use query state sequences. First, switch to using ```XCOPY /W```. How this fixes the problem with ```CHOICE```, is that we can read the escape character. (Note: this is only supported on Windows 10 and above since VT100 escape sequences are supported there). ```CHOICE``` cannot read the escape character, but ```XCOPY``` can since it can read an arbitrary byte of input. So we can use the query state sequences to automatically output to ```stdin``` without needing user input. It outputs in the form ```ESC[<r>;<c>R``` so we can just read it in ```XCOPY```, then exit if we get it. There are also other solutions like using ```SendKeys``` by embedding VBScript if you really wanted to, but that's pretty ugly and this solution is quite clean in my opinion. Below is an example program that does the same title changing as before, but you only need to press A once to exit back to ```MAIN```.

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
FOR /F %%A in ('ECHO PROMPT $E^| CMD') DO SET "\e=%%A"
IF not "%~1" == "" (
    GOTO :%~1
)
IF exist "%~dpn0.quit" (
    DEL /F /Q "%~dpn0.quit"
)
COPY NUL "%TEMP%\%~n0_signal.txt" >NUL

:MAIN
ECHO Press A to exit

"%~F0" CONTROL >"%temp%\%~n0_signal.txt" | "%~F0" GAME <"%temp%\%~n0_signal.txt"

ECHO No need to input extra key
PAUSE

EXIT /B

:GAME
FOR /L %%# in () DO (
    SET /P "input="
    IF "!input!" == "A" (
       <NUL SET /P "=%\e%[6n"
        EXIT 
    )
    SET "input="
    
    SET /A "number=(number + 1) %% 3"
    TITLE Number !number!
)

:CONTROL
FOR /L %%C in () do (
    IF EXIST "%~dpn0.quit" (
        EXIT
    )
    FOR /F "delims=" %%A in ('XCOPY /W "%~F0" "%~F0" 2^>nul') DO (
        SET "key=%%A"
        SET "key=!key:~-1!"
        IF /I "!key!" == "A" (
            <NUL SET /P ".=A"
        ) else IF "!key!" == "%\e%" (
            EXIT
        )
    )
)
GOTO :EOF
```

Tangentially, Grub4k wrote a quirky method to get the console size with this sequence, based on my suggestion to use the method found [here](https://www.dostips.com/forum/viewtopic.php?t=9454) by jeb.

```Batch
:conSize
set "width="
set "height="
for /l %%a in (2 1 13) do if not defined width (
    <nul set /p =%\e%[9999;9999H%\e%[6n%\e%[H
    for /l %%# in (1 1 %%a) do <con >nul pause
    for /f "skip=1 eol=" %%C in ('"replace /w ? . <con"') do (
        if "%%C"=="R" (
            set /a "height=!height:;=,width=!"
        ) else set "height=!height!%%C"
    )
)
if not defined width set "height="
exit /b 0
```

How it works is that ```ESC[9999;9999H``` moves the cursor as far as it can go, which is the bottom right corner. ```ESC[6n``` then asks where the cursor is so for a 120x30 console:

```
ESC[30;120R
```

It uses ```REPLACE /W``` to get input, for example:

```
Press any key to continue . . .
3
```

```REPLACE``` gives us the first character and clears the rest of the buffer. That's why we loop and ask 1 character each time. To skip the ones we already have, we use ```PAUSE```. Normally, a ```PAUSE``` empties the keyboard buffer first and then waits for a new key, but if you redirect its input, it takes exactly one character and leaves the rest.

An improvement over this method is instead using ```XCOPY /P``` (explained in [VT input](#vt-input-method)) since it returns all keys pressed. We have to ```TASKKILL``` since ```XCOPY /P``` doesn't end until it reads Y or N, which the sequence output doesn't have:

```Batch
:CONSIZE
SET "reply="
ECHO %\e%[9999;9999H%\e%[6n%\e%[H
FOR /F "tokens=3" %%C in ('START /B XCOPY /P /L %COMSPEC% . ^& TASKKILL /F /IM xcopy.exe ^>NUL') DO (
    SET "reply=!reply!%%C"
)
FOR /F "tokens=2,3 delims=[;R" %%A in ("%reply%") DO (
    SET "height=%%A"
    SET "width=%%B"
)
GOTO :EOF
```
Though it's less reliable since we use ```START /B``` it's possible for ```TASKKILL``` to kill ```XCOPY``` before it has the chance to read the buffer.

## Variations

### Arbitrary Threads

You can extend this technique to have an arbitrary number of threads. For example, I can ```START /B``` a ```RENDERER``` thread. 

```Batch
(START /B "" "%~F0" RENDERER) < "%TEMP%\%~n0_sig_render.txt"
"%~F0" CONTROL > "%TEMP%\%~n0_sig.txt" | "%~F0" GAME < "%TEMP%\%~n0_sig.txt" > "%TEMP%\%~n0_sig_render.txt"
```

The ```RENDERER``` thread reads ```stdin``` from a ```RENDERER``` file that ```GAME``` outputs to ```stdout```. In this way, we can separate the rendering logic (for example, sprite animations) into it's own separate thread, and only have ```GAME``` logic inside the ```GAME``` thread. See my Plants Vs Zombies implementation [here](https://github.com/thelowsunoverthemoon/Arcade.bat/blob/master/Scripts/PlantsVsZombies.bat).

<img src="img/plants.gif" >

Another example of using an auxiliary thread is if your game takes too many characters and you line goes over 8191 characters. This is very bad as it can just crash your process, so if you want to output some environment details for example, you can use a separate thread that outputs those. For example,

```Batch
START /B "" %0 RENDER_PROPS
"%~F0" CONTROL > "%TEMP%\%~n0_sig.txt" | "%~F0" MENU < "%TEMP%\%~n0_sig.txt"
```

You can see this in my platformer Momodora Lunar Glow [here](https://github.com/thelowsunoverthemoon/MomodoraLunarGlow/tree/main).

<img src="img/momo.gif">

The bottom section of sprites (the cat and bottom border) are outputted using ```RENDER_PROPS```, or else it would go over the 8191 limit. These design choices are based on what sort of game you are writing and what performance you have seen. For example, with separate threads, you can cleanly separate logic, and  also potentially have less environment variables for each thread which can improve performance since since ```SET``` degrades over time with a  larger environment. On the other hand, starting more threads means more overhead overall and this also cause all the threads to slow down. So it's a balance based on what your game needs.

### Same Thread

Another variation is to use the same process in ```GAME```. Currently, ```GAME``` runs in a different ```CMD``` process. The pipe blocks until the threads are done, so we do return to ```MAIN```, but we don't have the same environment. The environment of ```GAME``` (eg player health) is lost, unless you write it to a file, ```%ERRORLEVEL%```, or something similar.

To understand the new trick, it helps to understand how ```CMD``` actually run a pipe. Each side is run in a new ```CMD``` process. If the side is a program, ```CMD``` just starts it. If the side is a block in parentheses, ```CMD``` starts whatever program the ```%COMSPEC%``` variable points to, normally ```C:\Windows\system32\cmd.exe```, like this:

```
%COMSPEC% /S /D /c" ( your block )"
```

However, if ```%COMSPEC%``` points to your own Batch file, ```CMD``` doesn't start a new process at all. It runs your Batch file inside the current process, with ```/S /D /c" ( your block )"``` as the arguments, kind of like a ```GOTO``` to the top of the file, except the arguments are now ```/S /D /c" ( your block )"```. Tangentially, please do not overwrite environment variables without good cause, as they can cause a variety of things to go wrong. For example, a common mistake is to overwrite ```%TIME%```. It's a bad practice. Anyways, we put this as the very first line:

```Batch
IF /I "%~1" == "/S" GOTO :HOOK
```

Now ```:HOOK``` runs in our process, with our variables, while the pipe is still connected. Here is the example from the top using this. ```CONTROL``` still runs in its own process (it has to, since ```XCOPY``` blocks), but ```GAME``` now runs inside the main script, so when the game ends, ```number``` keeps the value it got in ```GAME```.

```Batch
@ECHO OFF
IF /I "%~1" == "/S" (
    GOTO :HOOK
)
SETLOCAL ENABLEDELAYEDEXPANSION
IF NOT defined save.comspec (
    SET "save.comspec=%COMSPEC%"
) else (
    SET "COMSPEC=%save.comspec%"
)
FOR /F %%A in ('ECHO PROMPT $E^| CMD') DO SET "\e=%%A"
IF not "%~1" == "" (
    GOTO :%~1
)
COPY NUL "%TEMP%\%~n0_signal.txt" >NUL

:MAIN
SET /A "state=12", "number=0"
ECHO State Before: %state%, %number%
ECHO Press A, B, or C. Press E to exit.

CALL :RUN

ECHO State After: %state%, %number%
PAUSE
EXIT /B

:RUN
SET "COMSPEC=%~F0"
CMD /D /C ""%~F0" CONTROL" >"%TEMP%\%~n0_signal.txt" | (BREAK)

:HOOK
SET "COMSPEC=%save.comspec%"
CALL :GAME <"%TEMP%\%~n0_signal.txt"
EXIT /B

:GAME
FOR %%a in (0 1 2 3 4 5 6 7 8 9) DO FOR %%b in (0 1 2 3 4 5 6 7 8 9) DO FOR %%c in (0 1 2 3 4 5 6 7 8 9) DO FOR %%d in (0 1 2 3 4 5 6 7 8 9) DO FOR %%e in (0 1 2 3 4 5 6 7 8 9) DO FOR %%f in (0 1 2 3 4 5 6 7 8 9) DO (
    SET /P "input="
    IF defined input (
        ECHO You pressed !input!
        IF "!input!" == "E" (
            GOTO :GAME_END
        )
        SET "input="
    )
    SET /A "number=(number + 1) %% 3"
    TITLE Number !number!
)
GOTO :GAME

:GAME_END
<NUL SET /P "=%\e%[6n"
EXIT /B

:CONTROL
FOR /L %%C in () DO (
    SET "key="
    FOR /F "delims=" %%A in ('XCOPY /W "%~F0" "%~F0" 2^>NUL') DO (
        IF not defined key (
            SET "key=%%A"
        )
    )
    SET "key=!key:~-1!"
    IF "!key!" == "%\e%" (
        EXIT
    )
    FOR %%K in (A B C E) DO (
        IF /I "!key!" == "%%K" (
            <NUL SET /P ".=%%K"
        )
    )
)
GOTO :EOF

```

This is a pretty different method. ```(BREAK)``` is a block that does nothing, but it's the crucial part (you can also use any command you want, except ```REM``` since it'll treat the remaining ")" as a comment). A pipe runs each block through ```%COMSPEC%```, and since ```%COMSPEC%``` is our file, that block becomes "run ```:HOOK``` in this process". The first thing ```:HOOK``` does is set ```%COMSPEC%``` back since if we forget, every pipe, block and ```FOR /F``` after that will also jump into our file. The left side has to be a program, which is why it's ```CMD /D /C ...``` instead of just ```"%~F0" CONTROL```. If the left side were a block, it would also get hooked, and it would run first. And since we can't ```EXIT``` out since it's the same process now (and we can't ```GOTO``` out of a ```FOR /L``` infinite loop), I use nested ```FOR``` loops to simulate a ```while```, see this article on while loops [here](https://www.dostips.com/forum/viewtopic.php?t=3487). The rest is very similar to the classic two process version. Another pro of this version is that it spawns 1 less process since we don't need a separate process for ```GAME``` anymore.

## Arrow Keys and Mouse

### Chimeras

This is really easy to do with Powershell or languages with Windows API access (you might not even need Windows API access, some languages get similar inputs with provided functions like Powershell / JScript.NET / C# can just use ```System.Windows.Forms.Cursor``` functions for mouse), in the same way shown in [Input Functions](#input-functions), because they have access to the Windows API. As a quick example, here's a setup in Powershell that gives you mouse input.

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
IF not "%~1" == "" (
    GOTO :%~1
)

POWERSHELL ^
$api = Add-Type -PassThru -Name Api -MemberDefinition ' ^
    [DllImport(\"kernel32\")] public static extern IntPtr GetStdHandle(int n); ^
    [DllImport(\"kernel32\")] public static extern void SetConsoleMode(IntPtr h, int mode); ^
    [DllImport(\"kernel32\")] public static extern void ReadConsoleInput(IntPtr h, int[] e, int n, int[] got); ^
'; ^
$in = $api::GetStdHandle(-10); ^
$api::SetConsoleMode($in, 0x90); ^
$e = New-Object int[] 5; ^
While ($true) { ^
    $api::ReadConsoleInput($in, $e, 1, @(0)); ^
    if ($e[0] -eq 2) { ^
        Write-Host (($e[1] -band 0xFFFF) + 1) (($e[1] -shr 16) + 1) $e[2] ^
    } ^
} >"%TEMP%\%~n0.txt" | "%~F0" GAME <"%TEMP%\%~n0.txt"

:GAME
FOR /L %%R in () DO (
    SET "line="
    SET /P "line="
    IF defined line (
        ECHO !line!
    )
)
```

Unfortunately .NET doesn't have console mouse position so we have to use ```DllImport``` for Windows API calls. ```SetConsoleMode``` is also needed to turn off QuickEdit since otherwise if you clicked something it would freeze the script. For more information on Chimeras see [this](https://www.dostips.com/forum/viewtopic.php?style=29&t=5543&start=60) Dostips thread.

### DISPDIAG method

However, there are uglier ways to get these inputs "natively", as in without using different languages like Powershell or C#, and not just using ```CERTUTIL``` to decode an ```exe``` or ```DLL```. Thus it uses ```exe```s already installed on Windows (from a certain version). The reason it's so ugly is because all the methods of input like ```SET /P``` get characters, but arrow keys are not characters.

One way to look at this is to use the ```DISPDIAG``` [command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dispdiag). The problem with this method is that we utilize the ```TITLE``` so you can't have your own title, it can potentially create very large files in games (albeit in ```%TEMP%```), works only on a narrow subset of Windows (```DISPDIAG``` is being replaced soon in Windows 11 as in the ```-testacpi``` parameter is being removed, and it uses escape sequences so it's Windows 10+), and there are some rules to follow to maximize the read speed. It's also much, much less clean than the classic multithreading version from [Basic Multithreading](#basic-multithreading). However, it's truly pure Batch and can handle any characters (eg capital, poison characters). Here's an example with a simple "game":

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
IF not "%~1" == "" (
    GOTO :%~1
)

START /B "" CONHOST CMD /D /C CALL "%~F0" MAIN >"%TEMP%\%~n0.txt"
EXIT /B

:MAIN
MODE 80, 25
CHCP 65001 >NUL
FOR /F %%E in ('ECHO PROMPT $E^| CMD') DO (
    SET "\e=%%E"
)

SET "row="
FOR /L %%X in (1, 1, 78) DO (
    SET "row=!row!•"
)
SET "bg=%\e%[36m"
FOR /L %%Y in (1, 1, 23) DO (
    SET "bg=!bg!%\e%[%%Y;2H!row!"
)


SET /A "px=41", "py=12", "seq=1"
ECHO %\e%[?25l%\e%[24;2HPress arrow keys to move, escape to quit%\e%]0;1:

START /B "" DISPDIAG -testacpi
CALL :GAME <"%TEMP%\%~n0.txt"

EXIT /B

:GAME
SET /A "next=seq + 1"
ECHO %\e%\!bg!%\e%[!py!;!px!H%\e%[38;2;215;163;255m☻%\e%]0;%next%:

:WAIT
SET "stop="
FOR /L %%R in (1, 1, 100) DO (
    IF not defined stop (
        SET "line="
        SET /P "line="
        IF not defined line (
            IF defined have (
                SET "stop=found"
            ) else (
                SET "stop=empty"
            )
        ) else (
            SET "buf=!buf!!line!"
            IF "!buf:]0;%seq%:=!" == "!buf!" (
                SET "buf=!buf:~-300!"
            ) else (
                SET "have=1"
                SET "got=!buf:*]0;%seq%:=!"
                IF not "!got:%\e%=!" == "!got!" (
                    SET "stop=found"
                )
            )
        )
    )
)
IF not "!stop!" == "found" (
    GOTO :WAIT
)
SET "buf="
SET "have="

SET "got=!got:*KEY: =!"
FOR /L %%K in (1,1,8) DO (
    IF "!got:~1,8!" == "Code: 0x" (
        SET "code=!got:~9,2!"
        SET "got=!got:~31!"
        CALL :KEY
    )
)
IF defined quit (
    EXIT /B
)
SET "seq=%next%"
GOTO :GAME

:KEY
IF "!code!" == "1b" (
    SET "quit=1"
) else IF "!code!" == "26" (
    IF !py! GTR 1 (
        SET /A "py-=1"
    )
) else IF "!code!" == "28" (
    IF !py! LSS 23 (
        SET /A "py+=1"
    )
) else IF "!code!" == "25" (
    IF !px! GTR 2 (
        SET /A "px-=1"
    )
) else IF "!code!" == "27" (
    IF !px! LSS 79 (
        SET /A "px+=1"
    )
)
GOTO :EOF

```

How it works is that ```DISPDIAG -testacpi``` reads every key press (including arrow keys) in a loop and prints it:

```
KEY: w	Code: 0x57	Scan Code: 0x11
KEY: ?	Code: 0x26	Scan Code: 0x48
```

At first it seems easy to just pipe it or redirect it to some process but for some reason, it uses ```WriteConsoleW``` which writes directly to the console buffer. You can't redirect or pipe it anywhere. ```CONHOST``` is the program behind every console window. If you start it yourself with its output redirected, it opens a normal console window and prints normally, but also redirects its output:

```Batch
START /B "" CONHOST CMD /D /C CALL "%~F0" MAIN >"%TEMP%\%~n0.txt"
```

So for example the file gets:

```
KEY: ?  Code: 0x26      Scan Code: 0x48
KEY: ?  Code: 0x27      Scan Code: 0x4d
KEY: w  Code: 0x57      Scan Code: 0x11
```

The file is a copy of the screen, so ```DISPDIAG```'s lines are on the screen too, so we need some way to "hide" it while allowing the game to still render. That's where the title setting sequence comes in: ```ESC]0;``` starts setting the window title, and the title is only set when ```ESC\``` comes. Until then, everything written goes into the title instead so when we close the title with ```ESC\```, ```CONHOST``` writes it to the file too:

```
ESC]0;5:KEY: ?Code: 0x26Scan Code: 0x48KEY: wCode: 0x57Scan Code: 0x11BEL
```

So rendering it is as simple as:

```Batch
ECHO %\e%\!out!%\e%]0;%next%:
```

The reason we have ```%next%``` is because ```CONHOST``` only writes a title when it changes. So if we didn't send anything or we had the same input, it wouldn't register. For the reading loop, we can just redirect the file to our ```CALL :GAME```. Since we have to parse through the file (it contains the whole game screen) until we find those keys, we use a bounded ```FOR /L``` which is much faster than an equivalent ```GOTO``` loop. The ```%stop%``` either has ```found```, means we have the whole title, or ```empty```, which means there's nothing new in the file yet (in which case we keep looping). Seeing ```]0;5:``` isn't enough because ```SET /P``` reads at most 1023 characters at a time so a read can stop in the middle of a title, which is why we have that other logic to get all the keys until the end of the title.

Everything the game draws goes through the file, so a big game reads a lot more each frame. That's why in a game, make sure not to draw in column 1. For example, here's a file with full rows:

```
ESC[H....(80 dots)....CRLF....(80 dots)....CRLF....(80 dots)....CRLF
```
Since we started with its output redirected, ```CONHOST``` runs as a "pseudo console", the mode Windows Terminal uses, so it describes the screen as VT text. So you can notice how when the next thing it writes starts at column 1 of the next row, it uses CRLF. Problem is, `SET /P` stops at CRLF. So instead of reading all 1023 characters it'll stop at each CRLF. The solution is to start it at column 2, to force `CONHOST`` to emit positioning sequences without CRLF. Eg:

```
ESC[1;2H....(78 dots)....ESC[2;2H....(78 dots)....ESC[3;2H....(78 dots)....
```

Now there are no line breaks, and ```SET /P``` takes the whole frame in 1023 character pieces, which vastly reduces the number of loops we need to do.

<img src="img/arrow.gif" >


### VT input method


With Windows 10, it introduces a console flag that allows cursor / control keys to emit certain escape sequences. From the [documentation](https://learn.microsoft.com/en-us/windows/console/console-virtual-terminal-sequences):

| Key | Characters |
| ------------- | ------------- |
| Up | ```ESC [ A``` |
| Down | ```ESC [ B``` |
| Right | ```ESC [ C``` |
| Left | ```ESC [ D``` |

After enabling VT input, we also need a certain sequence to enable mouse inputs, we just need the following sequence.

```Batch
ECHO %\e%[?1003h%\e%[?1006h
```

```?1003h``` reports clicks and every movement , and ```?1006h``` picks the format:

```
ESC[<button;x;yM
```

```x``` and ```y``` are the column and row, starting at 1. This is moving to column 19, row 4, then pressing and releasing the left button there:

```
ESC[<35;19;4m
ESC[<0;19;4M
ESC[<0;19;4m
```

| Button | Meaning |
| ------------- | ------------- |
| ```0``` | left |
| ```1``` | middle |
| ```2``` | right |
| ```32```, ```33```, ```34``` | moving with left, middle or right held down |
| ```35``` | moving with nothing held down |
| ```64``` | wheel up |
| ```65``` | wheel down |


So, we need to enable the ```ENABLE_VIRTUAL_TERMINAL_INPUT``` flag somehow with ```GetConsoleMode```. However, unlike enabling VT output which can be done with ```REG``` commands, enabling input is much less transparent. A solution to this is to use an already installed ```WSL```, since that enables VT input. The cons of this method is that not everyone has ```WSL``` it installed, it's quite resource heavy to open up ```WSL``` just for this, and it uses a bit of Bash so technically it's not really "native". However, the Bash is just for timing, you can replace it with an long ```PING``` if you really wanted to (but can be less reliable). For example:

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
IF not "%~1" == "" (
    GOTO :%~1
)

DEL "%TEMP%\%~n0_ready" "%TEMP%\%~n0_go" "%TEMP%\%~n0_done" 2>NUL
START /B "" CMD /D /C ""%~F0" HOLD"

:WAIT_READY
IF exist "%TEMP%\%~n0_done" (
    ECHO WSL did not start.
    PAUSE
    EXIT /B
)
IF not exist "%TEMP%\%~n0_ready" (
    GOTO :WAIT_READY
)
START /B "" CMD /D /C ""%~F0" MAIN"
EXIT

:HOLD
CD /D "%TEMP%"
WSL -e sh -c "touch '%~n0_ready'; while [ ! -e '%~n0_go' ]; do sleep 0.05; done"
COPY NUL "%TEMP%\%~n0_done" >NUL
EXIT /B

:MAIN
COPY NUL "%TEMP%\%~n0_go" >NUL

:WAIT_DONE
IF not exist "%TEMP%\%~n0_done" (
    GOTO :WAIT_DONE
)
DEL "%TEMP%\%~n0_ready" "%TEMP%\%~n0_go" "%TEMP%\%~n0_done"

ECHO Press any key. N quits.
"%~F0" CONTROL >"%TEMP%\%~n0_signal.txt" | "%~F0" GAME <"%TEMP%\%~n0_signal.txt"
ECHO Game End
PAUSE

EXIT /B

:GAME
FOR /L %%# in () DO (
    SET "key="
    SET /P "key="
    IF defined key (
        SET "key=!key:*(Y/N)? =!"
    )
    IF defined key (
        IF "!key:~1!" == "" (
            CALL :KEY
        )
    )
)

:KEY
IF "!last!" == "[" (
    SET "last="
    IF "!key!" == "A" (
        ECHO UP arrow
        GOTO :EOF
    ) else IF "!key!" == "B" (
        ECHO DOWN arrow
        GOTO :EOF
    ) else IF "!key!" == "C" (
        ECHO RIGHT arrow
        GOTO :EOF
    ) else IF "!key!" == "D" (
        ECHO LEFT arrow
        GOTO :EOF
    )
)
IF "!key!" == "[" (
    SET "last=["
    GOTO :EOF
)
ECHO !key!
IF /I "!key!" == "N" (
    EXIT
)
GOTO :EOF

:CONTROL
FOR /L %%C in () DO (
    DEL "%TEMP%\%~n0_copy\%~nx0" 2>NUL
    XCOPY /P "%~F0" "%TEMP%\%~n0_copy\" 2>NUL
    IF not exist "%TEMP%\%~n0_copy\%~nx0" (
        EXIT
    )
)
```

To explain the code, it relies on the fact that ```CMD``` saves the console mode and restores it after running a command it blocks for. For example, before starting the two sides of a pipe. ```START /B``` isn't waited for, so the mode is left alone for that. This means that a ```CMD``` that started while VT input was on will switch it back on before every program it runs. So all we need is to start one ```CMD``` while WSL is running, and run the game from that one. WSL can then exit and switch VT input off, and our ```CMD``` switches it back on before every program it runs from then on.

The tricky part is the timing. ```MAIN``` has to start while WSL is running, and the game can't start until WSL has exited, since WSL reads the keyboard while it runs. So we can create temporary files as an easy solution:

1. The launcher starts ```HOLD``` with ```START /B```, and waits for ```_ready```.
2. ```HOLD``` runs WSL and waits for it. On the Linux side, ```touch``` makes ```_ready```, then it waits until ```_go``` exists. All this time, VT input is on.
3. The launcher sees ```_ready``` and starts ```MAIN```. So ```MAIN``` starts with VT input on.
4. ```MAIN``` makes ```_go```, so the Linux side ends and WSL exits. ```MAIN``` waits for ```_done```.
5. ```HOLD``` makes ```_done``` only after ```WSL``` returns, so by then ```wsl.exe``` is gone, and so is the moment it switches VT input off.
6. ```MAIN``` starts the pipe. Before starting both sides, it puts its mode back, so VT input is on again, and ```CONTROL``` keeps it on before every ```XCOPY```.

For reading keys, I use ```XCOPY /P``` since arrow keys arrive as three keys at once. ```CHOICE``` empties the input when it starts and keeps only the first key, and ```XCOPY /W``` does one read and keeps only the first character. ```XCOPY /P``` has the advantage that it reads them one at a time and keeps anything typed ahead. The other advantage is that there's no continuous looping of ```XCOPY``` since it blocks until Y or N is hit. For example, if I put in a UP arrow, it comes out like this:

```
C:\Users\me\arrow.bat (Y/N)? ESC
C:\Users\me\arrow.bat (Y/N)? [
C:\Users\me\arrow.bat (Y/N)? A
```

Unfortunately since Y is fixed, that means Y copies the file, so ```CONTROL``` deletes the copy and starts a new ```XCOPY``` when that happens (since the command will end).

<img width="767" height="470" alt="image" src="https://github.com/user-attachments/assets/656696db-1a07-4175-b3a3-76a92336855a" />

Extending this to mouse inputs is pretty easy since we can just enable the mouse sequence and it'll start emitting (see the ```WINGET``` script below). As an alternative to ```WSL```, we can use ```WINGET```. Unfortunately it only works on ```WINGET``` 1.9+ as it was introduced when Sixels were introduced to Windows Terminal, but that means this method will have a long shelf life. Furthermore, there's no need for weird Bash stuff, and it's much less resource heavy. For example, the following script uses the ```WINGET``` method (but for mouse input instead, but it can easily be extended for cursor keys).

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
SET "cfg=%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\LocalState\settings.json"
IF not "%~1" == "" (
    GOTO :%~1
)

REN "%cfg%" settings.json.bak 2>NUL
>"%cfg%" ECHO {"visual":{"enableSixels":true}}

START /B "" COMP >NUL 2>NUL
START /B "" WINGET --info
PING -n 3 127.0.0.1 >NUL
START /B "" CMD /C CALL "%~F0" MAIN

EXIT

:MAIN
FOR /F %%E in ('ECHO PROMPT $E^| CMD') DO (
    SET "\e=%%E"
)
TASKKILL /F /IM comp.exe /IM winget.exe >NUL
DEL "%cfg%"
REN "%cfg%.bak" settings.json 2>NUL

CLS
ECHO %\e%[?1003h%\e%[?1006h
XCOPY /P /L "%~F0" "%TEMP%\" >"%TEMP%\%~n0.txt" | "%~F0" GAME <"%TEMP%\%~n0.txt"
EXIT

:GAME
FOR /L %%R in () DO (
    SET "key="
    SET /P "key="
    SET "key=!key:~-1!"
    IF "!key!" == "<" (
        SET "report="
    ) else IF /I "!key!" == "M" (
        FOR /F "tokens=1-3 delims=;" %%A in ("!report!") DO (
            ECHO %%B %%C %%A
        )
    ) else IF /I "!key!" == "N" (
        EXIT
    ) else IF not "!key!" == " " (
        SET "report=!report!!key!"
    )
)

```

First we have to we turn on ```enableSixels``` in its settings. What this does is make ```WINGET``` check to see if the console can draw Sixels (because since version 1.9, ```WINGET``` can show app icons in the console).

<img width="1241" height="376" alt="image" src="https://github.com/user-attachments/assets/bb45e0bd-32d6-461c-a742-0f660d5d1424" />

How it does that is by sending ```ESC[0c``` and reading the reply (that sequence basically asks the terminal what it can do). It also turns on VT input while waiting for the reply. Also we have to make sure to save the user's existing configuration.

```Batch
REN "%cfg%" settings.json.bak 2>NUL
>"%cfg%" ECHO {"visual":{"enableSixels":true}}
```

Problem is, the reply comes right away, so we don't have time to start a new ```CMD```. The solution is to "steal" the reply, so ```winget``` keeps waiting for it:

```Batch
START /B "" COMP >NUL
START /B "" WINGET --info
PING -n 3 127.0.0.1 >NUL
```

```COMP``` asks for a file name, so it just sits there waiting on the keyboard. The console "types" its reply like a key press, and since ```COMP``` was waiting first, it goes to ```COMP```. Now ```WINGET``` is stuck with VT input on. The ```PING``` gives it 2 seconds to load before starting ```CMD```. If I wasn't lazy I would do something similar to the ```WSL``` solution above instead of just arbitrary timing. Again, like the ```WSL``` solution, we're relying on the fact that ```CMD``` remembers the input mode it started with, and puts it back before every program it waits for. Our ```CMD``` started before all of this, so it would just turn VT input off again. That's why we start a new one now, which remembers it as on:

```Batch
START /B "" CMD /C CALL "%~F0" MAIN
EXIT
```

Now we don't need ```WINGET``` anymore. We end ```COMP``` and ```WINGET```. Then we restore the user configuration:

```Batch
TASKKILL /F /IM comp.exe /IM winget.exe >NUL
DEL "%cfg%"
REN "%cfg%.bak" settings.json 2>NUL
```

After that it's the normal two process setup, just slightly abbreviated with having ```XCOPY``` directly in the pipe, but it's the same idea. Something to add is that the ```WINGET``` path looks a bit iffy but ```Microsoft.DesktopAppInstaller_8wekyb3d8bbwe``` is the same on every PC. The part after the ```_``` is made from Microsoft's publisher name. ```/I``` is needed because a press ends with ```M```, but a release and movement end with ```m```. It's the case insensitive option for ```IF```, which is slightly obscure. The only problem is that beginning looks a bit weird since you can see the escape sequence, and if the user presses enter and some keys, then it'll mess up the timing since it can end ```WINGET``` before our ```CMD``` starts so it doesn't get the VT input flag. Though you can definitely write some text to tell the user not to touch anything.

### Click Only

If you're trying to go for a more backwards compatible script, then unfortunately the [Chimeras](#chimeras) section is your best bet. However, depending on the situation, you can take advantage of the QuickEdit feature in Conhost.

<img width="494" height="248" alt="image" src="https://github.com/user-attachments/assets/93779648-7508-450b-84fa-8e862089cf9c" />

If you're looking for click only, an extremely janky solution is to take advantage of the fact that the console puts "Select" in front of the title when you click (when QuickEdit is enabled, so to be complete you would need extra code to enable it via the ```REG``` family of commands). So if the title is "Test", a click turns it into "Select Test". We can ```START /B``` a second process to use ```TASKLIST``` (to search for a window title to see if there was a click). Since the click stays and freezes the script, it serves another purpose which is to end the selection. For some reason, changing the console size does this, so we can briefly shrink it and restore the size with two ```MODE``` commands. The user does see the brief twitch, and there is latency between clicking.

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
IF not "%~1" == "" (
    GOTO :%~1
)

MODE 80, 25
SET "mark=ClickTest"
TITLE %mark%

DEL "%TEMP%\%~n0_click" 2>NUL
START /B "" CMD /D /C ""%~F0" WATCH %mark%"

SET /A "frame=0", "clicks=0"
FOR /L %%? in () DO (
    SET /A "frame+=1"
    IF exist "%TEMP%\%~n0_click" (
        DEL "%TEMP%\%~n0_click"
        SET /A "clicks+=1"
        
    )
    ECHO Clicks !clicks!, Frame !frame!
)

:WATCH
FOR /L %%# in () DO (
    TASKLIST /FO CSV /NH /FI "WINDOWTITLE eq Select %2*" | FIND ".exe" >NUL
    IF not "!ERRORLEVEL!" == "1" (
        COPY NUL "%TEMP%\%~n0_click" >NUL
        MODE CON LINES=26 >NUL
        MODE CON LINES=25 >NUL
    )
)
```

Theoretically, you could also get the position if the user does a left click + right click + right click (left click selects the character on the console, and the double right click copies and pastes). This could work for like a slower paced game like one of those point and click mystery games. Eg for a mystery game it could work if only certain objects need to be selected. Extremely theoretically, to get the numerical coordinates, you could make every cell a different character and hide it with escape sequences (eg make background and foreground the same), but at that point you're using VT100 escape sequences so might as well use the methods above.

## Credits

Credits to dbenham for the original two process technique in his Snake game [here](https://archive.is/Y6hgZ). For more information about multithreading in Batch Script, see this [multithreading framework](https://www.dostips.com/forum/viewtopic.php?f=3&t=6601&p=63390#p63390) by Aacini, or my own implementations of parallel computation operations [here](https://github.com/thelowsunoverthemoon/loom).






