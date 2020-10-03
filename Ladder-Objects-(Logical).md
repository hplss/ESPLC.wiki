Logical Ladder Objects are objects that are used to perform logic operations and calculations within a logic script. These objects may contain within them several variables that are accessible to other objects within the script.
<br>
***

# Inputs
Input type objects represent an object that reads from a physical pin on the ESP-32 when performing a logic check. Currently, these objects are only capable of performing digital reads (binary 0/1) when performing logic operations, though support for analog reading is planned.

***

# Outputs
Output type objects represent an object that outputs to a physical pin on the ESP-32. Currently, these objects are only capable of performing digital writes (binary 0/1) when performing logic operations, though support for analog writing is planned.

***

# Variables
Variable objects represent containers for storing data that can be shared between ladder objects. Objects can be used to perform logic operations directly, treating them as boolean expressions (numeric values greater than 1 are treated as TRUE), or as arguments that can be passed into other objects (such as MATH type objects) so that additional calculations can be performed using the variable's stored data.<br>
"Bits" that are members of other objects are also representations of variable type objects.

***

# Timers
Timers represent a programming object that performs an action after a given time has been reached.
### Timer Sub-types:
<ul>
<li><b>TOF</b> - Timer Off</li>
<li><b>TON</b> - Timer On (Default)</li>
</ul>

### Available Bits:
<ul>
<li><b>TT</b> - Timer Timing</li>
<li><b>EN</b> - Timer Enabled</li>
<li><b>DN</b> - Timer Done</li>
<li><b>ACC</b> - Timer Accumulator</li>
<li><b>PRE</b> - Timer Preset</li>
</ul>

***

# Counters
Counter type objects count the number of high pulses (high line states) that are inputted, and output HIGH once the defined criteria are met (IE: Once a number of pulses have been counted).

### Counter Sub-types:
<ul>
<li><b>CTU</b> - Count-up timer.</li>
<li><b>CTD</b> - Count-down timer.</li>
</ul>

### Available Bits:

<ul>
<li><b>DN</b> - Counter done.</li>
<li><b>ACC</b> - Counter accumulator.</li>
<li><b>PRE</b> - Counter preset value.</li>
</ul>

***
# Math
Math objects are capable of performing a variety of different operations based on the type of math object being used. These objects have yet to be fully implemented.

### Available Math Objects:
<ul>
<li><b>SIN</b> - Sine operation block.<br></li>
<li><b>COS</b> - Cosine operation block.<br></li>
<li><b>TAN</b> - Tangent operation block.<br></li>
<li><b>MOV</b> - Move block.<br></li>
</ul>
