## Developer methods

### addDev
Registering a New Developer.

    addDev(
        bytes32 name,         // developer name
        bytes32 desc          // developer description
    )

### changeNameDev
Developer name change.

    changeNameDev(
        bytes32 name,         // new developer name
        bytes32 desc          // new developer description         
    )

### collectDev
Collect the accumulated amount of the developer. 
Transferring funds to the developer's address.

    collectDev()

### getNameDev
Returns Developer Name.

    getNameDev(
        address dev          // developer address 
    ) returns (bytes32)      // name

### getStoreBlockedDev
Returns developer lock status.

    getStoreBlockedDev(
        address dev          // developer address
    ) returns (bool)         // default - false  

### getRatingDev
Returns developer rating.
    
    getRatingDev(
        address dev          // developer address
    ) returns (int256)       // developer rating  

### getRevenueDev
Returns the current amount earned by the developer.

    getRevenueDev(
        address dev          // developer address
    ) returns (uint256)      // developer revenue  

### getInfoDev
Returns additional information about the developer.

    getInfoDev(
        address dev          // developer address
    ) returns (
        bytes32 name,        // developer name
        bytes32 desc,        // developer description 
        bool state,          // default - true 
        uint32 store         // default - 1
      )