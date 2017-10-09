# Password

This class is for hashing passwords and verifying passwords. It's a class under the class `hasher`.

## CarePackage.hasher.password.make(password, salt=None, saltSpecific=False)

`password` is a string. Name is self explanatory.

`salt` is the salt that will be used. If `saltSpecific` is `False`, then it will generate it's own salt. Leave blank if you are making a new account. 

`saltSpecific` is if you need a specific salt. Leave `False` if making an account, leave `True` if verifying an account.

Returns a list of the salt and a hashed password.

`return [str(password, "UTF-8"), str(salt, "UTF-8")]`

## CarePackage.hasher.password.save(username, password)

`username` is a string, self explanatory.

`password` is a unhashed password.

Uses `make` to record hashed passwords and salts.

## CarePackage.hasher.password.checkAccount(username)

`username` is a string.

Checks if an account exists. Returns a bool.

`return os.path.isfile("passwords/"+username+".txt")`

## CarePackage.hasher.password.login(username, password)

`username` is a string.

`password` is the unsalted password.

Checks if password attempt matches the password that has been recorded. Returns a bool.

`return passfile.read() == check`