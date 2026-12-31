## Intro

Batch Script is fun because there are so many ways to solve problems. There is so much obscure, undocumented, or buggy behaviour that can be used in creative ways, especially due to the way CMD parses Batch Script, even if they are less efficient than their normal counterparts. In this article, I give some interesting examples of this: multiple ways of solving a simple problem.

## Walking a String

This was posted by T3RRY on DosTips [here](https://www.dostips.com/forum/viewtopic.php?t=10290&hilit=lowsun). Given a string and a number, print each character of the string up to that number, like this:

```
string: This (!@#$%^&*() String
Stop at char #: 5
1:"T"
2:"h"
3:"i"
4:"s"
5:" "
```

It also has to stop if the string is shorter than the number. The catch is that you can't use:

* The digits 0 to 9
* ```IF```
* ```FOR```
* Delayed Expansion

### CMD /U

**Author**: aGerman

```Batch
@echo off &setlocal
set "s=This (!@#$%^&*() String"
set "n=15"

call set "s=%%s:~,%n%%%"
cmd /u /c ^"<nul set /p "=%s%"^"|find /v ""|findstr /n "^"

pause
```

aGerman's solution is very elegant. It doesn't have a loop since it cuts the string to ```n``` characters, and if the string is shorter than that, then you just get the whole string, so that's already solved. The trick is that ```CMD /U``` makes the output of internal commands Unicode, where each of these characters takes two bytes, and the second one is a 0. So ```abc``` becomes

```
a 00 b 00 c 00
```

When ```FIND``` reads this from a pipe, it treats that 0 as the end of a line. So ```FIND /V ""```, which normally prints every line, now prints every character on its own line. Finally, ```FINDSTR /N "^"``` matches every line and puts the line number in front. The output is slightly different unfortunately.


### Substrings and ERRORLEVEL

**Author**: Sintrode

```Batch
@echo off

set /a one=number_of_processors/number_of_processors
set /a zero=one-one
set /a two=one+one

set /p "string=Enter a string: "
set /p "limit=Enter the one-indexed character to stop at: "
set "%string%=throw an error if the string is empty" %two%>nul || exit /b
set "%limit%=throw an error if the limit is empty" %two%>nul || exit /b

:: call a subroutine and set the exit /b value to %current_index%/%limit%
set counter=%zero%
:loop
setlocal
call :get_substring || exit /b
endlocal
set /a counter+=one
goto :loop

:get_substring
set /a index_label=counter+one
call set "char=%%string:~%counter%,%one%%%"
rem throw an error if we've gone past the end of the string
set char>nul %two%>nul || exit /b %one%
echo %index_label%:"%char%"
set /a exit_code=%index_label%/%limit%
exit /b %exit_code%
```

For the numbers, it uses the fact that anything divided by itself is 1. ```NUMBER_OF_PROCESSORS``` is a variable that Windows always sets, so we get 1, and from there 0 and 2. To stop the loop, it uses math and exit codes. ```index / limit``` is 0 the whole time, until ```index``` reaches ```limit```, where it becomes 1. By giving that to ```EXIT /B```, the function "fails" exactly on the last character, and ```CALL :get_substring || EXIT /B``` ends the script.



### Substrings and SET /A

**Author**: T3RRY

```Batch
@Echo off & Setlocal
 Set /P "string=string: "
 Set /P "stop=Stop at char #: "
 Set /A zero=index=_nulvar_
 Set /A one = %zero%xa / %zero%xa , STDerr = one + one

:loop
 Call Set "character=%%string:~%index%,%one%%%"
 (
  Set character>nul && (
   Set /A "t=one/(stop-index)" && (
    Cmd/c Set /A one + index
    Echo(:"%character%"
    Set /A index += one
    Goto:loop
   )
  )
 ) %STDerr%>nul
Endlocal
```

This gets 0 from a variable that doesn't exist, since ```SET /A``` treats those as 0. Then it gets 1 in a really clever way. If ```zero``` is 0, then ```%zero%xa``` is ```0xa```, which is 10 in hexadecimal. So it's just 10 / 10, and it doesn't depend on any system variables. To stop, it uses another error: division by zero. ```one / (stop - index)``` works fine until ```index``` is the same as ```stop```. Then ```SET /A``` fails, so nothing after the ```&&``` runs, including the ```GOTO :loop```. ```SET character``` does the same for the end of the string, like above. It also has a neat way to print. Normally, ```SET /A``` doesn't print anything in a Batch file. But if you run it with ```CMD /C```, it prints the result, without a new line. So ```CMD /C SET /A one + index``` prints the index starting from 1, and then ```ECHO``` prints the rest on the same line.


### Substrings and Temp File

**Author**: Lowsun

```Batch
@ECHO OFF
SET /P "str=Enter string : "
SET /P "max=Enter number : "
SET /A "num=o=PROCESSOR_LEVEL / PROCESSOR_LEVEL", "t=o + o", "z=o - o"

CALL SET "str=%%str:~,%max%%%"
(
    ECHO :LOOP
    ECHO %t%^>NUL CALL :"%%str:~0,%o%%%"
    ECHO ECHO %%num%%:"%%str:~0,%o%%%"
    ECHO SET "str=%%str:~%o%%%"
    ECHO SET /A "num+=%o%"
    ECHO GOTO :LOOP
    ECHO :"~%z%
    ECHO PAUSE
    ECHO EXIT
)>"%TEMP%/CALLCHALL.bat"
CALL "%TEMP%/CALLCHALL.bat"
```

This one writes another Batch file and then runs it. If your string is ```abc``` and the number is ```2```, it looks like this:

```Batch
:LOOP
2>NUL CALL :"%str:~0,1%"
ECHO %num%:"%str:~0,1%"
SET "str=%str:~1%"
SET /A "num+=1"
GOTO :LOOP
:"~0
PAUSE
EXIT
```

The digits are all there, but they were written by the first script, so they're not in the code. For the 1, I used ```PROCESSOR_LEVEL``` divided by itself. Since the string gets one character shorter every time, we also don't need an index that changes. The trick is how it stops. When a variable isn't defined, cmd doesn't know what to do with ```%str:~0,1%```. It removes ```%str:``` and the last ```%```, but leaves the rest there as text so while there are still characters, the first line is something like

```Batch
CALL :"a"
```

There's no label like that, so it fails, the error goes to ```NUL```, and the loop continues. But when ```str``` is empty, it becomes

```Batch
CALL :"~0,1"
```

A label ends at a comma, so this jumps to ```:"~0```, which does exist.


## Slicing a Table
https://discord.com/channels/288498150145261568/288498150145261568/1530328273383329972

## Strlen


strlen

