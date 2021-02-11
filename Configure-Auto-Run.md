Tutorial Via [Tom's Hardware](https://www.tomshardware.com/how-to/run-script-at-boot-raspberry-pi) By [Avram Piltch](https://www.tomshardware.com/author/avram-piltch)
How to Run a Script at Raspberry Pi Boot

1. Edit your crontab list by typing:

sudo crontab -e
You can launch crontab without entering sudo, but if you do, you won’t be able to run scripts that require admin privileges. In fact, you get a different list of crontabs if you don’t use sudo so don’t forget to keep using it or not using it.

2. Select nano if you are prompted to ask for an editor.

Raspberry Pi Tutorial
(Image credit: Tom's Hardware)
A file opens.

3. Add a line at the end of the file that reads like this:

@reboot python3 /home/pi/myscript.py
The line has to begin with @reboot which tells it to run every time you boot the Raspberry Pi. If it’s a Python script, you’ll want to put the command to launch the python or python3 interpreter followed by the full path to your Python script. 

If it is a Bash script or another app, just put the full path to it.

Raspberry Pi Tutorial
(Image credit: Tom's Hardware)
4. Save and exit. In nano, you do that by hitting CTRL + X, answering Y and hitting Enter when prompted.

5. Make your script executable if it is a Bash script. Python scripts won’t need to be executable because the python interpreter already is. You can make any script executable by typing 

sudo chmod a+x FILENAME
If you want to remove your script from the crontab, simply type sudo crontab -e again and remove or comment out that line. Note that, if you are building a project that doesn’t require you to use the windowed environment, you can save system resources by configuring the Raspberry Pi to boot to the command line by entering sudo raspi-config and then navigating to Boot Options -> Desktop / CLI and selecting Console Autologin.