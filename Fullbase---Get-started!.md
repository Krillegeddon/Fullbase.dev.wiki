# Hello and welcome to Fullbase

First of all, the installation package is not done yet, so you need to do some extra manual steps in order to run Fullbase.

1. Download the zip file Fullbase.zip.
2. If you place it in folder c:\Temp and extract it, the root folder will become c:\Temp\Fullbase. Extract the files.
3. Go to bin folder and start FullbaseAdministrator.exe **(Start as Administrator)**
4. In the first tab (Folder setup), change the Installation folder to be the root folder of you installation (remove \bin in the end). Hit Save. This will make sure Fullbase knows which folder it is installed in.
5. Go to Projects tab
6. Enter the base folder (e.g. c:\Git) and the Project Name. Details on how to fill these out are found in the tab.
7. To the right of the Create button, choose "Example Project"
8. Hit Create button and wait. This can take up to a minute and no progress bar is shown yet!
9. Open SQL Management Studio and create a database with the same name as the project name in steps before.
10. Go to the root folder of your new application, e.g. c:\Git\MyProject and edit MyProject.user.json. For some PCs the queryString must be edited, typically "localhost" must be changed to your computer's name.

Done!

To start fullbase, just go to your installation folder of Fullbase and run "Start Fullbase.bat" - or bin\FullbaseWebApi.exe.

A command window will open up and the port will be shown, typically "https://*.5557".

Use that port number and surf to https://localhost:5557/ (or the port that was displayed in previous step).

You are up and running now!

You can just try hitting Save and Fullbase will now generate the database tables in your newly created database.

If there are any issues, please free to add Issues here on GitHub or contact me directly; christian@fullbase.dev.




