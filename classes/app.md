# `App`

This class is the entrypoint of this program.  
When the `jar` file is called, what happens is that the `main` method from this class is called.

## The `main` function

By inspecting this method a bit closely, we get a better understanding of what actually happens under the hood.

Initially, we can observe that some singletons are implemented, specfically [`ArgParser`](https://github.com/mikeanth-dev/Simp/wiki/ArgParser) and [`FilterBuilder`](https://github.com/mikeanth-dev/Simp/wiki/FilterBuilder). You can see a more detailed explanation of what each of them do in their respective wiki pages, but as a general idea, `ArgParser` parses the input arguments provided via the command line, and `FilterBuilder` runs an interactive shell session that guides you in selecting which filters you wish to apply to the image and the order.

``` java
...
// Get singleton instances
final ArgParser argParser = ArgParser.getInstance();
final FilterBuilder fBuilder = FilterBuilder.getInstance();

// Parse input arguments
argParser.parseArguments(args);
final File input = argParser.getInputFiles();
final File output = argParser.getOutputFile();
...
```

Next, if the `input` and `output` files are valid, the [`BmpIO`](https://github.com/mikeanth-dev/Simp/wiki/BmpIO) singleton jumps in and parses the input image, and stores it into an [`Image`](https://github.com/mikeanth-dev/Simp/wiki/Image) object.

``` java
...
if (input != null && output != null) {
    final BmpIO bmpIO = BmpIO.getInstance();
    // Read the input image into a Image object
    Image temp = bmpIO.read();
...
```

Once the image is parsed, the `FilterBuilder` kicks in the interactive part and the filter stack is built. After that, the filters are sequentially applied to the image, and the `BmpIo` class writes it to disk at the path specified via the `--output` flag in the command line.

``` java
...
// Run the interactive builder
fBuilder.run();

// Retrieve the filter list from the builder
final ArrayList<GenericFilter> filters = fBuilder.getFilters();

// Run each filter from the list, in order
// Supply each filter with the image produced by the previous one
for (int i = 0; i < filters.size(); i++) {
    temp = filters.get(i).apply(temp);
}

// After all the processing was done, save the image in bmp format
bmpIO.write(temp, output.getAbsolutePath());
...
```

In order to analyze and inspect the performance of our app, all of these classes mentioned above have their execution time tracked (see the [`GenericJob`](https://github.com/mikeanth-dev/Simp/wiki/GenericJob) class), and displayed at the end.

``` java
...
// Show a summary of the execution process
System.out.println("\nProcessing finished!");
System.out.println("You can find the processed image at: " + output.getAbsolutePath());
System.out.println("\n\n---- SUMMARY ----");
System.out.println("Parsing the input arguments took: " + argParser.getDuration() + " ms");
System.out.println("Parsing the input file took: " + bmpIO.getDuration() + " ms");
System.out.println("Building the filter list took: " + fBuilder.getDuration() + " ms");
for (int i = 0; i < filters.size(); i++) {
    System.out.println(
        "Applying the " + 
        filters.get(i).describe() + 
        " filter took: " + 
        filters.get(i).getDuration() + 
        " ms"
    );
}
System.out.println("-----------------\n");
...
```
