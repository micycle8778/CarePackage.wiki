Welcome to the CarePackage wiki! This place will define every function and class for you.

# Base

## CarePackage.rainbow(text, nl=True, bold=True)
**This function requires click to be installed**

`text` must be a string

`nl` is if the string will display the next printed text on a new line

`bold` is if the printed string will be bold. Looks better bold tbh.

Prints desired test in random colors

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