## Intro

Batch Script is fun because there are so many ways to solve problems. There is so much obscure, undocumented, or buggy behaviour that can be used in creative ways, especially due to the way CMD parses Batch Script, even if they are less efficient than their normal counterparts. In this article, I give some interesting examples of this: multiple ways of solving a simple problem.

## Examples


TODO

https://www.dostips.com/forum/viewtopic.php?t=10290&hilit=lowsun

https://discord.com/channels/288498150145261568/288498150145261568/1530328273383329972

https://discord.com/channels/288498150145261568/472106371555262476/1244818513533866035

strlen


aGerman
```
@echo off &setlocal
set "s=This (!@#$%^&*() String"
set "n=15"

call set "s=%%s:~,%n%%%"
cmd /u /c ^"<nul set /p "=%s%"^"|find /v ""|findstr /n "^"

pause
```


Sintrode
```
::------------------------------------------------------------------------------
:: NAME
::     StringWalker Challenge
::
:: DESCRIPTION
::     https://www.dostips.com/forum/viewtopic.php?f=3&t=10290&p=65607#p65607
::     Take a string and an integer and display each character up to the index
::     of the integer provided, assuming the string is 1-indexed (wtf). Literal
::     digits, if statements, for loops, and delayed expansion are not allowed.
::
:: AUTHOR
::     Sintrode/ShadowThief
::------------------------------------------------------------------------------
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

T3rry
```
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

```
Rem original golfed version:
Rem https://pastebin.com/gp86e5mK
Rem Pastebin Pass: split

@Set x=&Set/p"s=string: "&Set/pn=Stop at char #: &Set/az=i=x&Call Set/au=%%z%%xa/%%z%%xa,e=u+u
:l
@Call Set "v=%%s:~%i%,%u%%%"&@(Set v>nul&&(Set/A"t=u/(n-i)"&&(Cmd/cSet/Au+i&@Call Echo(:"%%v%%"&Set/Ai+=u&Goto:l)))%e%>nul
```

lowsun
```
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
)>TEMPCALLCHALL.bat
CALL TEMPCALLCHALL.bat
```
