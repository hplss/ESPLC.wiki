# Table of Contents

<ul>
<li><a href="#PLC-Logic-Script">PLC Logic Script</a></li>
<li><a href="#PLC-Object-Status">PLC Object Status</a></li>
<li><a href="#System-Configuration">System Configuration</a></li>
<li><a href="#Firmware-Update">Firmware Update</a></li>
</ul>

***

This page is dedicated to documenting the various features that are available in the Web based user interface.<br>
This interface is accessed by connecting directly to the device via its local IP address (typically 192.168.XXX.XXX), or the device hostname (provided that the local DNS server mode is active on the device).<br>
<br>
Every page (except for the index) has a "System Message" component at the top of it. This box displays any messages that may be important for the end user, including errors or other system status updates.

***

# PLC Logic Script

This page is the primary method that a user has available for entering the PLC logic script. Once a script has been entered, the user must apply it by clicking the "Apply Settings" button at the bottom. At this point, the previously initialized objects will be cleared from memory, and the system returned to its default state. The parser will attempt to parse the newly inputted script, initializing any objects and connecting them in the proper order (based on their operators); upon success, the PLC scan process begins.

### Available Fields

<dl>
<dt>Logic Script Text Area</dt>
<dd>The text area that the user enters the PLC logic script.</dd>
<dt>Save Script in Flash RAM</dt>
<dd>If this checkbox is checked when the user applies the new logic script, it is saved to flash ROM, and will be loaded on device boot.</dd>
</dl>

***

# PLC Object Status
This page is still under construction, but is intended to provide a user with a graphical method of viewing the currently initialized ladder logic  objects, as well as their current line state (logic state) and the values of any associated variables that are stored in each object.

***

# System Configuration
This page serves as a means of configuring device specific settings that are not intended to be accessed or set directly by the PLC logic script.

### Available Fields

***

# Firmware Update
This page is intended to allow a user to update the device firmware over the network.
### Available Fields
File browser, allowing for file type '.bin'.

***
