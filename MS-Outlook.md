# Level 1 Support Knowledge Manual for MS Outlook

## 1. Introduction to MS Outlook

Microsoft Outlook is an email client and personal information manager. It includes tools for managing email, calendar appointments, tasks, contacts, and notes. Outlook is widely used in business environments for handling email and scheduling tasks.

## 2. Common Level 1 Support Issues

### 2.1 Outlook Not Responding
**Description:** Outlook may freeze or become unresponsive. This issue usually occurs due to memory overload, conflicting applications, or corrupted files.

**Troubleshooting Steps:**
1. Search **Task Manager** in windows search.
2. Double click to open `Task Manager`.
2. Find `Outlook` (A) in the list of applications and select `End Task` (B) to close the program.
3. Restart Outlook to see if the problem persists.

### 2.2 Login Issues
**Description:** Users may be unable to log in due to incorrect credentials or server connection issues.

**Troubleshooting Steps:**
1. Confirm the username and password are correct.
2. If you forget the password, select 'Forget Password' to set a new one.
3. Verify that the email server is reachable:
   - Open a browser and try accessing the email server’s web portal.
4. If issues persist, contact the system administrator to reset the login.

### 2.3 Email Not Sending or Receiving
**Description:** Emails may fail to send or receive due to server connection issues, incorrect settings, or full mailbox storage.

**Troubleshooting Steps:**
1. Check the **Send/Receive** settings:
   - Go to **File > Options > Mail > Send/Receive**.
   - Ensure the settings are correct.
2. Verify that the internet connection is stable.
3. Ensure the mailbox has not exceeded the storage limit:
   - Go to **File > Info > Mailbox Cleanup**.
4. Try sending a test email and confirm it is received.

### 2.4 PST/OST File Issues
**Description:** PST and OST files can become corrupted, causing Outlook to malfunction or fail to open.

**Troubleshooting Steps:**
1. Close Outlook.
2. Open the **Inbox Repair Tool (ScanPST)**:
   - Locate **ScanPST.exe** (usually in `C:\Program Files\Microsoft Office`).
3. Select the corrupted PST or OST file to scan.
4. Click **Start** to begin the repair process.
5. Once completed, open Outlook and check if the issue is resolved.

### 2.5 Calendar Sync Issues
**Description:** Calendar events may fail to sync between devices or other applications, such as MS Teams or OneDrive.

**Troubleshooting Steps:**
1. Check that the calendar is set to sync:
   - Go to **File > Account Settings > Data Files**.
   - Ensure the correct calendar is selected.
2. Rebuild the **OST** file:
   - Close Outlook.
   - Delete the current OST file from the directory (usually `C:\Users\[Username]\AppData\Local\Microsoft\Outlook`).
   - Reopen Outlook to create a new OST file and sync the calendar again.

### 2.6 Attachment Problems
**Description:** Attachments may not open or upload due to file size limitations or compatibility issues.

**Troubleshooting Steps:**
1. Ensure the attachment size is within the allowable limit.
   - **Note:** Allowable limit of attachment size is **20 MB**.
2. If the file is too large, Compress to make it less than **20 MB**.
   - Right click on the file.
   - Select `Compress to` (A) > Desired compression tool (B).
3. Confirm the file format is supported by the recipient’s email client.
   

## 3. Basic Troubleshooting Steps

### 3.1 Restart Outlook
**Description:** Restarting the application can resolve most minor issues.

**Steps:**
1. Close Outlook completely.
2. Wait for a few seconds, then reopen the application.
3. Check if the issue persists.

### 3.2 Check Internet Connection
**Description:** Email delivery often fails due to network connectivity issues.

**Steps:**
1. Ensure the computer is connected to the internet.
   - Check the Wi-Fi or Ethernet connection status in the task bar.
2. Open a web browser to verify that websites load correctly.
3. If the connection is unstable, reset the modem/router.

### 3.3 Run Outlook in Safe Mode
**Description:** Safe Mode starts Outlook without add-ins, which can help identify if an add-in is causing the issue.

**Steps:**
1. Press `Windows + R` to open the **Run** dialog box.
2. Type `outlook.exe /safe` and press **Enter**.
3. Outlook will open in Safe Mode. Test if the issue is resolved.

### 3.4 Check for Updates
**Description:** Outdated versions of Outlook may cause performance or compatibility problems.

**Steps:**
1. Open Outlook and go to `File` > `Office Account` (A).
2. Select `Update Options` (A) and click `Update Now` (B).
3. Wait for the update process to complete.
4. Restart Outlook after updating.

### 3.5 Quick Repair
**Description:** Quick repair fixes most of the issues without the need of internet.

1. Select Windows icon in the task bar.
2. Search **Control Panel** and double click to open.
2. Select **Microsoft Office** and click **Change**.
3. Choose **Quick Repair** and follow the prompts.

## 4. Issue-Specific Troubleshooting

### 4.1 Outlook Not Responding
1. Search **Task Manager** in windows search.
2. Double click to open `Task Manager`.
3. End the **Outlook** task.
5. Open the **Control Panel**, go to **Programs > Programs and Features**.
6. Select **Microsoft Office** and click **Change**.
7. Choose **Quick Repair** and follow the prompts.

### 4.2 Login Issues
1. Check that the correct email address and password are entered.
2. Attempt to reset the password via the account recovery options.
3. Contact the IT helpdesk if account issues persist.

### 4.3 Email Sending/Receiving Problems
1. Ensure that **Send/Receive Groups** are configured correctly in **File > Options > Mail**.
2. Run a test connection via **File > Account Settings > Test Account Settings**.

### 4.4 PST/OST Issues
1. Use the **ScanPST** tool to repair PST or OST files.
2. Create a new Outlook profile and import the repaired files.

### 4.5 Calendar Sync Problems
1. Ensure sync settings are enabled for calendars.
2. Rebuild the Outlook **OST** file and check if sync issues persist.

### 4.6 Attachment Errors
1. Check the attachment size limit and compress large files if needed.
2. Verify file format compatibility.

## 5. Escalation Guidelines
1. If the issue remains unresolved after performing basic troubleshooting, escalate the case to Level 2 support.
2. Provide detailed notes on the steps taken and any error messages encountered.

## 6. Conclusion
This manual provides solutions to common Level 1 support issues in Microsoft Outlook. Always attempt these basic troubleshooting steps before escalating the problem to higher support levels.
