To begin working with Tradelib, one needs to install Java, Maven and Git. Most people use and IDE as well, and my choice in this area is Eclipse.

### Installing the Prerequisites
Nowadays one can use a package manager to install software on pretty much all operating systems. On Linux - use the default package manager (apt-get in Ubuntu/Mint/Debian). On Windows, a good choice is chocolatey. As part of my setup, I also setup JAVA_HOME and MAVEN_HOME environment variables, but am not sure whether this is necessary anymore. On Windows, I use Tortoise git.

### Cloning Tradelib
After installing Java, Maven, Tortoise Git and Eclipse, it's time to clone the Tradelib repository. The fastest way is to clone Tradelib directory into the Eclipse workspace directory. Again, in my workflow I have a workspace which is used only for trading related tasks. So, let's follow this design.

Create a directory called _jtrading_. For this instructions, I will assume the full path is: _C:\ttt\jtrading_. Using the Windows Explorer, go into that empty directory. Right click, and from the context menu select _Git Clone_. Setup Tradelib's repository path in the Tortoise window:

![](https://github.com/ivannp/wiki-images/blob/master/t1.jpg).

Once the operation finishes, there is a _tradelib_ directory in jtrading. Time to setup things for Eclipse.

First, using the command line, go to the _tradelib_ directory. On windows (using PowerShell):

    cd c:\ttt\jtrading\tradelib

Run the following to setup the project for Eclipse:

    mvn eclipse:eclipse



in which we want to put the Tradelib directory.