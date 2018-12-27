## Application methods

### addApp
Registering a New Application

Currently supported only IPFS storage system and Android applications

Application price is set in virtual units [PMC](RateContract#PMC)

    addApp(
        uint32 hashType,      // default 1 - IPFS
        uint32 appType,       // default 0 - android application 
        uint price,           // price App in virtual units
        bool publish,         // the developer decides whether to publish or not
        string hash)          // hash of content in storage system