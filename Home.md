# Getting Started
### Goal and Scope of TwitchSpawn
TwitchSpawn is the minecraft mod that the Twitch streamers using [`Streamlabs`](https://streamlabs.com) can use. It communicates with [`Streamlabs`](https://dev.streamlabs.com/) and [`Twitch`](https://dev.twitch.tv/) via their official API services to detect specific events (Such as subscriptions, bits and donations). These kind of detections are so important by the mod, because it aims to spawn items on those events! Items to be spawned are also hand-defined by the streamer via [`config.json`](https://github.com/iGoodie/TwitchSpawn/wiki/Config.json-Details).

### How to start TwitchSpawn?
It is really easy and quick to get TwitchSpawn going!
1. Login to your [Streamlabs](https://streamlabs.com) account.
2. From the menu at left, navigate to `API Settings` page
3. On the new opened view, switch to `API Tokens` tab
4. Copy your access token and socket api token to [`config.json`](https://github.com/iGoodie/TwitchSpawn/wiki/Config.json-Details).
5. Also include your minecraft nickname as either `streamer_mc_nick` or an element of `moderator_mc_nicks`. Otherwise, you will not be able to use `/twitchspawn` commands.
6. Configure rewards as you desire.
7. Launch your game (or server).
8. As a streamer or moderator, run `/twitchspawn start` command.
9. Tadaaa! You are now ready to enjoy the spawns!