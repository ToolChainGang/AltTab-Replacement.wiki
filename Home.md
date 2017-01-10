# AltTab-Replacement

This is a replacement for the Alt-Tab behaviour on linux Cinnamon.

The new version lists the Alt-Tab icons in a fixed, unchanging order. The user can
optionally specify the sort order by setting an environment variable.

<ul>
<li><a href="#Problem">The Problem Statement</a></li>
<li><a href="#ClassAndTitle">Determining class and title</a>
<li><a href="#SettingSortOrder">Setting the sort order</a></li>
<li><a href="#Installation">Installation</a></li>
</ul>

<a class="anchor" href="#Problem">
## The Problem Statement
</a>

On linux/Cinnamon (and windows), pressing &lt;alt&gt;&lt;tab&gt; pops up a list of active applications, allowing the user to
navigate and select a window to switch to. When a different window is selected, the current window is pushed down, and
the new window comes forward.

<img align="right" src="https://github.com/ToolChainGang/AltTab-Replacement/wiki/images/TaskOrder1.png">

The problem is that alt-tab sorts the windows in least-recently-used order; meaning, the window you are in is the 1st
position, the one you were in last is in 2nd position, and so on.

This works for switching between two - and only two - windows, but if you need three or more it quickly becomes a
permutation engine. Selecting the 4th window puts the 1st window in 2nd place, the 2nd window in 3rd place, and so on.

<img align="right" src="https://github.com/ToolChainGang/AltTab-Replacement/wiki/images/TaskOrder2.png">
<img align="right" src="https://github.com/ToolChainGang/AltTab-Replacement/wiki/images/TaskOrder3.png">

For example, if you simultaneously use an editor for source, a command window to build, and a third window for test
(seeing the results), you cannot quickly switch between windows because the ordering is always different. You have to
stop, look at the list, recognize the icons, and then tell your fingers how many times to tap the <tab> key.


Add one or two more apps (a file explorer say, or a system monitor) and it rapidly becomes an exercise in fumbling and
redoing while paying attention: your fingers *want* to learn a fixed action to switch to the editor, but half the time
they go somewhere else and you have to stop, look, and recover.

It's annoying as hell.

This new version always presents the tasks in a fixed order. Additionally, the user can specify the sort order by
setting an environment variable.

<a class="anchor" href="#ClassAndTitle">
## Determining class and title
</a>

The new Alt-Tab behaviour is determined by the CLASS and TITLE of the application window.

The CLASS identifies the application that is running, and will be something like "Firefox" or "Nemo".

The TITLE identifies what the application is showing, such as a specific web page
(firefox) or directory (Nemo). It is the string shown in the taskbar, and will be something like
"Google - Mozilla Firefox" or "Home", depending on what your application is doing at the time.

To list the window classes and titles:

````bash
#
# List all window titles
#
wmctrl -l -x | awk '{print substr($0,index($0,$5))}'

#
# List all window classes
#
wmctrl -l -x | awk '{ print substr($3,1+index($3,".")) }'

````

<a class="anchor" href="#SettingSortOrder">
## Setting the sort order
</a>

The user can set the sort order using environment variables:

1. In workspace n, the sort order is determined by "ALTTABORDERn" if this variable exists.
2. Otherwise, the sort order is determined by "ALTTABORDER" if this variable exists.
3. Otherwise, the windows are sorted by title.

The ALTTABORDER variables contain a list of CLASS:TITLE specifiers used to sort the windows. Multiple
specifiers are separated by semicolon.

Note: Workspaces are numbered from 1, not zero. The first (leftmost) workspace is "WORKSPACE1".

Example1:

````bash
export ALTTABORDER1="Firefox;Nemo;Gnome-terminal"
export ALTTABORDER2="Gnome-terminal:Edit;Gnome-terminal:Work;VirtualBox;Firefox;Nemo"
````

In WORKSPACE1 the alt-tab listing will have firefox leftmost (in first position), Nemo in 2nd position, the
terminal in third position. Other windows will be to the right of the terminal.

In WORKSPACE2 the alt-tab listing will have both terminals in the leftmost position, but the one titled "Edit" will
come before (to the left) of the one titled "Work" will be in 2nd position, followed by VirtualBox, Firefox, and Nemo.

All other workspaces will be sorted by title (the default).

Example2:

````bash
export ALTTABORDER="Firefox;Nemo;Gnome-terminal"
export ALTTABORDER2="Gnome-terminal:Edit;Gnome-terminal:Work;VirtualBox;Firefox;Nemo"
````

WORKSPACE2 Alt-Tab will be as described above.

All other workspaces will show Firefox->Nemo->Gnome.


Example3:

````bash
#
# No preference in window order
#
#export ALTTABORDER="Firefox;Nemo;Gnome-terminal"

````

Alt-tab will sort by title, the default.

<a class="anchor" href="#Installation">
## Installation
</a>

1. Login as root
2. cd /usr/share/cinnamon/js/ui/appSwitcher
3. cp appSwitcher.js appSwitcher.js.orig
4. cp location-of-project-files/appSwitcher.js .
5. Reboot window manager (usually ctrl-alt-esc does this)

Change "location-of-project-files" above with the directory where you downloaded the project file.
