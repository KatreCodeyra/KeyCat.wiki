##Description of the technological solution
* Python
* [OpenCV](http://opencv.org/)

The code is written in Python. For catching events from input devices we use _xwininfo_ and _xev tools_ or their alternatives. _Xwininfo_ will give the name and the id of the active window, which can be use to find the list of shortcuts available for that window and the latter is needed for _xev_ in order for it to know which window to watch. _Xev_ will list all events from the keyboard and mouse, from which the necessary information must be filtered out and transformed into usable format.

In order to identify which button was clicked on a specific window, we will use [OpenCV](http://opencv.org/). OpenCV is used for computer vision. In our application we will use it to analyze a screenshot of the given area where a mouse click happened. We will try to match an icon template against the screenshot of the area. If we find a match for the template, we can then conclude that the action happened and we will know what the action was.

##Description of papers used
* [“A User-Centered Theoretical Framework for Meaningful Gamification”](http://scottnicholson.com/pubs/meaningfulframework.pdf) - Scott Nicholson, 2012

Since there are no proven benefits in regards of using keyboard over mouse or vice versa, we need to find other ways to keep the users engrossed. For that reason we will bring in the principles of gamification.

Gamification is the act of taking game design elements and using them in non-game context. Most commonly that involves the scoring system. Our solution will be based on a research paper called [“A User-Centered Theoretical Framework for Meaningful Gamification”](http://scottnicholson.com/pubs/meaningfulframework.pdf) by Scott Nicholson, 2012.

According to the paper, using scores or achievements can keep the user motivated to keep using the program and as a result, to learn more. However, these goals must come from the user themselves as only then it will be meaningful for the user and will not feel forced.

The information presented to the user must be situationally relevant: they need to see information regarding to the action they just performed, not all possible actions.

Although presenting a score to a user can be motivating, this score must actually carry meaning. By presenting raw numbers to the user, it will only make the user question the motives behind that scores, without providing any value. However, by putting that info into an understandable form, e.g. percentage comparing mouse and keyboard usage, the user will actually benefit from that score and will want to improve it.
