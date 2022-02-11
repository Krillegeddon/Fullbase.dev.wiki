This video describes most of the steps described on this page:
[https://youtu.be/AZwkOu7Wlsg](https://youtu.be/AZwkOu7Wlsg)

First of all, the installation package is not fully done yet (I'm aiming for an npm -install in the future), so you need to do some extra manual steps in order to run Fullbase.

When done with the installation, I suggest you have a look at this video, which covers most of Fullbase functionality. After you are up and running, I think it is a good idea that you try things out together with the video:

[https://www.youtube.com/watch?v=qNnTbHdgf9Q](https://www.youtube.com/watch?v=qNnTbHdgf9Q)

... and also, don't miss the latest feature, which is Enum tables (being able to add data into tables directly from Fullbase):

[https://www.youtube.com/watch?v=S0nWAWisnkM](https://www.youtube.com/watch?v=S0nWAWisnkM)

... and the nice feature of creating data model out of an existing database and how to connect custom-SQL with DDL-commands:

[https://www.youtube.com/watch?v=yEjZuwt-bOM&t=2s](https://www.youtube.com/watch?v=yEjZuwt-bOM&t=2s)

... and basically go through the release list of the wiki home page and watch the demo-videos that you find interesting.

**Prerequisites:**
* Visual Studio 2019 or 2022 + Entity Framework 3.1 or 6.0
* VS Code
* SQL Server

**Installation**
1. Download the zip file Fullbase.zip.
2. If you place it in folder c:\Temp and extract it, the root folder will become c:\Temp\Fullbase. Extract the files.
3. Go to bin folder and start FullbaseAdministrator.exe **(Start as Administrator)**
4. In the first tab (Folder setup), change the Installation folder to be the root folder of you installation (remove \bin in the end). Hit Save. This will make sure Fullbase knows which folder it is installed in.

5. Go to Projects tab - Steps 6 - 10 describes how to get the example project installed on your computer to play around with!

6. Enter the base folder (e.g. c:\Git) and the Project Name ("SampleProject" would do fine). Details on how to fill these out are found in the tab.
7. To the right of the Create button, choose "Example Project"
8. Hit Create button and wait. This can take up to a minute and no progress bar is shown yet!

9. Open SQL Management Studio and create a database with the same name as the project name in steps before (e.g. "SammpleProject"). **Make sure you don't reuse an existing database, since Fullbase will try to drop tables and views that are not included in the project.** (Of course you are promted first! Fullbase will not automatically drop anything).

10. Go to the root folder of your new application, e.g. c:\Git\SampleProject and edit SampleProject.user.json. For some PCs the queryString must be edited, typically "localhost" must be changed to your computer's name.

11. If adding to source control, make sure you ignore SampleProject.user.json but include SampleProject.json. The User specific file will include your personal information, like what is expanded, and your local paths and query string. SampleProject.json includes all the project specific information that all members of a team must have.

Done!

To start Fullbase, just go to your installation folder of Fullbase and run "Start Fullbase.bat" - or bin\FullbaseWebApi.exe.

A command window will open up and the port will be shown, typically "https://*.5557".

Use that port number and surf to e.g https://localhost:5557/ (I have only been testing with Chrome, so I suggest to use Chrome)

Done!

You can just try hitting Save and Fullbase will now generate the database tables in your newly created database and no errors will be shown.

If all works out, you can now open the backend solution with Visual Studio and the frontend project with VS Code.

In Visual Studio, go the Program.cs file and change your QueryString to work on your PC. Also, Program.cs is not managed by Fullbase, so you can add your own custom logic to set the Query String using any type of technique.

In VS Code, go to App.svelte and add your custom logic to connect to correct host/port, add this import statement:

`import { fetchers } from "./WebApi";`

And then add your code to specify the correct url, e.g:

`fetchers.ApiBaseUrl = "https://localhost:44326/";`

App.svelte is not managed by Fullbase, so you can add your own code as you wish. Also, make note that the Sample Project includes some dummy code around authentication. The intention is of course that you shall add your own authentication here.

If there are any issues, please feel free to add Issues here on GitHub or contact me directly; christian@fullbase.dev.




