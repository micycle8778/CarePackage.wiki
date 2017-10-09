# Hasher

This class is about hashing. You might notice that some of the names are trying to avoid the `hash` built in function.

## CarePackage.hasher.hashing(data)

`data` is the data you want to hash. Make sure it's a string

Good for hashing files and strings. If you want to hash a file, read the file into the variable e.g.

`CarePackage.hasher.hashing(file.read())`

Returns a dictionary.

`return {"md5":hashlib.md5(bytes(data, "UTF-8")).hexdigest(), "sha1":hashlib.sha1(bytes(data, "UTF-8")).hexdigest(), "sha256":hashlib.sha256(bytes(data, "UTF-8")).hexdigest(), "sha512":hashlib.sha512(bytes(data, "UTF-8")).hexdigest()}`

## CarePackage.hasher.printout(data)

Same as `hasher.hashing`, just prints out the data for you. Doesn't return a dict.

# Password

For `CarePackage.hasher.password`, go [here](https://github.com/RainbowAsteroids/CarePackage/wiki/Password-Sub-Class).