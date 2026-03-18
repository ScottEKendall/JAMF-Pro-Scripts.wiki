# JAMF Pro Scripts #

My goal for this repo is to provide a consistent user interface for all of my user base and also trying to provide necessary utilities for the users so they do not need local admin rights.  All of these script take advantage of Bart Reardon's excellent [SwiftDialog app](https://github.com/swiftDialog/swiftDialog).  Below is a simplified overview of each script:


***


**Adobe Detect Multiple**: If you have multiple version of Adobe apps on your systems, this will scan your system for ALL versions of all Adobe apps and show you what is installed.

**Adobe License Transfer**: In our environment we have multi-user Macs and sometimes we need to transfer licenses from person to person.  

**AppDelete**: Allows users to delete items from a custom list of applications directories.  This will only delete the .app file and not the supporting files that go along with it.

**Architecture Scan**: Shows you a list of applications are their architecture (Intel or Apple Silicon).

**Battery Info**: Shows battery usage statistics and can warn you if you battery is in critical condition.

**Change FV Key**: This will force a regen & escrow of the local FileVault key...it will not be stored in your MDM until you do an inventory.

**ClearBrowserCache**:  Allows you to do a "one-click" clear browsers caches from all installed browsers.

**DeleteExpiredCertificates**: Remove expired certificates from your keychain.  Can be configured for specific Cert types.

**DeletePrinters**: Allows the end-user to delete printers from their system..local admin not required.

**Device Compliance**: Verify presence of Microsoft WPJ (Workplace Join Key) in the user's Keychain.

**DialogIconCreater**: Simple script allowing you to create custom icons (and overlay icons).  Multiple icon options are available (.app, SF Icons, built-in).

**DialogInventory**: Will display a GUI screen during JAMF recon commands so that the user can see some progress.

**DialogMsg**: powerful Multilingual notification window with several customizable options.

**DialogProgress**: Show a progress bar when deploying lengthy installs (such as Xcode or office), to give user feedback on progress.

**DiskUsage**: Quick scan to show the top 50 larges files (or directories).

**EntraIDRegistration**: Show the status of a users EntraID registration.

**EscrowBootStrap**: Allows you to assign a bootstrap token to another user. A bootstrap token is a secure credential that allows an MDM to automatically grant Secure Tokens to users, enabling them to unlock FileVault and authorize system updates without manual admin intervention.

**FixProfileOwner**: Scan specified directories and makes sure that the current logged in user is the owner (useful for makes sure all files in their $HOME directory has correct permissions)

**ForcePlatformSS**: Notification and process to migrate user into Apple's SSO Platform.

**GetBundleID**: Retrieve the BundleID and TeamID for apps installed on your system.  Useful for assigned managed login items.

**GrantSecureToken**: Assign a SecureToken to curent user: A SecureToken is a cryptographic attribute assigned to a user account that allows it to unlock FileVault-encrypted disks and authorize sensitive system operations like software updates. While the Bootstrap Token is an MDM tool to automate management, the SecureToken is the actual permission a local user needs to interact with the Mac's encrypted storage.

**InspectCrowedStrike**: Shows you the results of Crowdsrike process (if installed).

**JAMFBackupEmailAddres**: Creates a VCF file of contact emails from JAMF inventory records (Useful if you need to do a mass mailing to all managed systems).

**JAMFBackupScripts**: Make a backup copy of your JAMF System Scripts.

**JAMFBackupSSIcons**: Make a backup copy of your JAMF Self Service icons.

**JAMFBinaryRedeploy**: When a local system stops communicating with JAMF, you can "force" a redeployment of the JAMF binary, it will renew the enrollment.

**JAMFClearFailedMDM**: Sometimes failed MDM commands will prevent other commands from being delivered.  This will clear the failed MDM commands on a single system.

**JAMFConfigProfileSearch**: Allows you to search thru all of your JAMF Config Profiles for a particular phrase or keyword.  Handy to detemrine if you have multiple configurations for the same thing.

**JAMFGetDDMInfo**: Search thru all managed systems for JAMF Blueprint (DDM) installations, successes and failures.  Export options available.

**JAMFRecoverLock**: Set, View, or Clear the recovery key on a particular system.

**JAMFStaticGroupUtility**: 


