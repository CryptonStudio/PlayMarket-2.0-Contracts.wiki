## Developer methods

### addDev
Registering a New Developer

    addDev(
        bytes32 name,         // developer name
        bytes32 desc          // developer description
    )

### changeNameDev
Developer name change

    changeNameDev(
        bytes32 name,         // developer name
        bytes32 desc          // developer description         
    )
### collectDev
Collect the accumulated amount

    collectDev()

### getNameDev
Returns Developer Name

    getNameDev(
        address dev          // developer address 
    )

### getStoreBlockedDev
Returns developer lock status

    getStoreBlockedDev(
        address dev          // developer address
    )

### getRatingDev
Returns developer rating
    
    getRatingDev(
        address dev          // developer address
    )

### getRevenueDev
Returns the current amount earned by the developer

    getRevenueDev(
        address dev          // developer address
    )

### getInfoDev
Returns additional information about the developer

    getInfoDev(
        address dev          // developer address
    )