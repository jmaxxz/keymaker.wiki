By default August automatically updates a lock's firmware whenever a new version is released. This functionality can be used to push custom or old firmware versions to a lock. While it is possible to write support for this into the keymaker codebase that has not been done yet. 

Using [mitmproxy's -s](http://docs.mitmproxy.org/en/stable/scripting/inlinescripts.html) option and the following script one can make the official August application load any firmware they want their lock. **CAUTION: it is possible to brick an August lock by loading bad firmware via this script. Do not use this script if you are unwilling to accept the risk of bricking your lock**

```python
# insert code here
```
