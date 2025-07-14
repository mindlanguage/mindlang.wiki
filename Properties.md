# Properties

```
prop IDENTIFIER => EXPRESSION;
prop IDENTIFIER: TYPE => EXPRESION;
prop IDENTIFIER: TYPE {
	get => EXPRESSION;
	set => LR_STATEMENT;
}
prop IDENTIFIER: TYPE {
	get { ... }
	set { ... }
}
prop IDENTIFIER: TYPE {
	set(value) { ... }
}
prop IDENTIFIER: TYPE {
    set => LR_STATEMENT;
}
prop IDENTIFIER: TYPE;
prop IDENTIFER: TYPE { get; }
prop IDENTIFER: TYPE { set; }
prop IDENTIFER: TYPE { get; set; }
```