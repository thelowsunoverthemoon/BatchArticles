## Intro

Batch Script is fun because there are so many ways to solve problems. There is so much obscure, undocumented, or buggy behaviour that can be used in creative ways, especially due to the way CMD parses Batch Script, even if they are less efficient than their normal counterparts. In this article, I give some interesting examples of this: multiple ways of solving a simple problem.

## Table of Contents

* [Table Slicing](#table-slicing)
  * [The Normal Way](#the-normal-way)
  * [Deleting Text With !](#deleting-text-with-)
  * [Command Substitution](#command-substitution)
  * [FOR /F](#for-f)
* [Walking a String](#walking-a-string)
  * [CMD /U](#cmd-u)
  * [Substrings and ERRORLEVEL](#substrings-and-errorlevel)
  * [Substrings and SET /A](#substrings-and-set-a)
  * [Substrings and Temp File](#substrings-and-temp-file)
* [Strlen](#strlen)
  * [Looping](#looping)
  * [FOR Modifier](#for-modifier)
  * [Binary Search](#binary-search)
  * [Dipstick](#dipstick)
  * [FOR /F](#for-f-1)
  * [Unfinished Macro](#unfinished-macro)
  


## Table Slicing

This one is from [Discord](https://discord.com/channels/288498150145261568/288498150145261568/1530328273383329972). Say that you have a lookup table inside of a single variable, where each entry has an index and a value. How do you get only a part of it, eg entries 2 to 4?

```
0 "aaa b", 1 "cccc dddd", 2 "ee fff", 3 "gg hh", 4 "i j", 5 "k l", 6 "m n"
```

should give

```
"ee fff" "gg hh" "i j"
```

### The Normal Way

**Author**: Community

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
SET lookup="aaa b", "cccc dddd", "ee fff", "gg hh", "i j", "k l", "m n"
SET "first=2"
SET "last=4"

SET "cur=0"
FOR %%A in (!lookup!) DO (
    IF !cur! GEQ !first! IF !cur! LEQ !last! (
        SET result=!result! %%A
    )
    SET /A "cur+=1"
)

ECHO !result!
PAUSE
```

This goes over the whole table with a ```FOR```, and counts the entries with ```cur```. If it's between ```first``` and ```last```, then the entry gets added to ```result```. We don't need the indexes in the table, since the count is already the index. The problem is that it has to look at every entry, even if you only want three of them. 

### Deleting Text With !

**Author**: Grub4K

```Batch
@ECHO OFF
SETLOCAL DISABLEDELAYEDEXPANSION
SET "lookup="0"aaa b"1"cccc dddd"2"ee fff"3"gg hh"4"i j"5"k l"6"m n""
SETLOCAL ENABLEDELAYEDEXPANSION

SET "result=!lookup:*"2"=!"
SET "result=%result:"5"=!%!"
SET "result="%result:"="! "%""

ECHO !result!
PAUSE
```

 To cut off the start, it uses ```!lookup:*"2"=!```. A ```*``` at the start means everything up to and including that text, so everything before entry 2 is gone. The problem is the end, since there's no way to do ```"5"*```.

```Batch
SET "result=%result:"5"=!%!"
```

Remember that percent variables are expanded first, and delayed expansion comes after. So first, the ```"5"``` gets replaced with a ```!```, and there's another ```!``` at the end of the line. After this step, ```result``` is being set to

```
ee fff"3"gg hh"4"i j!k l"6"m n"!
                    ^^^^^^^^^^^^
```

Now, when delayed expansion runs, it sees a "variable" with the name ```k l"6"m n"```. Of course, that doesn't exist, so it expands to nothing. It deletes text by turning it into the name of a variable. The last ```SET``` uses the same trick again to remove the indexes. It replaces every ```"``` with ```"! "```, which gives

```
"ee fff"! "3"! "gg hh"! "4"! "i j"
        ^^^^^^        ^^^^^^
```

So this time, the "variables" are ``` "3"``` and ``` "4"```, and the spaces are already in the right place.

### Command Substitution

**Author**: Lowsun

When you replace text in a variable, the new text can have anything in it, even commands. So if you replace the character between the entries with ```&``` and some code, you can "unroll" the loop.

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
SET "list=#0,s=1,c=2#1,s=3,c=4#2,s=5,c=6#3,s=7,c=8#4,s=9,c=10#5,s=11,c=12#6,s=13,c=14"
SET "index=2"
SET "length=3"

FOR %%I in (!index!) DO SET "list=!list:*#%%I,=!"
SET /A cur=0,%list:#=,cur+=1&SET output=!output! "!s! !c!"&IF not "!cur!" == "!length!" SET /A%

ECHO Steps taken: !cur!
ECHO Output: !output!
PAUSE
```

which outputs

```
Steps taken: 3
Output:  "5 6" "7 8" "9 10"
```

Each entry is something that ```SET /A``` can run directly, eg ```s=5,c=6```, so there's no need to split anything. The first line cuts off the start, like before. The ```FOR``` is only there because you can't put an ```!index!``` inside of another ```!list!```, and the comma is so that ```#1``` doesn't also find ```#10```. Then, the second line replaces each ```#```. After cmd expands it, this is what it runs (I added the new lines)

```Batch
SET /A cur=0,s=5,c=6,cur+=1
&SET output=!output! "!s! !c!"
&IF not "!cur!" == "!length!" SET /A3,s=7,c=8,cur+=1
&SET output=!output! "!s! !c!"
&IF not "!cur!" == "!length!" SET /A4,s=9,c=10,cur+=1
...
```

So how does it stop? If an ```IF``` doesn't have parentheses, then everything after it on the line belongs to it, including all of the ```&```s. So each entry is inside of the ```IF``` of the one before. Once ```cur``` reaches ```length```, the whole rest of the line is skipped. There are some things to be careful of thouguh. The code only runs when there's a ```#```, so to get the last entry, you need something at the end of the list, like ```#END```. As well, a line can only be 8191 characters, so it only works for around 90 entries after the one you start from.

### FOR /F

**Author**: T3RRY


Both of the ones above have the same problem, in that they don't work inside of a code block, since all of the percent variables in there are expanded before any of it runs.

```Batch
SET lookup=`aaa b`cccc dddd`ee fff`gg hh`i j`k l`m n`

FOR /F "tokens=6* delims=`" %%A in ("!lookup!") DO SET "result=!lookup:%%A`%%B=!"
FOR /F "tokens=3* delims=`" %%A in ("!result!") DO SET "result=%%A`%%B"
SET result="!result:`=" "!
SET result=!result:~0,-2!

ECHO !result!
```

It doesn't even need the indexes in the table. First, ```tokens=6*``` splits the table at every `` ` ``, and puts the 6th entry into ```%%A```, and everything after it into ```%%B```. That's the part we don't want, so it's removed by replacing it with nothing. Then, ```tokens=3*``` does the same thing from the other side: it gets the 3rd entry and everything after it, which is exactly what we want to keep. This is the one that you should probably use. The only downside is that the indexes can't be ```!variables!```, since ```FOR /F``` doesn't allow that in its options. Tangentially, if you only need one entry, you can just do this. It removes everything up to the id, and then ```FOR /F``` takes everything up to the next `` ` ``. So if ```source``` is ``a`one`b`two` ``, then searching for ```b``` gives ```two```, which makes it a really easy dictionary.

```Batch
FOR /F "tokens=1 delims=`" %%G in ("!source:*id`=!") DO SET "lookup=%%G"
```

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


## Strlen

How about something basic like getting the string length? This is from the DosTips thread, [strLen boosted](https://www.dostips.com/forum/viewtopic.php?t=1429).

### Looping

**Author**: Community

The obvious way is to cut off one character at a time until there's nothing left.

```Batch
SET "s=!str!"
SET "len=0"
:NEXT
IF defined s (
    SET "s=!s:~1!"
    SET /A "len+=1"
    GOTO :NEXT
)
```

It works, but it's slow. Also, ```GOTO``` has to search the file for the label every time.

### FOR Modifier

**Author**: Community

```Batch
>len.tmp ECHO(!str!
FOR %%A in (len.tmp) DO (
    SET /A "len=%%~zA - 2"
)
```

Windows already knows the size of a file with the ```FOR``` modifier ```%%~z```. The 2 is for the new line at the end. The downside is that it counts bytes and it creates a temp file.

### Binary Search

**Author**: jeb

```Batch
SET "s=!str!#"
SET "len=0"
FOR %%P in (4096 2048 1024 512 256 128 64 32 16 8 4 2 1) DO (
    IF "!s:~%%P,1!" NEQ "" (
        SET /A "len+=%%P"
        SET "s=!s:~%%P!"
    )
)
```

Instead of checking every character, it asks if the string is longer than 4096. If it is, then it adds 4096 to the length and cuts that part off. Then 2048, then 1024, and so on. So it always takes 13 steps, no matter how long the string is. The ```#``` is there so that the string is never empty. It's just a classic form of binary search.

### Dipstick

**Author**: Aacini, jeb

But for short strings, you don't need a loop, jeb utilized the dipstick meethod:

```Batch
SET "s=!str!FEDCBA9876543210"
SET /A "len=0x!s:~15,1!"
```

If you add ```FEDCBA9876543210``` to the end of the string, then the string pushes it to the right. So the 16th character tells you how far it was pushed, which is the length. With ```Hello``` you get

```
HelloFEDCBA9876543210
               ^
```

which is ```5```. It only works up to 15 characters though, since a hexadecimal digit can only go up to F. So how do you do it for long strings? Aacini's idea is to use the same trick three times. If you only take every 256th character of the string, you get a much shorter one, and the length of that is how many blocks of 256 there are.

```Batch
SET "s=!str!#"
SET "len=0"
IF not "!s:~4096,1!" == "" (
    SET "s=!s:~4096!"
    SET "len=4096"
)

SET "t=!s:~3840,1!!s:~3584,1!!s:~3328,1!!s:~3072,1!!s:~2816,1!!s:~2560,1!!s:~2304,1!!s:~2048,1!!s:~1792,1!!s:~1536,1!!s:~1280,1!!s:~1024,1!!s:~768,1!!s:~512,1!!s:~256,1!FEDCBA9876543210"
SET /A "n=0x!t:~15,1! * 256", "len+=n"
FOR %%N in (!n!) DO SET "s=!s:~%%N!"

SET "t=!s:~240,1!!s:~224,1!!s:~208,1!!s:~192,1!!s:~176,1!!s:~160,1!!s:~144,1!!s:~128,1!!s:~112,1!!s:~96,1!!s:~80,1!!s:~64,1!!s:~48,1!!s:~32,1!!s:~16,1!FEDCBA9876543210"
SET /A "n=0x!t:~15,1! * 16", "len+=n"
FOR %%N in (!n!) DO SET "s=!s:~%%N!FEDCBA9876543210"

SET /A "len+=0x!s:~16,1!"
```

### FOR /F

**Author**: aGerman

aGerman made a macro out of it and used Aacini's idea, but without any variables, as ```FOR /F``` can do the pushing instead

```Batch
FOR /F "tokens=5 delims=|" %%A in ("X|!str:~2,1!|!str:~1,1!|!str:~0,1!|3|2|1|0") DO (
    SET "len=%%A"
)
```

This small version works for up to 3 characters. Say the string is ```ab```. Then, what ```FOR /F``` gets is

```
X||b|a|3|2|1|0
```

```FOR /F``` treats many delimiters in a row as one, so the missing character is just skipped. So every character that exists pushes the list to the right by one token, and the 5th token is ```2```. The ```X``` is there so that the line never starts with a ```;```, or else ```FOR /F``` would skip it.
```Batch
::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
:initStrLen
:: Computes the number of resulting UTF-16 code units in a string.
:: %strLen% str [len]
::   str - [ByRef In] Name of the variable containing the string to be measured.
::   len - [ByRef Out, Optional] Name of the variable that receives the measured
::         length. If omitted, the result is assigned to variable len.
::   Variable names must be passed unquoted.
:: Strings of up to 8191 characters are supported.
      %== ! -> exclamation mark, # -> caret ==%     FOR /F "TOKENS=1-3" %%! IN (
                                                        "! ! ^ ^^^! . ^!=^!^^^^"
      %== _ -> Unit Separtor (ASCII 31) ==%                 ) DO FOR /F %%_ IN (
                                  'FORFILES.EXE /P "%__APPDIR__%." /M "CMD.EXE"^
                                                /C "CMD.EXE /Q /D /C ECHO(0x1F"'
                                         ) DO FOR %%H IN (FEDCBA9876543210) DO ^
set strLen=^
%==% for /f %%? in ("%%! '") do for %%. in (1 2) do if %%.==2^
%=  =% for /f "tokens=1,2" %%1 in ("%%!$args%%! len") do^
%=    =% if not defined %%1 ((if %%? lss ' endlocal)^&set /a %%2=0)^
%=    =% else for /f "tokens=5,9,13,17 delims=%%_" %%4 in (^"^
%=     =%X%%_%%!%%1:~2047,1%%!%%_%%!%%1:~4095,1%%!%%_%%!%%1:~6143,1%%!%%_^
%=     =%17%%_13%%_7%%_3%%_16%%_12%%_6%%_2%%_^
%=     =%15%%_11%%_5%%_1%%_14%%_10%%_4%%_0^"^
%=    =% ) do for /f "tokens=9 delims=%%_" %%3 in (^"^
%=     =%X%%_%%!%%1:~0%%7777,1%%!%%_%%!%%1:~0%%7377,1%%!%%_^
%=     =%%%!%%1:~0%%6777,1%%!%%_%%!%%1:~0%%6377,1%%!%%_^
%=     =%%%!%%1:~0%%5777,1%%!%%_%%!%%1:~0%%5377,1%%!%%_%%!%%1:~0%%4377,1%%!%%_^
%=     =%%%44%%_%%40%%_%%54%%_%%50%%_%%64%%_%%60%%_%%74%%_%%70^"^
%=    =% ) do set $=%%!%%1:~0%%300%%!^
%=     =%%%H%%H%%H%%H%%H%%H%%H%%H%%H%%H%%H%%H%%H%%H%%H%%H^
%=     =%FFFFFFFFFFFFFFFFEEEEEEEEEEEEEEEEDDDDDDDDDDDDDDDDCCCCCCCCCCCCCCCC^
%=     =%BBBBBBBBBBBBBBBBAAAAAAAAAAAAAAAA99999999999999998888888888888888^
%=     =%7777777777777777666666666666666655555555555555554444444444444444^
%=     =%3333333333333333222222222222222211111111111111110000000000000000^&^
%=    =% for %%- in (0%%300+0x0%%!$:~511%%#,1%%!%%!$:~255%%#,1%%!) do^
%=      =% ((if %%? lss ' endlocal)^&set /a %%2=%%-)^
%==% else (if %%? gtr ' setlocal enabledelayedexpansion)^&set $args=
goto :eof
::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
```

It looks scary, but a lot of it is just formatting. All of the ```%=   =%``` are variables that don't exist, so they turn into nothing. As well, ```%%!``` is a ```!```, ```%%#``` is a ```^``` and ```%%_``` is the delimiter, so that you can define the macro with Delayed Expansion on or off. See [here](https://github.com/thelowsunoverthemoon/BatchArticles/blob/main/IntroToMacros.md#dynamic-delayed-expansion) for more info on this. The first big ```FOR /F``` finds which block of 2048 the string ends in. The second one finds which block of 256 it ends in. ```%%3``` has the first two digits of that, but in octal (base 8). If the offset in ```!str:~offset,1!``` starts with a 0, then CMD reads it as octal, and 256 is ```0400```. So you can just write the digits next to each other, like ```0%%300```, and there's no math needed. For the last 255 characters, it uses the dipstick. The table is 16 times ```FEDCBA9876543210``` (that's ```%%H```), and then 16 of each digit. So the character at 255 is the last digit of the length, and the one at 511 is the first digit, both in hexadecimal.

### Unfinished Macro

**Author**: Lowsun

All of the ones above save the length with a ```SET```, but writing to a variable is slow so we can use an unfinished macro so users can use the ```FOR``` variable without an extra ```SET``` as they wish.

```Batch
@ECHO OFF
SETLOCAL DISABLEDELAYEDEXPANSION
CALL :MACROS
SETLOCAL ENABLEDELAYEDEXPANSION

SET "str=Hello World"
%$short:@=str% ECHO !str! has %%L characters

PAUSE
EXIT /B

:MACROS
FOR /F "tokens=1,2" %%A in ('FORFILES /P "%~DP0." /M "%~NX0" /C "CMD /C ECHO 0x1F 0x0B"') DO (
    SET "US=%%A"
    SET "VT=%%B"
)

SET $short=FOR /F "tokens=11 delims=|" %%1 in ("X|!@:~9,1!|!@:~19,1!|!@:~29,1!|!@:~39,1!|!@:~49,1!|!@:~59,1!|!@:~69,1!|!@:~79,1!|!@:~89,1!|9|8|7|6|5|4|3|2|1|_") DO ^
FOR /F "tokens=13 delims=|_" %%L in ("X|!@:~%%10,1!|X|X|!@:~%%11,1!|!@:~%%12,1!|!@:~%%13,1!|!@:~%%14,1!|!@:~%%15,1!|!@:~%%16,1!|!@:~%%17,1!|!@:~%%18,1!|%%19|%%18|%%17|%%16|%%15|%%14|%%13|%%12|%%11|%%10|0") DO

CALL SET "$short=%%$short:|=%US%%%"
CALL SET "$short=%%$short:_=%VT%%%"
GOTO :EOF
```

The ```@``` is replaced with the name of your variable. It uses the same ```FOR /F``` trick as aGerman, but it finds normal digits and not octal ones, since those need a ```SET /A``` at the end. The first ```FOR /F``` finds the tens, and the second one finds the ones, eg with ```Hello World```, they get this

```
X|l|9|8|7|6|5|4|3|2|1|_
X|d|X|X|19|18|17|16|15|14|13|12|11|10|0
```


So what is the ```_```? It's the zero for the tens. If it was a real ```0```, then the offsets would be ```00``` to ```08```, and since ```08``` isn't a valid octal number, it breaks. CMD skips spaces in front of a number, so a space would work, but then we need to remove it at the end with ```delims```, and that also removes the spaces in your string. So it uses character 11 which nobody has one in their string. The two extra ```X```s are for the empty string. If a variable isn't defined, then ```!str:~9,1!``` leaves ```~9,1``` there, and the next ```!``` is now the start of a variable.  This one only works up to 99 characters (if it's longer, you get 99). For any length, it's the same idea, but it finds the block of 1000, then 200, 50, 10, and then the ones.

```Batch
SET $len=FOR /F "tokens=10,19 delims=|" %%1 in ("X|!@:~999,1!|!@:~1999,1!|!@:~2999,1!|!@:~3999,1!|!@:~4999,1!|!@:~5999,1!|!@:~6999,1!|!@:~7999,1!|8|7|6|5|4|3|2|1|_|0|0|0|0|0|0|0|0|_") DO ^
FOR /F "tokens=6,11,16 delims=|" %%3 in ("X|!@:~%%1199,1!|!@:~%%1399,1!|!@:~%%1599,1!|!@:~%%1799,1!|%%18|%%16|%%14|%%12|%%1%%2|%%19|%%17|%%15|%%13|%%11|%%180|%%160|%%140|%%120|%%1%%2%%2") DO ^
FOR /F "tokens=5,9,13,17,21 delims=|" %%5 in ("X|!@:~%%349,1!|!@:~%%399,1!|!@:~%%449,1!|%%45|%%40|%%35|%%5|%%46|%%41|%%36|%%31|%%47|%%42|%%37|%%32|%%48|%%43|%%38|%%33|%%49|%%44|%%39|%%34") DO ^
FOR /F "tokens=6 delims=|" %%1 in ("X|!@:~%%59,1!|!@:~%%69,1!|!@:~%%79,1!|!@:~%%89,1!|%%9|%%8|%%7|%%6|%%5") DO ^
FOR /F "tokens=13 delims=|_" %%L in ("X|!@:~%%10,1!|X|X|!@:~%%11,1!|!@:~%%12,1!|!@:~%%13,1!|!@:~%%14,1!|!@:~%%15,1!|!@:~%%16,1!|!@:~%%17,1!|!@:~%%18,1!|%%19|%%18|%%17|%%16|%%15|%%14|%%13|%%12|%%11|%%10|0") DO

CALL SET "$len=%%$len:|=%US%%%"
CALL SET "$len=%%$len:_=%VT%%%"
```
