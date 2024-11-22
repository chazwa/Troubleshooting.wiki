This guide provides extensive troubleshooting steps to help you resolve common Internet Connectivity problems for Windows and Mac OS. Whether you're experiencing slow speeds, intermittent connections, or complete outages, this guide will equip you with the knowledge needed to identify and address issues effectively. By following these steps, you can determine whether the problem lies with your equipment, network settings, or your Internet Service Provider (ISP) without needing to contact technical support.

Following this guide will ensure that you will save an efficient amount of time and will not provide any missed steps; Furthermore, this guide will be a great in discovering if perhaps you are dealing with either and Internet Service Provider issue, Software-Related issue, and/or perhaps an issue with the Hardware that you are currently using! 

Reference this guide to save time and maximize efficiency!

# Common Symptoms

To confirm if you are truly experiencing an issue with Internet Connectivity, view the Common Symptoms below!

- Unable to connect to the internet.
- Unable to connect to MULTIPLE Websites.
- Slow internet speeds.
- Frequent disconnections.
- Limited or no connectivity message.

#  Quick and Easy Checks that could resolve your issue immediately!

- Ensure all cables are securely connected and secured into your Modem and/or Router.
- Check if the modem and router are powered on and indicate green lights, confirm that it is working!


# Table of Contents

Please go down this list one by one, as this is the best way to follow this guide and to ensure that we can decipher if the issue you are having is with your Internet Service Provider, Software-Related issue, or Hardware-Related Issue.

1. Are Other Devices Within The Environment Accessing The Internet?
2. Can We Ping The Server?
3. Have We Utilized Nslookup And Traceroute Tools?
4. Perform DNS Flush.
5. Run SFC /Scannow.
6. Do You Have Ethernet Capabilities?
7. How Is The WiFi Driver?
8. Have We Performed A Network Reset?
9. Hard Reset/Power Drain.
10. Troubleshooting With Linux
11. Restore Point.
12. Soft PC Reset.
13. Hard PC Reset.
14. Contact PC Manufacturer Support. (Could This Be A Hardware Issue?)
15. Fresh/Clean Operating System Install.



# Troubleshooting Steps

## 1. Are Other Devices Within The Environment Accessing The Internet?

When troubleshooting internet connectivity issues, it's important to check if other devices can connect to the internet. If other devices are online, the problem is likely specific to the device experiencing issues, which can help narrow down the troubleshooting steps. Conversely, if no devices can connect, it indicates a broader network issue, such as a problem with the modem or router. This distinction allows for more efficient troubleshooting and helps avoid unnecessary adjustments to devices that are functioning correctly. Ultimately, verifying connectivity across multiple devices is a key step in identifying and resolving internet problems effectively.


### Contact Your Internet Service Provider.

If you are experiencing connectivity issues and have confirmed that other devices can connect to the internet, it may be wise to contact your Internet Service Provider (ISP) for assistance. Sometimes, during security updates or maintenance, settings on the modem can be inadvertently adjusted, potentially blocking specific devices while allowing others to connect without issue. In such cases, having your ISP perform a factory reset on your modem can help resolve these conflicts. This step is important to rule out any modem-related issues, especially since a simple power drain on the modem may not always be sufficient to rectify the problem. By involving your ISP, you ensure that any underlying issues with the modem are addressed effectively.

### Contact Your Router's Support or View Router's Hardware Manual. 

If you have the ability to configure network settings on your router, you can easily do this by accessing the router's console and adjusting the necessary settings. This may involve changing security configurations, updating firmware, or modifying access controls. If you're unable to make these adjustments or if the problem persists, it is advisable to consult the router's hardware manual for guidance. Additionally, contacting the router's customer support can be beneficial; they can assist you in performing a factory reset on the router. A factory reset will restore all settings to their default state, which may resolve any configurations that are blocking your device from accessing the network.

**Here are some "Size-Fit-All" Router Settings that you can follow that can help you discover if your device could be blocked or restricted from your Network; however, keep in mind, that every Router's Console is different as it pertains to configuring devices that have limited or restricted access. Please seek out your Router's Hardware Manual**
  
**Access the Router's Admin Panel**: Open a web browser and enter your router's IP address in the address bar. Common addresses include `192.168.1.1` or `192.168.0.1`. You can find this information on the router itself or in the user manual.

