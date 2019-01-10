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
make an insurance deposit ETH and PMT.

make sure, approve PMT to this contract first from address msg.sender.

    makeDeposit(
        address node,                     // node address
        uint value)                       // number of PMT tokens

### makeDepositETH
make an insurance deposit ETH

    makeDepositETH(
        address node                      // node address
    ) 

### makeDepositPMT
make an insurance deposit PMT.

make sure, approve PMT to this contract first from address msg.sender.

    makeDepositPMT(
        address node,                     // node address   
        uint value)                       // number of PMT tokens

### requestRefund
request a deposit refund.

    requestRefund(
        uint requestETH,                  // number of ETH
        uint requestPMT)                  // number of PMT tokens

### refund
refund deposit after request confirmation.

    refund() 

### getConfirmationNode
check node status.

    getConfirmationNode (
        address node                      // node address
    ) 

### getInfoNode
get information about Node.

    getInfoNode(
        address node                      // node address
    ) returns (
        uint32 hashType,                  // default 0 - IPFS
        bool collectState,                // true if the node requested a refund deposit
        uint collectTime,                 // after this time Node may get back insurance deposit (both)  
        string hash,                      // connect string
        string ip,                        // IP address node
        string coordinates                // node coordinates
    )

### getRevenueNode

    getRevenueNode (
        address node                      // node address
    ) returns (
        uint revenue                      // revenue node
    ) 

### getDepositNode

    getDepositNode (
        address node                      // node address
    ) returns (
        uint ETH,                         // current Node insurance deposit in ETH
        uint PMT,                         // current Node insurance deposit in PMT
        uint minETH,                      // current minimal insurance deposit in ETH for this Node
        uint minPMT,                      // current minimal insurance deposit in PMT for this Node
        uint refundTime,                  // after this time Node may get back insurance deposit (both)
        bool refundState                  // true if the node requested a refund deposit (can be a false, if the managing contract decides)
    ) 