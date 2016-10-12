I tested how Xev calculates mouse position. I found out that the top of the window has coordinates (0, 0), however, it is possible for these numbers to also be negative. That can happen, when the cursor goes over the window frame (also including the area where the program name and minimize, maximize and close buttons are located).

Coordinates depend only on the window.

When cursor goes out of the program window then no mouse data is collected.