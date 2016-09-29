# Problem
Shortcut Helper will help users learn keyboard shortcuts by showing a notification in the corner of the screen every time the user performs an action with the mouse that can also be achieved with a keyboard shortcut. The notification will show the shortcut and then fade away, in order to not interrupt the normal workflow of the user. Over time the user will remember the shortcuts and will become more proficient in using their keyboard for tasks that they previously conducted with the mouse.  
The shortcuts that Shortcut Helper knows, will be program based. Since many users like to use their own custom shortcuts, they also will have the option of changing the saved shortcuts in Shortcut Helper to match their preferences.  
The user can also see statistics comparing their keyboard and mouse usage. This will give the user an overview of their progress and will also encourage them to improve.  
These kinds of programs already exist, e.g. KeyRocket and AltMOUSE for Windows, Hotkey EVE and KeyCue for Mac. However, there are no programs like that for Linux. There is ShortcutFoo, which enables the user to practice shortcuts, however, this is done completely out of its normal context, as the user will simply see a text telling them which action to perform.
# Target group
Our target group consists on Linux users who wish to improve their keyboard shortcut knowledge and generally increase their keyboard usage at the expense of mouse usage. An example of such a user might be someone who works on their computer most of the day and wishes to spend less time moving their hand between the mouse and keyboard, as it can take a few moments to find the right place on the keyboard.  
We will be searching for potential users from Linux forums and Linux subreddit.
# Key functional requirements
The program will display an alert in the bottom right corner of the screen when the user performs an action with the mouse that could be substituted with a keyboard shortcut.  
The user will be able to use custom shortcuts.  
The user will see statistics of their keyboard shortcut and mouse usage comparison.
# Key non-functional requirements
The program must display an alert within a second of a mouse click that can be performed via keyboard shortcut.  
The program must not be obtrusive, it must not break the user’s normal workflow (e.g. by forcing them to click a button in order to close the alert).
# Technological solution
We will be writing our code in Python. For catching events from input devices we will use xwininfo and xev tools. Xwininfo will give the name and id of the active window, of those the former can be used to find the list of shortcuts available for that window and the latter is needed for xev in order for it to know which window to watch. Xev will list all events from the keyboard and mouse, from which the necessary information must be filtered out and transformed to a usable format.  
SInce there are no proven benefits in regards of using keyboard over mouse or vice versa, we will need to find other ways to keep the users engrossed. For that reason we will bring in the principles of gamification.
# Motivation for technological solution  
Gamification is the act of taking game design elements and using them in non-game context. Most commonly that involves the scoring system. Our solution will be based on a research paper called “A User-Centered Theoretical Framework for Meaningful Gamification” by Scott Nicholson, 2012.  
According to the paper, using scores or achievements can keep the user motivated to keep using the program and as a result, to learn more. However, these goals must come from the user themselves as only then it will be meaningful for the user and will not feel forced.  
The information presented to the user must be situationally relevant: they need to see information regarding to the action they just performed, not all possible actions.  
Although presenting a score to a user can be motivating, this score must actually carry meaning. By presenting raw numbers to the user, it will only make the user question the motives behind that scores, without providing any value. However, by putting that info into an understandable form, e.g. percentage comparing mouse and keyboard usage, the user will actually benefit from that score and will want to improve it.
