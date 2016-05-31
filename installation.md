Kabuki comes with an installer `install_to_pyboard.py`. Obviously this is specific to the Pyboard. Kabuki files are copied to the `lib/` directory and a `main.py` file will be created. Your program is then written in `nodes.py`. After installation, reboot the Pyboard. The `nodes.py` program will be loaded and run. This is the only reboot you'll need to do as you develop your programs.

You can now freely modify `nodes.py`. Once you have done so, simply press the user button to reload `nodes.py`. If your program throws an Error you'll get a red/blue flashing light sequence. You can connect to the Pyboard with `screen` or a terminal program to get the error report. Fix your `nodes.py` file and reload with the user button. No need to disconnect and eject/unmount the Pyboard.

Of course this approach takes over the user button. You are free to run your program a number of other ways. If you want to run your program with your own `main.py` file, you'll need to call `kabuki.run()` to kick off the main loop.

Note that the installer is pretty Mac OSX oriented. I don't have Windows or Linux available so I would welcome help in writing and installer for those platforms.