## Node methods

### addNode
Registering a New Node.

    addNode(
        uint32 hashType,                  // default 0 - IPFS
        string hash,                      // connect string
        string ip,                        // IP address node 
        string coordinates)               // node coordinates

### changeInfoNode
chnage information about Node.

    changeInfoNode(
        uint32 hashType,                  // default 0 - IPFS
        string hash,                      // connect string
        string ip,                        // IP address node 
        string coordinates)               // node coordinates

### requestCollectNode
request a collect the accumulated amount.
    
    requestCollectNode()

### collectNode
collect the accumulated amount.

    collectNode()

### makeDeposit
make an insurance deposit ETH and PMT

make sure, approve PMT to this contract first from address msg.sender

    makeDeposit(
        address node,                     // node address
        uint value)                       // number of PMT tokens

### makeDepositETH

### makeDepositPMT

### requestRefund

### refund

### getConfirmationNode

### getInfoNode

### getRevenueNode

### getDepositNode
