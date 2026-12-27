# Emulating Iterators in Batch Script

## What are Iterators?

In C#, iterators are objects that traverse a block of code. Everytime you call the iterator method, it runs the function until it hits ```yield```. For example, stealing from the Microsoft documentation

```C#
public IEnumerable<int> GetSingleDigitNumbersLoop()
{
    int index = 0;
    while (index < 10)
        yield return index++;
}
```

would return ```0, 1, 2, 3, ...``` everytime you call the function. An important component of iterators is that it **can** use lazy evaluation. That pretty much means that execution is paused until the next time ```yield``` is called. Thus, in Batch, that means you have to "pause" the inside of a ```FOR``` loop. The fastest, but hardest way to do is is to parse Batch to convert all loops to non looping commands. However, this would be a pain due to some of the archaic rules of Batch. An alternative is start a new process and use some sort of waiting mechanism. We will also ned to communicate to the main batch file : one way to communicate is through redirection, and catching the signal through ```SET /P```.

## The Ugly Way: Files and Code Generation 
That means we will have to precompile all the iterator functions to seperate batch files with a wait function. Something like this

```Batch
@ECHO OFF
(
    WAIT
    FUNCTION (replace YIELD with WAIT)
)<"wait%1.txt"
EXIT
```

Thus, we have

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION

CALL :ITER_INIT 3

ECHO Press a key to begin
PAUSE>NUL

(
    CALL :MAKE_ITER OTHER test2
    CALL :MAKE_ITER RANDOM test3
    CALL :MAKE_ITER RANGE test 200 300
    CALL :ITER test #a
    CALL :ITER test2 #b
    CALL :ITER test #c
    CALL :ITER test2 #d
    CALL :ITER test #e
    CALL :ITER test3 #f
    CALL :ITER test #g
    CALL :ITER test3 #h
    CALL :ITER test #i
    CALL :ITER test #j
    CALL :ITER test2 #k
)<"ret.txt"

SET #

PAUSE
EXIT /B

[iter] :RANGE
FOR /L %%Q in (%1, 1, %2) DO (
    YIELD RANGE %%Q
)
[iter] GOTO :EOF

[iter] :OTHER
FOR /L %%Q in (100, 50, 250) DO (
    YIELD OTHER %%Q
)
[iter] GOTO :EOF

[iter] :RANDOM
YIELD RANDOM BIRD
YIELD RANDOM GOOSE
YIELD RANDOM FLY
[iter] GOTO :EOF

:ITER <var> <ret>
SET "input="
ECHO a>>wait!%1!.txt

:WAIT_I
SET /P "input=" & IF defined input SET "%2=!input!" & GOTO :EOF
GOTO :WAIT_I

:MAKE_ITER <type> <ret> <args>
SET "input="
SET /A "%2=iter[num]", "iter[num]+=1"
START /B "" %1.bat !%2! %3 %4 %5 %6 %7 %8 %9

:WAIT_M
SET /P "input=" & IF defined input GOTO :EOF
GOTO :WAIT_M

:ITER_INIT <max>
DEL /F /Q wait*.txt ret.txt 2>NUL
(
    COPY NUL ret.txt
    FOR /L %%Q in (1, 1, %1) DO (
        COPY NUL wait%%Q.txt
    )
)>NUL

