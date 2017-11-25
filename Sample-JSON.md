sample symbols.json
```    
[
  {
    "symbol": "OSM",
    "status": "registered",
    "vote_started_at": null,
    "vote_end_at": null,
    "registered": "OSM.OpenSymbol",
    "listed": ["OSM.OpenSymbol", "OSM.OnlineSoccerManager", "OSM.OpenStreetMap"]
  },
  {
    "symbol": "USD",
    "status": "registered",
    "vote_started_at": null,
    "vote_end_at": null,
    "registered": "USD.DEXCAP",
    "listed": ["USD.DEXCAP", "USD.Tether", "USD.RBA"]
  },
  {
    "symbol": "PAY",
    "status": "registered",
    "vote_started_at": null,
    "vote_end_at": null,
    "registered": "PAY.TenX",
    "listed": ["PAY.TenX", "PAY.Paypal"]
  },
  {
    "symbol": "BITUSD",
    "status": "registered",
    "vote_started_at": null,
    "vote_end_at": null,
    "registered": "BITUSD.Bitshares",
    "listed": ["BITUSD.Bitshares"]
  },
  {
    "symbol": "GAME",
    "status": "voting",
    "vote_started_at": 1511599381,
    "vote_end_at": 1512000000,
    "registered": null,
    "listed": ["GAME.GameCredits", "GAME.Steam", "GAME.Playkey"]
  },
  {
    "symbol": "XXX",
    "status": "voting",
    "vote_started_at": 1511599381,
    "vote_end_at": 1512000000,
    "registered": null,
    "listed": ["XXX.KingBros", "XXX.Entertainment"]
  },
  {
    "symbol": "GOLD",
    "status": "voting",
    "vote_started_at": 1511599381,
    "vote_end_at": 1512000000,
    "registered": null,
    "listed": ["GOLD.IndiaEx", "GOLD.CapitalReserve"]
  }
]
```

sample game.json
```
{
  "symbol": "GAME",
  "vote_started_at": 1511599381,
  "vote_ended_at": 1512000000,
  "status": "voting",
  "listed": [
    {
      "id": "GAME.GameCredit",
      "name": "GameCredit",
      "symbol": "GAME",
      "address": "0x111",
      "owner": "0x000",
      "platform": "Ethereum",
      "project": "gamecredits",
      "votes": 10000
    },
    {
      "id": "GAME.Steam",
      "name": "Steam Game Credits",
      "owner": "0x000",
      "address": "0x888",
      "symbol": "GAME",
      "project": "Steam",
      "platform": "Omni",
      "votes": 10
    },
    {
      "id": "GAME.Playkey",
      "name": "PlayKey Game Credits",
      "owner": "0x999",
      "address": "0x999",
      "symbol": "GAME",
      "project": "Playkey",
      "platform": "Ethereum",
      "votes": 55
    }
  ]
}
```