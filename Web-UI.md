# Table of Contents

<ul>
<li><a href="#PLC-Logic-Script">PLC Logic Script</a></li>
<li><a href="#PLC-Object-Status">PLC Object Status</a></li>
<li><a href="#System-Configuration">System Configuration</a></li>
<ul>
<li><a href="#device-specific-settings">Device Specific Settings</a></li>
<li><a href="#system-security">System Security</a></li>
<li><a href="#wi-fi-network-settings">Wi-Fi Network Settings</a></li>
<li><a href="#remote-esplc-settings">Remote ESPLC Settings</a></li>
<li><a href="#system-time-settings">System Time Settings</a></li>
</ul>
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

<ul><dl>
<dt><li>Logic Script Text Area</li></dt>
<dd>The text area that the user enters the PLC logic script.</dd>
<dt><li>Save Script in Flash RAM</li></dt>
<dd>If this checkbox is checked when the user applies the new logic script, it is saved to flash ROM, and will be loaded on device boot.</dd>
</dl></ul>

***

# PLC Object Status
This page is still under construction, but is intended to provide a user with a graphical method of viewing the currently initialized ladder logic  objects, as well as their current line state (logic state) and the values of any associated variables that are stored in each object.

***

# System Configuration
This page serves as a means of configuring device specific settings that are not intended to be accessed or set directly by the PLC logic script.
Many of these settings are subject to change as the project progresses. More may be added, and existing may be removed at any time. <br>
Below are a list of settings, along with their descriptors.

### Device Specific Settings

<ul><dl>
<dt><li>Device Unique ID</li></dt>
<dd>This is the unique ID for the device, and primarily serves as a means of identifying individual devices in environments where multiple ESPLCs may be present. </dd>
<dt><li>Alert Verbosity Setting</li></dt>
<dd>This setting determines which messages will be recorded and sent to the user via the user-interface(s). This applies to both the Web UI "System Messages" field, as well as the Serial (UART) device.</dd>
</dl></ul>

### System Security

<ul><dl>
<dt><li>Admin Username</li></dt>
<dd>This is the user name that a user must enter in order to access the various system control pages on the Web UI.</dd>
<dt><li>Admin Password</li></dt>
<dd>This is the password that a user must enter in order to access the various system control pages on the Web UI.</dd>
<dt><li>Enable Bluetooth Interface</li></dt>
<dd>When this checkbox is set, the Bluetooth Interface is set to allow incoming connections. (Not currently used in the project)</dd>
<dt><li>Bluetooth Password</li></dt>
<dd>This is the password that one must enter when attempting to connect to the device via BlueTooth</dd>
</dl></ul>

### Wi-Fi Network Settings

<ul><dl>
<dt><li>Enable Access Point Mode</li></dt>
<dd>When this is checked, the ESPLC device will create a local access point for the user to connect to in order to access the Web UI. This setting is (currently) automatically enabled in the event that a connection to a local area network could not be established.</dd>
<dt><li>Access Point SSID</li></dt>
<dd>This is the broadcast SSID for the local access point (as it appears in a system's 'Available Networks' browser).</dd>
<dt><li>Access Point Password</li></dt>
<dd>this is the password that a user must enter in order to successfully connect to the access point.</dd>
<dt><li>Wi-Fi Network SSID</li></dt>
<dd>This drop-down menu shows all available networks that the ESPLC device was able to detect upon scan (new scan is performed each time the configuration page is loaded).</dd>
<dt><li>Wi-Fi Network Password</li></dt>
<dd>This is the password necessary to connect to the network that was selected in the 'Wi-Fi Network SSID' field.</dd>
<dt><li>Network Hostname</li></dt>
<dd>This is the name of the device as it shows up in a router's DHCP table (if applicable).</dd>
<dt><li>Station Connection Retry Count</li></dt>
<dd>This is the number of times that the ESPLC device will attempt to connect to the local network before failing.</dd>
<dt><li>Station Connection Attempt Timeout</li></dt>
<dd>This represents the number of seconds that a connection will be attempted before timing out (attempt failed).</dd>
<dt><li>Auto-retry on Disconnect (Station)</li></dt>
<dd>If checked, the device will attempt to reconnect to the previously defined station in the event that a connection failure is detected.</dd>
<dt><li>Enable DNS Server</li></dt>
<dd>If checked, the ESPLC device will begin hosting a DNS server using the hostname given in the 'DNS Hostname' field.</dd>
<dt><li>DNS Hostname</li></dt>
<dd>This is the hostname that is used to access the device Web UI (instead of a local IP). IE: http://hostname</dd>
</dl></ul>

### Remote ESPLC Settings

<ul><dl>
<dt><li></li></dt>
<dd></dd>
<dt><li></li></dt>
<dd></dd>
</dl></ul>

### System Time Settings

<ul><dl>
<dt><li>Enable NIST Time Updating</li></dt>
<dd>If checked, the ESPLC device will attempt to connect to a remote time server (internet access required) and update its local clock to the time that is reported by the time server.</dd>
<dt><li>NIST Time Update Server</li></dt>
<dd>This is the hostname of the time server (default: 'time.nist.gov').</dd>
<dt><li>Time Server Port</li></dt>
<dd>This is the network port that the time server accepts requests on.</dd>
<dt><li>NIST Time Update Frequency</li></dt>
<dd>This is the update frequency that time updates are requested on (with variable units of time). It should be noted that most time server hosts recommend that updates not be requested too often, as it creates unnecessary burden on their servers. </dd>
</dl></ul>

***

# Firmware Update
This page is intended to allow a user to update the device firmware over the network. Currently, there is no status indicator show update progress, etc. Currently, if a user begins updating the firmware with this method, the only indication that the process has completed is the return of a "Page could not load" screen on their browser. This does not necessarily indicate that the update has failed. Possible refining of this feature may be pursued in future updates. 

### Available Fields
File browser, allowing for file type '.bin'.

***