**Log In**: Enter your router's username and password. If you haven't changed these from the default, they are often set to "admin" for both fields, but it's best to verify this in your router's manual.

**Navigate to Device Management**: Look for a section labeled something like "Connected Devices," "Device Management," or "Client List." This section displays all devices currently connected to your network.

**Find Blocked Devices**: Within the device management section, locate any options related to "Access Control," "MAC Filtering," or "Parental Controls." Here, you should see a list of blocked devices.

**Unblock the Device**: Identify the device you wish to unblock and select it. There should be an option to delete or remove it from the blocked list, often represented by an "X" or a "Delete" button.

**Save Changes**: After unblocking the device, ensure you save any changes made in the settings before exiting.

  
## 2. Can We Ping The Server?
When you're having trouble with your internet connection, a simple test called a "ping" can help. This test sends a small message from your device to a specific website to see if it can be reached. If you get a response, it means the website is up and running, and your internet connection is working properly. However, if the ping fails, it indicates that there may be an issue with the website itself or with your device. This quick test helps determine whether the problem lies with the website being down or with the PC you are using. Overall, performing a ping test is an effective way to diagnose connectivity issues and identify where the problem might be.

### How to Ping In Windows.

Step 1: Open Command Prompt

Click on the Start Menu.

Type "cmd" and press Enter.

Step 2: Enter the Ping Command

In the Command Prompt, type "ping" followed by a space and the website URL or IP address.

Press Enter.

**Successful Response**
Indicates that your device successfully reached the server. The connection is working properly. So we know that the hardware is working!

**Request Timed Out**
Means your device did not receive a response from the server. The server may be down or unreachable, so now we know the hardware is working!

**Destination Unreachable**
Indicates that your device could not connect to the server. This could be due to an incorrect URL or server issues. Now we are looking at a possible hardware or software failure!


### How to Ping In macOS.

Step 1: Open Terminal

Click on the Finder icon.

Go to Applications > Utilities.

Open Terminal.

Step 2: Enter the Ping Command

In the Terminal window, type "ping" followed by a space and the website URL or IP address you want to test. (Example: www.google.com)

Press Enter to execute the command.

**Successful Response**
Indicates that your device successfully reached the server. The connection is working properly. So we know that the hardware is working!

**Request Timed Out**
Means your device did not receive a response from the server. The server may be down or unreachable, so now we know the hardware is working!

**Destination Unreachable**
Indicates that your device could not connect to the server. This could be due to an incorrect URL or server issues. Now we are looking at a possible hardware or software failure!


## 3. Have We Utilized Nslookup And Traceroute Tools?
When dealing with internet connectivity issues, using nslookup and traceroute can be very helpful in figuring out what’s wrong. Nslookup checks if a website's name is correctly linked to its address, which helps identify if there are problems with finding the site. Traceroute, on the other hand, shows the path that your data takes to reach a website, highlighting any delays or stops along the way. By using these tools, you can see if the problem is with how your computer finds the website or if there are issues on the network itself. Together, they help you understand where the connection is breaking down so you can take steps to fix it.

### How to Use nslookup In Windows

Step 1: Open Command Prompt

Click on the Start Menu.

Type "cmd" and press Enter.

Step 2: Enter the nslookup Command

In the Command Prompt window, type "nslookup" followed by a space and the website URL (e.g., nslookup www.example.com).

Press Enter to execute the command.

**Successful Resolution**
If you see an IP address returned for the website, it means your computer successfully found the website's address.  This would confirm that the hardware and software on your PC is working, so now we can isolate this down to the website's server itself.

**No Response or Error Message**
If you receive an error message stating that the server could not be found or that there was no response, this suggests a problem with the website. This could mean that the website is down or there is an issue with your internet connection or DNS settings. This would also confirm that the hardware is working appropriately, but lets continue with the Traceroute Command!

### How to Use nslookup In macOS

Step 1: Open Terminal

Click on the Finder.

Go to Applications > Utilities.

Open Terminal.

Step 2: Enter the nslookup Command

In the Terminal window, type "nslookup" followed by a space and the website URL (e.g., nslookup www.example.com).

Press Enter to execute the command.

**Successful Resolution**
If you see an IP address returned for the website, it means your computer successfully found the website's address.  This would confirm that the hardware and software on your PC is working, so now we can isolate this down to the website's server itself.

