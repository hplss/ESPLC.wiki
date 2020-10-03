Accessor types ladder objects represent objects that facilitate operations that pertain to devices or peripherals that are external to the ESP-32 package. 
<br>
For the scope of the project as it pertains to Senior Design II, the only object of this type is "Remote", though other objects may be added later.
<br>

<i>Examples of other potential (in the future) object types are:</i>
<ul><dl>
<dt><li><b>Serial</b></li></dt> <dd>This object could be used to send specific data over a serial interface after some logic calculation has been performed. <br> For Example: This object could facilitate communication between ESPLC and a host computer running some client software, connected via USB (UART).</dd>
<dt><li><b>SD</b></li></dt> <dd>This object could serve as a means of storing object data to an SD card, possibly in a CSV format.</dd>
</ul></dl>

***

# Remote
<b>This object is still in development.</b><br>
Remote type objects serve as a means of facilitating communication between multiple ESPLC devices that are connected to the same network. They communicate via TCP by connecting to a given IP address on a given port. 
There are two primary modes of operation that this object is intended to facilitate: <br>
<ul><dl>
<dt><li><b>IO Expander</b></li></dt> <dd>IO Expander mode allows the ESPLC to serve merely as a dummy that reacts to the commands of the externally connected ESPLC.<br> That is, the external ESPLC performs all logic calculations with its own internal logic script, and sends the results to the current ESPLC so that it may act upon them (using the available output pins to control a system, for example).</dd>
<dt><li><b>Cluster</b></li></dt> <dd>Cluster mode allows for both the local and remote ESPLC device to run and perform their own calculations with their own logic scripts. However, certain data between them may be shared that allows one to use the state of the other's object for its own calculations.</dd>
</ul></dl>