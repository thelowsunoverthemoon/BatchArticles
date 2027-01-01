## Introduction

This technique was discovered by user SpongeBelly and developed by Aacini in these DOStips threads [here](https://www.dostips.com/forum/viewtopic.php?f=3&t=6429) and [here](https://www.dostips.com/forum/viewtopic.php?f=3&t=6744). In the [macro](https://github.com/thelowsunoverthemoon/BatchArticles/blob/main/IntroToMacros.md) article, we put code in a variable. This time, we're putting code in the string substitution of a variable. For example, this prints every item in a list, without a ```FOR``` loop

```Batch
SET "list=apple,banana,cherry"
ECHO %list:,= & ECHO %
```
Outputs:
```
apple
banana
cherry
```

I like to call this "command substitution", since you're substituting commands instead of strings using the same syntax of [string substitution](https://ss64.com/nt/syntax-replace.html). Just a note, when working on these, it's way easier to debug by turning ```@ECHO ON``` and also ```ECHO``` the string so you can see what's actually happening. Since it typically contains special characters like ```&``` you can just ```ECHO``` it in quotes so you don't have to manually escape eg ```ECHO "%list:,= & ECHO %"```.

## Table of Contents
* [How Does it Work?](#how-does-it-work)
    * [Motivation](#motivation)
* [Basics](#basics)
    * [Splitting a String](#splitting-a-string)
    * [Running Code on Each Item](#running-code-on-each-item)
    * [Leaving Early](#leaving-early)
    * [Several Variables at Once](#several-variables-at-once)
* [Advanced](#advanced)
    * [SET /A](#set-a)
    * [Multiple Lists](#multiple-lists)
    * [Multithreading](#multithreading)
* [Overall](#overall)
      
## How Does it Work?

Normal string substitution looks like this

```Batch
SET "list=apple,banana,cherry"
ECHO %list:,= and %
```

Every ```,``` is replaced with ``` and ```, so it prints ```apple and banana and cherry```. ```CMD``` expands the ```%variables%``` first, and only after that does it look at the line to see which commands are in it. So instead of replacing just the text, you can replace it with commands. The trick is to remember that everything in Batch is just text, and that it "executes" after expanding ```%%``` variables, so think of the overall string after that expansion.

```Batch
SET "list=apple,banana,cherry"
ECHO %list:,= & ECHO %
```

Becomes:

```Batch
ECHO apple & ECHO banana & ECHO cherry
```

which is just three normal commands. It's basically like loop unrolling. This also means that it doesn't work with ```!list:,= & ECHO !```. Those are expanded after ```CMD``` has already split up the line.

### Motivation

This portion is based on SpongeBelly's post above. Let's say you want to get the last part of string, based on delimiters. For example, given a list:

```Batch
SET "list=apple,banana,cherry"
```

I want to get "cherry". Well, to get everything BUT the first part (```banana, cherry```), it's quite easy (and tangentially, not a very well known trick):

```Batch
ECHO %list:*,=%
```

And to get only the first part is also quite easy, but uglier:

```Batch
SET "head=%list:,=" & REM."%"
ECHO %head%
```

It's easier to see how this works if you write it out:

```Batch
SET "head=apple" & REM."banana" & REM."cherry"
```

```REM``` makes the rest of the line a comment, so only the first ```SET``` is run. The replacement starts with a ```"``` to close the ```SET "head=```, and ends with an open one, since the last ```"``` on the line has to close something. But, what if we use another ```SET``` instead of the ```REM```?

```Batch
SET "list=apple,banana,cherry"
SET "tail=%list:,=" & SET "tail=%"
ECHO %tail%
```

It becomes

```Batch
SET "tail=apple" & SET "tail=banana" & SET "tail=cherry"
```

So this gets the last piece, ```cherry```.


## Basics


### Splitting a String

This is taken directly from Aacini:

```Batch
SET "list=apple,banana,cherry"
SET "i=1"
SET "item[!i!]=%list:,=" & SET /A "i+=1" & SET "item[!i!]=%"
SET item[
```
Outputs:
```
item[1]=apple
item[2]=banana
item[3]=cherry
```

Written out, it's:

```Batch
SET "item[!i!]=apple"
SET /A "i+=1"
SET "item[!i!]=banana"
SET /A "i+=1"
SET "item[!i!]=cherry"
```

There are two nice things about this compared to a ```FOR```. It splits at only the comma, while ```FOR %%A in (%list%)``` also splits at spaces, ```;``` and ```=```. As well, a ```FOR``` thinks that ```*``` and ```?``` are file names, so it looks for those files instead of giving you the text, and ```what?``` just disappears if there aren't any. Here it's only text.

### Running Code on Each Item

The last piece never has anything after it, so the code in the middle doesn't run for it. The easiest way to fix this is to add one more delimiter at the end

```Batch
SET "list=3,8,5,12,"
SET "out="
SET "n=%list:,=" & SET /A "n*=n" & SET "out=!out! !n!" & SET "n=%"
ECHO %out%
```

This prints ``` 9 64 25 144```. So the pattern is always ```SET "n=%list:,="```, then your code, then ```SET "n=%"```. If you have an ```IF```, put it in parentheses

```Batch
SET "list=3,8,5,12,"
SET "out="
SET "n=%list:,=" & (IF !n! GTR 4 SET "out=!out! !n!") & SET "n=%"
ECHO %out%
```

which only keeps the ones that are bigger than 4, ``` 8 5 12```.

### Leaving Early

So what happens without the parentheses? Then everything after the ```IF``` on that line belongs to the ```IF```, including all of the ```&```s. So when it's false, the entire rest of the line is skipped. This finds the first number that's bigger than 20

```Batch
SET "list=5,8,13,21,34,55"
SET "n=%list:,=" & IF !n! LEQ 20 SET "n=%"
ECHO %n%
```

```Batch
SET "n=5" & IF !n! LEQ 20 SET "n=8" & IF !n! LEQ 20 SET "n=13" & IF !n! LEQ 20 SET "n=21" & IF !n! LEQ 20 SET "n=34" & IF ...
```

Each item is inside the ```IF``` of the one before, so as long as it's true, it keeps going. When it gets to 21, it stops.

### Several Variables at Once

Let's say you want to split a version number, but with real names instead of an array. This one is [also by Aacini](https://www.dostips.com/forum/viewtopic.php?p=65745#p65745)

```Batch
SET "version=1.0.2.25"
SET "major=%version:.=" & SET "minor=!revision!" & SET "revision=!build!" & SET "build=%"
ECHO %major% %minor% %revision% %build%
```

Only ```major``` and ```build``` are actually set from the string. Each time, the new piece goes in ```build```, and everything else moves over by one. So after 3 dots, the ```0``` has moved all the way to ```minor```. But honestly, for this, just use a ```FOR /F "tokens=1-4 delims=."```, this is just an clever technique that serves as inspiration.
