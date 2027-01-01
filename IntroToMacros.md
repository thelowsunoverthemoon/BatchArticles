## Introduction

In the [Delayed Expansion](https://github.com/thelowsunoverthemoon/BatchArticles/blob/main/IntroToDelayedExpansion.md) article, I compared Batch variables to macros in C. A macro is basically a name for a piece of code. Wherever you write the name, it's replaced with the code before anything runs. For example, in C

```C
#define SQUARE(x) ((x) * (x))
int area = SQUARE(5);
```

Will become

```C
int area = ((5) * (5));
```

Notice that nothing is "called" here, it's simply copy and paste with your paramters substituted in. So why use macros in Batch? The main reason is speed. ```CALL```ing a function is slow compared to just inlining it, because ```CMD``` has to open the file and search for the label each time (see [here](https://github.com/thelowsunoverthemoon/BatchArticles/blob/main/HowIMakeGamesInBatchScriptP3.md#call-and-goto)). A macro is already on the line when it runs, so there's nothing to search for. This is especially important for games where performance is vital. The other reason is that it keeps your code readable, since you don't have to copy the same block everywhere yourself.

## Table of Contents

* [Macros in Batch](#macros-in-batch)
* [Before Getting Started](#before-getting-started)
    * [Using Carets](#using-carets)
    * [Creating a Newline](#creating-a-newline)
    * [Macro Variables](#macro-variables)
    * [Escaping](#escaping)
* [Macro Forms](#macros-forms)
  * [No Parameters](#no-parameters)
  * [With Parameters](#no-parameters)
      * [Substitution](#substitution)
      * [Two Loops](#two-loops)
      * [Arguments First](#arguments-first)
* [Loading Macros](#loading-macros)
     * [From File](#from-file)
     * [From Function](#from-function)
* [Metaprogramming](#metaprogramming)
     * [Code Generation](#code-generation)
     * [Dynamic Delayed Expansion](#dynamic-delayed-expansion)
* [Credits](#credits)

## Macros in Batch

In Batch, everything is text, so any variable can be a macro. All you have to do is put a command in it, eg:

```Batch
SET "$hello=ECHO Hello & ECHO World"
%$hello%
```

Will print ```Hello``` and ```World```. The ```$``` isn't special. It's just a character that's allowed in names, and people use it (or ```@```) so that you can tell macros apart from normal variables. Now, what if you use ```!``` instead?

```Batch
SETLOCAL ENABLEDELAYEDEXPANSION
SET "$hello=ECHO Hello & ECHO World"
!$hello!
```

This prints ```Hello & ECHO World```. So it did run a command, but only the first one. To see why, we have to look at how ```CMD``` parses a line in relation to ```%%``` and ```!!``` variables. Please see [this post](https://stackoverflow.com/questions/4094699/how-does-the-windows-command-interpreter-cmd-exe-parse-scripts) on a more detailed explanation.

1. It expands the ```%variables%```.
2. It parses the line. This is where it works out the structure eg where one command ends and the next one starts, what's inside of an ```IF``` or a ```FOR```, etc.
3. It goes through that structure. For each command that it reaches, it fills in the ```FOR``` variables, and then the ```!variables!```.
4. It looks up the name of the command, eg ```ECHO```, and runs it.

So, a ```%macro%``` is there before step 2, which means that it can be pretty much anything like copy paste. However, a ```!macro!``` is only filled in at step 3. By then, the structure is already finished. Thus, only certain constructions work. Here's a table for the combinations:

| Works in ```!macro!```? | Command |
| ------------- | ------------- |
| Yes | Internal command (eg  ```ECHO```, ```SET```) |
| Yes | External programs (eg ```FINDSTR ```, other Batch files) |
| No | ```FOR``` and ```IF``` |
| No | Uses ```&```, ```&&```, ```\|\|```, ```\|```, ```<```, ```>```, ```(```, ```)```, ```@``` |

So is there a reason to use ```!``` for a macro? Yes, because it allows you to change the macro definition dynamically, similar to function pointers. Eg:

```Batch
SETLOCAL ENABLEDELAYEDEXPANSION
SET "hp=10"
SET "$on_idle=ECHO Standing around"
SET "$on_hit=SET /A hp-=3"

FOR %%S in (idle, hit, hit) DO (
    !$on_%%S!
)
ECHO !hp!
```

However this is only useful for rare cases.

## Before Getting Started

### Using Carets?

You might be tempted to just use carets. But carets are just a line continuation for the parser. Eg:

```Batch
SET $two=ECHO one^
    ECHO two
%$two%
```

Is still one line when run by ```CMD```, it's just when it's parsed, it escapes the newline so ```CMD``` thinks it's still part of the same line. But we want variables able to contain multiple lines of code, not just one line of code that can be parsed as separate lines. Thus, what we want is an actual new line inside a variable.

### Creating a Newline

Here's the snippet that you'll see at the top of a lot of scripts

```Batch
(SET \n=^^^

%= Above empty line is required =%)
```

The empty line has to be there, and it has to be completely empty. (The comment is a variable name that can't exist, so it expands to nothing. This is an alternative way to have comments when stuff like ```REM``` or ```::``` can't be used directly) So what does it do? Going through the three carets.

* ```^^``` is an escaped caret, so it becomes a normal ```^```.
* The last ```^``` is at the end of the line, so ```CMD``` throws away that line ending, and escapes whatever character is next. Since the next line is empty, the next character is another line ending. It's now escaped, so it's saved as a normal character instead of ending the command.

Therefore, ```\n``` is a caret and a line feed. (The brackets only show ```CMD``` where the command ends.) Now, when you put ```%\n%``` at the end of a line, the same thing happens again: the caret throws away the line feed after it, and escapes the next one, which is the real end of your line. So each ```%\n%``` leaves exactly one line feed in your macro, and ```CMD``` keeps reading the next line as the same command.

```Batch
SET $two=(%\n%
    ECHO one%\n%
    ECHO two%\n%
)
```

If you type ```SET $two```, you'll see that the macro is saved exactly as you wrote it, with all of the lines and spaces.

```
$two=(
    ECHO one
    ECHO two
)
```

Notice the brackets around the macro. Those are important, because when ```CMD``` finds a line feed in the middle of a line, it ignores everything after it. Inside brackets, it's still waiting for the ```)```, so it continues on to the next line. So this only applies to commands that don't start with ```IF``` and ```FOR```.

### Macro Variables

Let's say we want to have a variable that is expanded when it runs. For example:

```Batch
SET "who=world"
SET "$now=ECHO %who%"
SET "$also_now=ECHO !who!"
SET "$later=ECHO ^!who^!"
SET "who=moon"

%$now%
%$also_now%
%$later%
```

This prints ```world```, ```world``` and ```moon```. ```%who%``` and ```!who!``` is expanded when you define the macro, so ```$now``` and ```$also_now``` are ```ECHO world```. The ```^!``` is escaped, so ```$later``` is ```ECHO !who!```, and it's only expanded when it runs. Both of them are useful. For normal variables, you want the third one. But the first / second is great for things that never change, like the width of your screen, or an escape character. It makes the macro faster too, since there's nothing to look up anymore. What about ```%%who%%```? That becomes ```%who%``` in the macro, but it's never expanded, because ```CMD``` only does the ```%``` expansion once. It prints ```%who%```. That's also why ```FOR``` variables have to be doubled in the definition.

```Batch
SET $count=FOR %%A in (1, 2, 3) DO (%\n%
    ECHO %%A%\n%
)
```

You can also put a macro in another macro. With ```%```, it's copied into the definition, and if it has any special characters like ```&```, those will be parsed. In those cases, you can use ```!```.

### Escaping

This is the annoying part since you're writing code inside a ```SET```, ```CMD``` tries to parse it when you define it. So everything that you want to save for later has to be escaped. Furthermore, it depends on if Delayed Expansion is on when you define the macro due to the different parsing rules.

| Construction | Delayed Expansion off | Delayed Expansion on |
| ------------- | ------------- | ------------- |
| ```&``` ```\|``` ```<``` ```>``` | ```^&``` ```^\|``` ```^<``` ```^>``` | same |
| ```&``` etc. inside quotes | no change | same |
| ```!``` | ```!``` | ```^^!``` |
| ```!``` inside quotes | ```!``` | ```^!``` |
| ```%%A``` | ```%%A``` | same |
| ```%``` | ```%%``` | same |
| ```^&``` (to ```ECHO``` a ```&```) | ```^^^&``` | ```^^^^^^^&``` if there's a ```!``` in the macro, otherwise ```^^^&``` |
| comment | ```%= comment =%``` | same |

When you use a macro, its ```%``` isn't expanded again. So to print ```100%```, the macro should have ```100%```, not ```100%%```. That means you write ```100%%```, and with a newline after it, ```100%%%\n%```. Also, the reason for ```^^^^^^^&``` is because if Delayed Expansion is on and there's a ```!``` in the command (```SET``` in macro case), ```CMD``` goes through all of the carets a second time. So if you need to print special characters, it's easier to define with Delayed Expansion off, and turn it on after.

## Macros Forms

### No Parameters

Without parameters, the macro is the same as described above. It's simply ```SET```ing code into a variable and using it when needed. Again, you should use them if you need performance like in a game loop, and want to have the modularity of a ```CALL``` function without inlining everything, to keep readability and extensibility. Something to keep in mind, and this applies to both with paramters and no parameters, is that macros are variables, so big ones make your environment larger, and that slows down every ```SET``` operation (see [here](https://github.com/thelowsunoverthemoon/BatchArticles/blob/main/HowIMakeGamesInBatchScriptP3.md#environment)). But remember, when ```CMD``` reaches a code block, it expands all of the ```%``` first. So you can delete them as the first thing in your game loop's block:

```Batch
(
    SET "$draw="
    FOR /L %%# in () DO (
        %$draw%
    )
)
```

### With Parameters

Here's where things get interesting. With parameters, there are many methods to do it based on the circumstance. For example, for math, use substitution inside of a ```SET /A```. On the other hand, based on your code / contract, you can choose from arguments first, substitution with a ```FOR /F```, or the other ones.

#### Substitution

If you only have one parameter, you can use string substitution easily. Pick a character that you don't use in the macro, like ```@```, and replace it

```Batch
SET "$square=(@) * (@)"
SET /A "a=%$square:@=5%"
```

Since ```SET /A``` doesn't need an expansion, your contract can even make sure a variable name is defined first, so you don't even need a substitution. For example:

```Batch
SET "$area=area=w * h"
SET /A "w=3, h=4, %$area%"
```

If the macro is for math, Aacini has a nice [way](https://www.dostips.com/forum/viewtopic.php?f=3&t=6744) of naming them like C style functions:

```Batch
SET "rand(x)=(^!RANDOM^! * (x) / 32768 + 1)"
SET /A "dice=%rand(x):x=6% + %rand(x):x=6%"
ECHO You rolled %dice%
```

Batch lets you have parentheses in variable names, so that's just what the variable is called, and this is useful later because it provides a naming system for his later techniques, which will be covered. I have a more complicated example in my game [Prism Song](https://github.com/thelowsunoverthemoon/Games.bat/blob/main/PrismSong/PrismSong.bat) for a rain particle animation where the parameter controls how much rain is on the screen. Note that this doesn't follow my later convention of prefixing ```$```.

```Batch
SET anim[rain]=SET "par[disp]=^!par[disp]^!%col:c=111;207;242%"%\n%
FOR /L %%T in (1, 1, @) DO (%\n%
    SET /A "par[x]=^!RANDOM^!*90/32768+1","par[y]=^!RANDOM^!*19/32768+1"%\n%
    FOR %%S in ("^!par[y]^!;^!par[x]^!") DO (%\n%
        IF "^!lev[bou]^!" == "^!lev[bou]:.%%~S.=^!" (%\n%
            SET "par[disp]=^!par[disp]^!%ESC%[^!par[y]^!;^!par[x]^!H│"%\n%
        ) else (%\n%
            SET "par[disp]=^!par[disp]^!%ESC%[^!par[y]^!;^!par[x]^!H%bk:n=1%\│/"%\n%
        )%\n%
    )%\n%
)
```

Since it's all text, the parameter can be anything, even code:

```Batch
SET $repeat=FOR /L %%N in (1, 1, 3) DO (@)
%$repeat:@=ECHO hi & ECHO bye%
```

What about more parameters? Depending on your code, while you can only do one substitution at a time, but you can put more than one thing in it, and let a ```FOR /F``` split it. For example:

```Batch
SET $add=FOR /F "tokens=1-3" %%1 in ("@") DO SET /A "%%3=%%1 + %%2"
%$add:@=3 4 result%
```

This is a underrated, since it's both fast and simple. The problem is that, if you want variables inside the arguments, you can only use ```!!``` variables if enclosing in ```%%```:

```Batch
SET "a=1"
%$add:@=!a! 4 result%
```

Or if the command is permitted from the table in [Macros in Batch](#macros-in-batch), ```%%``` variables if enclosing in ```!!```:

```Batch
SET "$square=(@) * (@)"
SET "hp=7"
SET /A "a=!$square:@=%hp%!"
```

This works because the substitution only puts the text ```!a!``` into the macro, and it's expanded later when the ```FOR /F``` runs. ```%variables%``` and ```FOR``` variables don't work though, since the first ```%``` ends the substitution. Variables can be expanded inside the macro, of course, but it loses the flexibility of a normal ```CALL``` where it can take in an arbitrary variable construction or value, whereas for these ones you'll have to choose one interface. Here's one that takes in variable names instead of direct values:

```Batch
SET $add=FOR /F "tokens=1-3" %%1 in ("@") DO SET /A "%%3=^!%%1^! + ^!%%2^!"
SET /A "a=1, b=2"
%$add:@=a b result%
```

If your parameters are all numbers and your code permits, we can even combine it with the technique at the top of the script and just substitute the list (here I add optional spacing just for readbility):

```Batch
SET $area=(%\n%
    SET /A "@, area=w * h"%\n%
    ECHO Area is ^^!area^^!%\n%
)
%$area:@= w=5, h=2 %
```

You might think this is useless since you can just ```SET``` the variables beforehand the same way, but this could potentially save a ```SET /A``` (eg if you're using the same variable name right before you don't have to ```SET```, or if you don't even need to ```SET``` at all). You can also do default arguments really easily this way, eg ```SET``` them before in the same ```SET /A```. ```SET /A``` can do it by itself too. Aacini [found](https://www.dostips.com/forum/viewtopic.php?p=57449#p57449) this one

```Batch
SET "high(x,y)=(a=x,y, b=(x,y), a-((a-b)&(a-b>>31)))"
SET /A "result=%high(x,y):x,y=3,8% * 10"
ECHO %result%
```

This gets the bigger number, so it prints 80. Here, we replace ```x,y``` as one piece of text, so it starts with ```a=3,8, b=(3,8)```. In ```SET /A```, ```a=3,8``` is two expressions, ```a=3``` and then a lonely ```8```, so ```a``` is 3. But with parentheses, ```(3,8)``` is one expression, and its value is the last thing in it. So ```b``` is 8. You can check that behaviour out by going on the console and just typing ```SET /A (3, 8)``` for example. Aacini also has this absolutely genius alternative for two parameters, which uses both kinds of expansion

```Batch
SET "high(x,y)=(a=(x), ^!high(y)"
SET "high(y)=b=(y), a-((a-b)&(a-b>>31)))"

SET /A "result=%high(x,y):x=3%:y=8! * 10"
ECHO %result%
```

This looks completely broken. There's a ```%``` that opens and a ```!``` that closes. But if you trace through it it makes sense (each line is the next expansion):

```Batch
SET /A "result=%high(x,y):x=3%:y=8! * 10"
SET /A "result=(a=(3), !high(y):y=8! * 10"
SET /A "result=(a=(3), b=(8), a-((a-b)&(a-b>>31))) * 10"
```

The first half ends with an open ```!high(y)```. So after the ```%``` is expanded, the ```:y=8!``` that's left over is exactly what's missing to finish it. Tangentially, this sort of "broken" construction can make some really neat looking syntactic sugar. For example, if you don't want to make substring syntax more readable:


```Batch
SET ".first=:~0,1^!"
SET ".last=:~-1^!"
SET ".left=:~0,@^!"

SET "name=hello big world"
ECHO !name%.first% !name%.last% !name%.left:@=5%
```

Or Javascript style strings with numbers in it, though this one is less foreign since it just closes a ```SET``` quote.

```Batch
SET "{=" ^& SET /A "_="
SET "}=" ^& SET "s=^!s^!^!_^!"

SET "gold=7"
SET "s=You have %{%gold * 2%}% coins"
ECHO !s!
```

Can we do this for 3 parameters? After ```:y=3```, we need something that closes the ```!``` and opens a new one. Since ```%``` is expanded first, that can just be another macro:

```Batch
SET "cube(x,y,z)=(a=(x), ^!cube(y)"
SET "cube(y)=b=(y), "
SET "cube(z)=^!^!cube(end)"
SET "cube(end)=c=(z), a * b * c)"

SET /A "size=%cube(x,y,z):x=5%:y=3%cube(z)%:z=4! + 1"
ECHO %size%
```

This prints 61. Again, each line is the next expansion:

```Batch
SET /A "size=%cube(x,y,z):x=5%:y=3%cube(z)%:z=4! + 1"
SET /A "size=(a=(5), !cube(y):y=3!!cube(end):z=4! + 1"
SET /A "size=(a=(5), b=(3), c=(4), a * b * c) + 1"
```

The first ```!``` in ```%cube(z)%``` finishes ```y```, and the second one is the new open one for ```z```. You can keep going like this for more parameters, but each one needs two more variables. Also be careful with the names, eg if you call it ```box```, then ```:x=5``` replaces the ```x``` in the name too. There's also a shorter way. Instead of one substitution for each parameter, put all of them in the same one, and use ```!``` to get rid of the ones you don't want:

```Batch
SET "$greet=ECHO Hello @^!, you have ^!@ coins. Bye @^!"
%$greet:@=Tom!15%
```

This prints ```Hello Tom, you have 15 coins. Bye Tom```. After the first expansion, it's

```Batch
ECHO Hello Tom!15!, you have !Tom!15 coins. Bye Tom!15!
```

```!15!``` and ```!Tom!``` are variables that don't exist, so they just disappear. Thus, ```@!``` is the first parameter, and ```!@``` is the second. The downside is that you have to write the values directly, since a ```!variable!``` has a ```!``` in it. In ```SET /A``` you don't have that problem, since it can read variables by their name. And since ```a=x,y,z``` already gets the first number and ```(x,y,z)``` the last, we only need the ```!``` for the middle one, so we get 3 parameters:

```Batch
SET "volume(x,y,z)=((a=x,y,z, a) * (1^!x,y,z^!) * (x,y,z))"
SET /A "size=%volume(x,y,z):x,y,z=2!,3!,4% + 1"
ECHO %size%
```

This prints 25. Here's what each part turns into:

```Batch
(a=2!,3!,4, a)   ->  (a=2,4, a)   ->  2
(1!2!,3!,4!)     ->  (1,3)        ->  3
(2!,3!,4)        ->  (2,4)        ->  4
```

The ```1``` is only there so that there's something before the ```,```. You can use variables and math too, eg ```x,y,z=w!,h + 1!,d```. There's also an extremely ugly way to have more than 2 non-named parameters with substitution (but again I would not recommend, just substitute the actual assignments like ```@=w=1, h=2```), for example with 3 arguments:

```Batch
SET ",=), _3=_2, _2=_1, _1=("
SET "volume(x,y,z)=(_1=(x,y,z), _3 * _2 * _1)"

SET /A "size=!volume(x,y,z):x,y,z=2%,%3%,%4! + 1"
ECHO %size%
```
This prints 25. The ```%,%``` are expanded first, and then the ```!``` puts all of it in the function. So it's

```Batch
(_1=(2), _3=_2, _2=_1, _1=(3), _3=_2, _2=_1, _1=(4), _3 * _2 * _1) + 1
```

Every ```%,%``` finishes the current number, moves all of them over by one, and starts the next one. If your numbers are small, you can even pack them into one variable with bitshifting

```Batch
SET ";=))<<10|("
SET "volume(x,y,z)=(_=(((x,y,z), (_>>20) * (_>>10&1023) * (_&1023))"

SET /A "size=!volume(x,y,z):x,y,z=2%;%3%;%4!"
ECHO %size%
```

You can even use ```FOR``` [modifiers](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/for) to separate arguments. For example, ```%%~nA``` gives you the name of a file, and ```%%~xA``` gives you the extension. It doesn't matter if the file exists. So you can use them to split a parameter at the ```.```

```Batch
SET $greet=FOR %%A in ("@") DO ECHO %%~nA and %%~xA
%$greet:@=hello.world%
```

But don't actually use this, since ```CMD``` thinks it's a file, it uses extra Windows API calls to look for the file, so do not do this. It's just something interesting. Finally, if you're feeling fancy, you can cut the macro into pieces so each can have an independent variable:

```Batch
SET "$clamp=(v=@"
SET "$from=, lo=@"
SET "$to=, hi=@, v+=(lo-v)&(v-lo>>31), v-=(v-hi)&(hi-v>>31))"

SET "hp=130"
SET /A "hp=%$clamp:@=hp - 5%%$from:@=0%%$to:@=100%"
ECHO %hp%
```

At the end of the day ```FOR /F``` for multiple arguments for substitution is the most flexible and usually the fastest. But again, it depends on the situation.

#### Two Loops

What if you want it to have the same flexible interface as ```CALL```, eg ```%$show% %hello% !world.%num%!```? The problem is that the arguments come after the macro, and the macro is just text. When it runs, the arguments haven't been reached yet. User jeb [came up with a way](https://www.dostips.com/forum/viewtopic.php?f=3&t=2518) to put the arguments at the end. After some improvements by other people in the thread, it looks like this

```Batch
SET $show=FOR %%N in (1, 2) DO IF "%%N" == "2" (%\n%
    FOR /F "tokens=1,2" %%1 in ("^!args^!") DO (%\n%
        ECHO first: %%1, second: %%2%\n%
    )%\n%
) else SET args=

%$show% hello world
```

Look at the end of the macro. It's ```SET args=```, so whatever you write after the macro becomes a part of that ```SET```. Then, the loop runs twice. The first time, ```%%N``` is 1, so it runs the ```else```, which saves the arguments. The second time, it runs the actual macro, and now ```!args!``` is there. Eg, expanded, it looks like this when it runs:

```Batch
FOR %%N in (1, 2) DO IF "%%N" == "2" (
    FOR /F "tokens=1,2" %%1 in ("!args!") DO (
        ECHO first: %%1, second: %%2
    )
) else SET args=hello world
```

This is the standard way, and it's what you'll see in most scripts. You need Delayed Expansion for it, because of ```!args!```. If you want a macro that also works when it's off, see this [thread](https://www.dostips.com/forum/viewtopic.php?f=3&t=10983) or [Dynamic Delayed Expansion](#dynamic-delayed-expansion) which is based on it. You don't have to end it with something other than ```SET args=```. For example, with ```SET /A```, you can get named parameters with default values

```Batch
SET $box=FOR %%N in (1, 2) DO IF "%%N" == "2" (%\n%
    ECHO Box at ^^!x^^!, ^^!y^^! with size ^^!w^^! x ^^!h^^!%\n%
) else SET /A x=1, y=1, w=10, h=3,

%$box% x=2, w=5 * 4
%$box% y=7
```

Which prints

```
Box at 2, 1 with size 20 x 3
Box at 1, 7 with size 10 x 3
```

#### Arguments First

The two loops are only there because the arguments come last. So what if they come first? dbenham's original version did the same thing, all you need is to cut a ```FOR /F``` in half

```Batch
SET $with=FOR /F "eol= tokens=1-9" %%1 in ("
SET $add=^") DO SET /A "%%3=%%1 + %%2"

%$with% 3 4 result %$add%
```
There's no loop, no ```IF```, and no ```args``` variable, so it's much simpler. The only downside is that it's more cumbersome to use. The ```eol= ``` is there since ```FOR /F``` skips lines that start with ```;``` by default. And the first quote is escaped as ```^"```, otherwise ```CMD``` thinks that everything after it is inside quotes, and all of your escaping is backwards. So this by itself isn't that useful. However, this method of construction allows to emulate functional programming. For example, if a macro is the second half of a ```FOR /F```, it can also end with the first half of the next one. So the result goes straight into the next macro:

```Batch
SET $add=^") DO SET /A "_=%%1 + %%2" ^& !$with!^^!_^^!
SET $mul=^") DO SET /A "_=%%1 * %%2" ^& !$with!^^!_^^!
SET $do=^") DO

%$with% 3 4 %$add% 10 %$mul% %$do% ECHO %%1
```

This is ```(3 + 4) * 10```, so it prints 70. ```$add``` leaves 7 as the first argument of whatever is next, so ```$mul``` gets ```7 10```. ```$do``` is the end of the chain, and after it you can put any command, with the result in ```%%1```. If you've ever used a functional language, it's like the pipe operator, for example, in Elixir

```Elixir
3 |> add(4) |> mul(10) |> IO.puts()
```

If you think of each macro as a function that takes in a value and gives a value to the next one, then a lot of functional programming works in Batch. For example, map and filter:

```Batch
SET $range=^") DO FOR /L %%N in (%%1, 1, %%2) DO !$with!%%N

SET $map=^") DO SET /A "_=
SET $next=^" ^& !$with!^^!_^^!

SET $filter=^") DO IF
SET $pass=!$with!%%1

%$with% 1 10 %$range% %$map% %%1 * %%1 %$next% %$filter% %%1 GTR 50 %$pass% %$do% ECHO %%1
```

This takes the numbers from 1 to 10, squares them, only keeps the ones that are greater than 50, and prints ```64```, ```81``` and ```100```. Since they're all variables, you can also compose them, eg:

```Batch
SET $square=!$map! %%1 * %%1 !$next!
SET $big=!$filter! %%1 GTR 50 !$pass!

%$with% 1 10 %$range% %$square% %$big% %$do% ECHO %%1
```

## Loading Macros

Escaping and all the special rules of macros means it's easy to hit a weird error and just be stuck on it. So we can go one abstraction layer up, and just generate the macros from so format.

### From File

Instead of using ```SET```, we can use write it as normal text somewhere in your file, then read it at the start with ```FINDSTR``` and save it. This is similar to the techniques of using ```FINDSTR``` or ```FIND``` to find lines of bytes in the file, and using ```CERTUTIL``` to decode it into an ```exe```. This idea is from T3RRY's [AutoMacro](https://www.dostips.com/forum/viewtopic.php?p=70190), which is this, but much more expansive, eg options for arguments, comments, and macros that depend on each other.


```Batch
@ECHO OFF
SETLOCAL DISABLEDELAYEDEXPANSION
FOR /F "tokens=1,2* delims=:" %%A in ('FINDSTR /N "^$box:" "%~f0"') DO (
    SET "$box[%%A]=%%C"
)
SETLOCAL ENABLEDELAYEDEXPANSION
(SET LF=^
%= an empty line =%
)
SET "body="
FOR /F "tokens=1* delims==" %%A in ('SET $box[') DO (
    SET "body=!body!!%%A!!LF!"
)
SET $box=FOR %%N in (1, 2) DO IF "%%N" == "2" (!LF!!body!) else SET args=

%$box% hello there

PAUSE
EXIT /B

$box:ECHO +------+ ^& ^| 100%
$box:FOR %A in (1, 2) DO (
$box:    ECHO %A !args!
$box:)
```

```FINDSTR``` finds each line that starts with ```$box:```. ```/N``` adds the line number, so each line gets its own variable. Then they're joined together with a line feed in between. The first loop has Delayed Expansion off, or else each ```!``` would disappear. There's no ```%\n%```, and no ```^^!```. You write it exactly like you would in the command line, which is why it's ```%A``` and not ```%%A```. The downside is that you lose the dynamic part. Since the text is never parsed, a ```%variable%``` in it is never expanded, so you can't put your screen width or another macro in it anymore.

### From Function

The previous technique used a special construction, and the code is still "macro" code just you don't need to escape it. But what happens if you want to just write normal code? Eg this function:

```Batch
:MAX <a> <b> <return>
IF %~1 GTR %~2 (
    SET "%~3=%~1"
) else (
    SET "%~3=%~2"
)
GOTO :EOF
```

In a function, ```%~1``` is the first argument, without quotes. But let's say that this text was in a macro. Then ```%~1``` isn't an argument, since the ```%``` expansion is already over. So if there's a ```FOR``` variable called ```%1```, then ```%~1``` is that variable, without quotes. So, if we name our ```FOR``` variables ```%%0``` to ```%%9```, the text of a function is already a working macro. We don't have to change anything. All we need is something that reads the function from the file, and puts the two loops around it

```Batch
@ECHO OFF
SETLOCAL ENABLEDELAYEDEXPANSION
CALL :INLINE MAX LENGTH

CALL :MAX 5 12 result
ECHO !result!

%$MAX% 5 12 result
ECHO !result!

SET "text=hello there world"
%$LENGTH% text size
ECHO !size!

PAUSE
EXIT /B

:MAX <a> <b> <return>
IF %~1 GTR %~2 (
    SET "%~3=%~1"
) else (
    SET "%~3=%~2"
)
GOTO :EOF

:LENGTH <variable> <return>
SET "rest=#!%~1!"
SET "%~2=0"
FOR %%N in (4096, 2048, 1024, 512, 256, 128, 64, 32, 16, 8, 4, 2, 1) DO (
    IF not "!rest:~%%N,1!" == "" (
        SET /A "%~2+=%%N"
        SET "rest=!rest:~%%N!"
    )
)
GOTO :EOF

:INLINE <functions>
(SET LF=^
%= an empty line =%
)
SET "names= %* "
SET "name="

<"%~f0" (
    FOR /L %%L in (1, 1, 2000) DO IF not "!names!" == " " (
        SET "line="
        SET /P "line="
        IF defined line (
            IF not defined name (
                IF "!line:~0,1!" == ":" (
                    FOR /F "tokens=1 delims=: " %%F in ("!line!") DO (
                        IF not "!names: %%F =!" == "!names!" (
                            SET "name=%%F"
                            SET "body="
                        )
                    )
                )
            ) else (
                IF "!line!" == "GOTO :EOF" (
                    FOR %%F in (!name!) DO (
                        SET $%%F=FOR %%N in (1, 2^) DO IF "%%N" == "2" (FOR /F "tokens=1-10" %%0 in (":%%F ^!args^!"^) DO (!LF!!body!^)^) else SET args=
                        SET "names=!names: %%F = !"
                    )
                    SET "name="
                ) else (
                    SET "body=!body!!line:%%%%=%%!!LF!"
                )
            )
        )
    )
)
GOTO :EOF
```

This prints ```12```, ```12``` and ```17```. ```CALL :INLINE MAX LENGTH``` makes ```$MAX``` and ```$LENGTH``` from the functions with those names. After that, you can just change ```CALL :MAX``` to ```%$MAX%```, and you're done. Everything is the same, and you can still ```CALL``` it like before. It reads its own file with ```SET /P``` instead of ```FINDSTR```. It can't have a ```GOTO``` or a label in it though since that's how the script knows the function ends, and it must end with ```GOTO :EOF```, eg an ```EXIT /B``` in the middle would leave your main script, but you can adjust this code to be more flexible. You can't use ```%variables%```, ```%*``` or ```SHIFT``` either, so use ```!variables!``` instead.

## Metaprogramming

In my opinion metaprogramming is one of the most powerful aspects of Batch Script because everything is text, so you can observe the state of your own code. This is especially true with macros, because the hard part, getting it into text that you can manipulate, is already done. Thus, you can apply a variety of metaprogramming techniques to macros.

### Code Generation

This is a simplified version of T3RRY's sprite [script](https://discord.com/channels/288498150145261568/1587022671047172127). Since a macro is just text, you can also build one with a loop. Let's say you have 30 sprites, and you want to draw them all with a single ```ECHO```. Normally, you'd have a ```FOR /L``` that goes through each sprite every frame. Instead, run that loop once at the start, and have it write the code

```Batch
SET "$draw=ECHO "
FOR /L %%N in (1, 1, 30) DO (
    SET "$draw=!$draw!%\E%[^!y[%%N]^!;^!x[%%N]^!H^!sprite[%%N]^!"
)
```

Assuming that ```\E``` is the escape character, ```$draw``` is now

```Batch
ECHO ESC[!y[1]!;!x[1]!H!sprite[1]!ESC[!y[2]!;!x[2]!H!sprite[2]!...
```

Notice the difference between ```!$draw!```, which is expanded now since we're adding to it, and ```^!y[%%N]^!```, which is saved for later. So in the game loop, there's only ```%$draw%```. This is just a fancier form of loop unrolling.

```Batch
SET "$move=SET /A _=0"
FOR /L %%N in (1, 1, 30) DO (
    SET "$move=!$move!, x[%%N]+=v[%%N]"
)
```

Here's another example, this time of adding to an arbitrary macro. Let's say you want to know how many times each macro is used. Instead of editing all of them, you can prepend in to a loop:

```Batch
FOR %%M in ($jump, $move) DO (
    SET "%%M=SET /A calls[%%M]+=1 & !%%M!"
)
```

This puts a counter in front of each macro, and the rest of it stays the same. You still use them like before, even the ones with arguments, since the end of the macro is still the end. When you're done, ```SET calls[``` shows you

```
calls[$jump]=5
calls[$move]=4
```


### Dynamic Delayed Expansion

This topic is from the [DosTips thread](https://www.dostips.com/forum/viewtopic.php?f=3&t=10983) by jeb. Most macros need Delayed Expansion. But what if you're writing a macro for other people, and you don't know if they have it on? You could always put a ```SETLOCAL ENABLEDELAYEDEXPANSION``` in it, but ```SETLOCAL``` copies the entire environment, so it's quite slow, so we want the macro to check if it's on, and only use ```SETLOCAL``` if it isn't.

How do you check? With ```!!```, since if Delayed Expansion is on, it's an empty variable, so it disappears. If it's off, it's just two characters. That's why we loop through the possible ```!``` to make sure that, in any environment, we can accurately detect it. The problem is that once the macro has turned it on, you can't check anymore, but you still need to know if you have to use ```ENDLOCAL``` at the end. So you have to save the answer somewhere, and a ```FOR``` variable is perfect for that. The original idea by jeb was:

```Batch
FOR /F %%! in ("! ^! ^^^!") DO ^
SET $show=FOR /F "tokens=2" %%E in ("%%!%%! D """) DO FOR %%N in (1 2) DO IF %%N == 2 (%\n%
    ECHO(%%!args:~1%%!%\n%
    FOR %%E in (%%~E) DO ENDLOCAL%\n%
) ELSE (FOR %%E in (%%~E) DO SETLOCAL EnableDelayedExpansion)^&SET args=
```

The ```FOR /F``` takes the second word of ```!! D ""```. With delayed expansion off, that's ```D```. With it on, the ```!!``` disappears, so it's ```""```. I thought of a fun solution:

```Batch
FOR /F %%! in ("! ^! ^^^!") DO ^
SET $show=FOR %%N in (1 2) DO IF %%N == 2 FOR /F "tokens=2-7" %%1 in ("%%!%%! SET REM ENABLEDELAYEDEXPANSION END REM LOCAL") DO (%\n%
    %%1%%6 %%3%\n%
    ECHO(%%!args:~1%%!%\n%
    %%4%%6%\n%
) ELSE SET args=
```

With delayed expansion off, ```!!``` is the first word, so ```%%1``` to ```%%6``` are ```SET REM ENABLEDELAYEDEXPANSION END REM LOCAL```. That makes ```%%1%%6 %%3``` into ```SETLOCAL ENABLEDELAYEDEXPANSION```, and ```%%4%%6``` into ```ENDLOCAL```. With it on, ```!!``` disappears and everything shifts by one, so ```%%1``` is ```REM```, ```%%4``` is ```REM```, and ```%%6``` is empty. The lines become ```REM END``` and ```REM```, which do nothing. aGerman simplified it to:

```Batch
FOR /F %%! in ("! ^! ^^^!") DO ^
SET $show=FOR %%N in (1 2) DO IF %%N == 2 FOR /F "tokens=2" %%? in ("%%!%%! "" REM=") DO (%\n%
    %%~?SETLOCAL EnableDelayedExpansion%\n%
    ECHO(%%!args:~1%%!%\n%
    %%~?ENDLOCAL%\n%
) ELSE SET args=
```

While this is very elegant, it's actually slower (including mine) because the command names come from a FOR variable. Thus, the fastest way by aGerman is to do this, and also the most basic in hindsight:


```Batch
FOR /F %%! in ("! ^! ^^^!") DO ^
SET $show=FOR /F "tokens=2" %%1 in ("%%!%%! 1 0") DO FOR %%N in (1 2) DO IF %%N == 2 (%\n%
    ECHO(%%!args:~1%%!%\n%
    IF %%1 == 1 ENDLOCAL%\n%
) ELSE (IF %%1 == 1 SETLOCAL EnableDelayedExpansion)^&SET args=
```

## Credits

Credits to jeb, dbenham, and more for creating the macro techniques. Credits to aGerman and T3RRY for their ideas used in this intro.
