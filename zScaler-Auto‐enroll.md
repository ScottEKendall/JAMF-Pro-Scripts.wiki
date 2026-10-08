The below info should let zScaler auto-enroll users so they do not have to type in anything when the zScaler app pops up.  A couple of key take aways:

* Do not install zScaler during preStage as the Config Profile has to be in place before the app is installed.
* during the "auto login", it does flash the UI on the screen, but it goes away after login...Bad UI design, but at least it accomplishes the task.
* use the domain: **com.zscaler.installparms**

`
PLIST for your reference

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">

<plist version="1.0">
    <dict>
        <key>installation-parameters</key>
        <dict>
            <key>hideAppUIOnLaunch</key>
            <string>0</string>
            <key>cloudName</key>
            <string>zscalerthree</string>
            <key>policyToken</key>
            <string>[YOUR COMPANY ZSCALER TOKEN</string>
            <key>userName</key>
            <string></string>
            <key>externalRedirect</key>
            <string>false</string>
            <key>strictEnforcement</key>
            <string>0</string>
            <key>userDomain</key>
            <string>[COMPANY DOMAIN]</string>
            <key>launchTray</key>
            <string>1</string>
            <key>enableFips</key>
            <string>0</string>
        </dict>
    </dict>
</plist>
`


