# Developing tools for API Blueprint

It is best to consume the API Blueprint directly either via a **[binding](https://github.com/apiaryio/drafter#bindings) interface**, the [**native parser interface**](https://github.com/apiaryio/snowcrash/blob/master/src/Blueprint.h) or the [API Blueprint parsing service](http://docs.apiblueprintapi.apiary.io/).

Alternatively, you can use the parser [command line tool](https://github.com/apiaryio/drafter#command-line-tool) and then process its output [Refract API Description](https://github.com/refractproject/refract-spec/blob/master/namespaces/api-description-namespace.md).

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

    protagonist.parse(blueprint, function(error, result) {

        ...
    });
    ```

## Using the command line tool

1. Get Drafter command line tool

    ```sh
    $ brew install --HEAD \
        https://raw.github.com/apiaryio/drafter/master/tools/homebrew/drafter.rb
    ```

    Build notes for [Linux](https://github.com/apiaryio/drafter#drafter-command-line-tool) and [Windows](https://github.com/apiaryio/drafter/wiki/Building-on-Windows).

2. Parse API Blueprint into the Refract API Description namespace:

    ```sh
    $ cat << 'EOF' | drafter --format json
    # GET /message
    + Response 200 (text/plain)
    
            Hello World!
    EOF
    {
      "element": "parseResult",
      "content": [
        {
          "element": "category",

     ...
    ```

## Using the native parser interface (C/C++)

1. Build Drafter

    ```sh
    $ ./configure
    $ make
    ```

    See full [build instructions](https://github.com/apiaryio/drafter#build)

2. Parse your API Blueprint into its AST

    ```c++
    #include "drafter.h"         // Blueprint Parser
    #include "SerializeResult.h" // Result Wrapper for serialization
    #include "sosJSON.h"         // Serializer

     mdp::ByteBuffer blueprint = R"(
    # My API
    ## GET /message
     + Response 200 (text/plain)

            Hello World!
    )";

    // Blueprint parsing
     snowcrash::ParseResult<snowcrash::Blueprint> ast;
     drafter::ParseBlueprint(blueprint, 0, ast);

     std::cout << "API Name: " << ast.node.name << std::endl;

    // Serialization to JSON format
     sos::SerializeJSON serializer;
     serializer.process(drafter::WrapResult(ast.node, drafter::WrapperOptions(drafter::RefractASTType)), std::cout);
    ``` 

## Using the API Blueprint parsing service

```shell
$ curl -X POST '
    --header "Content-Type: text/vnd.apiblueprint" \
    --header "Accept: application/vnd.refract.parse-result+json" \
    --data-binary "# My API Blueprint" \
    https://api.apiblueprint.org/parser
{"element":"parseResult","content":[{"element":"category","meta":{"classes":["api"],"title":"My API Blueprint"},"content":[]}]}
```

Full API documentation for the API Blueprint parsing service can be found at [Apiary](http://docs.apiblueprintapi.apiary.io/).