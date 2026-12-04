# Changelog

## 1.14.0 - 03/12/2026

- New Actions: **Broadcast actions** - broadcast your own intents to control other apps or trigger external tools (see **Actions** / **Broadcast actions**)
- New Actions: **Screen rotation 0°**, **Screen rotation 90°**, **Screen rotation 180°**, **Screen rotation 270°** (see **Actions** / **Actions**)
- New option: **Show/hide navigation bar** - this feature is available subject to the necessary permissions and on certain devices only (see **Misc** / **Gestures and navigation bar**)
- New option: **Disable system back gesture** - this feature is available subject to the necessary permissions and on certain devices only (see **Misc** / **Gestures and navigation bar**)
- Various bug fixes and improvements

## 1.13.0 - 23/11/2026

- New Option: **Exponential cursor movement** - modulation of the cursor's acceleration based on the tracker's acceleration (see **Auto Cursor** / **Behaviour**)
- New Option: **Activate on lock screen** - make Auto Cursor available on the lock screen (see **Misc** / **Lock screen**)
- Improved smoothness and responsiveness of of the tracker and cursor : lighter rendering, a more fluid cursor trail and continuous spring animations
- Various bug fixes and improvements

## 1.12.4 - 15/11/2026

- Various bug fixes and improvements

## 1.12.3 - 13/11/2026

- Introduction of an optional programme to support developer: if the app makes your daily life easier, a tip lets me spend more time on it: new features arrive sooner and bugs get fixed faster (see **Misc/Tips scheme**)
- Various bug fixes and improvements

## 1.12.2 - 09/11/2026

- New Action: **Temporarily disable triggers for Xms** (long click to modify the delay)
- New Actions: **Move the cursor to the beginning** and **Move the cursor to the end**
- New Option: ability to set the minimum duration for a long press on triggers up to 70 ms
- Added an option to set a time limit for the **Screenshot** action – see **Actions/Screenshot** (long press)
- Added an option to enable/disable Shizuku Actions - see **Required permission**
- New Option: ability to add shortcuts to launcher from **Misc**
- New Shortcuts: enable/disable triggers left/right/bottom
- Bug fixes: root gestures would freeze and become unresponsive after a certain amount of time
- Bug fixes: shortcuts were not always executed correctly
- Bug fixes: activities were not always executed correctly when using recent or previous apps
- Bug fixes: unnecessary **Google Play unavailable** notification
- Shizuku can now be used in place of the Root or Write Secure Settings permission for all relevant actions
- Improved handling of the user on/off switch to enable/disable the service
- Improvements to Keyboard Detection
- Improvements to Backup and Restore Management
- Improvements in calibration wizard
- Improved performance and reliability

## 1.12.1 - 16/09/2026

- Improved synchronisation between the brightness slider and the system brightness slider
- New option to fine-tune the synchronisation settings between the brightness slider and the system slider (see **Volume and brightness sliders**)
- Fixed a bug affecting the long-press action on the trigger
- Improvements to the management of the Root service
- New languages: Turkish, Vietnamese

## 1.12.0 - 31/08/2026

- New design of the sliders and possibility to choose orientation (see **Volume and brightness sliders**)
- New options : define the **single-click**, **long-click** and **double-click** actions for the list of recent apps
- New options for Shizuku and Root in recent apps : force stop, force stop and remove from recents, force stop and restart
- New option in recent apps : show information screen
- New option : display the app that has focus in the list of recent apps (see **Recent Apps**)
- New option : define slider background color and transparency (see **Volume and brightness sliders**)
- New option : hide/show auto brightness button (see **Volume and brightness sliders**)
- New option : choose position of auto brightness button (see **Volume and brightness sliders**)
- New option : hide/show volume type selection button (see **Volume and brightness sliders**)
- New option : choose position of volume type selection button (see **Volume and brightness sliders**)
- New option : disable or enable the triggers when the notifications pane is open (see **Misc**)
- New option : button to restore the default colour in the colour palettes
- Fixed a bug that prevented the multimedia volume slider from functioning correctly under HyperOS
- Fixed a bug affecting the use of the "Show cursor left/right" shortcuts
- Improved detection of clicks, long clicks, double clicks on triggers
- Fixed: the toggle tile was not available on some systems
- Fixed: the blacklist was not working properly with certain applications
- Fixed: incorrect display of the tutorial screen
- Fixed : under certain circumstances, the screen might stop responding when using the volume or brightness slider
- Memory footprint and performance improvements
- Update target API

