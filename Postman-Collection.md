## What is Postman
[Postman](https://www.getpostman.com/) is an graphical tool which makes it easy to interact with restful APIs. In order to document the August's restful APIs a postman collection has been created and checked into this repository <insert link here>.

## Getting Started

1. [Install the Postman application](https://www.getpostman.com/).
2. [Import](https://www.getpostman.com/docs/importing_swagger) collection included in this repository.
3. Setup the following [environmental variables](https://www.getpostman.com/docs/environments).


```
+---------------+----------------------------------------------------+--------------------------------------+
| Variable Name | Description                                        | Example value                        |
+===============+====================================================+======================================+
| installid     | A random value used by the APIs to determine       | 00000000-0000-0000-0000-000000000000 |
|               | if this device is authorized to access this        |                                      |
|               | user's account.                                    |                                      |
+---------------+----------------------------------------------------+--------------------------------------+
| KeaseApiKey   | An key which appears to be shared by all users     | 14445b6a2dba                         |
|               | which provides API access. Use the provided        |                                      |
|               | example value.                                     |                                      |
+---------------+----------------------------------------------------+--------------------------------------+
| ApiKey        | The current user's JWT token. (This token is       | aaaaaaaaaa.bbbbbbbbbbb.cccccccccccc  |
|               | provided via the authentication apis, but one      |                                      |
|               | should initialize this variable with a value to    |                                      |
|               | make it easier to set later.)                      |                                      |
+---------------+----------------------------------------------------+--------------------------------------+
```