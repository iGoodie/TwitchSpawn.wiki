# :gear: Config.json
Config.json file can be found under `../config/TwitchSpawn/config.json` path. It is a JSON format file used by TwitchSpawn to read your credentials and reward choices. It is compounded by several [token](https://github.com/iGoodie/TwitchSpawn/wiki/_new#fleur_de_lis-tokens) strings, [nickname strings](https://github.com/iGoodie/TwitchSpawn/wiki/_new#fleur_de_lis-streamer-and-moderator-nicknames) and [reward arrays](https://github.com/iGoodie/TwitchSpawn/wiki/_new#fleur_de_lis-rewards-object);
```json
{
  "access_token": "<YOUR ACCESS_TOKEN HERE>",
  "socket_api_token": "<YOUR SOCKET_API_TOKEN HERE>",
  "streamer_mc_nick": "<YOUR MINECRAFT NICK HERE",
  "streamer_twitch_nick": "<YOUR TWITCH NICK HERE>",
  "moderator_mc_nicks": [ "TestNick1", "ModNick2" ],
  "rewards": {
    "bit_rewards": [],
    "donation_rewards": [],
    "sub_rewards": []
  }
}
```

## :fleur_de_lis: Tokens
There are 2 tokens that are used by TwitchSpawn: access token and stream api token. These credentials are unique to Streamlabs users. You can gather your tokens by logging into your Streamlabs account and doing the following;

![Streamlabs API Tokens Tab](https://cdn.discordapp.com/attachments/460909423045509140/506632938067197953/help1.png)

## :fleur_de_lis: Streamer and Moderator Nicknames
Since the streamer has 2 nicks available, their Minecraft nickname and Twitch nickname, TwitchSpawn needs to know them. `streamer_mc_nick` should be filled with their Minecraft nickname. `streamer_twitch_nick` should be filled with their Twitch nickname. Examplar streamer nicknames:
```json
...
  "streamer_mc_nick": "iGoodie",
  "streamer_twitch_nick": "iGoodiex",
```

> *Note That:* Only streamers and moderators can use `/twitchspawn` commands. The streamer user which can use the command is determined with `streamer_mc_nick` property by TwitchSpawn.

Lets say that streamer also wants their precious moderators to be able to use `/twitchspawn` commands as well. Then they have to fill desired moderator minecraft nicks in the `moderator_mc_nicks` string array. Examplar moderator nicknames:
```json
...
  "moderator_mc_nicks": [ "Redowar", "pomapi", "Neeta" ]
```

## :fleur_de_lis: Rewards Object
Rewards object contains a few arrays as its fields. Every field of `rewards` object contains a list of rewards mapped to different event. For example, `bit_rewards` field contains a list of rewards to be used when a bit donation is received. Rewards object currently composed by these fields;
```json
...
  "rewards": {
    "bit_rewards": [...],
    "donation_rewards": [...],
    "sub_rewards": [...],
```

### Bit Rewards
"Bit rewards" is an object array, which contains reward entries. It should be placed under `rewards` object! When evaluating the 
```json
... (inside bit_rewards array of course)
      {
        "minimum_bit": 0,
        "items": [
          "minecraft:stick",
          "minecraft:apple"
        ]
      }
```

### Donation Rewards

### Subscription Rewards