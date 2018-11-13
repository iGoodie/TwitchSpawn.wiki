In-game commands can be only used by streamer and moderators. You can edit streamer and moderator nicknames in [`config.json`](https://github.com/iGoodie/TwitchSpawn/wiki/Config.json-Details).

General structure of TwitchSpawn commands is like following:
`/twitchspawn <module_name> <opt:arg1> <opt:arg2> <opt:arg3>`

Syntax rule of written module will be printed on chat after a invalid command callback.

## :fleur_de_lis: Modules
| Module Name | Module Syntax | Description |
|-------------|----------------|-------------|
| Start | `/twitchspawn start` | Tries to connect to Streamlabs via `socket api token` from [`config.json`](https://github.com/iGoodie/TwitchSpawn/wiki/Config.json-Details). After successful connection, keeps listening for event responses on socket. |
| Stop | `/twitchspawn stop` | Stops TwitchSpawn from listening to responses on socket. |
| Reload Configs | `/twitchspawn reloadcfg` | Reloads config files from `../config/TwitchSpawn/` without requiring any restart. |
| Status | `/twitchspawn status` | Sends current status of TwitchSpawn to the chat. |
| Test | `/twitchspawn test <actor_nick> <amount> <opt:action_type>` | Simulates an event with given actor nick and amount. Type is `donation` by default. Type can also be `sub, b, s, d, subs, f, bits, host, h, donation, subscription, follow` |