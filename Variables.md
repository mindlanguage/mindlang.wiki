# Variables

```
MUTABILITY IDENTIFIER: TYPE;
MUTABILITY IDENTIFIER: TYPE = EXPRESSION;
MUTABILITY IDENTIFIER = EXPRESSION;
```

Where MUTABILITY is either let, mut, const or enum.

For parameters and struct members you may omit MUTABILITY as it will default to const (parameters) and let (structs).