**No Response or Error Message**
If you receive an error message stating that the server could not be found or that there was no response, this suggests a problem with the website. This could mean that the website is down or there is an issue with your internet connection or DNS settings. This would also confirm that the hardware is working appropriately, but lets continue with the Traceroute Command!

## 4. Perform DNS Flush.
A DNS flush helps resolve internet connectivity issues by clearing outdated or incorrect information stored in your device's DNS cache. Think of the DNS cache as a contact list that remembers website addresses to speed up access. Sometimes, this list can become outdated, similar to having an old phone number for a friend. When you perform a DNS flush, you're refreshing this list, prompting your computer to look up the correct website addresses from the DNS server. This process can fix problems like being unable to access certain sites, ensuring you connect to the right addresses and restoring proper internet functionality.

### How to Perform DNS Flush On Windows.

Step 1: Open Command Prompt as Administrator

Search for "cmd" in the Start menu, right-click on it, and select Run as Administrator.

Step 2: Flush the DNS Cache

Type "ipconfig /flushdns" and press Enter. 

You’ll see a message confirming that the DNS cache has been successfully flushed.

### How to Perform DNS Flush On macOS.

Step 1: Open Terminal

Press Command + Space to open Spotlight Search, type Terminal, and open the application.

Step 2: Flush the DNS Cache

Type the following command and Press Enter:

sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder

Enter your administrator password when prompted. There will be no confirmation message, but the DNS cache will be cleared.

## 5. Run SFC /Scannow.

Running an SFC (System File Checker) scan can help resolve internet connectivity issues by checking for and repairing corrupted system files on your computer. These system files are essential for your computer to function correctly, much like how a car needs all its parts to run smoothly. If any of these files are damaged or missing, it can lead to problems, including difficulties with connecting to the internet. The SFC scan looks for these corrupted files and replaces them with the correct versions from a backup stored on your computer. By ensuring that all system files are intact, an SFC scan can restore your internet connectivity and improve overall system performance!


### How to Perform SFC On Windows.

Step 1: Open Command Prompt as Administrator

Search for cmd in the Start menu, right-click on Command Prompt, and select Run as Administrator.

Step 2: Run the SFC Scan

Type sfc /scannow and press Enter. Wait for the scan to complete, which may take some time, and follow any prompts if issues are found.

### How to Perform SFC On macOS.

Step 1: Open Terminal
Press Command + Space to open Spotlight Search, type Terminal, and hit Enter to open the application.

Step 2: Run the fsck Command

Type the following command and press Enter:

sudo fsck -fy

Enter your administrator password when prompted. This command checks and repairs your system files.

## 6. Do You Have Ethernet Capabilities?

Checking if you have Ethernet capabilities when experiencing Wi-Fi issues is important for troubleshooting. If your computer has an Ethernet port and you can connect to the internet using a wired connection, this helps isolate the problem to the wireless card or settings on your computer. A stable Ethernet connection indicates that your router is functioning properly, which rules out broader connectivity issues. By testing the Ethernet connection, you can determine if the problem lies specifically with the Wi-Fi network or the wireless adapter in your device.

If you do not have an Ethernet port on your PC, consider seeking out an Ethernet adapter or utilizing a docking station that may have Ethernet capabilities. **We are looking to isolating the issue as this is the main goal in discovering if perhaps we are working with a Hardware or Software-related issue at this point in this guide!**

## 7. How Is The WiFi Driver?

### Instructions For Windows.

**Step 1: Access Device Manager**

Right-click on the Start button (the Windows icon) located at the bottom left corner of your screen.
From the context menu, select Device Manager.

**Step 2: Locate the Wireless Adapter**

In the Device Manager window, look for the section labeled Network adapters.
Click the small arrow (or caret) next to it to expand the list of network devices.

Find your wireless adapter in the list; it may be labeled as "Wi-Fi," "Wireless," or something similar.
Check for any warning icons (like a yellow triangle) or error messages next to the adapter. These indicators suggest there may be an issue with the wireless adapter.

**Step 3: Refresh the Wireless Adapter**

Right-click on your wireless adapter.
Select Disable device from the context menu. This action will temporarily turn off the adapter.
Wait a moment, then right-click on the adapter again and choose Enable device. This will reactivate the adapter and can help resolve minor connectivity issues.

**Step 4: Toggle Wi-Fi Settings/Check Taskbar for Wi-Fi Icon**

