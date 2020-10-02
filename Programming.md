# Syntax
The PLC Logic script can be thought of as a series of rungs in a ladder. Each line of code represents an individual rung, and is its own "logic statement". Each logic statement performs a series of comparison operations, and then executes an action based on the final outcome of those calculations.
<br>
<br>
New Ladder Objects are initialized in both declarative form, or inline with other code.
Examples:
<br>
`SW1[INPUT,15]`
<br>
`OUTPUT1[OUTPUT,16]`
<br>

Syntactically, the logic flow reads from left to right through a given logic statement. The first object in a given "rung" always begins with an initial "line state" of logic HIGH (or 1), and subsequently determines of the line state should change based on its given operating parameters.
IE: If a toggle switch (SW1) is low when it should be HIGH for a statement to be TRUE, the subsequent line state is LOW (or 0). This state is then passed into the following object in the statement. 
<br>
<br>
`SW1=OUTPUT1`
<br>
As seen here, if SW1 is LOW (assuming a normally open switch), then OUTPUT1 is LOW.
<br>
### operator '()' - Nest Operator 
Currently, ESPLC supports multiple tiers of nested logic statements. 
Example: `SW1*(SW2+SW3*(SW4*SW5))=OUTPUT1`
<br>
### Operator '[]' - Arguments Operator
This operator indicates that the encapsulated text represents a set of arguments that are needed for defining a new object. This can be used 
### Operator '.' - Bit Operator
### Operator '*' - AND Operator
### Operator '+' - Or Operator
This operator indicates that the logic state from two successive statements are to be passed to the next object.
<br>
Example: `SW1+SW2*SW3=OUTPUT1`
<br>
Here, Either SW1 OR (SW2 AND SW3) will yield a HIGH state being sent to OUTPUT1
### Operator '=' - Assignment Operator
This operator is used to perform a logical assignments. Typically used at the end of a logic statement.
