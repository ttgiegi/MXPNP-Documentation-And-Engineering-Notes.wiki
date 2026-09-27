# Installation and First Launch

This guide takes a new Windows user from downloading MXPNP to opening the application in Preview Mode. Authorization can be installed later when full functionality is required.

## Step 1 - Download the installer

Open the [MXPNP releases](https://github.com/ttgiegi/MXPNP-Documentation-And-Engineering-Notes/releases) page and download the **.msi** installer. In the release shown below, the complete installer is `MXPNP-Preview-0.0.21.msi` (112 MB).

The small `MXPNP-Preview-0.0.21-setup.exe` file is only about 539 KB. Do not assume it contains the complete application. The simplest and safest choice is to download the MSI directly. If you use the setup launcher, download the matching MSI as well.

<img width="897" alt="Step 1 - Download the MXPNP installer from the release assets" src="https://github.com/user-attachments/assets/49d7b215-82e7-436c-b8bf-6110f0ae8f49" />

## Step 2 - Choose the installation directory

Run the MSI installer and choose the installation directory. The installer in this example shows `D:\MXPNP-0.0.21\` as the selected location. You may keep the offered location or use **Browse** to select another directory; another directory is not required.

<img width="499" alt="Step 2 - Choose the MXPNP installation directory" src="https://github.com/user-attachments/assets/a20f19be-454c-4616-99c0-073377e9f2f5" />

## Step 3 - Optional desktop shortcut

After installation, open the MXPNP installation directory and find `MXpnp.exe`. A desktop shortcut is optional: MXPNP works without one.

For convenient day-to-day access, right-click `MXpnp.exe`, then choose **Send to** > **Desktop (create shortcut)**.

<img width="780" alt="Step 3 - MXpnp.exe in the installation directory" src="https://github.com/user-attachments/assets/6b0e229d-745b-4dd7-b51d-08a885fee336" />

## Step 4 - Launch MXPNP in Preview Mode

Start `MXpnp.exe`. MXPNP can open in **Preview Mode** before full authorization is installed; the window title identifies this state. Preview Mode lets you launch and explore the application, while some functions require authorization.

<img width="900" alt="Step 4 - MXPNP launched in Preview Mode" src="https://github.com/user-attachments/assets/9e38a843-8540-428a-a9f3-14f2baf409aa" />

## Authorization - Enable full functionality

If you have been provided with authorization files, use the default per-user directory:

`C:\Users\<YourWindowsUsername>\AppData\Local\MXPNP\Configs\Authorization\`

For example, the screenshot uses `C:\Users\MX\AppData\Local\MXPNP\Configs\Authorization\`, but `MX` is only an example username. Replace it with your own Windows username. You can reach the location from File Explorer by entering `%LOCALAPPDATA%\MXPNP\Configs\Authorization\` in the address bar.

Place only the authorization files supplied to you in that folder. If the folder is absent, create it or follow the instructions provided with your authorization material.

MXPNP also recognizes a deployment-local authorization configuration at `<MXPNP installation directory>\Configs\Authorization\`. If both locations are present, the deployment-local configuration is used first. Keep each authorization file set together in one location.

<img width="780" alt="Authorization files folder" src="https://github.com/user-attachments/assets/b380ef62-1435-40bb-b340-44a1bf215903" />

After a valid authorization file is installed, restart MXPNP to apply it.