Look at the bottom right corner of your taskbar for the Wi-Fi icon.
Click on the Wi-Fi icon to open network settings.
Toggle the Wi-Fi button off and then back on. **This simple action can often restore internet connectivity.**

_**Ensure Airplane Mode is Off**_

_**While you’re in this area of the taskbar, make sure that Airplane Mode is turned off. If Airplane Mode is enabled, it will disable all wireless communications, including Wi-Fi.**_

Should the Refreshing the WiFi Adapter not resolve the Internet Connectivity, we will need to look into uninstall and installing the Wireless Adapter.

**Instructions to Uninstall The Wireless Driver.**

If you are still experiencing connectivity issues after these steps, you may need to uninstall and reinstall the wireless driver.

Return to Device Manager.

Right-click on your wireless adapter again and select Uninstall device from the context menu.

_**Do Not Delete Driver Software**_

When prompted, ensure that you do not check the box that says "Delete the driver software for this device." This keeps the driver available for reinstallation.

After uninstalling, restart your computer. 

Upon rebooting, Windows will automatically detect and reinstall the wireless adapter with default settings, which can help fix any underlying issues affecting your connection.

By following these steps, you should be able to diagnose and potentially resolve any issues with your wireless adapter in Windows.

## 8. Have We Performed A Network Reset?

Performing a network reset on your PC is essential if uninstalling and reinstalling the wireless driver does not resolve internet connectivity issues. This process reinstalls and resets all network adapters and settings to their default state, addressing potential misconfigurations that could be causing disruptions. Sometimes, the problem lies not with the drivers but with corrupted network settings that traditional troubleshooting cannot fix. A network reset clears out these problematic configurations, allowing Windows to automatically reinstall the necessary adapters and reconfigure the settings. Keep in mind that a network reset will erase all saved Wi-Fi networks and passwords, so be sure to back up any important information before proceeding.

### Steps to Perform A Network Reset On Windows

**Open Settings**
Click the Start button (Windows icon) in the bottom left corner of your screen.
Select Settings (the gear icon) from the menu.

**Navigate to Network & Internet**
In the Settings window, click on Network & Internet.

**Access Status Tab**
In the left sidebar, ensure you are on the Status tab.

**Initiate Network Reset**
Scroll down and find the Network reset option at the bottom of the page.
Click on it to open the network reset screen.

**Confirm the Reset**
Click on the Reset now button.

A prompt will appear asking you to confirm the reset; click Yes to proceed. Windows will then state that it will be restarting in 5 minutes; click Okay.

_**Be Patient**_
Although nothing may appear to be happening immediately, please be patient as Windows is working in the background. 

After about 3 minutes, you will receive a notification indicating that it will shut down in 2 minutes.

**Restart Your Computer**
Your computer will automatically restart after 5 minutes, or you can restart it manually to save time.

After completing these steps, your network settings will be restored to their default state, and you will need to reconnect to your Wi-Fi networks by entering your passwords again.


### Steps to Perform A Network Reset On Windows on macOS

**Open System Preferences**
Click the **Apple menu** (the Apple icon) in the top left corner of your screen.

Select **System Preferences** from the dropdown menu.

**Go to Network Settings**

In the System Preferences window, click on **Network**.

**Remove Your Wi-Fi Connection**

In the left sidebar, select **Wi-Fi**.

Click the **- (minus)** button at the bottom of the list to remove the Wi-Fi connection.

Confirm the action if prompted.

**Re-add Your Wi-Fi Connection**

Click the **+ (plus)** button at the bottom of the sidebar.

From the dropdown menu, select **Wi-Fi** and click **Create**.

Your Mac will create a new Wi-Fi connection.

**Reconnect to Your Wi-Fi Network**

After re-adding, make sure your new Wi-Fi connection is selected.

Enter your Wi-Fi password when prompted to reconnect.

**Apply Changes**

Click the **Apply** button in the bottom right corner of the Network window to save your changes.

### Final Step: Restart Your Mac (Optional)

While not always necessary, restarting your Mac can help ensure that all changes take effect properly. You can do this by clicking the Apple menu and selecting **Restart**.



## 9. Hard Reset/Power Drain.
## 10. Troubleshooting With Linux
## 11. Restore Point.
## 12. Soft PC Reset.
## 13. Hard PC Reset.
## 14. Contact PC Manufacturer Support. (Could This Be A Hardware Issue?)
## 15. Fresh/Clean Operating System Install.
















  






