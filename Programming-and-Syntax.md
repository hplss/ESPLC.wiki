# Table of Contents 

<ul>
<li><a href="#programming-syntax">Programming Syntax</a></li>
<li><a href="#operator----arguments-operator">Operator '[]' - Arguments</a></li>
<li><a href="#operator----assignment-operator">Operator '=' - Assignment</a></li>
<li><a href="#operator----and-operator">Operator '*' - AND</a></li>
<li><a href="#operator----or-operator">Operator '+' - OR</a></li>  
<li><a href="#operator----nest-operator">Operator '()' - Nest</a></li>  
<li><a href="#operator----bit-operator">Operator '.' - Bit</a></li>  
</ul>

***

# Programming Syntax
The PLC Logic script can be thought of as a series of rungs in a ladder. Each line of code represents an individual rung, and is its own "logic statement". Each logic statement performs a series of comparison operations, and then executes an action based on the final outcome of those calculations.
<br>
Syntactically, the logic flow reads from left to right through a given logic statement. The first object in a given "rung" always begins with an initial "line state" of logic HIGH (or 1), and subsequently determines of the line state should change based on its given operating parameters.
<br>
IE: If a toggle switch (SW1) is low when it should be HIGH for a statement to be TRUE, the subsequent line state is LOW (or 0). This state is then passed into the following object in the statement. 
<br>
<br>
`SW1=OUTPUT1`
<br>
As seen here, if SW1 is LOW (assuming a normally open switch), then OUTPUT1 is LOW.
<br>
Note that the case of letters does not (currently) matter when programming the logic script, as all characters are re-interpreted to be upper-case.
<br>
Spaces are also removed by the parser, and thus have no impact on the script. 
***

### Operator '[]' - Arguments Operator
This operator indicates that the encapsulated text represents a set of arguments that are needed for defining a new object. 
New Ladder Objects are initialized in both declarative form, or inline with other code.
Examples:
<br>
`SW1[INPUT,15]`
<br>
`OUTPUT1[OUTPUT,16]`

***

### Operator '=' - Assignment Operator
This operator is used to perform a logical assignments. Typically used at the end of a logic statement.

***
### Operator '*' - AND Operator
This operator indicates that the final line state of a given statement is in series (dependent) on the output state of the preceding object. 
In other words, this is a series operation.
<br>
Example: `SW1*SW2=OUTPUT1`
<br>
Here, both SW1 and SW2 must output logic HIGH before OUTPUT1 is HIGH.

***

### Operator '+' - Or Operator
This operator indicates that the logic state from two successive statements are to be passed to the next object.
<br>
Example: `SW1+SW2*SW3=OUTPUT1`
<br>
Here, either SW1 OR (SW2 AND SW3) must output logic HIGH before OUTPUT1 is HIGH.

***

### Operator '()' - Nest Operator 
Currently, ESPLC supports multiple tiers of nested logic statements. 
Example: `SW1*(SW2+SW3*(SW4*SW5))=OUTPUT1`
<br>

***

### Operator '.' - Bit Operator
This operator is used for accessing specific bits that represent variables that are specific to different object types (see object documentation for lists of bits). These bits are then used as a means of performing logic calculations, or as arguments for performing more advanced calculations via other Ladder Objects (such as math objects).
<br>
Example: `TIMER1[TIMER,1000]` -- Initialize a timer (TIMER ON by default) with a counter value of 1 second.
<br>
`TIMER1.DN=OUTPUT1`
<br>
When TIMER1.DN is HIGH (greater than 0), OUTPUT1 is set to logic HIGH.

