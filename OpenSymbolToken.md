OpenSymbolsToken
###


```
symbol: "OSM"
name: "OpenSymbol"
decimals: 0
totalSupply: 100000000

balances: { 
   0x000: 0
   0x001: 2
   0x002: 100
} 

redeemed: {
   0x000: 1
}

transfer()
transferFrom()
balanceOf(addr)

```

### User redeem token

User sends a 0ETH transaction to `OpenSymbolToken` contract, default callable `function()` that receive any balances.

- Check if user has redeemed in `redeemed[msg.sender]`, increment both redeemed and balance.

- When `msg.value` is greater than zero, and actual rate will be calculated from the following table.

- 0: free
- up to 1ETH : 10000
- up to 10ETH 10: 1000
- up to 100ETH: 100
- else: 10


 
 - 