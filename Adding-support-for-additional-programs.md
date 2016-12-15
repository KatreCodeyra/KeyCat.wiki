In order to add support for a new program a couple of things are needed - a bunch of button templates, the program name and shortcut key values.
Button actions for a program are stored in a JSON array that is made up of objects such as the one that follows:

    {
        "program": "chrome",
        "id": "chrome_new_tab",
        "name": "New tab",
        "templates": [
              "data/buttons/chrome/new_tab_template.png",
              "data/buttons/chrome/new_tab_button.png"
         ],
        "shortcuts": [[37, 28]]
    }     

The program property refers to the program window name.

The id property is a unique identifier given to the specific button. Can be anything, but for clarity it's best to do _program name_ + _button name_.

The name property is for clarity.

The templates array refers to the image templates of the button to detect.

The shortcuts property refers to the shortkey codes that are used as a shortcut for the action. In the above example 37 refers to "LCtrl" and 28 refers to the "T" button. The keycodes can be seen in the "key_codes.py" file.

##An example of adding a new action to be detected by a program.

First we open a window of the desired program which we want to add support for.
Then we get the window name for the desired program using the command:

     basename $(ll /proc/$(xprop _NET_WM_PID | awk "{print \$NF}")/exe | awk "{print \$NF}")

Once the above line is run a reticle will appear and once you click on a window, it will print its name out into the terminal.

Alternatively, if that doesn't work, then one could go into the code, open up the Python file "program_identifier.py", navigate to the method "_get_program_name_from_path" and add a print to that line like so:

![](http://i.imgur.com/T89RtJ6.png)

And run the program from the terminal with the usual command "python keycat". When you click on a window, then the identifier will be printed out into the terminal.

For our example it will be "firefox".
After that we take a screenshot of the button that we want to add support for. It should be in its selected form(clicked, if it looks different than when selected).
In this instance it will be the "New Private Window" button.

![](http://i.imgur.com/TL46mBq.png)

Save the image under your keycat project folder with the name you desire. I'm going to name it "private_window.png" and store it in a newly created folder called "firefox" under keycat/data/buttons/.

![](http://i.imgur.com/j8tnYiU.png)

When hovering over the button, Firefox tells us that the shortcut for this action is Ctrl + Shift + P. We need the keycode values for these buttons, so we can open up "key_codes.py" and look for the corresponding values in the list. We can see that LCtrl is 37, LShift is 50, P is 33.

Now we're in a position where we have the program identifier, the icon for the button and the keycodes for the shortcuts. Open up buttons_config.json, add to the "buttons" array property an object like this:

    {
        "program": "firefox",
        "id": "firefox_private_window",
        "name": "Private window",
        "templates": [
              "data/buttons/firefox/private_window.png"
         ],
        "shortcuts": [[37, 50, 33]]
    }   

If your button has varying looks, then you can include them all in the array.
The buttons_config.json file should look something like this now:

![](http://i.imgur.com/Ewg0vmp.png)

Finally you should include an empty **__init__.py** file in the newly created program's folder. This'll make sure that the new templates get initialized for your program. 
Alternatively you can skip adding the file and simply delete your database.db file located under keycat/data instead.
The final result should look like this in the file hierarchy:

![](http://i.imgur.com/CHx28Zx.png)

Now when you run the program, it should understand when you click on the "New Private Window" button and pop up a notification informing you of the shortcut you could use instead.