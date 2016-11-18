This tutorial covers in details how to install the **tradelib** library and how to get running the **simple-momentum** strategies which uses **tradelib**.

## Installing Spring Tool Suite

I use Spring to wire up the strategies and their configurations. Thus, although **tradelib** is not using Spring, if you want to run the example strategy without any changes, you need Spring. There are [various ways to install it](http://spring.io/tools/sts/all), I usually do the **Update Sites** option, but the other options should work too.

## Cloning the Projects and Setting Up the Workspace

The fastest way is to clone Tradelib directory into the Eclipse workspace directory. Again, in my workflow I have a workspace which is used only for trading related tasks. So, let's follow this design.

Create a directory called **jtrading**. For this instructions, I will assume the full path is: **C:\ttt\jtrading**. First, initialize the workspace, by making it the active workspace in Eclipse. For that, open Eclipse, and from the File menu select **Switch Workspace**.

![](https://github.com/ivannp/wiki-images/blob/master/workspace.jpg).

Choose **Other** and then **C:\ttt\jtrading** into the following dialog box. Now we have an initialized workspace. Let's clone **tradelib** now.

For the cloning step I am using [Tortoise Git](https://tortoisegit.org/), but any Git shell would do.

Using the Windows Explorer , go into the empty **c:\ttt\jtrading** directory. Right click, and from the context menu select **Git Clone**. Setup **tradelib's** repository path in the Tortoise window:

![](https://github.com/ivannp/wiki-images/blob/master/t1.png).

Once the operation finishes, there is a **tradelib** directory in **jtrading**.

Repeat the steps above cloning the [Simple Momentum Strategy](https://github.com/ivannp/simple-momentum) into the same workspace.

Now **jtrading** contains two subfolders:

* tradelib
* simple-momentum

For each of these two we need to add them to the workspace and change them to maven project.

Now things are setup to import **tradelib** into Eclipse. Open Eclipse, and create a new Java project.

![](https://github.com/ivannp/wiki-images/blob/master/eclipse1.jpg)

When the **New Java Project** dialog appears, put **tradelib** as the name:

![](https://github.com/ivannp/wiki-images/blob/master/eclipse3.png)

Yes, the name should match the folder we have already created in the workspace. Select **Finish**.

The next step is to convert **tradelib** to a maven project. Right click on the project, select **Configure** and then **Convert to Maven Project**:

![](https://github.com/ivannp/wiki-images/blob/master/eclipse4.png)

At this point, there is a **tradelib** project in our workspace and after a bit it should show without any errors.

![](https://github.com/ivannp/wiki-images/blob/master/eclipse2.jpg)

Next, clone simple-momentum:

![](https://github.com/ivannp/wiki-images/blob/master/t2.png)

Next follow the same steps as above, adding **simple-momentum** to the workspace and converting **simple-momentum** to a maven project.

In order to build from Eclipse, there is one last step - we need to add **tradelib** as a dependency for **simple-momentum**. Right click on the **simple-momentum** project, and select **Build Path**, then **Configure Build Path**.

![](https://github.com/ivannp/wiki-images/blob/master/eclipse5.png)

In the **Properties for simple-momentum** dialog box, first change the tab to **Projects**, then hit the **Add...** and mark **tradelib**.

![](https://github.com/ivannp/wiki-images/blob/master/eclipse6.png)

Hit OK and we are done.

## Running the Simple Momentum Back-Test

Once again, right click on the **simple-momentum** project, select **Run As**, and then **Spring Boot App** (or **Java Application**).

![](https://github.com/ivannp/wiki-images/blob/master/eclipse7.png)

The back-testing runs, and the output is produced in the **Console** window:

![](https://github.com/ivannp/wiki-images/blob/master/eclipse8.png)