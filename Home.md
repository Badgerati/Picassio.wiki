Picassio is a PowerShell v3.0+ provisioning/deployment script which uses a single linear JSON file to determine what commands to execute.

Picassio is named so, as you take a just built empty server/computer and 'paint' it like a canvas using Picassio. The JSON file you pass in is called a 'palette' and this contains a 'paint' object which is an array of 'colours'.

All of Picassio's features are modularised, allowing for people to have the ability to create extension modules for third-party use.


Features
========
The following are all supported by Picassio:

* Install/upgrade/uninstall software via Chocolatey
* Clone/checkout repositories from Git/SVN
* Build projects/solutions using MSBuild
* Run specified commands using either Command Prompt or PowerShell
* Install/uninstall and stop/start Windows services
* Copy files/folders with inclusions/exclusions
* Call Vagrant
* Add/remove entries from the hosts file
* Extension modules can be written for third-parties


Dependencies
============
Picassio only depends on a few applications, and when required will automatically install them for you:

* Chocolatey
* git
* svn
* Vagrant

The above will only be installed when Picassio needs to use them. For example, using a software type colour to install node.js will automatically install Chocolatey as well, or cloning a Git branch will auto-install Git if needed.

To view the source code, you can see the ps1 scripts via:

* PowerShell ISE
* Your favourite text editor
* Visual Studio (you will need the "PowerShell Tools" Visual Studio extension)