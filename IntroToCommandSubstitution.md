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

I like to call this "command substitution", since you're substituting commands instead of strings using the same syntax of [string substitution](https://ss64.com/nt/syntax-replace.html).

## Table of Contents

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

### The First Piece

The oldest version of this is to get everything before the first delimiter.

```Batch
SET "list=apple,banana,cherry"
SET "head=%list:,=" & REM."%"
ECHO %head%
```

It's easier to see if you write it out

```Batch
SET "head=apple" & REM."banana" & REM."cherry"
```

```REM``` makes the rest of the line a comment, so only the first ```SET``` is run. The replacement starts with a ```"``` to close the ```SET "head=```, and ends with an open one, since the last ```"``` on the line has to close something. 

### The Last Piece

What if we use another ```SET``` instead of the ```REM```?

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
