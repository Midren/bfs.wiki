JSON-RPC is a remote procedure call protocol encoded in JSON. Basically, we have to specify the next values:
```
{
    "jsonrpc": "2.0",
    "method":  "function, that will be called remotely",
    "params":  [{params, that will be used for function},
    "id":      1
}
```

All communication with Ethereum blockchain is accomplished using the next two methods:
* [eth_call](https://github.com/ethereum/wiki/wiki/JSON-RPC#eth_call)
* [eth_sendTransaction](https://github.com/ethereum/wiki/wiki/JSON-RPC#eth_sendtransaction)

Importantly, that all params for Ethereum function should be encoded using [Solidity ABI](https://solidity.readthedocs.io/en/develop/abi-spec.html#examples).