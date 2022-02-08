After a successful installation of the library, you will need to perform authentication to get access to the Mantium App. 

## Create a User
If you do not already have an account, [register on the Mantium platform](https://app.mantiumai.com/). Enter your email address and create a password. After you've verified the email, you'll be able to sign in to the Mantium application. You'll also need your username and password to obtain a token for API use. This token will expire after **10 hours** and must be refreshed to continue to use the API.

## Authentication Credentials
Set authentication credentials in your environment. Setting MANTIUM_USER and MANTIUM_PASSWORD will allow the client to obtain the authentication token, which will re-authenticate when the token expires.

It's also possible to directly set the token through the MANTIUM_TOKEN environment variable. Documentation for authenticating can be found [here](https://developer.mantiumai.com/reference#access_token_login_v1_auth_login_access_token_post)

+ Linux/MacOS
```bash
export MANTIUM_USER='<username>'
export MANTIUM_PASSWORD='<password>'
```
+ Windows
```Batchfile
set MANTIUM_USER="<username>"
set MANTIUM_PASSWORD="<password>"
```
+ Windows Powershell
```Powershell
$env:MANTIUM_USER="<username>"
$env:MANTIUM_PASSWORD="<password>"
```

### Using Environment Variables

You can use environment variables to perform authentication. This is the recommended method to authenticate Mantium's client in your app. 

#### Step 1

+ Create a `.env` file
In your working directory, create a `.env` file. In this file save your login credentials as shown below.

```bash
MANTIUM_USER='<username>'
MANTIUM_PASSWORD='<password>'
```

#### Step 2
Use the following lines of code in your script file `.py` to perform authentication.

```py
from mantiumapi import prompt
from mantiumapi import client

from dotenv import load_dotenv

# load Mantium credentials
load_dotenv()
mantium_user = os.getenv("MANTIUM_USER")
mantium_password = os.getenv("MANTIUM_PASSWORD")

# Mantium Token
mantium_token = client.BearerAuth().get_token()

```
The same process works for `Jupyter Notebook`, provided that you can set your environment variables in an `.env` file in your working directory e.g Jupyter Notebook in VSCode. Note that if you are using VScode Jupyter Notebook, you are to select the Virtual Environment as your kernel. You can change Kernel with the `Change Kernel` button on the top right corner. 