## 1.11.1 - 12/06/2026

- Fix: Shizuku actions were not working properly on specific versions of Android

## 1.11.0 - 01/06/2026

- New Action: **Previous app** (Shizuku required)
- New Action: **Recent apps** (Shizuku required)
- New Action: **Kill current app** (Shizuku required)
- New Action: **Remove current app from recent apps** (Shizuku required)
- New Action: **Remove all apps from recent apps** (Shizuku required)
- New Action: **Previous app** (root required)
- New Action: **Recent apps** (root required)
- New Action: **Kill current app** (root required)
- New Action: **Remove current app from recent apps** (root required)
- New Action: **Remove all apps from recent apps** (root required)
- New option : tracker fling effect (see **Auto Cursor / Behaviour**)
- New traduction : Japanese
- Fix : In-app purchases were unavailable on certain versions of Android
- Fix : improved vibration support for recent versions of Android
- Fix : restoring preferences from a backup file could fail in certain circumstances
- Fixed a bug that prevented PIP from triggering when using the Home action

## 1.10.2 - 06/10/2025

- New option : sound on/vibrate (see **Toggle actions**)
- Fixed a bug preventing Shizuku from being handled correctly

## 1.10.1 - 26/08/2025

- Update target API
- Fixed a bug in vibration management
- Fixed a bug in the display of selected shortcuts for actions on menus or triggers

## 1.10.0 - 05/07/2025

- Graphical refresh of the interface

## 1.9.0 - 21/05/2025

- Possibility of adjusting color and transparency of the ring and dot part of the cursor
- Bluetooth toggle action removed for Android versions above 13
- Fix : Apparition of permanent cursor on screen when editing settings
- Alphabetical sorting of application shortcuts
- Minimum trigger height set at 5%
- Maximum trigger width set at 200px
- Various bug fixes and improvements

## 1.8.1 - 07/09/2024

- Various bug fixes and improvements

## <a href="https://github.com/toneiv/AutoCursor/milestone/15">1.8.0</a> - 06/09/2024

- New option : double click for trigger action (see **Trigger actions**) (Pro version)
- New option for revealing the trigger area in a colour of your choice when it is touched. This can be useful for triggering clicks and long clicks on the trigger area (see **Trigger actions**)
- Shizuku support for granting Write Secure Permissions
- In the free version, AutoCursor can now be selected from the list of applications that can be launched from the menu

## 1.7.10 - 29/08/2024

- Fix bugs with main Service on Android 34

## 1.7.8 - 28/08/2024

- New Action: **Select all text** to select the entire text of the text area in focus
- New Action: **Copy text** to copy the current selection to the clipboard
- New Action: **Cut text** to cut the current selection to the clipboard
- Fixed a bug in importing from backup files
- Update target API
- Various bug fixes and improvements

## 1.7.7 - 22/06/2023

- Improved management of foldable Android devices

## 1.7.6 - 21/06/2023

- Various bug fixes and improvements

## 1.7.5 - 21/06/2023

- Improved cursor and tracker animations
- Various bug fixes and improvements

## 1.7.4 - 31/05/2023

- Fixed a bug in importing from backup files
- Various bug fixes and improvements

## 1.7.3 - 23/05/2023

- Various bug fixes and improvements

## 1.7.2 - 17/05/2023

- Improved management of triggers when the keyboard appears
- The backup files now include the name of the application
- Various bug fixes and improvements

## 1.7.1 - 15/05/2023

- New option:**Keep accessibility running** tries to restore the accessibility service if it is killed by the system (see **Required permission**)
- Better support for rooted devices
- Various bug fixes and improvements

## 1.7.0 - 03/05/2023

