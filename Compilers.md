## Javascript

There is no real compiler packaged for Javascript yet. But you can use the following procedure to compile a script

    % edit foo_.js 
    Edit your streamline source and save it.
    Then create an empty output file
    % echo > foo.js
    Load the module with node-streamline. This will regenerate foo.js
    % node-streamline foo

## CoffeeScript

The `coffee-streamline` script accepts the same commmand line options as the regular `coffee` script. So you can use it to compile streamline CoffeeScript source. You just need to include the following line into your streamline source files:

    # !!STREAMLINE!!

For example, you can compile the diskUsage*.coffee examples and put the result of the compilation in an `output` directory with the following commands:

    % mkdir output
    % coffee-streamline -o output -c examples
