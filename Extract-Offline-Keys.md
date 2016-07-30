## Using [iPhone Explorer](http://www.macblurayplayer.com/iphone-explorer-mac.htm)
The follow steps can be used to bypass the certificate pinning used by the August smartphone app without needing to jailbreak the device.

1. Download and install [iPhone Explorer](http://www.macblurayplayer.com/iphone-explorer-mac.htm).
2. Connect iPhone to computer and run iPhone Explorer. (On newer versions of iOS open a backup instead)
3. Select _User Apps_.
4. Search for and open _August_.
5. Navigate to _Library/Preferences_.
6. Download _com.august.iossapp.plist_ to your computer and open it with plist editor.
7. Locate and record all values within dictionaries named like _AGCurrentUserOfflineKey_{lockid}_.
8. These values are the offline keys which can be used to access the lock.