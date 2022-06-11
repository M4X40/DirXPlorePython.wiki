**DirXPlore** is a Python script that acts as a terminal version for Windows File Explorer.

This currently is **WINDOWS 7+ ONLY**, with some plans for a MacOS & Ubuntu version later.

.. contents::

Installation
============

Installation is very simple, just download the script from ``Releases``, and run the script.
All required modules will automagically install themselves, as well as updating pip. (For the nerds, this is done using subprocess)
 - The modules that are downloaded include:
    - TermColor
    - Unipath
    - Prompt_Toolkit

If you want to disable the module download for whatever reason, Line **5** is your friend.

Main Menu
=========

This is the initial page you are sent to after the installation process. It should look a little something like::

    Current Directory: C:\Users\dirxp
    
    [0]   >>   Move Up (C:\Users)
    [1]   >>   View Contents
    [2]   >>   Type Directory

Lets go over what each of these does, shall we?

[0] Move Up
-----------

This is used to move up in the directory you are currently in (e.g. C:/Users/DirXP > C:/Users).

[1] View Contents
-----------------

This lets you view the Files/Subfolders of the Current Directory. These are indexed in order by name, descending. More information is in ``Content Viewing``

[2] Type Directory
------------------

Type Directory allows you to change to a specific directory, without having to navigate much. As of now, you are required to input the full path, and not the local path, of the directory.

[3] Console Here
----------------

This is new to 1.3.0. This will open up a Python Console with error reporting built in. You can run any python command and ``probably`` mess with the script itself.

Content Viewing
===============

All files and subfolders will be shown, including hidden/system folders/files. Examples of this are shown with ``desktop.ini`` and ``$Recycle-Bin``.
There is one exception to this however, data streams. These will not show, no matter what. You will have to use separate tools to find those.

Indexing
--------

All items have a ``Index Number``, which looks like this:
``[01]``

You can select an item by typing its Index Number. If the item is a folder, it will switch your directory to said folder, otherwise, the file selected will be open with the default program on your machine.

``Note: typing an index outside of the given range will result in an error, but not cause any harm to the script or the directory. The script handles IndexErrors itself so there is no hassle.``

File Information System
-----------------------

This is a new feature in release 1.1.0. The File Information System (F.I.S) is a system in which you are given information about a user-selected file.
This information can include File Name, Size, Extension, Creation Date, and Modification Date.

The F.I.S will look something like this::

          File Info for: DirXPlore.py
    ________________________________________
    Name         |        DirXPlore
    Extension    |        .py
    Size         |        6.970703125 MB
    Created      |        1647743941.8419933
    Modified     |        1647836592.4208443
    ________________________________________

``Note: The Created and Modified numbers will have offical date/time info soon.``

Extraction
----------

This is new to 1.1.5, where if the file you are viewing (using the `F.I.S.`) is either a `.zip`, `.rar`, `.7z` or a `.gz`, you get a new [2] option. Selecting this will extract the contents of the zipped folder and give you progress updates as you go.

Text Editor
-----------

This is new to 1.2.0, where if the file you are viewing (using the F.I.S.) is a text or script file, you get a new [2] option. Selecting this will open a new window to edit the text.

Run File Here
-------------

This is new to 1.3.0, Same as the ``Console Here`` function in the Main Menu, but is solely used for running python scripts.
When the selected script is terminated, you will get the ``Press any key to continue...`` prompt, and DirXPlore will continue to run as normal.

Future Plans
============

These future plans are in my reach, just need the motivation to get there:

Completed Projects
------------------

 - [+] Built-In text editor, similar to VIM for linux.
 - [+] Compressed Folder extractor, will work with .zip, .rar, .7z, .gz, and other formats.
 - [+] Built-In console/IPY Window
 - [+] Windows 7 (colorless) Compatible version.

Currently Being Worked On
-------------------------
 
 - [-] MacOS version, complete with all features that the Windows version has.

Not in progress
---------------

 - [X] Ubuntu version, with more advanced (less user-friendly) capabilities.
 - [X] Quick Access, like Windows
 - [X] Tabs, or as close as i can get
 - [X] File Similarity View, check if 2 or more files are similar or check if a string is in other files.
