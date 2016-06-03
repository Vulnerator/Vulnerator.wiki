# Overview
Version 6 of the software underwent a major user interface (UI) redesign; this overhaul was to serve two functions:

1. **Update Technology:** Switching from ```WinForms``` to ```WPF``` allows for amazing functionality increases, such as the ability to use data binding to update displayed information in real time with greater ease
2. **User Experience Enhancement:** The larger of the two goals, v6.x is designed to place everything you need right at your fingertips as you need it.  Instead of opening a separate window to check your settings, you can easily glance over and modify them without leaving the main area of the application

To get started learning the software, please continue reading or select from the table of contents below; as new features are added, this page will be updated accordingly.

## Table of Contents

* [Window Components](#window-components)
* [Changing the Theme](#changing-the-theme)
* [Parsing Files](#parsing-files)
  * [Setting Parsing Options](#setting-parsing-options)
  * [Importing Files](#importing-files)
  * [Generating Reports](#generating-reports)
* [Using Mitigations](#using-mitigations)
  * [Adding New Mitigations](#adding-mitigations)
  * [Importing Mitigations](#importing-mitigations)
  * [Updating Mitigations](#updating-mitigations)
  * [Deleting Mitigations](#deleting-mitigations)

## Window Components
If you are new to the application, please take a few moments to become acquainted with its current structure, as shown and detailed below:
![Vulnerator Main Window](Images/VulneratorMain.jpg)  

1. **Page Selector:** A tab control that allows you to navigate amongst the various features of Vulnerator:
  * **Reporting:** The main feature of the application, this tab contains all of the controls related to parsing vulnerability files and creating human-readable reports from them.  This tab is the main splash page for the application
  * **Mitigations:** The page containing the graphical interface for creating and maintaining reusable mitigations for ongoing vulnerabilities
  * **Vulnerability Glance:** This tab provides a quick insight into the results of the most recently parsed vulnerabilities.  This tab contains additional reporting functionality surrounding IAVMs, and is currently under construction
  * **Asset Contacts:** Another feature currently in the development process, this is designed to allow users to quickly and efficiently build a listing of customers for each individual system as well as user-defined groups of systems. Once created, these lists will be able to be used to generate emails to contacts informing them of current vulnerabilities that fall under their area or responsibility
2. **Reporting Options Pane:** This is the main control hub of the application; it is within this pane that you will provide the parameters regarding the report(s) that you want to construct as well as the raw vulnerability files to be parsed.  This area also contains the "Execute" file for vulnerability parsing
3. **File Listing:** A grid showing the current listing of files to be parsed, their type, and their current status
4. **Window Controls:** Similar to other Windows applications, these controls affect the positioning of the window (full screen, partial screen, minimized, and closed); take note that closing the window also exits the application
5. **Flyout Command Buttons:** These buttons will launch "flyout" windows that allow you to either view additional information about the program or customize the program to your liking, depending on which link is selected:
  * **News:** As of v6.1.1, Vulnerator now self reports on issues and releases posted on the project's GitHub site.  Should you ever come across a bug or question the currency of the release you are using, this is a hub of information to which you can turn
  * **About:** Here, you can find information about the application such as the version you are running as well as contact details for the creator and links to pertinent sites
  * **Theme:** If you are going to look at a computer screen for any amount of time, it might as well be something you'd like to look at.  Here, you have the ability do decide between a light or dark theme as well as an accent color of your choice
6. **Status Bar:** It is within this pane that you can check to verify the status of the activity you have performed - application progress and basic error reporting are noted here
7. **File Counter:** As the name implies, this is where you can quickly check to make sure that all of the files you intend to parse are accounted for

## Changing the Theme
To begin the process of changing the theme, click the "theme" link in the title bar, as noted above; this will launch the following flyout control:
![Theme Flyout](Images/ThemeFlyout.jpg)  

Within this pane, select either a "light" or "dark" base theme as well as any of the accent colors provided; hovering over the accent square will provide a pop-up with the color's name.

## Parsing Files
As the main feature of Vulnerator, parsing vulnerability files and reporting from them takes center stage within the application.

1. **Select Your Reporting Options**:

### Setting Parsing Options

### Importing Files

### Generating Reports

## Using Mitigations

### Adding New Mitigations

### Importing Mitigations

### Updating Mitigations

### Deleting Mitigations