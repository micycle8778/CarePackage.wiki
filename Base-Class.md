# Base

All of these functions aren't in a class.

`CarePackage.[FUNCTION]()`

## CarePackage.rainbow(text, bold=True)
`text` must be a string

`bold` is if the printed string will be bold. Looks better bold tbh.

Returns desired text in random colors

## CarePackage.addData(adding, file="save", append=True)
`adding` is the text or list you want to add to a file.

`file` is the file you want to add text too.

`append` is a boolean determining if you want to add something to a file or create a new file.

If `append=True`, then make `adding` a string.

If `append=False`, then make `adding` a list.

This function saves data to a file. Perfect for saving variables for a game or other reasons.

## CarePackage.loadData(file="save")
`file` is the file you want to load

Loads data line by line. Returns a list of your variables as strings.

## CarePackage.menu(choices, message="What is your choice? ")
`choices` is the options the user will see

Make sure `choices` is a list!

`message` is the message the user will see under the list!

Make sure `message` is a string!

Perfect for making menus!

Example:

`CarePackage.menu(["Say Hello", 'Wave", "Ignore"], message="A stranger suddenly appears!")`

    1. Say Hello

    2. Wave

    3. Ignore

    A stranger suddenly appears!

## CarePackage.style(text, bold=False, fg)

`text` is the string that will be styled

`bold` is a bool that determines if the returned string is bold

`fg` is the color of the text

Accepted `fg` values: red, pink, yellow, blue, green, grey

You can add your own colors by inputting this line: `CarePackage.color["COLORNAME"] = "ASCI ESCAPE CODE"` This also works with bg escape codes.

Returns a styled string

## CarePackage.cmd(pipe=False, command)

`pipe` is a bool. If set to `True`, it will return the output of the command. Otherwise, it will run the command.

`command` is a string that is the command... Self explanatory.

Runs a command.