For setting up local blockchain can be [Aleth](https://github.com/ethereum/aleth).

**Build**
```sh
git clone https://github.com/ethereum/aleth
mkdir aleth/build; cd buld  # Create a build directory.
cmake ..               # Configure the project.
cmake --build .        # Build all default targets.
```

**Setting up**

[Here](https://github.com/ethereum/aleth/blob/master/doc/private_net_remix.rst) you can find a guide, how to set up blockchain and deploy the contract. All the communication with the # filesystem is accomplished with smart-contract [MemoryManager](https://github.com/RomanMilishchuk/bfs/blob/master/solidity/MemoryManager.sol#L8).