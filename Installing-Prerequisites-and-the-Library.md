To begin working with Tradelib, one needs to install Java, Maven and Git. Most people use and IDE as well, and my choice in this area is Eclipse.

### Installing the Prerequisites
Nowadays one can use a package manager to install software on pretty much all operating systems. On Linux - use the default package manager (apt-get in Ubuntu/Mint/Debian). On Windows, a good choice is chocolatey. As part of my setup, I also setup JAVA_HOME and MAVEN_HOME environment variables, but am not sure whether this is necessary anymore. On Windows, I use Tortoise git.

### Cloning Tradelib
After installing Java, Maven, Tortoise Git and Eclipse, it's time to clone the Tradelib repository. The fastest way is to clone Tradelib directory into the Eclipse workspace directory. Again, in my workflow I have a workspace which is used only for trading related tasks. So, let's follow this design.

Create a directory called _jtrading_. For this instructions, I will assume the full path is: _C:\ttt\jtrading_. First, initialize the workspace, by making it the active workspace in Eclipse. For that, open Eclipse, and from the File menu select _Switch Workspace_.

![](https://github.com/ivannp/wiki-images/blob/master/workspace.jpg).

Choose _Other_ and then _C:\ttt\jtrading_ into the following dialog box. Now we have an initialized workspace. Close Eclipse and let's clone Tradelib.

Using the Windows Explorer, go into that empty directory. Right click, and from the context menu select _Git Clone_. Setup Tradelib's repository path in the Tortoise window:

![](https://github.com/ivannp/wiki-images/blob/master/t1.jpg).

Once the operation finishes, there is a _tradelib_ directory in jtrading. The next step is to setup things for Eclipse.

First, using the command line, go to the _tradelib_ directory. On windows (using PowerShell):

    cd c:\ttt\jtrading\tradelib

Then setup the Eclipse project via Maven:

    mvn eclipse:eclipse

This produces an output like:

![](https://github.com/ivannp/wiki-images/blob/master/ps1.jpg)

Now things are setup to import Tradelib into Eclipse. Open Eclipse, and create a new Java project calling it Tradelib.

![](https://github.com/ivannp/wiki-images/blob/master/eclipse1.jpg)

Yes, the name should match what we have already created in the workspace. Hit enter, and we are done. There is a _Tradelib_ project in our workspace.

![](https://github.com/ivannp/wiki-images/blob/master/eclipse2.jpg)

The idea of this layout is to share the same workspace between the framework, _Tradelib_, and the strategies. Each will still have its own directory, thus, a separate Git project, so one doesn't mess up the library open source code with the, likely, proprietary strategy code.