Bard is a bot with a wide variety of possibilities and features. This page will go step by step on how to basically configure the bot.

1. Either download and extract the code .zip file from GitHub or clone it any other way.
2. Add a redirect URI in Discord Developer Portal > Your bot > OAuth2 > General > Redirects. It should be in this format: YOUR_ADDRESS_AND_PORT_HERE/api/auth/redirect
3. Create a .env file in the project's directory and use the .env template below to configure your bot.
4. Open a terminal in the project's directory.
5. Install required dependencies using the following command: ``npm install``
6. Run ``node deploy_commands.js`` to configure bot's Discord commands.
7. Run ``node .`` to start the bot.

## .env template
```
# General configuration
DISCORD_TOKEN=YOUR_TOKEN_HERE
BOT_CLIENT_ID=YOUR_BOT_ID_HERE
GUILD_ID=YOUR_SERVER_ID_HERE
LANGUAGE=en_GB # Default: en_GB, pl_PL

DP_FORCE_YTDL_MOD="play-dl" # For compatibility purposes, don't modify

# Dashboard server configuration
PORT=5555 # You can put anything you want here, if you have access to port 80, use it as it is the main port used by web browsers
CLIENT_SECRET=YOUR_CLIENT_SECRET # You can get it from Discord Developer Portal > Your bot > OAuth2 > General
REDIRECT=http://localhost:5555 # You should put your server address without '/' at the end here
```

Now that you have configured the bot. I recommend you configuring [[your own language|Language and localisation guide]] or some [[custom dashboard themes|Custom dashboard themes wiki]]!