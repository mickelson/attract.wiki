#About Squirrel
[Squirrel](http://www.squirrel-lang.org/) is the scripting language built into Attract-Mode which allows users to extend the functionality of the frontend.

You can view some of the scripts used in the following folders on your Attract-Mode installation:
```
modules/
plugins/
layouts/
```
Some are contained in folders, but each of them use text files with the .nut extension which uses the Squirrel language format.

#Getting Started
It's helpful to have some basic programming understanding, but isn't required. Since Squirrel is a programming language it has its own syntax in regards to variables, functions, objects and classes. We'll try to keep things simple here, but you can learn more about Squirrel at these links:

[Squirrel 3.0 Reference Manual](http://www.squirrel-lang.org/doc/squirrel3.html)  
[Squirrel 3.0 Standard Library Manual](http://www.squirrel-lang.org/doc/sqstdlib3.html)

##Squirrel Syntax
###Variables
A variable is a way to store a value or a reference to something in your script.
```
    local myInteger = 100;
    ::myString = "This is global";
```
A variable can be an **integer** (negative or positive number), a **float** (decimal number) a **string** (text), a **boolean** (true/false), **arrays** and **tables** (multiple values), **functions** (mini-script) or an instance to a **class** (a reference to an object). 

Variable names should be short but understandable - usually with a lowercase first letter and uppercase for additional words or use all lowercase with an underscore (_) to separate words. There can be no spaces or most special characters.

Variables can be stored **local** to the script, or stored in the Squirrel *root* table using :: in front of the variable name to be access globally from any script.

Note that each variable line ends with a semi-colon as with most programming languages.  

###Functions
A function is a way to separate a block of code that performs a certain function. You might make a 'debug' function that prints some text:  
```
function debug( text )
{
    print( "Debug: " + text + "\n" );
    return true;
}
```
Functions can then be *called* anywhere else in the script, meaning you don't have to keep re-writing the code. 

Functions can include variables that are passed to it allowing it to perform calculations. If desired, you can *return* a value from your function which can then be *assigned* to a variable.

A function can be on a single line, but is sometimes better to span across multiple lines for readability. A function does not have to have the semi-colon at the end of it.

Squirrel provides many useful built-in functions, for example the print( str ) function used above.

###Tables
To store multiple values within a single variable, you can use what Squirrel calls a *table*.
```
local myTable = {
  firstValue: "This is the first value",
  secondValue: 100
}
```
A table begins with the opening curly brace and ends with the closing curly brace. Each item you include in the table will be a variable name, followed by a colon, then the variables value. If you include more than one variable, each one should be separated with a comma.

A table can be on a single line, but is sometimes better to span across multiple lines for readability. A table  does not have to have the semi-colon at the end of it.

##Frontend Binding
To interact with Attract-Mode from a Squirrel script, an **fe** *table* is made accessible to you in any .nut file you create. A table contains variables and functions that will be useful to you. For example, if you want to know the directory your script or layout is running from:
```
print( fe.script_dir + "\n" );
```
A full list of the functions and variables that can be found using **fe** can be seen at:
[Layout and Plugin Programming Reference](https://github.com/mickelson/attract/blob/master/Layouts.md)

We will use the *fe* table as we go on, so you can reference that if you want to know more about a certain variable or function we use.

#Layouts
*Coming Soon*

#Plugins
*Coming Soon*

##Modules
*Coming Soon*
