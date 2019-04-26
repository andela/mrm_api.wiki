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