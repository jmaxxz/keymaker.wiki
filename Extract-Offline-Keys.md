## Using [iExplorer](https://www.macroplant.com/iexplorer/)
The follow steps can be used to extract the offline keys used by the August smartphone app without needing to jailbreak the device by working off of a backup of the device.

1. Download and install [iexplorer](https://www.macroplant.com/iexplorer/).
2. Backup iPhone to computer and run iexplorer.
3. Select _Backup Explorer_.
4. Search for and open _August_.
5. Select _AppDomain-com.August.iosapp_
5. Navigate to _Library/Preferences_.
6. Right click on _com.august.iossapp.plist_ and select view in explorer.
7. Open the file with plist editor.
8. Locate and record all values within dictionaries named like _AGCurrentUserOfflineKey_{lockid}_.
9. These values are the offline keys which can be used to access the lock.