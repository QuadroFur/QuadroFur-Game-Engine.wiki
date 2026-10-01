this area is for getting started with the engine. It will go through everything from the ground up, and will progress as the engine evolves. Feel free to skip ahead to later sections, if you already have Visual Studio set up, and ready to go!

# Visual Studio install

To begin, the engine uses a program known as Microsoft Build Tools, to take the code, and make it work properly with all the added stuff that the engine needs. Sadly, this means the engine will only work on a Windows based computer (for now...). This also means, you need Visual Studio (or any IDE of your choice, and MS build tools, but this tutorial will only cover installing VS).

To install the latest Visual Studio, head to the website (https://visualstudio.microsoft.com/) and download the installer. Once you have the installer running, you will see a screen similar to this:

<img width="1541" height="auto" alt="image" src="https://github.com/user-attachments/assets/9d289445-1c5d-4f63-878d-de98fdd53225" />
<i>I already have Visual Studio installed, so ignore all the ticked, highlighted packages</i>

<br/>Select the "Desktop Development with C++" package, and then press install (also feel free to change the install while downloading setting). This will install both the Visual Studio IDE, and the Microsoft Build Tools we need to get going, like I mentioned earlier. This will take a while to download, so I recommend leaving it for a while and returning to it later. But that's it for the install!

# Loading the project

The next big thing to do is load the project. This is a fairly simple step, so really won't take too long. For this step, the prior step must have been complete, and the install for Visual Studio must be complete.

The first thing to do, is to download the project file from the GitHub (here!) Go to the repository main page, press the green `< > Code` button in the top right, and press "Download Zip". Save the zip wherever, and wait for it to download!

<img width="1187" height="auto" alt="image" src="https://github.com/user-attachments/assets/20cc7688-4967-4989-8600-244d45ab1321" />

Once the zip has downloaded, extract the files, and head into them. Inside the folder, will be a few files labeled ".gitignore" and similar, all of which you can ignore. Going into the "QuadroFur's Game Engine" folder, will show a file named `QuadroFur's Game Engine.slnx`. This is the file you are going to want to open with Visual Studio.