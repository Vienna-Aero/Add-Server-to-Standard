<img width="70" height="70" alt="window" src="https://github.com/user-attachments/assets/0c02ed41-db76-4351-bb78-1cd4c9b317e0" /> # Standard series, such as servers

# Server inject to standard*
 This is a guide on how to display or add certain small programs (command-line tools) typically found in Windows Server so that they can run on commonly used versions of Windows (such as the Home, Professional, or Workstation editions, or even Windows IoT Enterprise LTSC).
This program, more precisely this script, I tested on Windows 10 IoT LTSC and it worked perfectly without any errors with the system.

# 1. Display reasons when shutting down and restarting
When you click the Start button and select the shutdown or restart option, several choices appear. See the image below for an example.
* **Function:** Enables the **Shutdown Event Tracker** / shutdown reason logging. Windows records the shutdown reason in the **Event Viewer** (System log) and/or displays a prompt asking for a reason after a crash or unexpected shutdown.
<img width="343" height="153" alt="image" src="https://github.com/user-attachments/assets/476d8d9b-0280-4300-a228-70c63501b329" />
<img width="318" height="153" alt="image" src="https://github.com/user-attachments/assets/6a2f4990-9147-450a-906f-4807f5f13913" />
<img width="313" height="153" alt="image" src="https://github.com/user-attachments/assets/61bdba8e-3f61-48ad-b1ca-03a171db909e" />

Copy the command prompt:
```cmd
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Reliability" /v ShutdownReasonOn /t REG_DWORD /d 1 /f
```
And
```cmd
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Reliability" /v ShutdownReasonUI /t REG_DWORD /d 1 /f
```

* **Purpose:** Helps troubleshoot unexpected restarts or power-offs, and tracks who or what initiated the shutdown.
* **Note:** Run as **Administrator** before run this prompt

To deactivate, copy this code:
```cmd
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Reliability" /v ShutdownReasonOn /t REG_DWORD /d 0 /f
```
And
```cmd
reg delete "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Reliability" /v ShutdownReasonOn /f
```

Done

# 2. Displays details of what Windows processes during boot
This command modifies the Windows Registry to enable Verbose Status Messages.
* **Function:** During Windows boot, shutdown, logon, or logoff, the screen will display detailed status messages about what is currently being processed (e.g., *Applying Group Policy*, *Running startup scripts*, *Waiting for services*, etc.) instead of just showing *"Please wait"* or a spinning animation.
<img width="200" height="84" alt="image" src="https://github.com/user-attachments/assets/62cc3816-7724-452e-a7f3-8f7f359ba3ab" />
<img width="277" height="73" alt="image" src="https://github.com/user-attachments/assets/974d226c-863c-4899-a7eb-8bba8019fb8c" />

Copy the command prompt:
```cmd
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v VerboseStatus /t REG_DWORD /d 1 /f
```
* **Purpose:** Helps troubleshoot issues when Windows feels slow or hangs during startup or shutdown.
* **Note:** The `HKLM` (Local Machine) command requires **Command Prompt / Terminal** with **Administrator** privileges.
  
To deactivate, copy this code:
* **Note:** Run as **Administrator** before run this prompt
```cmd
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v VerboseStatus /t REG_DWORD /d 0 /f
```
And

```cmd
reg delete "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v VerboseStatus /f
```

Done

# Note
.*The small script above is a program designed to enable features that are fully available and active only in Windows Server. These features are not present in standard Windows editions (such as Home or Professional) and must be enabled manually.
I will continue to update this repository, and I will keep learning and exploring everything related to it, so that it may be of use to everyone even if some might consider this script pointless, or feel that it slightly complicates their workflow or user experience when using the Windows operating system. Thank you.
