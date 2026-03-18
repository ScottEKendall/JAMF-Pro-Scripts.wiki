# JAMF Pro Scripts #

My goal for this repo is to provide a consistent user interface for all of my user base and also trying to provide necessary utilities for the users so they do not need local admin rights.  All of these script take advantage of Bart Reardon's excellent [SwiftDialog app](https://github.com/swiftDialog/swiftDialog).  Below is a simplified overview of each script:


***

### Adobe Detect Multiple 
If you have multiple version of Adobe apps on your systems, this will scan your system for ALL versions of all Adobe apps and show you what is installed.

### Adobe License Transfer
In our environment we have multi-user Macs and sometimes we need to transfer licenses from person to person.  

### AppDelete
Allows users to delete items from a custom list of applications directories.  This will only delete the .app file and not the supporting files that go along with it.

### Architecture Scan
Shows you a list of applications are their architecture (Intel or Apple Silicon).

### Battery Info
Shows battery usage statistics and can warn you if you battery is in critical condition.

### Change FV Key
This will force a regen & escrow of the local FileVault key...it will not be stored in your MDM until you do an inventory.

### ClearBrowserCache   
Allows you to do a "one-click" clear browsers caches from all installed browsers.

### DeleteExpiredCertificates  
Remove expired certificates from your keychain.  Can be configured for specific Cert types.

### DeletePrinters  
Allows the end-user to delete printers from their system..local admin not required.

### Device Compliance  
Verify presence of Microsoft WPJ (Workplace Join Key) in the user's Keychain.

### DialogIconCreater  
Simple script allowing you to create custom icons (and overlay icons).  Multiple icon options are available (.app, SF Icons, built-in).

### DialogInventory  
Will display a GUI screen during JAMF recon commands so that the user can see some progress.

### DialogMsg  
Powerful Multilingual notification window with several customizable options.

### DialogProgress  
Show a progress bar when deploying lengthy installs (such as Xcode or office), to give user feedback on progress.

### DiskUsage  
Quick scan to show the top 50 larges files (or directories).

### EntraIDRegistration  
Show the status of a users EntraID registration.

### EscrowBootStrap  
Allows you to assign a bootstrap token to another user. A bootstrap token is a secure credential that allows an MDM to automatically grant Secure Tokens to users, enabling them to unlock FileVault and authorize system updates without manual admin intervention.

### FixProfileOwner  
Scan specified directories and makes sure that the current logged in user is the owner (useful for makes sure all files in their $HOME directory has correct permissions)

### ForcePlatformSS  
Notification and process to migrate user into Apple's SSO Platform.

### GetBundleID  
Retrieve the BundleID and TeamID for apps installed on your system.  Useful for assigned managed login items.

### GrantSecureToken  
Assign a SecureToken to curent user: A SecureToken is a cryptographic attribute assigned to a user account that allows it to unlock FileVault-encrypted disks and authorize sensitive system operations like software updates. While the Bootstrap Token is an MDM tool to automate management, the SecureToken is the actual permission a local user needs to interact with the Mac's encrypted storage.

### InspectCrowedStrike  
Shows you the results of Crowdsrike process (if installed).

### JAMFBackupEmailAddres  
Creates a VCF file of contact emails from JAMF inventory records (Useful if you need to do a mass mailing to all managed systems).

### JAMFBackupScripts  
Make a backup copy of your JAMF System Scripts.

### JAMFBackupSSIcons  
Make a backup copy of your JAMF Self Service icons.

### JAMFBinaryRedeploy  
When a local system stops communicating with JAMF, you can "force" a redeployment of the JAMF binary, it will renew the enrollment.

### JAMFClearFailedMDM  
Sometimes failed MDM commands will prevent other commands from being delivered.  This will clear the failed MDM commands on a single system.

### JAMFConfigProfileSearch  
Allows you to search thru all of your JAMF Config Profiles for a particular phrase or keyword.  Handy to detemrine if you have multiple configurations for the same thing.

### JAMFGetDDMInfo  
Search thru all managed systems for JAMF Blueprint (DDM) installations, successes and failures.  Export options available.

### JAMFRecoverLock  
Set, View, or Clear the recovery key on a particular system.

### JAMFStaticGroupUtility
View, Add or Delete JAMF static group members

### JAMFSystemUtilities
Several utilities on one script to perform backups, clear failed MDM commands, Compare Profiles, get application usage & find multiple user assigned systems.  Lots of configuration options.

### Low Disk Space
Presents the end user with a warning if available disk spaces exceeds threshold, reminding them to clear up their Hard Drive.

### MigrateUserAccunt
Basically performs a "rename" on a local users account, but this performs a create user, migrate data and backup process (much safer than a rename).

### MigrationWizard
think of this as the Apple Migration Wizard, but doesn't require admin rights to operate.  Very useful for migrating information between computers.

###M ountNetworkDrive 
this can be used to connect to network drives when the user is either on-prem or connected over VPN.

### Move Desktop Docs 
Use this to migrate a users Desktop & Documents folder to a shared location and create a link to the newly migrated files.  Useful for multi-user Macs where all data can be shared.

### NukeAdobeCC
This will erase all evidence of Adobe apps from the system.  Useful for when Adobe starts misbehaving and the normal uninstall doesn't work.

### PasswordExpire
Presents the user with a notification of when their password is about to expire (less than two weeks) or a notification reminder when less than 7 days

### PPPC Nudge
Notification system to assist the end user on how to enable Privacy settings.

### ReadDDMSoftwareUpates
Displays information about pending DDM software updates installed on your system.

### RemoveAdobeApps
Will display all of the Adobe apps on a system and allow the user to choose what can be removed (you can run this in interactive mode or silent mode).

### Reset Keychain
Sometimes items in the keychain can get corrupted.  This will make a backup copy and create a new blank keychain

### Restart zScaler
This will attempt to restart the zScaler tunnel if it is not active and/or perform a restart if necessary.

### RetieveFV
Retrieves & Displays the FileVault recovery key from JAMF so you can give it to the end user

### SetDefaultApps
Ability to assign defaults apps to be opened when documents are opened.  Can set mailto: http: ftp: and others.

### SpeedTest
Quick speed test of a users internet connection.

### TextFileSearch
Search thru any given directory of scripts / text files for a particular key / string.

### Uptime
Displays the numbers of days since a system has been restarted with an option to restart

### ViewInventory
Displays a quick "snapshot" inventory of various items of a system (either local or JAMF inventory)

### ViewLogs
Highly customizable log viewer, so users can send in emails of log files

### WallpaperPicker
Shows the users a "carousel" of pictures and allows them to set their background to the chosen picture

### WhatsMyIP
Displays all of the IPv4 addresses found on a system (including Cisco VPN)

### WindowsNameFix
Make sure all of your macOS files are windows "safe"...useful for upload to OneDrive, DropBox, etc





