## DAO events

### ProposalAdded
    event ProposalAdded(
        uint proposalID, 
        address recipient, 
        uint amount, 
        string description, 
        string fullDescHash);

### Voted
    event Voted(
        uint proposalID, 
        bool position, 
        address voter, 
        string justification);

### ProposalTallied
    event ProposalTallied(
        uint proposalID, 
        uint votesSupport, 
        uint votesAgainst, 
        uint quorum, bool active);    

### ChangeOfRules
    event ChangeOfRules(
        uint newMinimumQuorum, 
        uint newdebatingPeriodDuration, 
        uint newRequisiteMajority);

### Payment
    event Payment(address indexed sender, uint amount);


## DAO methods

### addProposal
Adding a New Proposal

    addProposal(
        address recipient,            // ether receiver
        uint    amount,               // amount of ether to send, in wei
        string  desc,                 // description of job
        string  fullDescHash,         // hash of full description of job
        bytes   transactionByteCode)  // bytecode of transaction

### vote

### executeProposal

### checkProposalCode

### changeVotingRules
