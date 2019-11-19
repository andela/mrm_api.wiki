Authentication is a core part of our integration with the Google Calendar API. This page contains information that should help you understand how authentication is currently implemented on this project.

### Google Account ###
The current account used for all Google API access is converge.notification@andela.com. Logging into this account via the Web requires Okta credentials which have been pinned on the #Converge Slack channel.

### Interaction with the Google Calendar ###
The Backend API interacts with the Google Calendar API using both API Keys and OAUTH. 

API Keys are generally used to allow developers access to services provided by another party. In this case, we use our API Key to access the Google Calendar API. Our API Key is associated with the converge.notications@andela.com project and this can be verified on the API console. The API Key information is also pinned on the #mrm-backend channel.

OAUTH is a protocol used for authorization. To be able to make the changes we need to make on the Google Calendar API, we need to be authorized to do so. We use OAUTH every day and more specifically OAUTH 2.0. Every morning when you try to access the internet at the office and you are asked the login with your Google account, you are actually going through an OAUTH process. 
The Backend API also uses OAUTH to get authorized to make calls to the Google API. However because there is no human to punch in an email and password, there are libraries and tools that help to simulate this process and provide our server access to these services.

### About these libraries ###
The Python library we use in the backend to help with OAUTH is called `oauth2client`. It not only helps to manage the OAUTH connection but most importantly, it refreshes the OAUTH token. OAUTH tokens expire after some time and without some kind of auto-refresh mechanism, life can get pretty hard. 
The Converge API has a helper file `calendar.py` that has a function `set_api_credentials` where all the magic happens. Getting this piece of code to work the first time can be quite interesting(read "hacked") though so I'll try and take you through what I had to do to set up OAUTH the first time. (PS: This is not something you do every day, **only when you must**)

### Setting up an API Client ###
1. The first thing to do is got the Google API console while logged in using the converge.notification@andela.com account. Thereafter, select the `learning-map` project.
2. You'll need to generate some credentials. 1 API Key and 1 OAUTH Client ID which comes with a Client ID and a Client secret. Copy this 3 values and set them aside.

Now we'll need to apply these credentials to the Converge API environment variables.

3. In the env variables,assign `API_KEY`, `OOATH2_CLIENT_ID` and `OOATH2_CLIENT_SECRET` the appropriate values.

Next, we have to generate the `credentials.json` file. This file is an integral part of the OAUTH setup and does not happen automatically in the `set_api_credentials` function. To create that file, follow these steps:

4. Open a python interactive shell and run the following commands
```
import os
import argparse
from oauth2client import file, client, tools
from oauth2client.client import OAuth2WebServerFlow

store = file.Storage('credentials.json')
flow = OAuth2WebServerFlow(os.getenv('OOATH2_CLIENT_ID'),os.getenv('OOATH2_CLIENT_SECRET'),'https://www.googleapis.com/auth/calendar')
flow.redirect_uri = 'https://converge-staging-push.andela.com' # You can replace the redirect_uri as you see fit

parser = argparse.ArgumentParser(add_help=False)
parser.add_argument('--logging_level', default='ERROR')
parser.add_argument('--noauth_local_webserver', action='store_true',
                default=True, help='Do not run a local web server.')
args = parser.parse_args([])

credentials = tools.run_flow(flow, store, arg)
```

5. Upon execution of the last line, you will be asked to provide a verification code before the file can be created. You will also be provided with a URL to where you should be able to get the verification code. (PS: If you get a `redirect_uri_mismatch` error, that's probably because the URI you provided does not match in the URL. Also, remember that you must be the owner of this domain you provided)

6. It the last operation was successful, pat yourself on the back because you just created a credentials.json file that is associated with your Google account.

Now that your API Key and `credentials.json` file are aligned, you should be able to make calls to the Google Calendar API. The credentials file contains the OAUTH token and other parameters relating to your account. Remember the token refreshes itself so no need to worry about expiry ;)