- Support for the potential conflict with the tracker when a drag action is executed
- Redesign of animations
- New Action: **Turn off screen**
- Improved on-screen keyboard management
- Improved screen rotation management
- Improved display of available widgets
- Fixed bugs in the "Show left/right cursor" widget
- Fixed bugs in the "Temporarily disable triggers" actions
- Support for themed icons on Android 13

## 1.6.8 - 06/12/2022

- New Action: **Adjust Volume (System, Media, Notification, Ringtone or Alarm) with slider** (see **Media actions**)
- New Action: **Adjust Brightness with slider** (see **Actions**)
- Ability to set the thickness of a trigger to a minimum value of 5px
- Improved management of trigger rotation
- Various bug fixes and improvements

## 1.6.7 - 12/09/2022

- Improvement of the paste function
- New Actions: **Temporarily disable triggers for 5, 10 or 30s**

## 1.6.6 - 29/08/2022

- Vibration strength can now be adjusted up to 500ms

## 1.6.5 - 27/06/2022

- New Action: **Toggle Flashlight** (Android Marshmallow and up)
- New Action: **Scroll backward** and **Scroll forward** : can be used for example to scroll through a web page
- Ability to set the shape of the trigger (rectangle, rectangle with round corners, line) (see **Trigger look**)
- Ability to set the strength and colour of the halo for different state of the tracker (see **Settings** / **Color**)
- Ability to use an intent to activate/deactivate the trigger of your choice (see **https://autocursor.toneiv.eu/faq** / **Intent / Tasker**)

## 1.6.4 - 30/05/2022

- Various bug fixes and improvements

## 1.6.3 - 25/05/2022

- Various bug fixes and improvements

## 1.6.2 - 16/05/2022

- New: auto click with pointer on first release after swipe (see **Settings** / **Behaviour** / **Auto click**)
- New: auto click with pointer after each move (see **Settings** / **Behaviour** / **Auto click**)
- New: possibility to adjust color of the tracker when auto click is on (See **Settings** / **Colors** / **Tracker auto-click color and transparency**)
- New: menu available on the tracker with following actions : copy text, toggle auto-click, close (See **Settings** / **Behaviour** / **Action on long click**, **Action on double click**, **Action when clicking outside while pressing the tracker**)
- New: **Copy text** action available through the tracker menu
- New: improved animations, performance and memory footprint
- Fixed: bad behaviour of the Toggle Auto-rotate action
- Various bug fixes and improvements

## 1.5.7 - 10/03/2022

- New: improved compatibility with native Android navigation gestures
- Various bug fixes and improvements

## 1.5.6 - 26/02/2022

- Fixed: on some devices a significant delay could be observed when clicking on the tracker
- Various bug fixes and improvements

## 1.5.5 - 31/01/2022

- Fixed: a shift when manipulating the cursor could appear on some devices

## 1.5.4 - 15/01/2022

- Fixed: ability to define launcher in blacklist list
- Fixed: Auto Cursor now works on more system screens
- New: Ability to specify the location of the cursor on the screen when using the "Show left/right cursor" shortcut (see https://autocursor.toneiv.eu/faq#intent02)

## 1.5.3 - 10/01/2022

- Various bug fixes and improvements

## 1.5.2 - 16/12/2021

- Fixed: bug affecting click on trigger

## 1.5.1 - 16/12/2021

- New: **Recent applications menu** position : the position of the menu on the screen is now configurable (see **Recent Apps** / **Size and appearance**)
- New: Action/application/shortcut selection screens are now filterable
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/AutoCursor/milestone/13">1.5.0</a> - 08/12/2021

- New: **Recent applications action** available: including the ability to set sound and vibration on click and long click, the ability to set a blacklist (application not to be displayed in the recent menu) as well as the ability to customise columns, rows and icon size
- New: **Previous App** action can now be used instead of **Previous App Native** action
- New: vibration and sound can be set for trigger (see **Misc** / **Trigger sound and vibration**)
- New: vibration and sound can be set for cursor (see **Settings** / **Cursor sound and vibration**)
- New: Added information to fix the bug affecting the tab group view in **Google Chrome**: this is an option available in **Chrome** when an application uses the accessibility service (see in **Google Chrome** **Settings** / **Accessibility** / Uncheck **Simplified view for open tabs**)
- New: **Round corner on trigger** option : it is now possible to enable or disable this option (see **Trigger** / **Trigger look**)

## 1.4.7 - 16/10/2021

- Update **Google Play Billing Library** to 4.0.0

## <a href="https://github.com/toneiv/AutoCursor/milestone/12">1.4.6</a> - 11/10/2021

- Update **Target API level 30 (Android 11)**
- New: possibility to fix delay for the **Previous App Native** action (see **Choose Action** / **Actions** / **Previous App Native** then long click)
- New: **Fixed: top of the screen** option for **Vertical reference point** (see **Auto Cursor** / **Behaviour**)
- New: Option to temporarily turn off gestures when keyboard is showing (see **Misc** / **Keyboard Behaviour**)
- New: Option to show the nav bar when keyboard is showing (see **Misc** / **Keyboard Behaviour**)

## 1.4.5 - 01/07/2021

- New: possibility to reduce the long click delay of the cursor to 250 ms

## 1.4.4 - 29/04/2021

- Fixed: bug affecting icon color and transparency

## 1.4.3 - 28/04/2021

- Fixed: compatibility issue with backup and restore on **Android 11**
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/AutoCursor/milestone/11">1.4.2</a> - 22/03/2021

- New: possibility to add a glowing halo effect on tracker
- Improved **Click & drag** functionality
- Various bug fixes and improvements

## 1.4.1 - 03/03/2021

- New: possibility to add several independent triggers
- New: simplified interface for positioning triggers
- New: possibility to choose delay for long click activation on the cursor
- Improvement in click, long click and drag detection
- New: Hungarian translation thanks to István Kriskó (istvan.krisko@gmail.com)
- Memory footprint improvements
- Performance improvements
- Various bug fixes and improvements
- Fixed: missing translations available again

## <a href="https://github.com/toneiv/AutoCursor/milestone/10">1.3.5</a> - 08/01/2021

- New:  possibility to choose action on cursor long click (none, long click, click, remove cursor)
- New:  possibility to choose action on cursor long click and drag (none, drag)
- New:  possibility to choose color for the cursor
- Various bug fixes and improvements

## 1.3.4 - 04/01/2021

- New : sound feedback can be added for click and/or long click on the menus (see **Misc** / **Sound and vibration**)
- New : triggers can be set to remain in portrait mode position (see **Misc** / **Rotation behaviour**)
- New : triggers can be set to appear only in portrait or lanscape mode (see **Misc** / **Rotation behaviour**)
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/AutoCursor/milestone/7">1.3.3</a> - 09/12/2020

- New: cursor can be set to have no delay and thus remain on the screen until it is manually removed

## 1.3.2 - 05/12/2020

- Fixed: crash in tuto screen for **4.4. android version**

## <a href="https://github.com/toneiv/AutoCursor/milestone/8">1.3.1</a> - 04/12/2020

- Fixed: **Auto Cursor** is available again in settings screen in **Android 10**
- Overall efficiency and fluidity improvement
- Various bug fixes and improvements

## 1.2.1 - 20/11/2020

- Various bug fixes and improvements

## 1.2.0 - 19/11/2020

- New: option to remove the cursor by flinging it on any side of the screen (see **Auto Cursor** / **Behaviour**)
- New: navigation drawer
- Enhancement of interface lisibility
- Various bug fixes and improvements

## 1.1.15 - 10/11/2020

- New: option to choose animation on tracker click
- Various bug fixes and improvements

## 1.1.14 - 05/11/2020

- Various bug fixes and improvements

## 1.1.13 - 27/10/2020

- New: option to hide **Auto Cursor is displaying over other apps** persistent notification (see **Misc**)
- Fixed: compatibility with latest **Google Review API**
- Fixed: error with classic and modern cursor icon in **Android 4.4**

## 1.1.12 - 07/10/2020

- Various bug fixes and improvements

## 1.1.11 - 30/09/2020

- New: improvement in compatibility with **Android 11**
- Various bug fixes and improvements

## 1.1.10 - 02/09/2020

- Fixed: increased blacklist compatibility (especially with games)

## 1.1.9 - 01/09/2020

- New: interface enhancements
- Various bug fixes and improvements

## 1.1.8 - 28/08/2020

- Fixed: unexpected crash in tutorial screens for **Android 4.4**

## 1.1.7 - 26/08/2020

- Fixed: on some devices, the purchase service for the **Pro version** was not working properly

## 1.1.6 - 24/08/2020

- Various bug fixes and improvements

## 1.1.5 - 09/08/2020

- Various bug fixes and improvements

## 1.1.4 - 09/08/2020

- New: improvement for click on trigger detection
- Various bug fixes and improvements

## 1.1.3 - 08/08/2020

- New: improvement in compatibility with future **Android 11**
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/AutoCursor/milestone/6">1.1.2</a> - 06/08/2020

- New: option to choose size of the cursor
- New: option to choose shape of the cursor
- New: option to choose animation on cursor click
- New: live update of cursor and tracker when editing options
- Various bug fixes and improvements

## 1.1.1 - 28/07/2020

- New: ability to remove 250ms delay on click (when **No Action on Double click** is selected)
- Various bug fixes and improvements

## 1.1.0 - 27/07/2020

- Various bug fixes and improvements

## 1.0.1 - 08/07/2020

- Various bug fixes and improvements

## <a href="https://github.com/toneiv/AutoCursor/milestone/5">1.0.0</a> - 06/07/2020

- New: ability to duplicate settings from one side to another (see **Trigger** / **Template**)
- New: ability to define action on double click on the tracker
- New: ability to define action on click outside the tracker
- New: ability to define action when clicking outside while pressing the tracker
- New: ability to define a vertical dynamic reference point for the tracker (see **Cursor** / **Vertical reference point**)
- New: ability to define waiting time for second action on each trigger (see **Trigger** / **Actions**)
- Fixed: the cursor launched with shortcuts did not always reach the side
- Fixed: the cursor launched with shortcuts wasn't set properly on landcape mode

## <a href="https://github.com/toneiv/AutoCursor/milestone/4">0.9.3</a> - 01/07/2020

- New: min delay for disapperance of cursor set to 200ms
- New: 2 shortcuts, show cursor left and show cursor right

## <a href="https://github.com/toneiv/AutoCursor/milestone/3">0.9.2</a> - 29/06/2020

- Fixed: enhanced precision when dragging the cursor
- Fixed: prevents accidental clicks when dragging the cursor
- New:  possibility to choose the style for the tracker countdown
- New:  ability to precisely position the triggers as a percentage of the screen
- New:  live update of the trigger when changing its settings

## 0.9.1 - 25/06/2020

- Fixed: the cursor did not display correctly in landscape mode

## <a href="https://github.com/toneiv/AutoCursor/milestone/2">0.9.0</a> - 22/06/2020

- New: possibility to choose the sensitivity to cursor movement
- New: Auto Cursor is available when Quick Settings is displayed
- Fixed: improved management of clicks and long clicks on triggers
- Overall efficiency and fluidity improvement

## 0.8.5 - 18/06/2020

- Fixed: cursor will not interact with triggers or tracker while moving
- Fixed: cursor stopped working unexpectedly with some devices
- Various bug fixes and improvements

## <a href="https://github.com/toneiv/AutoCursor/milestone/1">0.8.4</a> - 17/06/2020

- New: improved cursor drag functionality: ability to perform complex move
- New: animation when performing drag or move
- New: improved cursor trail fluidity
- New: added cursor trail effect
- New: 2 shortcuts, start and stop Auto Cursor
- Fixed: less intrusive popup warning for Huawei devices

## 0.8.3 - 09/06/2020

- Fixed: bug with **Google Play**

## 0.8.2 - 08/06/2020

- New: cursor now available for **Android** Versions lower than **Nougat (24)**

## 0.8.1 - 08/06/2020

- New: cursor compatibility mode to improve its operation with some versions of **Android**
- Fixed: the tracker was not correctly drawn when changing dimensions
- First public release
