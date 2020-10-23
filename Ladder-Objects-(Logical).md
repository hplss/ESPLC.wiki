# Table of Contents

<ul>
<li><a href="#Inputs">Inputs</a></li>
<li><a href="#Outputs">Outputs</a></li>
<li><a href="#Variables">Variables</a></li>
<li><a href="#Timers">Timers</a></li>
<li><a href="#Counters">Counters</a></li>
<li><a href="#Math">Math</a></li>
<li><a href="#ONS">ONS</a></li>
</ul>

Logical Ladder Objects are objects that are used to perform logic operations and calculations within a logic script. These objects may contain within them several variables that are accessible to other objects within the script.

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
<ul><dl>
<li><dt><b>TOF</b> - Timer Off</dt></li> <dd>Timer outputs logic HIGH until accumulator value reaches or exceeds the preset value, then LOW.</dd>
<li><dt><b>TON</b> - Timer On (Default)</dt></li> <dd>Timer outputs logic LOW until accumulator value reaches or exceeds the preset value, then HIGH.</dd>
</dl></ul>

### Available Bits:
<ul><dl>
<li><dt><b>TT</b> - Timer Timing</dt></li> <dd>Boolean Value - HIGH when timer is counting (not done).</dd>
<li><dt><b>EN</b> - Timer Enabled</dt></li> <dd>Boolean Value - HIGH when the timer has HIGH line state inputted into it.</dd>
<li><dt><b>DN</b> - Timer Done</dt></li> <dd>Boolean Value - HIGH when the timer has reached its defined timer value.</dd>
<li><dt><b>ACC</b> - Timer Accumulator</dt></li> <dd>Integer Value - Represents the amount of elapsed time (in ms) since the timer has had a HIGH line state inputted.</dd>
<li><dt><b>PRE</b> - Timer Preset</dt></li> <dd>Integer Value - Represents the time value (in ms) that the timer must reach before activating.</dd>
</ul></dl>

***

# Counters
Counter type objects count the number of high pulses (high line states) that are inputted, and output HIGH once the defined criteria are met (IE: Once a number of pulses have been counted).

### Counter Sub-types:
<ul><dl>
<li><dt><b>CTU</b> - Count-up timer.</li></dt> <dd>Count up timers start at a certain accumulator value (typically 0) and count up for each input pulse from the line state. Once the accumulator value reaches or exceeds the preset value, the timer is "done".</dd>
<li><dt><b>CTD</b> - Count-down timer.</li></dt> <dd>Count down timers start at a certain accumulator value and count down for each input pulse from the line state. Once the accumulator value reaches or falls below the preset value, the timer is "done".</dd>
</ul></dl>

### Available Bits:

<ul><dl>
<li><dt><b>DN</b> - Counter done.</dt></li> <dd>Boolean Value - HIGH when the counter has reached its defined counter value</dd>
<li><dt><b>ACC</b> - Counter accumulator.</dt></li> <dd>Numeric Value - Represents the value that the counter has currently counted up to.</dd>
<li><dt><b>PRE</b> - Counter preset value.</dt></li> <dd>Numeric Value - Represents the value that the counter must reach in order to activate.</dd>
</ul></dl>

***
# Math
Math objects are capable of performing a variety of different operations based on the type of math object being used. These include both standard math operations and comparison operations. These objects have yet to be fully implemented.

### Available Math Objects:
<ul>
<li><b>SIN</b> - Sine operation block.<br></li>
<li><b>COS</b> - Cosine operation block.<br></li>
<li><b>TAN</b> - Tangent operation block.<br></li>
<li><b>MOV</b> - Move block.<br></li>
</ul>

### Available Comparison Objects:
<ul>
<li><b>LES</b> - Less-than operation block.<br></li>
<li><b>LEQ</b> - Less-than-or-equal-to operation block.<br></li>
<li><b>GRT</b> - Greater-than operation block.<br></li>
<li><b>GRQ</b> - Greater-than-or-equal-to operation block.<br></li>
<li><b>EQ</b> - Equal-to operation block.<br></li>
</ul>

***
# ONS
ONS (oneshot) objects are used to enable a HIGH signal (pulse) for a single scan cycle followed by a LOW signal until reset. These objects are declared inline in conjunction with other objects. This object has yet to be fully implemented.
