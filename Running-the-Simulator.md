# How to build and run the TTR Mouse Click Simulator

If you just want to download and run the TTR Mouse Click Simulator, please follow these steps.

Because the TTR Mouse Click Simulator is currently distributed only in source code form but not in binary form (.EXE), you need to **build** the simulator before you can run it. This is however not as hard as it sounds:

1. You will need to install the following build tools for .NET 4.6. If you have already done this before on your computer (or you have Visual Studio 2015 installed), please skip to step 2.

    1. If you're running an Windows version **older than Windows 10**, download and run the <a href="https://go.microsoft.com/fwlink/?LinkId=671728" target="_blank">.NET Framework 4.6.1</a> installer. On Windows 10 and higher, the .NET Framework 4.6 is already included.
    1. Download and run the <a href="https://www.microsoft.com/en-us/download/details.aspx?id=48159" target="_blank">Microsoft Build Tools 2015</a> installer.
    1. Download and run the <a href="https://go.microsoft.com/fwlink/?LinkId=528261" target="_blank">.NET Framework 4.6 Targeting Pack</a> installer. When the download page prompts you which file to download, select **NDP46-TargetingPack-KB3045566.exe**.


1. Download the [TTR Mouse Click Simulator as ZIP file](https://github.com/TTExtensions/MouseClickSimulator/archive/master.zip) and extract it.<br>
**Note:** If you don't have a custom Zip program installed, don't simply double-click on the downloaded .zip file (because if you would run the BUILD script from there, it wouldn't find the project file).<br>
Instead, right-click on it and select "Extract all..." to extract all the contents to a new folder:<br>
![extract-zipfile](https://cloud.githubusercontent.com/assets/15179430/11919376/4c94b7b4-a751-11e5-92ee-5c9777998850.png)

1. Open the extracted folder and double-click on the **BUILD** script file:
    ![extracted-zip](https://cloud.githubusercontent.com/assets/15179430/10739974/e3c13c96-7c1f-11e5-9a63-45552159bf91.png)

1. A console window should pop up displaying the build status. Please wait until it shows "Build successful":
    ![build-successful](https://cloud.githubusercontent.com/assets/15179430/11324392/d2e81342-9130-11e5-9d48-9bb873cb342f.png)

1. Now open the folder "TTMouseclickSimulator". There, you will find a folder "bin" with another folder "Release". It should now contain the TTR Mouse Click Simulator executable read to run:
    ![build-result](https://cloud.githubusercontent.com/assets/15179430/10770143/04f7b302-7cea-11e5-9b13-1ba7fa078ada.png)

That's it! You can now start the Mouse Click Simulator by double-clicking on the TTMouseclickSimulator.exe file. You can find sample projects and a project for the automatic fishing function for Punchline Place in the **SampleProjects** folder.