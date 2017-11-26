OpenSymbolsToken
###

```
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

### User redeem free token
 

User sends a 0ETH transaction to OpenSymbolToken contract, default callable `function()` that receive any balances.

- Check if user has redeemed `redeemed[msg.sender]`, increment both redeemed and balance.

- When `msg.value` is greater than zero, and actual rate will be calculated from total redeemed amount

- 0: free
- 1: 10000
- 10: 1000
- 100: 100
- else: 10


 
 - 