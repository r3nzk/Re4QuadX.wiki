# Automation

RE4QuadX introduces tool automation, it is designed to centralize and simplify the use of external utilities. This feature allows you to unpack and repack game files directly from the editor, eliminating the need for manual file and folder management. The goal is to reduce complexity and clutter associated with external tool usage.

***

# Automation Guide

To use automation, you must first assign the executable paths for your desired tools within the editor's settings.

* Navigate to the **Settings** menu.
* Locate the **Tools Paths** section.
* Assign the full path for each tool's `.exe` file to its respective field.

### Supported Tools

Currently, the program supports automation for the following tool types: **DAT**, **UDAS**, **LFS**, **PACK**, and **GCA**.

### Using Automation

Once the executables are assigned, the setup is complete. You can now access automation functions via the editor's menus:

* **Main Menustrip:** Access functions under the **"Tool"** menu.
* **Toolstrip Buttons:** Use the dedicated toolbar buttons for quick actions.

These allow you to perform actions like repacking or unpacking individual rooms and executing mass unpack operations for rooms or textures. The program will prompt for any necessary steps or options before running the external tool automatically. *Note: Some tools may still require additional user input to finalize the action.*

### Compatibility and Version Specificity

It is important to note that you do not need to set up every tool. Assign only the tools relevant to the game version you intend to edit.

For instance, the **GCA tool** is exclusive to the *Resident Evil 4 (2007)* version. If you are not targeting this specific release, you can leave that path blank.

***

# Get tools

Re4QuadX is designed for broad compatibility with various community-developed tools. While some may require additional user input based on their internal operation, they should mostly work.

Here is a list of open-source compatible tools you can use:

* **DAT/UDAS Tool** by JADERLINK: **[https://github.com/JADERLINK/JADERLINK_DATUDAS_TOOL](https://github.com/JADERLINK/JADERLINK_DATUDAS_TOOL)**
* **re4lfs** by emoose: **[https://github.com/emoose/re4-research/releases/tag/1.2a](https://github.com/emoose/re4-research/releases/tag/1.2a)**
* **GCA Tool** by JADERLINK: **[https://github.com/JADERLINK/RE4-2007-GCA-TOOL](https://github.com/JADERLINK/RE4-2007-GCA-TOOL)**