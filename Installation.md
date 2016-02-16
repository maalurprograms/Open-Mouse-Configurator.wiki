### 1. xbindkeyconf Folder
You need to have the xbindkeycfg folder. It contains the following Items:
* omc_profiles: This file sends the key that you mapped on you’re mouse to the system.
* send_key.py: This file contains your profiles.

Copy the folder to your user home and rename it from `xbindkeyconf` to `.xbindkeyconf`.

### 2. Install packages
Use: `sudo apt-get install xbindkey xautomation`

Now you should have a .xbindkeysrc file in you’re home directory. That file has the following syntax:

    `
    "[command]"
      b:[Buttonnumber] = [key(combination)]
    `
In our case that is:

    `
    "python [your path to home]/.xbindkeyconf/sendkey.py Page_Up"
      b:9
    `
If you press now the up thumb button it will send Page Up.

### 3. Restart service after manual editing

After editing kill process with `killall xbindkey` and then restart with `xbindkey`

Documentation: http://linux.die.net/man/1/xte