_**Needs rewriting**_

We will be writing our code in Python. For catching events from input devices we will use xwininfo and xev tools. Xwininfo will give the name and id of the active window, of those the former can be used to find the list of shortcuts available for that window and the latter is needed for xev in order for it to know which window to watch. Xev will list all events from the keyboard and mouse, from which the necessary information must be filtered out and transformed to a usable format.

Since there are no proven benefits in regards of using keyboard over mouse or vice versa, we will need to find other ways to keep the users engrossed. For that reason we will bring in the principles of gamification.

Gamification is the act of taking game design elements and using them in non-game context. Most commonly that involves the scoring system. Our solution will be based on a research paper called “A User-Centered Theoretical Framework for Meaningful Gamification” by Scott Nicholson, 2012.

According to the paper, using scores or achievements can keep the user motivated to keep using the program and as a result, to learn more. However, these goals must come from the user themselves as only then it will be meaningful for the user and will not feel forced.

The information presented to the user must be situationally relevant: they need to see information regarding to the action they just performed, not all possible actions.

Although presenting a score to a user can be motivating, this score must actually carry meaning. By presenting raw numbers to the user, it will only make the user question the motives behind that scores, without providing any value. However, by putting that info into an understandable form, e.g. percentage comparing mouse and keyboard usage, the user will actually benefit from that score and will want to improve it.