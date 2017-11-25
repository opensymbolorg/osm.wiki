```

OpenSymbolRegistry
—————
{
  fee: { 2: 1, 3: 0.05, 4: 0.02, 5: 0.01, 6: 0.01}

  assetsIndex: { 0: "OSM.OpenSymbol", 1: "BTC.BitcoinCore", 2: "ETH.Ethereum"},
  assets: {
    “OSM.OpenSymbol”: {
       symbol: “OSM”,      name: “Open Symbol token”,
       decimal: 16,
       address: 0x88888,
       platform: "Ethereum"
     }
  }
  symbolsIndex: { 0: "OSM", 1: "BTC", 2: "ETH"},
  symbols: {
   “OSM”: {
      vote_started_at:    Time | block_no,
      vote_ended_at:     Time | block_no,
      registered: “OSM.OpenSymbol.eth”
      listed: [“OSM.OpenSymbol.eth”: 1, “OSM.OnlineSoccerManager.cxp”: 0]
    }
   }
}

vote("OSM.")
register()
assetsCount() 
lookupAddress()
lookup("OSM")

event Registered()
event DataUpdated()
}
```