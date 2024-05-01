## Decision Making

If, Then, Elif, Else: Reactant, Product, Elif, Else

Switch, Case, Break: Experiments, Reaction, Spill

## Looping

For: For

While: While

Do: Do

## Grammar
assignment	   → <variable> "=" <factor> 

variable       → <identifier>

term           → factor ( ( "-" | "+" ) factor )* ;

factor         → unary ( ( "/" | "*" ) unary )* ;

unary          → ( "-" ) unary | primary ;

primary        → NUMBER | IDENTIFIER | "(" term ")" ;
