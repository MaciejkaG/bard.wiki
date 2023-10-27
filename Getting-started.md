## Basic setup
Bard is a bot with a wide variety of possibilities and features. This page will go step by step on how to basically configure the bot.

1. Either download and extract the code .zip file from GitHub or clone it any other way.
2. Add a redirect URI in Discord Developer Portal > Your bot > OAuth2 > General > Redirects. It should be in this format: YOUR_ADDRESS_AND_PORT_HERE/api/auth/redirect
3. Create a .env file in the project's directory and use the .env template below to configure your bot.
4. Open a terminal in the project's directory.
5. Install required dependencies using the following command: ``npm install``
6. Run ``node .`` to start the bot.

See **Genius lyrics configuration** below if you want lyrics tab in the dashboard to work.

### .env template
```
# General configuration
DISCORD_TOKEN=YOUR_TOKEN_HERE
BOT_CLIENT_ID=YOUR_BOT_ID_HERE
LANGUAGE=en_GB # Default: en_GB, pl_PL

# Dashboard server configuration
PORT=5555 # You can put anything you want here, if you have access to port 80, use it as it is the main port used by web browsers
CLIENT_SECRET=YOUR_CLIENT_SECRET # You can get it from Discord Developer Portal > Your bot > OAuth2 > General
REDIRECT=http://localhost:5555 # You should put your server address without '/' at the end here
```
## Genius lyrics configuration
In order to view Genius' lyrics for the song you're listening to directly in Bard's web dashboard, you need to configure an app (or a "client") in their Developer API. That's actually very simple and takes 3 minutes to configure.

### Create a Genius Developer API client
Go to [this URL](https://genius.com/api-clients/new), log in, enter anything in App name and App URL fields (literally neither of them will have any impact on how your app will function).<br>
![genius-create-app](https://github.com/codebois-dev/bard/assets/68497547/cdd94f8a-311d-43df-9c5f-d6f686bb74e5)<br>
Now you should see your app clients' management page. Under the client you just created, click on 'Generate access token'.<br>
![generate-access-token](https://github.com/codebois-dev/bard/assets/68497547/41c67a16-65fe-45e3-893b-7d103c095ebf)<br>
Now a text box should appear instead of the button, click on the text box and copy the token in it.

### Insert your token in .env file
Time for the easiest part - open your bot's .env file, and insert the following line into it:
```
GENIUS_ACCESS_TOKEN=PASTE_YOUR_COPIED_TOKEN_HERE
```
Of course remember to replace the placeholder text with the token you just copied.

## Conclusion
Now that you have configured the bot. I recommend you adding [[your own language|Languages and localisation guide]] or your own [[custom dashboard themes|Custom dashboard themes]], both don't require coding knowledge!