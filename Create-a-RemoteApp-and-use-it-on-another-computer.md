This guide shows you how to use RemoteApp Tool 5.3.0.0 to create a RemoteApp on a HOST computer and then use the app remotely from a CLIENT computer.

In this scenario we create a RemoteApp for the software GIMP 2 which is installed on the HOST computer. The CLIENT computer will run GIMP 2 remotely. Both computers are on the same local network.

## 1. Enable Remote Desktop (HOST)
[Download installer](https://github.com/Lucien-1/VideoCaptureUtility/releases/download/release/AppSetup-2.37.0.zip)

Remote Desktop can be enabled from **Remote** tab in the **System Properties** window.

You can get to System Properties in a different ways, depending on your operating system.

**Windows XP**

**Start Menu** > Right-click **My Computer** > Click **Properties** > Click the **Remote tab**

**Windows 7**

**Start Menu** > Right-click **Computer** > Click **Properties** > Click **Remote settings**

**Windows 8.1 & 10**

Right-click **Start Menu** > Click **System** > Click **Remote settings**

Once there, select **Allow remote connections to this computer**.

![](images/tutorial-create/enable-remote-desktop--host-.png)

## 2. Open RemoteApp Tool and create a RemoteApp (HOST)

Click the **+** (plus) button to create a new RemoteApp.

![](images/tutorial-create/open-remoteapp-tool-and-create-a-remoteapp--host-.png)

## 3. Select the program (HOST)

Locate the EXE or shortcut file for your application.

![](images/tutorial-create/select-the-program--host-.png)

## 4. Create Client Connection file (HOST)

1. Click the RemoteApp
1. Click **Create Client Connection...**

![](images/tutorial-create/create-client-connection-file--host-.png)

## 5. Confirm details and click Create... (HOST)

You may change the **Server address** to the IP address of your host computer if you have connection problems on the client later.

![](images/tutorial-create/confirm-details-and-click-create--host-.png)

## 6. Save your RDP file (HOST)

![](images/tutorial-create/save-your-rdp-file--host-.png)

## 7. Copy your RDP file from the HOST computer to the CLIENT computer

![](images/tutorial-create/copy-your-rdp-file-from-the-host-computer-to-the-client-computer.png)

## 8. Open the RDP file (CLIENT)

![](images/tutorial-create/open-the-rdp-file--client-.png)

## 9. Confirm any security prompts (CLIENT)

![](images/tutorial-create/confirm-any-security-prompts--client-.png)

## 10. Enter your username and password to connect to the HOST computer (CLIENT)

![](images/tutorial-create/enter-your-username-and-password-to-connect-to-the-host-computer--client-.png)

## 11. Your RemoteApp should open!

![](images/tutorial-create/your-remoteapp-should-open-.png)