### 1. `xbindkeyconf` Folder
You need to have the folder `.xbindkeyconf` in you’re home directory. If it not exists just create it.
In this folder you have to put a file with no content called `omc_profiles`.

Now copy this code in a file called `sendkey.py` also in the `.xbindkeyconf` folder:

    from subprocess import Popen, PIPE
    from time import sleep
    import sys
    
    
    def keypress(sequence):
        p = Popen(['xte'], stdin=PIPE)
        p.communicate(input=sequence)
    
    commands = list()
    args = sys.argv[1].split("+")
    i=0
    
    for arg in args:
    try:
        if(args[i+1]):
            commands.insert(i, "keydown "+arg)
            commands.insert(i+1, "keyup "+arg)

    except:
        commands.insert(i, "key "+arg)
    i+=1

    command = "\n".join(commands)+"\n"
    
    keypress(command)

Now copy this code in a file called `restart_services.sh` also in the `.xbindkeyconf` folder:

    killall xbindkeys
    xbindkeys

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