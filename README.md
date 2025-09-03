# Twitch-Chat-Translator
Outputs twitch chat messages to your console while also translating them if needed.


Pre-Setup
1. Go to https://dev.twitch.tv and log in
2. Click on console and register your application
3. Fill out the application. Under OAuth Redirect URLs, put http://localhost:17563
4. Keep your Client ID and Client Secret somewhere secure

Program setup:
1. Type 'pip install twitchAPI' and 'pip install googletrans' into console
2. In the 'APP_ID' field, input your Client ID
3. In the 'APP_SECRET' field, input your Client Secret
4. In the 'TARGET_CHANNEL' field, input the name of the channel(s) you would like to join. (EX: ['Jhay','Mariomaxx'])
5. The chat messages will appear on your console. If they are in a different language, it will be translated according to 'Language' field. You can change it to whichever
language you need.