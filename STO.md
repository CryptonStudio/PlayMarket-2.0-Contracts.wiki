## STO methods

### addAppICOInfo

    addAppICOInfo (
        uint app,                   // application ID
        string name,                // token name
        string symbol,              // token symbol
        uint startsAt,              // STO starts at
        uint numberOfPeriods,       // STO number of periods
        uint durationOfPeriod,      // STO duration of period  
        uint targetInUSD,           // STO target in USD
        string hash,                // hash of content STO in storage system
        uint32 hashType)            // default 1 - IPFS  