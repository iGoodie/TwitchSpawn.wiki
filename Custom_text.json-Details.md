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
| expression | description | exemplar format | exemplar evaluation |
|----|---|----|----|
| `${actor}` | Nickname of the actor of the event | ${actor} donated you! | Neeta donated you! |
| `${streamer}` | Nickname of the streamer | ${actor} followed ${streamer}! | Neeta followed iGoodie! |
| `${amount}` | Amount contained within the event. For e.g, it means donated amount for donation event. Remember that, some events like "following" don't have an amount parameter, so they won't be evaluated. | ${actor} donated ${amount} USD! | Neeta donated 55.5 USD! |
| `${amount_i}` | Same as `${amount}`, but truncated version of it. For e.g `1.5` value will be truncated into `1`. | ${actor} is a sub for ${amount_i} month(s)! | Neeta is a sub for 5 month(s)! |
| `${item}` | Localized name of rewarded item for received event. | ${actor} rewarded you with ${item} | Neeta rewarded you with Diamond Block! |