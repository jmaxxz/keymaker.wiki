## What is Postman
[Postman](https://www.getpostman.com/) is an graphical tool which makes it easy to interact with restful APIs. In order to document the August's restful APIs a postman collection has been created and checked into this repository <insert link here>.

## Getting Started

1. [Install the Postman application](https://www.getpostman.com/).
2. [Import](https://www.getpostman.com/docs/importing_swagger) collection included in this repository.
3. Setup the following [environmental variables](https://www.getpostman.com/docs/environments).


<table>
<tr>
<th>Variable Name</th>
<th>Description</th>
<th>Example value</th>
</tr>

<tr>
<td>installid</td>
<td>A random value used by the APIs to determine if this device is authorized to access this user's account.</td>
<td>00000000-0000-0000-0000-000000000000</td>
</tr>

<tr>
<td>KeaseApiKey</td>
<td>An key which appears to be shared by all users which provides API access. Use the provided example value.</td>
<td>14445b6a2dba</td>
</tr>

<tr>
<td>ApiKey</td>
<td>The current user's JWT token. (This token is provided via the authentication apis, but one should initialize this variable with a value to make it easier to set late</td>
<td>aaaaaaaaaa.bbbbbbbbbbb.cccccccccccc</td>
</tr>
</table>