SET /A "iter[num]=1", "mode=1"
FOR /F "tokens=1,*" %%A in (%~nx0) DO (
    IF /I "%%A" == "[iter]" (
        IF !mode! EQU 1 (
            SET "name=%%B"
            SET "name=!name::=!"
            (
                ECHO @ECHO OFF
                ECHO GOTO :FUNC
                ECHO :WAIT
                ECHO SET /P "input=" ^& IF defined input SET "input=" ^& GOTO :EOF
                ECHO GOTO :WAIT
                ECHO :FUNC
                ECHO SET "file=%%1"
                ECHO SHIFT /1
                ECHO (
                ECHO     ECHO a ^>^>ret.txt ^& CALL :WAIT
            )>!name!.bat
        ) else (
            (
                ECHO ^)^<"wait%%file%%.txt"
                ECHO EXIT
            )>>!name!.bat
        )
        SET /A "mode*=-1"
    ) else IF !mode! EQU -1 (
        (IF /I "%%A" == "YIELD" (
            ECHO ECHO %%B ^>^>ret.txt ^& CALL :WAIT
        ) else (
            ECHO %%A %%B
        ))>>!name!.bat
    )
)
GOTO :EOF
```

We can redirect a "wait" file into each of the iterator functions, so they will only run once they receive a message from the main batch. The main batch will then wait until it receives the value from ```YIELD```. Since there is only one return at a time, we can redirect all of it to one ret.txt, where it is received by the main batch. Thus, we get

```
#a=RANGE 200
#b=OTHER 100
#c=RANGE 201
#d=OTHER 150
#e=RANGE 202
#f=RANDOM BIRD
#g=RANGE 203
#h=RANDOM GOOSE
#i=RANGE 204
#j=RANGE 205
#k=OTHER 200
```

Unfortunately there are some drawbacks to this method in particular. All the iterators have to be in one ret.txt or we will have to clear it if we break the redirection. As well, commands like ```PAUSE``` won't work since we are inside the redirection. However, these limitations can be worked around. There is also an alternative method (though very slightly slower) using a lock file instead of waiting for a signal. It is the exact same thing, but much more robust because we depend on the file itself, not its contents.

```Batch
:ITER <var> <ret>
ECHO a>>wait!%1!.txt

:WAIT_I
IF exist ret.0 SET /P %2=<ret.0 & MOVE ret.0 ret.1 >NUL & GOTO :EOF
GOTO :WAIT_I

:MAKE_ITER <type> <ret> <args>
SET /A "%2=iter[num]", "iter[num]+=1"
START /B "" %1.bat !%2! %3 %4 %5 %6 %7 %8 %9

:WAIT_M
IF exist ret.0 RENAME ret.0 ret.1 & GOTO :EOF
GOTO :WAIT_M

:ITER_INIT <max>
DEL /F /Q wait*.txt ret.* 2>NUL

ECHO.>ret.1
FOR /L %%Q in (1, 1, %1) DO (
    ECHO.>wait%%Q.txt
)

SET /A "iter[num]=1", "mode=1"
FOR /F "tokens=1,*" %%A in (%~nx0) DO (
    IF /I "%%A" == "[iter]" (
        IF !mode! EQU 1 (
            SET "name=%%B"
            SET "name=!name::=!"
            (
                ECHO @ECHO OFF
                ECHO GOTO :FUNC
                ECHO :WAIT
                ECHO SET /P "input=" ^& IF defined input SET "input=" ^& GOTO :EOF
                ECHO GOTO :WAIT
                ECHO :FUNC
                ECHO SET "file=%%1"
                ECHO SHIFT /1
                ECHO (
                ECHO     RENAME ret.1 ret.0 ^& CALL :WAIT
            )>!name!.bat
        ) else (
            (
                ECHO ^)^<"wait%%file%%.txt"
                ECHO EXIT
            )>>!name!.bat
        )
        SET /A "mode*=-1"
    ) else IF !mode! EQU -1 (
        (IF /I "%%A" == "YIELD" (
            ECHO ECHO %%B ^>ret.0 ^& CALL :WAIT
        ) else (
            ECHO %%A %%B
        ))>>!name!.bat
    )
)
GOTO :EOF
```

Because of this, we can actually ```PAUSE``` inside, and won't need to enclose it in a redirection. Overall though, there are still some problems, such as nested iterators, killing the iterator when it reaches the last loop, and the fact that both sides are constantly looping while they wait, which takes up a whole core. However, there is a way to solve all of these, using pipes.

## The Clean Way: Pipes and Streams
This was inspired by my work on parallel computing in Batch, [here](https://github.com/thelowsunoverthemoon/loom), and also doesn't need temporary files, and is faster. Normally, pipes only go one way. In ```A | B```, ```A``` can talk to ```B```, but ```B``` can't answer. But there's a neat trick we can do to make them go both ways.

```Batch
CMD /C ""%~F0" RING" 0<&3 | REM
```

To run a pipe, ```CMD``` has to create it first, and the end that you read from gets put in the first free handle. Since ```0```, ```1```, and ```2``` are always used, that's ```3``` (there's also 4-9). When it then starts the left side, that handle is still open. Thus, with ```0<&3```, we can grab it, and the left side now has both ends of the same pipe: it writes to it with ```1```, and reads from it with ```0```. The ```REM``` doesn't do anything, it's just there so that we have a pipe. Tangentially, you can't just use handle ```3``` inside the new process, since only ```0```, ```1```, and ```2``` get passed on. That's why we have to move it to ```0```. So why is this useful? Well, think about what happens when you run a normal pipe like this:

```Batch
WORKER_1 | WORKER_2 | MAIN
```

```WORKER_1``` reads from the keyboard, and ```MAIN``` prints to the screen, because that's what the ```CMD``` that started them has. But if we run it inside of the ```CMD``` above, then what it has is the two ends of our pipe. So ```WORKER_1``` reads from the pipe, and ```MAIN``` writes to the pipe. So now everyone can talk to everyone, by passing messages around using a [ring topology](https://en.wikipedia.org/wiki/Ring_network). Then, it's simple to just use ```SET /P``` to wait for a message. There is one problem left. Each side of a pipe is a new process, so ```MAIN``` would lose all of its variables when it ends. To fix this, we can use the ```%COMSPEC%``` trick from my multithreading article. Please see [here](https://github.com/thelowsunoverthemoon/BatchArticles/blob/main/HowIMakeGamesInBatchScriptP1.md#same-thread) for more details. As a quick explanation, if a side of the pipe is a block, cmd runs it using the program in ```%COMSPEC%```. But if that is our own Batch file, it doesn't start a new process, it just jumps to the top of our file, with ```/S``` as the first argument, while the pipe is still connected. So we can use it twice:

```Batch
SET "save.comspec=%COMSPEC%"
SET "COMSPEC=%~F0"
SET "stage=RING"
(BREAK) | REM

