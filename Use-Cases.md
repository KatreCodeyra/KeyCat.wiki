1. Use Case: **Show shortcut alert upon mouse click**
2. Task ID: [#8](../../issues/8), [#11](../../issues/11), [#13](../../issues/13), [#14](../../issues/14), [#15](../../issues/15), [#16](../../issues/16), [#27](../../issues/27), [#28](../../issues/28)
3. Primary actor: User, KeyCat software
4. Precondition: KeyCat and Sublime text editor are running
5. PostConditions: Shortcut alert is displayed in the bottom right corner
6. Basic Flow: 
  1. User clicks something in Sublime text editor.
  2. KeyCat recognizes what action was performed by the click.
  3. KeyCat matches performed action with a keyboard shortcut.
  4. KeyCat displays the keyboard shortcut alert in the bottom right corner of the screen.
7. Alternate Flows:
  1. If the click captured in step 2 of the Basic Flow is part of a bigger sequence of clicks, then
    1. Wait for next click
      
    Example: User is clicking "File -> Save" the first click is "File" and could be matched to "Alt" keyboard shortcut. KeyCat should wait for second click. Second click "Save" determines that keyboard shortcut should be "Alt+S".
  2. In step 3 of Basic flow, if the action has no matched keyboard shortcut, then no alert should be shown (as opposed to showing a keyboard shortcut with a partial match).

__

1. Use Case: **User performs displayed keyboard shortcut**
2. Task ID: [#21](../../issues/21), [#22](../../issues/22), [#23](../../issues/23), [#24](../../issues/24)
3. Primary actor: User, KeyCat software
4. Precondition: The User has seen keyboard shortcut displayed at the end of Use Case 1
5. PostConditions: Action intended by user is performed in Sublime text editor
6. Basic Flow:
  1. User performs the keyboard shortcut (instead of doing mouse clicks)
  2. Intended behaviour is seen from Sublime text editor
  3. KeyCat saves event statistics
7. Alternate Flows:
  *-