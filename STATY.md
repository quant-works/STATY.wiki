**STATY** provides a user-friendly interface for performing various classical statistical and machine learning methods on a user-specific data. 

This guide explains how to get started with the STATY portable version. This means you don't need Python installed - everything is bundled in a single folder! When you're done using it, simply delete the folder. 

If you'd like to see a short video preview of what to expect, click on the short video preview [here](https://netcase.hs-osnabrueck.de/index.php/s/ya71wzpAZYOQQnk).

**Get started with STATY.AI**

# Windows

**1. Download and Extract STATY App:**  
Download the app for your operating system from [here](https://netcase.hs-osnabrueck.de/index.php/s/yT9UFe3SFg42akT). 
> [!TIP]
> For faster extraction, right-click on the downloaded file and select "7-Zip" -> "Extract Here". If you don't have 7-Zip, you can download it for free from 7-Zip: https://7-zip.de/. Extracting with 7-Zip should take about 2 minutes.

**2. Start the App:**  
Double-click on `run_staty.exe`. Windows may display a blue window warning you about the app. Don't worry, this is because it's a Python application. Click on "More information" and then "Run anyway" to proceed. The app will open in your default web browser. It may take a while for everything to load.

# macOS

**1. Download STATY App:**   
Download the app for your operating system from [here](https://netcase.hs-osnabrueck.de/index.php/s/yT9UFe3SFg42akT). 

**2. Grant Permissions:**  
Right-click on the folder `staty` and select `New Terminal at Folder`. Then, copy and paste the following command in the Terminal and press Enter:  
`xattr -dr com.apple.quarantine run_staty`   

**Note:** This step is necessary only the very first time you use STATY. This is because STATY is a Python application, and macOS requires permission to run downloaded applications.

**3. Start the App:**  
**First-time launch:**<br>
&emsp; a) Double-click `run_staty.exe` to open the terminal.<br>
&emsp; b) Once the terminal finishes loading, close it.<br>
&emsp; c) Double-click `run_staty.exe` a second time. The app will open in your default web browser, though it may take a moment to load.

**Every other time:**<br>
&emsp;Just double-click `run_staty.exe` once. This will open a terminal window of STATY and the app will open directly in your default web browser.


# Using STATY
The app also includes a terminal window for Python-related output, giving you a real Python experience.

**To Close the App:** 
1. Close the terminal window.
2. Then, close the web browser window.


**STATY source code:** For developers who prefer the source code, the STATY.AI project is available [here](https://github.com/quant-works/STATY). 





