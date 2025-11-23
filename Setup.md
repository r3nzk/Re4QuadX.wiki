## Getting xfile

**xfile.dat** is a file from **RE4 (2007/Sourcenext)** version that contains essential 3D model assets (items, enemies, interactable objects, etc). This data serves as the **default** source for model display in Re4QuadX because it is convenient and lightweight. 

_(You can completelly ignore this step and use your desired version source files, but this will require extracting them manually and individualy)_

#### 1) Obtain the Source File

You must first obtain the original `xFile.dat` file. You can get it pretty easily by searching for "Resident Evil 4 (2005) - PC" on the **[Internet Digital Archive](https://archive.org/)** or use any other preferred method to get it.

#### 2) Extract the Data

The editor requires the contents of `xFile.dat` to be extracted to be read. You can extract it by using some of many the community-made tools that extracts `.dat` files.

_I personally use [JADERLINK's DATUDAS Tool](https://github.com/JADERLINK/JADERLINK_DATUDAS_TOOL)._

* Place the `xFile.dat` file in the tool's folder and execute the extraction.
* The result will be an **output folder** containing all the necessary model files. This folder is what Re4QuadX needs.

#### 3) Assign the Path in the Editor

1. Open Re4QuadX and navigate to the **Settings** menu.
2. In the **Game Paths** section, assign the full path to the extracted **xFile folder**.

#### 4) Reload Assets

For the 3D models to work, you must either **restart the program** or **check the "Reload Models/JSON" checkbox** before closing the settings menu. All items, enemies, and objects should now display with their proper 3D representation.

***

## Getting game paths

**Game paths** are the link between Re4QuadX and your specific game installation. This is essential for locating necessary room data.

In the **Settings** menu, assign the **root folder** of your target *Resident Evil 4* version to the respective fields. The root folder is the primary game directory.

***

## Tools

Check the **[Automation and Tools](https://github.com/r3nzk/Re4QuadX/wiki/Automation-and-Tools)** page for an in-depth guide on utilizing advanced features and batch utilities.