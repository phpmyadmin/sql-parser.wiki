The point of this document is to give developers a better understanding of the internals of this library. As the name suggests, the purpose of this library is to parse SQL queries.

The library is split into two main components and a few smaller ones that will be covered in the following sections along with details about the implementation, alternative solutions and why the current implementation was used.

This library was originally developed for phpMyAdmin during the Google Summer of Code 2015. Some design choices might have been made to fit phpMyAdmin's needs.

## Lexer

### Purpose

The purpose of the lexer (short for "lexical analyzer", also known as "tokenizer") is to process a sequence of characters into a sequence of tokens that can serve as input for the parser, which produces parse trees.

### Implementation

The biggest part of the code related to the lexer can be found in `src/Lexer.php`. The entire implementation is done in one class that exposes one method `lex()` which is used for tokenizing the given string, which may be a native string or an instance of `UtfString`.

UTF-8 strings that are not instance of `UtfString` may still be parsed mostly correct since all keywords that are used for identifying structures are completely ASCII strings. __NOTE__: Token's positions might be inaccurate if the string contains multi-byte character and is not an instance of `UtfString`.

By default, the lexer will define the `USE_UTF_STRINGS` constant as `true` which automatically wraps UTF-8 strings using `UtfStrign`.

To tokenize string, a `Lexer` instance will loop through all characters of the string and try finding structures based on some rules. Every time a structure has been found, a new `Token` instance is created and added to the tokens list `$lexer->list`. At the end, an additional token of type `Token::TYPE_DELIMITER` is added to mark the end of the query. Unrecognized structure are of type `Token::TYPE_NONE`.

Sometimes, some parse rules might conflict and this is the reason why an array which defines the order in which the rules are applied has been defined (`Token::$PARSER_METHODS`). For each character, each method is called until one of them returns a valid `Token` instance. For more information about conflicts, please check the comments in code.

Depending on the `Context` used, the parsing might differ from version to version or from server to server. Another context can be loaded using `Context::load()` or `Context::loadClosest()` which call `Context::load()` multiple times until the most suitable context is found.

## Parser

### Purpose

The parser is meant to take an array of tokens as input and create a parse tree that is basically the executable form of the statement. For each statement, a `Statement` instance is created and added to `$parser->statements`.

The parser's output is the final product of analysis.

### Implementation

The implementation of the parser looks a lot with the implementation of the lexer, but this time, the unit that is being processed is no longer a single character, but a token. For each token, an appropriate class is found (which is an extension of class `Statement`). Those classes are only defined for statement types (e.g. `SELECT`, `INSERT`, etc.).

To check exactly what statements are being parsed, please refer to `Parser::$STATEMENT_PARSERS` and for keywords `Parser::$KEYWORD_PARSERS`.

To parse a statement, multiple classes of type `Component` are used. Those classes must have a `parse` method which is meant to continue the parsing. These `parse` methods usually return one or more objects of the same class. It does exactly the same thing as the `$statement->parse()` method, but on a lower level, parsing the keywords inside the statement (e.g. `FROM`, `WHERE`, etc.).

The difference between `$statement->parse()` and `Component::parse()` is that the latter is a static method. This happens because the result of the function may be multiple objects of another type (e.g. `ExpressionArray` returns `Expression[]`).

## UtfString

`UtfString` defines an array-like interface for UTF-8 strings, similar to the one that native strings has. It was implemented because, at this time, PHP does not have built-in support for UTF-8 strings.

The implementation makes use of ArrayAccess interface and it is defined in `src/UtfString.php`, Currently, only read methods were implemented.

If, in the future, PHP decides to natively array like access for UTF-8 strings, this class can be easily removed with minor modifications to the code base.

## Error Reporting

When I first designed the library, I had to choose between multiple error reporting systems. I could have used exceptions (or errors) and throw one each time a problem occurred, but the parsing would halt immediately; or each time an error occurred, a log would be created and if required, an exception could be thrown. I chose the latter solution because I can easily toggle to the first solution and have the advantages of both methods.

One of the most important advantage of the first method is that once an error occurred there is no point in wasting resources by further analyzing the query. Usually, as soon as one error was found the rest of the result is flawed because previously reported errors affect the rest of the process. However, the disadvantage of this issue is that sometimes the library might lack a proper context and misreport an error. This situation would lead to a halt of the process of parsing and will produce no result. In some situations, a partially wrong result might be better than no result and this is where the second solution is a better choice.