Welcome to the **Mame File Manager** wiki!

MFM is a desktop application for creating lists and extracting play sets of MAME Roms, CHDs and Extras to another location from complete or larger sets. GUI based on MAMEUI. You can scroll through machines, view extras images & read all related information(history.dat, mameinfo.dat, messinfo.dat, sysinfo.dat).

Basic front end capability to run MAME.

Advanced usage to parse MAME to generate version specific Data Sets. Any MAME version or derivative that exposes -listXML. Current chekd in code and next release include a -listinfo parser. This addition allows for the automation of creating Data Sets back to MAME 0.34.

Requires minimum 5+ GB RAM for JVM to parse complete newest (0.225) MAME.

Requires Java.

[MFM Releases](https://github.com/phweda/MFM/releases)

![MFM UI](https://github.com/phweda/MFM/blob/master/Images/MFM%20UI%200.9.5-1.png)


### Built in lists
* Softwarelists
* Arcade
* BIOS
* CHD
* Clone
* Devices
* Cocktail
* Horizontal
* Imperfect
* LCD
* No Clone
* Raster
* Simultaneous
* System(MESS)
* Vector
* Vertical


### ListBuilder
>_**Filters**_
* MAME(Arcade, System)
* Orientation(Vertical,Horizontal,Cocktail)
* Display(Raster,Vector,LCD)
* No Clones
* No Imperfect
* No Mature
* No Mechanical
* Number of Game Buttons
* Number of Players
* Simultaneous play
* Joystick(s)
* Languages
* Year
* Categories
* Controls(Any, All, Exact)

![](https://github.com/phweda/MFM/blob/master/Images/MFM%20UI%20ListBuilder%200.9.png)

### ListEditor
Multi-select to add to or remove from a Working List. Add a list to the current Working List. Intersection (machines in both) of this list with current Working List entries. Subtract a list from the current Working List.

![](https://github.com/phweda/MFM/blob/master/Images/MFM%20UI%200.9.5-5%20List%20Editor.png)


***Introduction***

MAME File Manager (MFM) is a desktop application for creating lists of Games and Systems,
and extracting sets of MAME ROMs, CHDs, and Extras to another location from complete or larger
sets. As of June 2018 the total of MAME resources is 3.0 TB+! MFM helps you create smaller sets.

Its primary goals are:
* Display all available information for each Machine<sup>1</sup>
* Filter machines to create lists
* Create Playsets<sup>2</sup> from lists

The primary focus of MFM is machines that are runnable<sup>3</sup>. However we share both full and runnable
only Data Sets.

***

<sup>1</sup> Machine is the current MAME term for a Game or System

<sup>2</sup> Playset is a subset of MAME resources; ROMs, CHDs and Extras, for a list of machines

<sup>3</sup> Runnable here is defined by Machine being marked Good or Imperfect by the MAME developers

***

MFM **does not** audit or manage ROMs/CHDs/Extras in any way except for the intended copying a
subset of runnable machines to a different location. It does not validate those files. Use a ROM
Manager (such as [clrmamepro](http://mamedev.emulab.it/clrmamepro), [RomVault](http://www.romvault.com/) or [JRomManager](https://github.com/optyfr/JRomManager) to validate/fix your sets.

MFM will run MAME for you if you have your MAME properly setup and configured. This is a
limited feature providing basics such as running a machine or running and recording a machine. MFM
**does not** seek to be a full MAME frontend.


***Prerequisites***

Java 8 or higher installed. Java 10 recommended. In September 2018, Java 11.

At least one set of: MAME ROMs, CHDs, Software List ROMs or Software List CHDs.

MAME – some features of MFM require the MAME executable or additionally MAME
preconfigured to run Machines. (see MAME Installation)

Theoretically MFM will run on any OS with Java 8 (or higher) JVM.

Tested Operating Systems:
* Windows 7 & 10
* Linux Ubuntu 16.10
* Mac OS X El Capitan

****RAM Memory****

Minimum System RAM for the JVM (Java Virtual Machine) will vary based on many factors.
For simple 'out of the box' usage you need at least 1 GB although 2 GB is recommended. Parsing
MAME (see Advanced Usage) requires 4+ GB. With Data Sets the most recent MAME versions,
0.190+, the recommended minimum RAM to run the ALL data sets is 2 GB.

For 32-bit Java your maximum RAM for the JVM is approximately 1280 to 1536 MB.

****Screen Size****

1280 x 1024 is the smallest screen size that MFM supports. However note that if you use the
large or very large fonts some things will not show completely at that resolution.

1600 x 1024 or larger is recommended.


***Installation***

File MFM (version).zip

Unzip all contents into a folder. Recommended is to give MFM its own folder.


**Get Data Sets**

Download one or more Data Sets from the site where you obtained MFM. These are placed into
(MFM Root)/Data folder. MFM automatically searches that folder.

If Java system variables are set in your OS (standard Java x64 installation) MFM is ready to run.
Exception is if you are on 32-bit Java, you must edit the startup script.

Use the MFM.bat or MFM.sh<sup>4</sup> file provided. These will run without editing. If you do not have Java
system variables set you will need to edit your .bat or .sh to point to the Java executable. See editing
startup scripts.

***

<sup>4</sup> Unix users need to execute "chmod +x MFM.sh" first

***


****From Previous MFM****

If you have a previous MFM you can copy over your playlists.

Copy file **MFM_Playlists.xml** from your old MFM to your new **(MFM Root)/Settings** folder.


***First Run***

A settings windows will open. Image contains example entries as if filled out by you. Left-click
twice on the edit box to launch the File Chooser. Any path you can traverse in the File Chooser can be
used.


![MFM Settings](https://github.com/phweda/MFM/blob/master/Images/MFM Settings 01.jpg)


* Playset directory is where MFM will copy resources to. Simplest setup is to use your MAME
directory.

* MAME Executable is where the installed binary of MAME is (mame64.exe), NOT the
installation binary (e.g. mame0180b_64bit.exe).

* MAME ROMs NON-MERGED checkbox to differentiate Split and Merged sets from Non-
Merged. Check if you have Non-Merged ROM set. If you have a Split or Merged set and check
this your set will be missing some or all required ROMs. If unchecked and you have a Non-
Merged set unneeded resources are copied.


If you have more than one Data Set you will then be prompted to select a Data Set.


![MFM Pick a data set](https://github.com/phweda/MFM/blob/master/Images/Pick a data set.jpg)

![MFM Pick a data set2](https://github.com/phweda/MFM/blob/master/Images/Pick a data set2.jpg)


***User Interface***

There are two basic modes: Full and List Only.

Below is a screenshot of Full mode with MAME XML in the left hand panel.


![MFM UI 0.9.5-1](https://github.com/phweda/MFM/blob/master/Images/MFM UI 0.9.5-1.jpg)

The List Only mode can be activated via switch -list (see Command Line Options).

Below is a screenshot of Full mode with an ALL data set loaded.

![MFM 0.85](https://github.com/phweda/MFM/blob/master/Images/MFM 0.85.jpg)

When you load an All data set or parse MAME for all machines, those marked as _preliminary_ (not
runnable), will be highlighted in red. Preliminary machines only appear in the: All, Arcade, BIOS,
Devices, Systems(MESS), and Languages lists.



****List only mode****

![MFM list only](https://github.com/phweda/MFM/blob/master/Images/MFM list only.jpg)

Below is a screenshot of List only mode with no XML. This setup uses the least memory. It is possible,
but not recommended, to run the latest All sets in this configuration with 1,280 MB RAM.

![MFM list only2](https://github.com/phweda/MFM/blob/master/Images/MFM list only2.jpg)


***List builder***

![MFM UI ListBuilder 0.9](https://github.com/phweda/MFM/blob/master/Images/MFM UI ListBuilder 0.9.jpg)


**Set Base List** – Select one of your lists to filter. Default is the built-in Runnable (All) list.

**Categories** – if no categories are selected, MFM does not filter categories

**Controls** – if no controls are selected, MFM does not filter controls

_Any_ → Machine has at least one of the selected Controls

_All_ → Machine has all the selected controls

_Exact_ → Machine has exactly the selected controls

Make your selections, enter a List Name, and press the Create List button. If the list generated has one
or more entries, it will be created and displayed in the main view.

**Save List to File** – Saves selected list to a text file in the **(MFM Root)/Lists** directory. File name is
**(List Name)(Data Version).txt**

**Import List** – Imports list from a text file

<s>Diff Lists</s> – Removed feature; see List Editor


***List Editor***
List Editor provides manual editing and List combination capabilities.

![MFM UI ListEditor 0.9-1](https://github.com/phweda/MFM/blob/master/Images/MFM UI ListEditor 0.9-1.jpg)

Blue circle arrow: Toggle view to side by side or top to bottom


![MFM UI ListEditor 0.9-2](https://github.com/phweda/MFM/blob/master/Images/MFM UI ListEditor 0.9-2.jpg)

Left hand or Top List contains all machines. These are the MAME Machine names. If you hover over
an entry the tooltip will show the description. Example: 1941j → 1941: Counter Attack (Japan)

Multi-select ( Ctrl then click entries with left mouse button) to add or remove machines from the
Working List.

Drop down selects a list to:

U Add this list to the current Working List

∩ Intersection (machines in both) of this list with current Working List entries

− Subtract this list from the current Working List


***Software Lists***

With 0.9.5 MFM now supports MAME Software Lists. As the name implies, these are lists of
software for MAME: Computers, Game Consoles, and Handhelds. Note MFM 0.9.5 does not support
the copying of individual software from lists. That capability will be added in the next release.

![MFM UI 0.9.5-3 (SoftwareList Menu)](https://github.com/phweda/MFM/blob/master/Images/MFM UI 0.9.5-3 (SoftwareList Menu).jpg)

![MFM UI 0.9.5-4 (segacd SoftwareList)](https://github.com/phweda/MFM/blob/master/Images/MFM UI 0.9.5-4 (segacd SoftwareList).jpg)


***Resources***

**Scanning**

When MFM scans (**Resources_ → _Scan Resources_), it catalogs all of the files in the roots of
your ROMs, CHDs, and Extras sets. Every time you update or change your sets you must rescan. This
data is stored in **(MFM Root)/Settings/Resources_cache.ser**


**Copying**

When you select **Resources** → _Copy Resources_, MFM looks up resources in the
**Resources_cache.ser** for each machine in the selected list. It copies them to the corresponding folder
in your playset directory.

It is important to keep your sets 'clean'. MFM utilizes naming conventions to identify and copy
resources. ROMs and CHDs by filename, and Extras by zip or folder name plus filename. If there are
naming collisions in your sets, duplicate names, MFM resource copying behavior is not guaranteed.


***Command Line Options***

<s>-all Include non runnable machines in lists (only applies when you parse MAME)</s>
Moved to UI see Parse MAME → All or Parse MAME → Runnable

-list list only view

-d debug logging

-m memory usage logging

-s system out development logging – writes to command shell – some of these also go to the standard debug log














