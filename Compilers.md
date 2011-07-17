## Javascript

The `node-streamline` script can be used to compile one or more scripts. The command line options are similar to CoffeeScript (with additional options to control how output lines are formatted):

    -c, --compile          compile *_.js files and save as *.js files
    -o, --output           set the directory for compiled files
    -li, --lines-ignore    don't do anything special with line numbers
    -lm, --lines-mark      insert a comment with original line number at the beginning of lines.
    -lp, --lines-preserve  rearrange output so that lines number match (to get correct line numbers in stack traces).

For example

    node-streamline -c .           # recompiles all *_.js scripts in current tree
    node-streamline -o out -c lib  # compiles all *_.js scripts in 'lib' and put the compiled files under 'out'

Note: the `-o` option must come first

The scripts loaded with `require` are also automatically recompiled if you run you main script with `node-streamline` or if you call `require('streamline')` at the beginning of your main script. So you do not have to recompile manually before running your program. But the compiler is handy if you want to produce files for other environments than node (browser for example).

## CoffeeScript

Note: this section is obsolete. The !!STREAMLINE!! directive has been deprecated. Instead, you need to call your file `xxx_.coffee` if you want coffee-streamline to transform it.

The `coffee-streamline` script accepts the same commmand line options as the regular `coffee` script. So you can use it to compile streamline CoffeeScript source. You just need to include the following line into your streamline source files:

    # !!STREAMLINE!!

For example, you can compile the diskUsage*.coffee examples and put the result of the compilation in an `output` directory with the following commands:

    % mkdir output
    % coffee-streamline -o output -c examples
