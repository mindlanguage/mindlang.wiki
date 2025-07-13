# Functions

```
fn IDENTIFIER();
fn IDENTIFIER() -> TYPE;
fn IDENTIFIER() ~> TYPE;
fn IDENTIFIER() ~> TYPE,ERRORTYPE;
fn IDENTIFIER() => EXPRESSION;
fn IDENTIFIER() { ... }
fn IDENTIFIER(PARAMETERS, ...) { ... }
fn IDENTIFIER(TEMPLATE_ARGS, ...)() { ... }
fn IDENTIFIER(TEMPLATE_ARGS, ...)(PARAMETERS, ...) { ... }
```

Nested functions are supported.