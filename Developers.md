# Developing tools for API Blueprint

**NOTE: This article is outdated, proceed with care.**

It is best to consume the API Blueprint AST directly either via a **[binding](https://github.com/apiaryio/snowcrash#bindings) interface** or the [**native parser interface**](https://github.com/apiaryio/snowcrash/blob/master/src/Blueprint.h).

Alternatively, you can use the parser [command line tool](https://github.com/apiaryio/snowcrash#snow-crash-command-line-tool) and then process its output [AST media type](https://github.com/apiaryio/snowcrash/wiki/API-Blueprint-AST-Media-Types).

## Using a parser binding (Node.js)

1. Install binding for your language (e.g. [Protagonist](https://github.com/apiaryio/protagonist) for Node.js)

    ```sh
    $ npm install protagonist
    ```

2. Parse your API Blueprint into its AST

    ```javascript
    var protagonist = require('protagonist');

    var blueprint = '''
    # GET /message
    + Response 200 (text/plain)

            Hello World!
    ''';

    protagonist.parse(blueprint, function(err, result) {

        ...
    });
    ```

## Using the command line tool

1. Get Snow Crash command line tool

    ```sh
    $ brew install --HEAD \
        https://raw.github.com/apiaryio/snowcrash/master/tools/homebrew/snowcrash.rb
    ```

    Build notes for [Linux](https://github.com/apiaryio/snowcrash#snow-crash-command-line-tool) and [Windows](https://github.com/apiaryio/snowcrash/wiki/Building-on-Windows).

2. Parse API Blueprint into its AST media type

    ```sh
    $ cat << 'EOF' | snowcrash --format json
    # GET /message
    + Response 200 (text/plain)
    
            Hello World!
    EOF
    {
      "_version": "1.0",
      "metadata": {},
      "name": "",
      "description": "",
     
     ...
    ```

## Using the native parser interface (C/C++)

1. Build Snow Crash

    ```sh
    $ ./configure
    $ make
    ```

    See full [build instructions](https://github.com/apiaryio/snowcrash#build)

2. Parse your API Blueprint into its AST

    ```c++
    #include "snowcrash.h"

    snowcrash::SourceData blueprint = R"(
    # GET /message
    + Response 200 (text/plain)

            Hello World!
    )";
    snowcrash::Result result;
    snowcrash::Blueprint ast;
    
    snowcrash::parse(blueprint, 0, result, ast);
    
    ...
    ``` 