:HOOK_RING
SET "stage=MAIN"
0<&3 %workers% (BREAK)

:HOOK_MAIN
SET "COMSPEC=%save.comspec%"
CALL :%function% 8<&0 9>&1 0<CON 1>CON
ECHO QUIT
SET /P "line="
EXIT /B
```

The first ```(BREAK)``` jumps to ```:HOOK_RING```. Now it's our own process that writes into the pipe. From there, we start the workers, where ```%workers%``` is a string like ```CMD /D /C ""%~F0" WORKER 1" | CMD /D /C ""%~F0" WORKER 2" |```, and the first one gets the other end with ```0<&3```. The second ```(BREAK)``` is the last one in the line, so when it jumps to ```:HOOK_MAIN```, we are in the position of ```MAIN```, but in the same process. This also gives us something else. I said above that handle ```3``` and up don't get passed on to a new process, but ```:MAIN``` isn't a new process anymore. So with ```8<&0 9>&1 0<CON 1>CON```, we can move the ring to ```8``` and ```9```, and put the keyboard and the screen back to where they were. That means that ```ECHO```, ```PAUSE```, and ```SET /P``` all work like normal in ```:MAIN```, and only the macros use the ring. We do the same for the workers, so you can even use ```ECHO``` inside of an iterator. Thus, we have

```Batch
@ECHO OFF
IF /I "%~1" == "/S" (
    GOTO :HOOK_%stage%
)
SETLOCAL ENABLEDELAYEDEXPANSION
IF not "%~1" == "" (
    SET "COMSPEC=%save.comspec%"
    CALL :%* 8<&0 9>&1 0<CON 1>CON
    EXIT
)
CALL :MACROS

CALL :ITER_RUN 4 MAIN
SET #

PAUSE
EXIT /B

:MAIN
%$make_iter% OTHER test2
%$make_iter% RANDOM test3
%$make_iter% RANGE test 200 300
%$make_iter% NESTED test4 !test2!
%$iter% test #a
%$iter% test2 #b
%$iter% test #c
%$iter% test2 #d
%$iter% test #e
%$iter% test3 #f
%$iter% test #g
%$iter% test3 #h
%$iter% test #i
%$iter% test #j
%$iter% test2 #k
%$iter% test4 #l
GOTO :EOF

:RANGE <from> <to>
FOR /L %%Q in (%1, 1, %2) DO (
    %$yield% RANGE %%Q
)
GOTO :EOF

:OTHER
FOR /L %%Q in (100, 50, 250) DO (
    %$yield% OTHER %%Q
)
GOTO :EOF

:RANDOM
%$yield% RANDOM BIRD
%$yield% RANDOM GOOSE
%$yield% RANDOM FLY
GOTO :EOF

:NESTED <iterator>
SET "source=%1"
FOR /L %%Q in (1, 1, 3) DO (
    %$iter% source inner
    %$yield% NESTED !inner!
)
GOTO :EOF

