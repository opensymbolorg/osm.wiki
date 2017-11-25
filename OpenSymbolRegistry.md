```

OpenSymbolRegistry
—————
{
  fee: { 2: 1, 3: 0.05, 4: 0.02, 5: 0.01, 6: 0.01}

  assets: {
    “OSM.OpenSymbol.eth”: {
     symbol: “OSM”,      name: “Open Symbol token”,
     decimal: 16,
     address: 0x88888
     }
  }
  symbols: {
   “OSM”: {
      vote_started_at:    Time | block_no,
      vote_ended_at:     Time | block_no,
      registered: “OSM.OpenSymbol.eth”
      listed: [“OSM.OpenSymbol.eth”: 1, “OSM.OnlineSoccerManager.cxp”: 0]
    }
   }
}

vote(“OSM.OpenSymbol.eth”)
register()
unregister()         # when do we unregister?
transfer()
assetsCount() 
lookupAddress()
lookupSymbol()

event Registered()
event Unregistered()
event DataUpdated()
}
```