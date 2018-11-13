`config.json` file can be found under `../config/TwitchSpawn/config.json` path. It is a JSON format file used by TwitchSpawn to read your credentials and reward choices. It is compounded by several [token strings](#fleur_de_lis-tokens), [nickname strings](#fleur_de_lis-streamer-and-moderator-nicknames) and [reward arrays](#fleur_de_lis-rewards-object);
```json
{
  "access_token": "<YOUR ACCESS_TOKEN HERE>",
  "socket_api_token": "<YOUR SOCKET_API_TOKEN HERE>",
  "streamer_mc_nick": "<YOUR MINECRAFT NICK HERE>",
  "streamer_twitch_nick": "<YOUR TWITCH NICK HERE>",
  "moderator_mc_nicks": [ "TestNick1", "ModNick2" ],
  "rewards": {
    "follow_rewards": [...],
    "host_rewards": [...],
    "bit_rewards": [...],
    "donation_rewards": [...],
    "sub_rewards": [...]
  }
}
```
> *Note That:* You can edit/verify/create your JSON files using online JSON editors as well. Exemplar JSON editor: https://jsoneditoronline.org/

## :fleur_de_lis: Tokens
There are 2 tokens that are used by TwitchSpawn: `access token` and `socket api token`. These credentials are unique to Streamlabs users. You can gather your tokens by logging into your Streamlabs account and doing the following;

```json
...
  "access_token": "<YOUR ACCESS_TOKEN HERE>",
  "socket_api_token": "<YOUR SOCKET_API_TOKEN HERE>"
```

![Streamlabs API Tokens Tab](https://cdn.discordapp.com/attachments/460909423045509140/506632938067197953/help1.png)

## :fleur_de_lis: Streamer and Moderator Nicknames
Since the streamer has 2 nicks available - their Minecraft nickname and Twitch nickname - TwitchSpawn needs to know them. `streamer_mc_nick` should be filled with their Minecraft nickname. `streamer_twitch_nick` should be filled with their Twitch nickname. Examplar streamer nicknames:
```json
...
  "streamer_mc_nick": "iGoodie",
  "streamer_twitch_nick": "iGoodiex",
```

> *Note That:* Only streamers and moderators can use `/twitchspawn` [command](https://github.com/iGoodie/TwitchSpawn/wiki/In-game-Commands)s. The streamer user which can use the [command](https://github.com/iGoodie/TwitchSpawn/wiki/In-game-Commands) is determined with `streamer_mc_nick` field by TwitchSpawn.

Lets say that streamer also wants their precious moderators to be able to use `/twitchspawn` [command](https://github.com/iGoodie/TwitchSpawn/wiki/In-game-Commands)s as well. Then they have to fill desired moderator minecraft nicks in the `moderator_mc_nicks` string array. Examplar moderator nicknames:
```json
...
  "moderator_mc_nicks": [ "Redowar", "pomapi", "Neeta" ]
```

## :fleur_de_lis: Rewards Object
Rewards object contains a few arrays as its fields. Every field of `rewards` object contains a list of rewards mapped to different event. For example, `bit_rewards` field contains a list of rewards to be used when a bit donation is received. Rewards object currently composed by these fields;
```json
...
  "rewards": {
    "follow_rewards": [...],
    "host_rewards": [...],
    "bit_rewards": [...],
    "donation_rewards": [...],
    "sub_rewards": [...]
  }
```

While evaluating the reward for an event, received amount (can be bits, subs months or donation amount) will be compared with the minimum values starting from the last element inside the rewards array. Then TwitchSpawn will spawn a random item selected from `items` array inside the rewards array.
> *Note That:* Putting reward entries in an ascending order is the most efficient way, since TwitchSpawn starts comparing with minimum value starting from the very last element.

### Bit Rewards
"Bit rewards" is an object array, which contains reward entries. It should be placed under `rewards` object! An exemplar bit reward entry could be like following;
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
> *Note That:* You can insert as many entries as you desire under `bit_rewards` array separated by a comma (<kbd>,</kbd>).

* `minimum_bit` represents the minimum required bit amount in order for this entry to be selected by the selector.
* `items` array contains the item names to be randomly selected from it and spawned. Above example has the meaning of having %50 chance of spawning `minecraft:stick` item on minimum 0 bits donations

### Donation Rewards
"Donation rewards" is an object array, which contains reward entries. It should be placed under `rewards` object! An exemplar donation reward entry could be like following;
```json
... (inside donation_rewards array of course)
      {
        "minimum_amount": 15,
        "items": [
          "minecraft:stick",
          "minecraft:apple"
        ]
      }
```
> *Note That:* You can insert as many entries as you desire under `donation_rewards` array separated by a comma (<kbd>,</kbd>).

* `minimum_amount` represents the minimum required amount (Currency determined by Streamlabs) in order for this entry to be selected by the selector.
* `items` array contains the item names to be randomly selected from it and spawned. Above example has the meaning of having %50 chance of spawning `minecraft:apple` item on minimum 15 Units (Again, unit is determined by Streamlabs) donations.

### Subscription Rewards
"Subscription rewards" is an object array, which contains reward entries. It should be placed under `rewards` object! An exemplar subscription reward entry could be like following;
```json
... (inside sub_rewards array of course)
      {
        "minimum_months": 10,
        "items": [
          "minecraft:diamond_block"
        ]
      }
```
> *Note That:* You can insert as many entries as you desire under `sub_rewards` array separated by a comma (<kbd>,</kbd>).

* `minimum_months` represents the minimum required amount of months in order for this entry to be selected by the selector.
* `items` array contains the item names to be randomly selected from it and spawned. Above example has the meaning of having %100 chance of spawning `minecraft:diamond_block` item on minimum 10 months subscription.

### Host Rewards
"Host rewards" is an object array, which contains reward entries. It should be placed under `rewards` object! An exemplar host reward entry could be like following;
```json
... (inside host_rewards array of course)
      {
        "minimum_viewer": 10,
        "items": [
          "minecraft:diamond_block"
        ]
      }
```
> *Note That:* You can insert as many entries as you desire under `host_rewards` array separated by a comma (<kbd>,</kbd>).

* `minimum_viewer` represents the minimum required amount of viewers in order for this entry to be selected by the selector.
* `items` array contains the item names to be randomly selected from it and spawned. Above example has the meaning of having %100 chance of spawning `minecraft:diamond_block` item on minimum 10 viewer hosts.

### Follow Rewards
"Follow rewards" is a string array, which contains reward item names. Since it doesn't contain any amount information, its format is a bit different than the other reward arrays. It should be placed under `rewards` object. Exemplar `follow_rewards` could be like following;
```json
...
  "follow_rewards": [ "minecraft:apple", "minecraft:diamond" ]
```