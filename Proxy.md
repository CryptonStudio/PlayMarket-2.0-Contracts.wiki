## Proxy global variables

	struct Version {
        address PlayMarket;			// DAO PlayMarket 2.0 platform contract address
        address ICO;			// DAO PlayMarket 2.0 platform ICO contract address
        bytes32 version;			// version PM 2.0
        uint256 endTime;			// support end time (0 - indefinite)
    }
	
    Version[] public versions;		// array of struct Version

	
## Proxy events
### addVersionLog 

    event addVersionLog(address PlayMarket, address ICO, bytes32 version, uint256 endTime, uint256 i);

### changeVersionLog
    event changeVersionLog(address PlayMarket, address ICO, bytes32 version, uint256 endTime, uint256 i);


## Proxy methods

### getLastVersion
returns data about the latest version of smart-contractions DAO PlayMarket 2.0 platform

	getLastVersion(
	) returns (
		address PlayMarket,		// DAO PlayMarket 2.0 platform contract address
		address ICO, 			// DAO PlayMarket 2.0 platform ICO contract address
		bytes32 version, 		// version PM 2.0
		uint256 endTime, 		// support end time (0 - indefinite)
		uint256 number			// sequence number in array
	)
        

### getVersion
returns data about the specified version  of smart-contractions DAO PlayMarket 2.0 platform

	getVersion(
		bytes32 _version		//set version of smart-contact
	) returns (
		address PlayMarket,		// DAO PlayMarket 2.0 platform contract address
		address ICO, 			// DAO PlayMarket 2.0 platform ICO contract address
		bytes32 version, 		// version PM 2.0
		uint256 endTime, 		// support end time (0 - indefinite)
		uint256 number			// sequence number in array
	)
			