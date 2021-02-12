# Filter Builder

This class handles the interactive process of building the stack of filters that will be applied to the input image.

## Description

This class is built with the `Singleton` pattern, and as such, only one instance of it can exist at a time in the app. This instance can be accessed via the `getInstance()` method.

Inside this class, there are multiple private methods `create*Filter()` that basically encapsulate a small CLI interaction where the user is asked for input in order to create custom instances of all available filters. We won't go into detail about them, as they're basically just a bunch of `System.out.println(...)` and `if`/`switch` statements.  
The only thing of importance about them, is that they utilize the [`Prompter`](https://github.com/mikeanth-dev/Simp/wiki/Prompter) singleton to handle user input.

With that out of the way, the main functionality of this class is implemented in the `build()` method. This method asks the user for the type of filter to add to the stack, repeatedly, until the exit code is entered.

> Note that the `build()` method is private and cannot be called from outside the class.

That is by design, since this class extends `GenericJob`, so we need to keep track of performance and execution time. Inside the `run()` method, a [`Timer`](https://github.com/mikeanth-dev/Simp/wiki/Timer) instance is implemented to keep track of the execution time and it is ultimately stored in `duration`.

Finally, the `toString()` method is overridden to provide a short description of this class: "Interactive filter stack builder".
