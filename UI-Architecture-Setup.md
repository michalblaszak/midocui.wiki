UI Architecture Setup
=====================
The root of the UI design is Desktop component.
It contains the following components:
1. System level menu bar - it's different and independent from window level menu bars.
2. System level status bar - it's different and independent from window level status bars.
3. The list of open windows.

Desktop Navigation
==================
Alt-x - exit the application - closes the entire UI and ends the program.
Alt-F10 - activates/deactivates the system level menu bar.
Ctrl-Tab - moves focus the next window (the window sequence is determined by the order in which they were opened).
Alt-c - closes the currently active window.

System Menu Bar Navigation
==========================
Alt-F10 - deactivates the system level menu bar.
F10 - same as Alt-F10.
Left/Right Arrow - moves highlight to the previous/next menu item.
Enter - activates the selected menu item.
Unhandled keystrokes are consumed and are not passed to further processing.
