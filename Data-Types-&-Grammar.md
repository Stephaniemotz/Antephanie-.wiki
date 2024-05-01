## Decision Making
### If, Then, Elif, Else: Reactant, Product, Elif, Else
* Reactant: This is the decision-making statement that tests a condition. If the condition is true, it executes the code inside the block. It's like checking if a reactant is present.
* Product: Represents the outcome or the operation that follows if the condition in the "if" statement is true. It is analogous to a product formed in a reaction.
* Elif: Short for "else if," it allows for additional conditions to be tested if the previous conditions fail. It's like checking for another possible reactant if the first isn't present.
* Else: Executes if all the preceding conditions in the "if" and "elif" statements are false. It's like the default operation when no reactants trigger a reaction.
### Switch, Case, Break: Experiments, Reaction, Spill
* Experiments: Acts as a control statement that switches the execution path based on the value of a variable. It's like selecting different experiments based on criteria.
* Reaction: Represents specific conditions under the "switch" that, if met, execute associated blocks of code. Each case has a different possible reaction in an experiment.
* Spill: Ends the execution of the current case in the switch statement, preventing the execution from spilling over into the next case. Similar to containing a chemical spill.
## Looping
### For, While, Do-While: For, While, Do-While
* For: Used to repeat a block of code a certain number of times, which is useful for iterating over arrays or performing repetitive tasks until a condition changes.
* While: A loop that continues to execute as long as the given condition is true. Useful for repeating a set of actions until a specific state is reached, like continuing a reaction until a certain concentration is achieved.
* Do-While: Similar to a "while" loop but ensures that the code block is executed at least once before the condition is tested. Like performing an initial step in a process before checking if further steps are needed.
## Grammar
* assignment → "=": Represents the assignment operator, which is used to assign a value to a variable.
* variable: Represents identifiers used to store values during a program's execution.
* term → factor ( ( "-" | "+" ) factor ): A term is composed of factors that can be added or subtracted. It's a part of an expression used in programming for calculations.
* factor → unary ( ( "/" | "" ) unary ): A factor is a component of a term and involves multiplication or division of unary expressions.
unary → ( "-" ) unary | primary: Unary represents an expression that might have a unary minus (negative sign) indicating negation or can be a primary expression.
* primary → NUMBER | IDENTIFIER | "(" term ")": Primary expressions include numbers, variables, or entire terms enclosed in parentheses. This aids in setting the precedence of operations in calculations.