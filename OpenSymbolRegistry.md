```

OpenSymbolRegistry
—————
{
  fee: { 2: 1, 3: 0.05, 4: 0.02, 5: 0.01, 6: 0.01}
  assetsIndex: {0: "OSM.OpenSymbol", 1: "BTC.BitcoinCore", 2: "ETH.Ethereum"},
  assets: {
    "OSM.OpenSymbol": {
       symbol: “OSM”,      
       name: “Open Symbol token”,
       decimal: 8,
       address: 0x88888,
       platform: "Ethereum",
       votes: 12,
       owner: 0x1111
     },
    { symbol: "BTC" }, { symbol: "ETH" }
  }
  
  symbolsIndex: { 0: "OSM", 1: "BTC", 2: "ETH"},
  symbols: {
   “OSM”: {
      vote_started_at:   block_no,
      vote_ended_at:     block_no,
      registered: “OSM.OpenSymbol.eth”
      listed: [“OSM.OpenSymbol”, “OSM.OnlineSoccerManager”]
    }
   }
}
---
register()
lookup()  #  lookup("OSM") or lookup("OSM.Omni")
vote()
update()
symbolsCount()
assetsCount()
lookupAddress()
---
event Registered()
event Updated()
}
```