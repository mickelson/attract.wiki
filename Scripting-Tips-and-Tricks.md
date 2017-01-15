This is a collection of code snippets or tricks that have been learned to ease scripting:

#Using Tables
Tables in squirrel are super handy.. you can store multiple values in a single object, similar to an array - but using named references. This is helpful when creating layouts because you can store your layout configurations or other values in a single table and reference it within your code:

```
  local myConfig = {
    color = [ 0, 200, 0 ],
    text = "A saved value"
  }

  local myText = fe.add_text(myConfig.text, 0, 0, fe.layout.width, 20)
  myText.set_rgb(myConfig.color[0],myConfig.color[1],myConfig.color[2])
```
You can use single named values with an equals sign, but if you want to use numbers or spaces in variable names, you'll need to use quotes with a colon to store those in a table:
```
 local config = { "my variable": value }
```

You can use this to make supporting multiple aspect ratios much easier!
```
   local aspect = "4x3"  //make this a config option!
   local config = {
      "4x3": {
         "text1": { msg = "[Title]", x = 0, y = 0, width = fe.layout.width, height = 20 }
      }
   }
   local text1 = fe.add_text(config[aspect].text1.msg, config[aspect].text1.x, config[aspect].text1.y, config[aspect].text1.width, config[aspect].text1.height)
```

#setProps function
To make setting multiple props on objects even easier, use this setProps function:
```
//set properties on any object
::setProps <- function(target, props) {
    foreach( key, val in props )
        try {
            target[key] = val
        } catch(e) { "error setting property: " + key }
}
```
This function will attempt to set all properties in a given table on an object, so you can do this:
```
local config = { x = 0, y = 0, width = fe.layout.width, height = 20 }
local text1 = fe.add_text("", -1, -1, 1, 1)
 setProps(text1, config)
```
We just created a text offscreen, then set all the properties for it at once. We made the setProps function a global value so it can be accessed from other scripts...

#Global (Root table) Values
You may be familiar with local values to initialize a variable, but these only make your variable available in the local environment (aka - that script file). If you need variables to be available when other .nut files are called, you can register them in the 'root' table, using double colons:

```
::myGlobals <- {
  myValue = 1
}
```
Funny thing is - EVERYTHING in squirrel - is stored in one big table. The fe variable is stored in the root table, which is why you have access to it from all scripts. Note the arrow-dash, which 'pushes' your value into the root table.

HOWEVER, keep in mind that the global variables are shared - so you might run into naming conflicts with other modules or scripts that you are including, which could cause errors in your layout.
