## Seamlessly accessing Windows RemoteApps from Linux

1. First of all enable Remote Desktop on Windows, as described in the first step [https://github.com/kimmknight/remoteapptool/wiki/Create-a-RemoteApp-and-use-it-on-another-computer#1-enable-remote-desktop-host](here).
2. Then (still on Windows), add `explorer.exe` as a remote app:
    
    ![image](https://github.com/user-attachments/assets/9bdb8953-f4dd-4e8f-95f9-ed1cd1639e33)

3. Now on Linux, install [FreeRDP](https://github.com/FreeRDP/FreeRDP).
    You should now have a command like `xfreerdp` or `xfreerdp3` available.
    Please note that `wlfreerdp` is deprecated, but that's okay since xfreerdp works on wayland just fine.

4. You can now connect to the RemoteApp by running the following command from a terminal:
    (Make sure to replace myUser and myPassword with your Windows user credentials and `192.168.1.123` with the IP address of your Windows machine.)
    ``` Bash
    xfreerdp3 /cert:ignore /u:myUser /p:myPassword /app:'%windir%\explorer.exe' /v:192.168.1.123:3389
    ```

## Notes
Please be aware that although it may seem counterintuitive, it is strongly recommended to launch your applications from the Explorer window rather than adding them directly as remote apps. Otherwise, you may encounter issues with many applications, particularly those with multiple windows, and running multiple applications simultaneously may not be possible at all.

## The final result is a seamless experience

![image](https://github.com/user-attachments/assets/f8f358fc-4864-4fb0-a8af-69740f872d2b)
