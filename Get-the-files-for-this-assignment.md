[repo]: https://github.com/pioneer-dsl-2018/picobot
[assignment workflow]: https://pioneer-dsl-2018.github.io/resources/Assignment-HOWTO.html
[Schoology]: https://app.schoology.com/course/1448538421/updates

## Overview
In this part of the assignment, you'll get the code from GitHub to your own computer. There's nothing to turn in for this part of the assignment; but you'll want to make sure the code is properly loaded in IntelliJ before moving on.

## Fork the repository and create your local clone
Use our [assignment workflow] to fork the [repository][repo] for this assignment and checkout a local clone of your fork on your computer.

## Load the code into IntelliJ
To load the code into IntelliJ, follow these steps:
  1. Open IntelliJ. _(If this is the first time you're opening IntelliJ, you might be asked to configure it. Feel free to do so or skip this step.)_
  1. From the splash screen, select `Import Project`. Find the directory of your local clone and click `Open`.
  1. Select the option `Import project from external model` and choose `sbt`. Click `Next`.
  1. Click `Finish`.
  1. IntelliJ will read the files and configure the project, which might take a little while. When it's done, you'll see a list of folders and files on the left side of IntelliJ.

## Make sure the code is loaded properly
Let's double-check that your code is loaded and that IntelliJ is properly configured for Scala. We'll do so by running some tests that I've included with this project. To run the tests:
   1. Expand the `src` folder, then keep expanding the following folders: `main` > `scala` > `pioneer`.
   1. Inside this folder, you should see the file `LibraryEmpty`. Right-click on the file and select `Run 'LibraryEmpty'`. 
   1. IntelliJ will compile the code, which may take awhile. Once the code is compiled, a window should pop up, showing a picobot in an empty room. Right now, the picobot won't do much—it doesn't know how to navigate the room. But, if the window displays, then we're ready to go. 

![running-picobot](https://user-images.githubusercontent.com/2831333/38458411-ec260c1a-3a52-11e8-8115-bfa68cd65cde.png)

   4. If the code doesn't compile or the window doesn't display, post a message on [Schoology], with as much descriptive detail as you can (e.g., the steps you took, what happened, any error messages, screen shots, etc.). Please be sure to post in the Updates part of the course. That way, I'll get an email and be able to respond quickly.

## Next steps
Now that the code is loaded in IntelliJ, you're ready to 
[[start coding|Write-a-"library"-version-of-the-empty-room-bot]]!