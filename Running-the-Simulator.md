# How to build and run the TT Mouse Click Simulator

If you just want to download and run the TT Mouse Click Simulator, please follow these steps.

Because the TT Mouse Click Simulator is currently distributed only in source code form but not in binary form (.EXE), you will need to **build** the simulator before you can run it. Don't worry, this can be done in a few simple steps:

0. If you haven't already done this before on your computer (and you don't have Visual Studio 2022 or higher installed), download and install the current **[Microsoft .NET SDK](https://dotnet.microsoft.com/en-us/download) for Windows** (on the page, click on the **Download .NET SDK** button).

1. Download the [TT Mouse Click Simulator as ZIP file](/kpreisser/MouseClickSimulator/archive/refs/heads/master.zip) and extract it.<br>
**Note:** If you don't have a custom Zip program installed, don't simply double-click on the downloaded .zip file (because if you would run the BUILD script from there, it wouldn't find the project file).<br>
Instead, right-click on it and select "Extract all..." to extract all the contents to a new folder:<br>
![extract-zip](https://user-images.githubusercontent.com/13289184/148647326-f4f9aa2a-8676-4506-a775-3e061b624eaa.png)

1. Open the extracted folder and double-click on the **BUILD** script file:
   ![extracted-zip](https://user-images.githubusercontent.com/13289184/148647251-8c5eee5c-ac1b-4c61-b8c6-009267028f20.png)

    (If a **Windows Defender SmartScreen** dialog pops up, click on "More info", and then on "Run anyway" - This is because the `.cmd` file is marked as "downloaded from the internet".)

1. A console window should pop up displaying the build status. Please wait until it shows "Build successful":
   ![build-successful](https://user-images.githubusercontent.com/13289184/148646822-e62f9b62-0b33-42af-8bc3-5ec7f85655f7.png)

1. Now go into the folders `TTMouseclickSimulator` -> `bin` -> `Release` -> `net6.0-windows` -> `publish`.
   That one should now contain the TT Mouse Click Simulator application ready to run:
   ![application-ready](https://user-images.githubusercontent.com/13289184/148647284-a064e908-eeac-4909-a37b-adc94645899a.png)

That's it! You can now start the Mouse Click Simulator by double-clicking on the TTMouseclickSimulator application file. You can find a sample project and projects for the automatic fishing function (and gardening) in the **SampleProjects** folder.

**Please note:** The **Display Mode** must be set to **Windowed** in the Toontown Options (under "Video") for the simulator to work correctly. Also, for **Corporate Clash**, the aspect ratio must be set to **Adaptive** (this is already the default).