# MEKON/HOBO Javadoc #

All [MEKON](MEKON.md), [MEKON-OWL](MEKONOWL.md) and [HOBO](HOBO.md) API code comes with **comprehensive Javadoc** comments. In all three cases, a detailed **overview description** of the sub-project code is provided by the package-overview file for the **root-package** of the relevant sub-project.

## Javadoc Generation Folder ##

The top-level folder in the Mekon-Hobo project SVN contains a javadoc generation folder, "javadoc". This folder contains a script that builds all javadoc for MEKON, MEKON-OWL and HOBO. This script references a **general overview description** file containing the description that will appear on the main index page of the javadoc. This top-level overview description merely provides references to the overview descriptions for the component sub-projects. The javadoc is created in the sub-folder "javadoc/mekon-hobo".

## Contents of Javadoc Generation Folder ##

The javadoc generation folder contains the following files:

  * **mk.bat/sh:** Script that builds the javadoc
  * **mekon-hobo-overview.html:** General overview description file for the javadoc
