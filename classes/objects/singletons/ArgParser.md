# ArgParser

This singleton is responsible for parsing the command line input arguments.

The available arguments are:

|      Description       | Short form |  Long Form   |
| :--------------------: | :--------: | :----------: |
|       Show help        |     -h     |    --help    |
| Provide an input image |   -i=...   | --input=...  |
| Provide an output path |   -o=...   | --output=... |

## Description

This class is built with the `Singleton` pattern, and as such, only one instance of it can exist at a time in the app. This instance can be accessed via the `getInstance()` method.

The arguments it can store, are the input and output file paths, accessible only via `getter` and `setter` methods.

Both `setters` for the `inputFile` and the `outputFile` take in as arguments a `String`, which represents the actual path we're trying to save, and a `boolean` which tells us if we should override an existing stored path, if a previous path was already saved.  
> Note that these `setters` are `private` methods, and can only be called inside this class.

Next, there is the actual parsing method, `parse(String[] args)`, which takes the `args` argument from the `main(final String[] args)` function.  
> Note that this function is `private` as well, and thus inaccessible from outside of the class.

The final method, which implements the actual functionality of the app is `parseArguments(final String[] args)`. What this method does is that it runs the `parse(final String[] args)` method and keeps track of execution time via the [`Timer`](https://github.com/mikeanth-dev/Simp/wiki/Timer) singleton.  
> Keep in mind that this class extends `GenericJob`, so it has a field that stored the `duration`.

Finally, the `toString()` method is overridden to return basically a short description of this class: "Argument parser".
