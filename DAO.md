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
Log a vote for a proposal

    vote(
        uint proposalID,              // proposal number
        bool supportsProposal,        // true - support, false - against
        string justificationText)     // optional - justification text

### executeProposal
Finish vote

    executeProposal(
        uint proposalID,              // proposal number
        bytes transactionByteCode)    // if the proposal contained a bytecode, you need to send it

### checkProposalCode
Check if a proposal code matches

    checkProposalCode(
        uint proposalID,              // proposal number
        address recipient,            // who to send the ether to
        uint amount,                  // amount of ether to send
        bytes transactionByteCode)    // bytecode of transaction

### changeVotingRules
Change voting rules

    function changeVotingRules(
        uint minimumQuorum,           // how many members must vote on a proposal for it to be executed 
        uint debatingPeriodDuration,  // the minimum amount of delay between when a proposal is made and when it can be executed
        uint requisiteMajority        // the proposal needs to have 50% plus this number
    )