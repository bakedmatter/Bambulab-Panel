Printer Panel
Control a Bambu Lab 3D printer from your phone over your own network. A Windows PC runs a small bridge; your phone opens it in a browser. No cloud account is involved.

Unofficial project. Not affiliated with, endorsed by or supported by Bambu Lab. Use it at your own risk.

What it does
Print progress, layer and time left; pause, resume and stop
Live camera and light
Nozzle, bed and part fan
Print speed
Homing and movement (locked while printing)
It does not upload files or start prints.

Compatibility
Developed against a Bambu Lab A1 on firmware 01.05.00.00. Status, connection and acceptance of light, fan, nozzle, bed and speed commands were checked on that printer. Homing, movement and pause/resume/stop have automated tests against a simulator only. Other models are untested.

The PC needs 64-bit Windows 10 or 11.

Set up the printer
On the printer's screen, open the network settings and turn on LAN Only Mode.
Turn on Developer Mode in the same menu.
Switch the printer off and on again.
Note the access code shown there.
Without Developer Mode, firmware 01.05 refuses fan, temperature and movement commands (HMS 0500-0500-0001-0007). Status still works.

Trade-off: Developer Mode turns off the printer's command checks and its cloud connection. Anyone on your network who has the access code can then control the printer.

Install
Download PrinterPanelSetup.exe from this repository's Releases page and run it. It is not code-signed, so Windows may show a SmartScreen warning.
Choose a private settings folder and click Install.
Enter the printer details and choose a PIN.
Read the explanation, then click Run in background. The icon is near the clock, possibly under the ^ arrow.
On your phone, on the same network, open the address shown and enter the PIN.
Run the installer again to update, reconfigure or uninstall.

Run from source
Developed with Python 3.10; newer versions should work but are untested. There is nothing else to install.

python printer-panel\server.py
--setup enters the printer details again and --reset deletes them. Tests use a simulated printer and never contact a real one:

python printer-panel\tests\test_setup.py
python printer-panel\tests\test_panel.py
Build the installer
installer\build.ps1 uses the C# compiler included with Windows and bundles a Python 3.10 (64-bit) folder, which must be signed by the Python Software Foundation:

powershell -ExecutionPolicy Bypass -File installer\build.ps1 -Python C:\path\to\Python310
Security
The settings file holds the access code unencrypted. Never commit or share config.json or printer-panel-config.json; .gitignore excludes both.
The phone connection is plain HTTP protected by a PIN. Use it only on a network you trust, and do not forward port 8090 to the internet.
The printer's certificate is remembered on first connection, and a changed certificate is refused.
Temperatures and movement are limited, and only a fixed list of commands can reach the printer.
If your access code is ever exposed, change it on the printer.
Troubleshooting
Problem	Try
"Port 8090 is in use"	Another copy is running. Exit it first.
"The printer is blocking control"	Turn on LAN Only Mode and Developer Mode, then restart the printer.
Phone cannot connect	Use the same Wi-Fi (not a guest network) and run the installer again to add the firewall rule.
Address stopped working	Reserve the PC's and printer's IP addresses in your router.
Credits and license
Code: MIT. Protocol details come mainly from OpenBambuAPI, an unofficial reference.

Not covered by the MIT license:

Icon: from icon-icons.com (icon 52951), under its author's own terms.
Python and OpenSSL: included in the installer under their own licenses, which are installed as runtime\LICENSE.txt.
Bambu Lab and its product names are trademarks of their owner.
