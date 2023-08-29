## Basic setup
Bard is a bot with a wide variety of possibilities and features. This page will go step by step on how to basically configure the bot.

1. Either download and extract the code .zip file from GitHub or clone it any other way.
2. Add a redirect URI in Discord Developer Portal > Your bot > OAuth2 > General > Redirects. It should be in this format: YOUR_ADDRESS_AND_PORT_HERE/api/auth/redirect
3. Create a .env file in the project's directory and use the .env template below to configure your bot.
4. Open a terminal in the project's directory.
5. Install required dependencies using the following command: ``npm install``
6. Run ``node deploy_commands.js`` to configure bot's Discord commands.
7. Run ``node .`` to start the bot.

### .env template
```
# General configuration
DISCORD_TOKEN=YOUR_TOKEN_HERE
BOT_CLIENT_ID=YOUR_BOT_ID_HERE
GUILD_ID=YOUR_SERVER_ID_HERE
LANGUAGE=en_GB # Default: en_GB, pl_PL

DP_FORCE_YTDL_MOD="ytdl-core" # For compatibility purposes, don't modify

# Dashboard server configuration
PORT=5555 # You can put anything you want here, if you have access to port 80, use it as it is the main port used by web browsers
CLIENT_SECRET=YOUR_CLIENT_SECRET # You can get it from Discord Developer Portal > Your bot > OAuth2 > General
REDIRECT=http://localhost:5555 # You should put your server address without '/' at the end here
```
## Use Genius' official API instead of scraping
Sometimes, if you're using a VPS or some other type of cloud hosting to run Bard, Genius will ask for captcha to ensure that Bard is human... The problem is it isn't and bard will throw an error, which is why we need to fix it. By default Bard will scrape the lyrics directly, sometimes however Genius detects it and as any other service it hates scrapers so it tries to verify your humanity. In order to still fetch lyrics properly, we need to use their official API for developers. It might sound complicated but it's actually just 3 minutes to configure.

If you're not experiencing an error, you may still want to use their API as it is overall more reliable and we really recommend that as it is more kind to Genius, because we're not scraping. If you just want to quickly enjoy music with your friends, you can skip this part. Either way you can follow the guide below to quickly configure your Genius API client.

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