
# Requisites
<ul><dl>
<dt><li><a href="https://code.visualstudio.com/download">Visual Studio Code</a></dt> <dd>This is the IDE environment used for the ESPLC project.</dd></li>
<dt><li><a href="https://platformio.org/install/ide?install=vscode">Platform IO</a></dt> <dd>Platform IO is an extension for Visual Studio code that facilitates embedded system development.</dd></li>
<dt><li><a href="https://platformio.org/platforms/espressif32">ESP-32 Framework</a></dt> <dd>This framework installs into Platform IO, and contains all of the necessary libraries needed for compiling the project.</dd></li>
<dt><li><a href="https://github.com/aswmkm/ESPLC">ESPLC Source Code</a></dt> <dd>This is the project source code, as hosted on GitHub.</dd></li>
</ul></dl>

***

# Setting up the Environment

<ol>
<li>Download and install Visual Studio Code.</li>
<li>Follow the instructions given in the link above (in Requisites) for installing Platform IO.</li>
<li>Install the Espressif 32 platform in Platform IO.</li>
</ol>

***

# Compiling and Flashing to the Device

<ol>
<li>Download the ESPLC project files by cloning the repository onto your device. Open the project folder in VSCode.
<li>Compile the files by selecting 'Build' at the bottom of the window. This button is denoted by a checkmark.
<li>After building, the program must be uploaded to the board using the 'Upload' button at the bottom of the window. This is denoted by a right-facing arrow. ***NOTE: For successful communication to occur you may need to hold down the BOOT button on your ESP32 board. This is the only other button on the board besides ENABLE.**
<li>After a successful upload, the board is ready to receive logic scripts via the web interface.
</ol>
