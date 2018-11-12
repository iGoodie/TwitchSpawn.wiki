`custom_text.json` file can be found under `../config/TwitchSpawn/custom_text.json` path. It is a JSON format file used by TwitchSpawn to create display messages on specific event occurrences. It is compounded by several event fields: `donation`, `bit_donation`, `subscription`, `follow` and `host`. And their corresponding texts can be customized by using evaluative expressions, such as `${actor}`!

```json
{
  "donation": {
    "upper_text_format": "${actor} donated ${amount} USD to ${streamer}!",
    "lower_text_format": "${actor} rewarded you with ${item}!"
  },
  "bit_donation": {...},
  "subscription": {...},
  "follow": {...},
  "host": {...}
}
```
> *Note That:* You can edit/verify/create your JSON files using online JSON editors as well. Examplar JSON editor: https://jsoneditoronline.org/

## :fleur_de_lis:Expressions
| expression | description | examplar format | examplar evaluation |
|----|----|----|----|
| `${actor}` | Nickname of  | ${actor} donated you! | Neeta donated you! |
| `${streamer}` | a |
| `${streamer}` | a |