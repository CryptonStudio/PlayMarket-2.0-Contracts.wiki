## Application methods

### addApp
Registering a New Application

Currently supported only IPFS storage system and Android applications

    addApp(
        uint32 hashType,      // default 0 - IPFS
        uint32 appType,       // default 0 - android application 
        uint price,           // price App in virtual units ([PMC](RateContract#PMC))
        bool publish,         // the developer decides whether to publish or not
        string hash)          // hash of content in storage system