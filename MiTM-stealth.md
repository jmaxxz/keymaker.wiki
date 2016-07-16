The August smart phone application sends all unlock and lock events back to their web-servers. The primary benefit of this to users is they can see when a guest unlocks or locks their door. However, August records this and other data for all users, including lock owners. This is not only creepy it is dangerous! By doing this August is ensuring their webservers not only have the keys to open your lock, but they also have detailed records which strongly indicate when you are home, and when you are not.

Owners can run the following script via [mitmproxy's -s](http://docs.mitmproxy.org/en/stable/scripting/inlinescripts.html) option to prevent August from recording when you open and close your lock. Guests can use this script to prevent lock owners from knowing when you lock or unlock their homes, disproving August's claim that owners will know when guests come and go.

```python
from mitmproxy.models import HTTPResponse
from netlib.http import Headers
def request(context, flow):
	if flow.request.path.lower().startswith(("/locks/usage/", "/locks/log/unknown/", "/locks/log/requesttime")):
		resp = HTTPResponse(
			b"HTTP/1.1", 200, b"OK",
			Headers(Content_Type="application/json"),
			b"{\"message\":\"success\"}"
		)
		flow.reply(resp)
```

