Before start contributing to Crux repository, you need to configure your IDE to follow our code conventions.

**1. Installing Eclipse**

Download an empty Eclipse installation from [Eclipse site](https://www.eclipse.org/downloads/). Choose the standard **Eclispe IDE for Java Developers**.

**2. Configuring Workspace**

Import the Crux default workspace configurations. You can do this in two ways. You can choose one of them:

**2.1 Importing the code style files**

Import the following files into your

_Preferences -> Java -> Code Style_ section in your Eclipse.

* [triggolabs-code-templates.xml](https://github.com/CruxFramework/contribute/blob/master/eclipse/triggolabs-code-templates.xml)
* [triggolabs-code-formatter.xml](https://github.com/CruxFramework/contribute/blob/master/eclipse/triggolabs-code-formatter.xml)

![code-templates](https://raw.githubusercontent.com/CruxFramework/contribute/master/eclipse/img/Code-templates.png)

![code-formatter](https://raw.githubusercontent.com/CruxFramework/contribute/master/eclipse/img/Formatter.png)


**2.2 Importing the workspace preferences file**

If you are using Eclipse Luna, you can replace the previous step by this single step. Select on Eclipse Menu the option

_File -> import... -> Preferences_.

Then choose the file 
* [workspace-eclipse-luna.epf](https://github.com/CruxFramework/contribute/blob/master/eclipse/workspace-eclipse-luna.epf)

![preferences](https://raw.githubusercontent.com/CruxFramework/contribute/master/eclipse/img/preferences.png)

Check the checkbox **Java Code Style Preferences** and click Finish

![import-workspace](https://raw.githubusercontent.com/CruxFramework/contribute/master/eclipse/img/import-workspace.png)

