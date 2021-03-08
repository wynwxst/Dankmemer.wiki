```json
{
  "dev": true,
  "premium": false,
  "token": "your bot token here",
  "shardCount": 1,
  "help": {
    "title": string,
    "message": string,
    "footer": string
  },
  "defaultPrefix": string,
  "devs": [string],
  "imgenKey": "",
  "gif": "",
  "porn": "",
  "weeb": "",
  "mashape": "",
  "webhooks": {
    "shard": {
      "id": id for webhook,
      "token": token for webhook
    },
    "cluster": {
      "id": id for webhook,
      "token": token for webhook
    }
  },
  "featureRequestChannel": optional string,
  "spamReportChannel": optional string,
  "errorChannel": optional string
}
```

# webhook tokens

You can obtain the webhook id by looking at its link, the number after https://discord.com/api/webhooks/ is the id, and the part after that is the token.

to create a webhook simply go to channel settings and create new webhook