Logical Ladder Objects are objects that are used to perform logic operations and calculations within a logic script. These objects may contain within them several variables that are accessible to other objects within the script.
<br>
***

# Inputs
Input type objects represent an object that reads from a physical pin on the ESP-32 when performing a logic check. Currently, these objects are only capable of performing digital reads (binary 0/1) when performing logic operations, though support for analog reading is planned.
# Outputs
Output type objects represent an object that outputs to a physical pin on the ESP-32. Currently, these objects are only capable of performing digital writes (binary 0/1) when performing logic operations, though support for analog writing is planned.

***

# Variables
Variable objects represent containers for storing data that can be shared between ladder objects. 

***

# Timers
Timers represent a programming object that performs an action after a given time has been reached.
### Timer Sub-types:
<b>TOF</b> - Timer Off<br>
<b>TON</b> - Timer On (Default)

### Available Bits:
<b>TT</b> - Timer Timing <br>
<b>EN</b> - Timer Enabled <br>
<b>DN</b> - Timer Done <br>
<b>ACC</b> - Timer Accumulator <br>
<b>PRE</b> - Timer Preset<br>

***

# Counters
Counter type objects count the number of high pulses (high line states) that are inputted, and output HIGH once the defined criteria are met (IE: Once a number of pulses have been counted).

### Counter Sub-types:
<b>CTU</b> - Count-up timer. <br>
<b>CTD</b> - Count-down timer. <br>

### Available Bits:

<b>DN</b> - Counter done.<br>
<b>ACC</b> - Counter accumulator.<br>
<b>PRE</b> - Counter preset value.<br>
***
# Math
Math objects are capable of performing a variety of different operations based on the type of math object being used. These objects have yet to be fully implemented.

### Available Math Objects:
<b>SIN</b> - Sine operation block.<br>
<b>COS</b> - Cosine operation block.<br>
<b>TAN</b> - Tangent operation block.<br>
<b>MOV</b> - Move block.<br>
