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
      * [SET /A](#set-a)
      * [FOR Modifiers](#for-modifiers)
      * [Two Loops](#two-loops)
      * [Arguments First](#arguments-first)
* [Macro Generation](#macro-generation)
     * [From File](#from-file)
     * [From Function](#from-function)
* [Metaprogramming](#metaprogramming)
     * [Dynamic Delayed Expansion](#dynamic-delayed-expansion)
     * [Macro Manipulation](#macro-manipulation)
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

## Metaprogramming

talk abt the strenghts of codegen n batch, everyghig nis text etc
