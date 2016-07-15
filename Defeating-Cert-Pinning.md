## Using Hidden Application Mode
The follow steps can be used to bypass the certificate pinning used by the August smartphone app without needing to jailbreak the device.

1. Open settings
2. Press and hold the application version number.
3. Enter "DreadfulDow" in the prompt (case sensitive).
4. Tap on https://api-production.august.com to change web-service the application will use.
5. Tap other to specify a custom URL.
6. Enter url of server you control which can relay requests to August's server. (Both HTTP and HTTPS can be used.)
7. Monitor to, modify, and otherwise mess with traffic between the app and the August services.

## Using [iPhone Explorer](http://www.macblurayplayer.com/iphone-explorer-mac.htm)
The follow steps can be used to bypass the certificate pinning used by the August smartphone app without needing to jailbreak the device.

1. Download and install [iPhone Explorer](http://www.macblurayplayer.com/iphone-explorer-mac.htm).
2. Connect iPhone to computer and run iPhone Explorer.
3. Select _User Apps_.
4. Search for and open _August_.
5. Navigate to _Library/Preferences_.
6. Download _com.august.iossapp.plist_ to your computer and open it with plist editor.
7. Add a new row to the _root_ dictionary with a key of _APIBaseUrl_.
8. For the value enter url of server you control which can relay requests to August's server. (Both HTTP and HTTPS can be used.) Example: _http://127.0.0.1:8080_
9. Monitor to, modify, and otherwise mess with traffic between the app and the August services.
