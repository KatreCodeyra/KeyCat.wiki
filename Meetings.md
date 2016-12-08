# 8. Decemeber 2016
Participants: Asko, Katre, Hans, Maksim, Marko  
Duration: 100 min

Overview:
* We now have a website

Decisions:
* We will take screenshots of more programs for next week
  * Katre takes galculator
  * Hans takes VLC

# 1. December 2016
Participants: Asko, Katre, Hans, Janne, Maksim, Margus, Marko  
Duration: 86 min

Overview:
* Program is basically ready. Need to add support for more programs apart from Chrome now.

# 24. November 2016
Participants: Katre, Hans, Maksim, Margus, Marko  
Duration: 97 min

Overview:
* Found a way to count downloads

Decisions:
* Need more gamification

# 17. November 2016
Participants: Katre, Hans, Maksim, Margus, Marko  
Duration: 102 min

Overview:
* Set up a virtual machine for testing

Decisions:
* Need to find a solution to different button lengths problem
* Need to find a solution to keycodes problem
* Need to add version numbers to required packages
* Need to make sure only one instance is running
* Need to make sure statistics are accessible even after version change
* Datafile goes under home into a hidden folder

# 10. November 2016
Participants: Asko, Hans, Katre, Maksim, Margus, Marko  
Duration: 2h

Overview:
* Program currently works for sure in Ubuntu and its different versions.

Decisions:
* Might be possible to listen to button click events, but it's not reliable. Will have to look into it.
* Need to make installation easier for customers.

# 3. November 2016
Participants: Hans, Katre, Maksim, Margus  
Duration: 2h

Overview:
* We can now install our program using pip

Decisions:
* We now need to find a way to close the program

# 27. October 2016
Participants: Asko, Hans, Janne, Katre, Maksim, Margus, Marko  
Duration: 2h

Overview:
* We now have one working button
* Problems with running the program

Decisions:
* Image recognition is fast, but we need to convert the screenshot first
* We should make the image black and white
* We will save the templates in black and white as well

# 20. October 2016
Participants: Hans, Katre, Maksim, Margus, Marko  
Duration: 2h

Overview:
* Maksim worked on database and figured out what kind we need
* Katre worked on notifications and concluded we should use the built in notification system
* Margus worked on keyboard input and taking screenshots of a specific part of the screen
* Hans worked on getting OpenCV to work. Initially tried to make it read text but that did not work so will proceed with template matching

Decisions:
* Figure out how to filter templates to improve speed
* Replaced Sublime Text with Google Chrome
* We will start promoting our program when we have an initial working version

Tasks for next time can be found under milestone 'Week 8'.

# 13. October 2016
Participants: Asko, Hans, Janne, Katre, Maksim, Margus, Marko  
Duration: 1h

Overview:
* Discussed development progress

Decisions:
* Guesstimate is a good word and we will continue using it
* Assigned tasks for next week
* Hopefully eventually our program will start to grow on its own, with users adding their own favourite programs
* Once we have an initial working product we will start involving other people, but it should not be too early. We should have something presentable
* Next time we will have: working input detection, working click detection for one button, working simple analysis, notification in a corner

# 06. October 2016
Participants: Asko, Hans, Katre, Maksim, Margus, Marko  
Duration: 2h

Overview:
* Hans and Margus gave an overview of their findings (taking screenshots and analysing them)
* Decided that we should clear out the gray areas and start working on our project
* Discussed how to make the installation of our program easier

Decisions:
* For us it is not important to earn money but rather to spread our program and hopefully find other experienced contributors

Tasks for the next time:
* Hans will rewrite the text of [[Technological solution]]
* We will work on Sublime Text only in the beginning
* We will focus on the menu and add other sections later
* Performance is not the biggest concern in the beginning
* Asko is responsible for making sure we have everything in order for the next deadline

# 29. September 2016
Participants: Asko, Hans, Katre, Margus  
Duration: 2h

Decisions:  
* Every feature will be in its own branch, where it will be reviewed and then merged to default branch
* We will use Fleep for our conversations
* PyCharm is the recommended IDE
* We will use OpenCV for detecting mouseclicks
* We will write tests  
* We will use the current newest version of Python
* We will start from Sublime Text

Tasks for the next time:  
* Setting up the project base (Maksim)  
* Researching Python Clean Code rules and finding a way to enforce it, like with ESLint for JavaScript (Janne)  
* Finding out how to use Python to take a screenshot of only one program (Asko)  
* Finding out how long does it take to take a screenshot and if it is fast enough (Margus)  
* Finding out how long it takes to analyze an image (Hans)  
* Finding out how to get the location of the cursor and what is it in relation to (Katre)  