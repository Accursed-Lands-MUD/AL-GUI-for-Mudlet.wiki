Workflow.

Merge the code into main.

Leverages
- https://github.com/demonnic/muddler/wiki/CI#on-github
- https://github.com/Accursed-Lands-MUD/AL-GUI-for-Mudlet/blob/main/.github/workflows/ci.yml

Build action creates an mpackage file
https://github.com/Accursed-Lands-MUD/AL-GUI-for-Mudlet/actions/runs/22547101343

Download it and change the binary to the version number and upload it into a new release:
alui.mpackage
alui_1.2.3.mpackage

Github will add a .zip ending to it, rename it to remove that extension.

https://github.com/Accursed-Lands-MUD/AL-GUI-for-Mudlet/releases/new

Once published with the version tag, grab the mpackage location for the mud code:
https://github.com/Accursed-Lands-MUD/AL-GUI-for-Mudlet/releases/download/v1.2.3/alui_1.2.3.mpackage.zip

Follow the guide here to make it live in the mud:
- https://github.com/Amirani-al/Accursedlands-LIB/wiki/Mudlet-release-integration

Once those files are updated, logging in should present:


[ INFO ]  - Downloading and installing package 'alui_123' (url='https://github.com/Accursed-Lands-
MUD/AL-GUI-for-Mudlet/releases/download/v1.2.3/alui_1.2.3.mpackage').
