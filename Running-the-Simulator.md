# How to build and run the TTR Mouse Click Simulator

If you just want to download and run the TTR Mouse Click Simulator, please follow these steps.

Because the TTR Mouse Click Simulator is currently distributed only in source code form but not in binary form (.EXE), you need to **build** the simulator before you can run it. This is however not as hard as it sounds:

0. You will need to install the **Microsoft .NET SDK**. If you have already done this before on your computer (or you have Visual Studio 2022 or higher installed), please skip to step 1.

    1. Download and install the current <a href="https://dotnet.microsoft.com/en-us/download" target="_blank">.NET SDK</a> for Windows (on the page, click on the **Download .NET SDK** link).

1. Download the [TTR Mouse Click Simulator as ZIP file](/kpreisser/MouseClickSimulator/archive/refs/heads/master.zip) and extract it.<br>
**Note:** If you don't have a custom Zip program installed, don't simply double-click on the downloaded .zip file (because if you would run the BUILD script from there, it wouldn't find the project file).<br>
Instead, right-click on it and select "Extract all..." to extract all the contents to a new folder:<br>
![extract-zip](https://user-images.githubusercontent.com/13289184/148646632-7930ca0f-4535-45f1-8518-ba6c587b91db.png)

1. Open the extracted folder and double-click on the **BUILD** script file:
   ![extracted-zip](https://user-images.githubusercontent.com/13289184/148646766-3ceb4356-816b-45c8-ae28-2af921c2e33d.png)

1. A console window should pop up displaying the build status. Please wait until it shows "Build successful":
   ![build-successful](https://user-images.githubusercontent.com/13289184/148646822-e62f9b62-0b33-42af-8bc3-5ec7f85655f7.png)

1. Now go into the folders `TTMouseclickSimulator`, `bin`, `Release`, `net6.0-windows`, `publish`.
   That one should now contain the TTR Mouse Click Simulator application read to run:
   ![application-ready](https://user-images.githubusercontent.com/13289184/148646896-41b54de9-4174-41fe-860e-0b10581bfac1.png)

That's it! You can now start the Mouse Click Simulator by double-clicking on the TTMouseclickSimulator application file. You can find a sample project and projects for the automatic fishing function (and gardening) in the **SampleProjects** folder.

**Please note:** The **Display Mode** must be set to **Windowed** in the Toontown Options (under "Video") for the simulator to work correctly.