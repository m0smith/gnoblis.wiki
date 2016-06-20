Welcome to the gnoblis wiki!

Gnoblis is designed to work with minimal keyboard input.  Mobile devices are always with us but very hard to write code upon.  This project is intended to enable a developer to write code without a full keyboard.

The primary concepts are: scopes, symbols,stream, type and expressions.

## Do what I mean

The system should be able to apply composable elements such as blueprint and deisgn pattern in a high-level way as well as  allow the user to lower-level constructs.  This should include things like eliminating spaces and understand mobile keyboards work including speech to text.

## Scopes

Scopes are blocks that represent lexical scoping.  This can include classes, functions, methods, loops, etc.  In addition, scopes will also represent other nest-like constructs including name spaces, packages, etc.

## Symbols

Symbols represent things like variables, parameters.

## Types 

Types define acceptable transforms and ensure that the data  moving through the system conforms to the expectations. All the parts of the stream receiving from a source will have a type or multiple types. Transformers convert one type to another while sinks recieve a given type or types. This is not typing in the content way that Java does typing elements Haskell St structures

## Streams

Streams have three elements: the source,  Transformations,  and sinks.  Most programming tasks can be thought of as streams

A source can be anything that  can provide data that could include an expression a database query or a collection. A sink is anything that can accept the given types and can be a variable, collection, standard out.  Transforms accept data of types and output it in other type.


## Expressions

Expressions represent things like constants,arithmetic, function calls, instance creation etc