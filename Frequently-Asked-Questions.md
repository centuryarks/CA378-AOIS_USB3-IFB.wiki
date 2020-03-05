# Model: CA378-AOIS_USB3-IFB
* ## About installation failure
### Q1-1: Exposure / Analog Gain etc. cannot be adjusted.
A1-1: Please check the following steps. <br>
https://github.com/centuryarks/CA378-AOIS_USB3-IFB<br>
SoftwareSetupGuide_v1.3.1.pdf (Page 6-7)<br>
2.3. Visual Studio 2015 Visual C++ Redistributable Package installation<br>
2.4. Register registry of COM<br>
### Q1-2: "The application has failed to start because its side-by-side configuration is incorrect. Please see the application event log or use the command-line sxstrace.exe tool for more details."<br>Tell me how to deal with it.
A1-2: The version of the runtime library of Visual C ++ may be different.<br>
Sorry for your inconvenience, please install from the following link and try.<br>
https://www.microsoft.com/en-US/download/details.aspx?id=15336
### Q1-3: Tell me how to handle error 0x80070005.
A1-3: Make sure that you are not running as an administrator, or that access has been restricted by an internal administrator.
SoftwareSetupGuide_v1.3.1.pdf (Page 7)<br>
2.4. Register registry of COM<br>
Right click on the bat file stored below and execute it as administrator.<br>
64bit environment: USBCA_v1.3.1 CAExtensionUnit bin x64 CAExtensionDLL_Install.bat<br>
32bit environment: USBCA_v1.3.1 CAExtensionUnit bin CAExtensionDLL_Install.bat