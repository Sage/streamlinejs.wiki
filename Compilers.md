## Javascript

The `node-streamline` script can be used to compile one or more scripts. The command line options are similar to CoffeeScript (with additional options to control how output lines are formatted):

```
-c,  --compile         compile *_.js files and save as *.js files
-f,  --force           force recompilation of files that have not been modified.
-v,  --verbose         displays the names of files being compiled.
-li, --lines-ignore    don't do anything special with line numbers.
-lm, --lines-mark      insert a comment with original line number at the beginning of lines.
-lp, --lines-preserve  rearrange output so that lines number match (to get correct line numbers in stack traces).
-h,  --help            displays this help message.
```

For example:

```sh
node-streamline -c .           # recompiles all modified *_.js scripts in current tree
node-streamline -f -v -c lib   # compiles all *_.js scripts in 'lib' in verbose mode. 
```

Note: the `-f` and `-v` options must come before the `-c` option.

The scripts loaded with `require` are also automatically recompiled if you run you main script with `node-streamline` or if you call `require('streamline')` at the beginning of your main script. So you do not have to recompile manually before running your program. But the compiler is handy if you want to produce files for other environments than node (browser for example).

Note: you can also control line numbering / folding by setting a line option inside the source file. If you do so, the file level setting will override the options that you specified on the command line. Here is an example:

```javascript
// streamline.options = { "lines": "ignore" }
```

## CoffeeScript

The `coffee-streamline` script can be used to run _streamlined_ CoffeeScript code. You just need to call your streamline CoffeeScript source files `xxx_.coffee`. The `coffee-streamline` script will apply the streamline transform if it detects the `-` character before the `.coffee` extension.

If you want to compile _streamlined_ CoffeeScript source to Javascript, you have to do two passes: a first pass with `coffee -c` to generate the `xxx_.js` files, and a second pass with `node-streamline -c` to generate `xxx.js` from `xxx_.js`.

Limitation: this compilation process does not work with _main_ modules that contain asynchronous calls at top level (like the `diskUsage` examples) but it should work with all _library_ modules that define asynchronous functions but don't call them from their top level script. 