:ITER_RUN <max> <function>
SET "me=MAIN"
SET "function=%2"
SET "workers="
FOR /L %%Q in (1, 1, %1) DO (
    SET "workers=!workers!CMD /D /C ""%~F0" WORKER %%Q" | "
)

SET "save.comspec=%COMSPEC%"
SET "COMSPEC=%~F0"
SET "stage=RING"
(BREAK) | REM

:HOOK_RING
SET "stage=MAIN"
0<&3 %workers% (BREAK)

:HOOK_MAIN
SET "COMSPEC=%save.comspec%"
CALL :%function% 8<&0 9>&1 0<CON 1>CON
ECHO QUIT
SET /P "line="
EXIT /B

:WORKER <number>
SET "me=%1"
%$receive%
FOR /F "tokens=1,*" %%A in ("!message!") DO (
    SET "asker=%%A"
    SET "function=%%B"
)
%$yield%

CALL :!function!

FOR /L %%# in () DO (
    %$yield%
)

:FORWARD
FOR /L %%# in (1, 1, 50) DO (
    >&9 ECHO !line!
    IF "!line!" == "QUIT" (
        EXIT
    )

    <&8 SET /P "line="
    FOR /F "tokens=1,*" %%A in ("!line!") DO (
        IF "%%A" == "!me!" (
            SET "message=%%B"
            GOTO :EOF
        )
    )
)
GOTO :FORWARD

:MACROS
(SET \n=^^^

)

SET $receive=(%\n%
    ^<^&8 SET /P "line="%\n%
    FOR /F "tokens=1,*" %%A in ("^!line^!") DO (%\n%
        IF "%%A" == "^!me^!" (%\n%
            SET "message=%%B"%\n%
        ) else (%\n%
            CALL :FORWARD%\n%
        )%\n%
    )%\n%
)

SET $yield=FOR %%. in (1, 2) DO IF "%%." == "2" (%\n%
    ^>^&9 ECHO ^^!asker^^!^^!args^^!%\n%
    !$receive!%\n%
    SET "asker=^!message^!"%\n%
) else SET args=

SET $make_iter=FOR %%. in (1, 2) DO IF "%%." == "2" (%\n%
    FOR /F "tokens=1,2,*" %%X in ("^!args^!") DO (%\n%
        SET /A "%%Y=iter[num]+=1"%\n%
        ^>^&9 ECHO ^^!%%Y^^! ^^!me^^! %%X %%Z%\n%
        !$receive!%\n%
    )%\n%
) else SET args=

SET $iter=FOR %%. in (1, 2) DO IF "%%." == "2" (%\n%
    FOR /F "tokens=1,2" %%X in ("^!args^!") DO (%\n%
        ^>^&9 ECHO ^^!%%X^^! ^^!me^^!%\n%
        !$receive!%\n%
        SET "%%Y=^!message^!"%\n%
    )%\n%
) else SET args=
GOTO :EOF
```

which gives

```
#a=RANGE 200
#b=OTHER 100
#c=RANGE 201
#d=OTHER 150
#e=RANGE 202
#f=RANDOM BIRD
#g=RANGE 203
#h=RANDOM GOOSE
#i=RANGE 204
#j=RANGE 205
#k=OTHER 200
#l=NESTED OTHER 250
```

```ITER_RUN``` starts the ring with as many workers as you want, which don't do anything yet, and then runs your function. ```%$make_iter%``` gives the next free worker a function to run, by sending it a message like ```3 MAIN RANGE 200 300```, eg "worker 3, MAIN wants you to run RANGE 200 300". So just like before, ```test``` is only the number of the iterator. ```%$iter% test #a``` sends ```3 MAIN``` around the ring, eg "worker 3, MAIN wants a value", and then waits. When the worker receives it, it continues until the next ```%$yield%```, and sends back ```MAIN RANGE 200```, which gets put in ```#a```. Because the name of the asker is in the message, it doesn't have to be ```MAIN``` that asks. That's why we can give ```!test2!``` to ```NESTED```, and it can use that iterator in the middle of its own loop. When the function ends, the worker just yields nothing forever, so an empty value means that it's finished. Finally, when your function is done, ```ITER_RUN``` sends ```QUIT```, which everyone passes on before exiting. For more information on macro syntax with arguments, please see [this](https://www.dostips.com/forum/viewtopic.php?f=3&t=2518) thread.
