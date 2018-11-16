
## Challenges / things that need to be covered

* currency conversion: we have the fiat in possession and should only convert when redeeming the tokens representing that fiat. when do we convert? what exchange rate are we using?
* how do track work done and how do we convert/reward to token?
* how do we escrow funds for retainer contracts?
* how do we authorize/revoke franchises? who is the superuser authorized to do that? does it happen on the chain or off?
* what happens when we close a escrow/project?
* what is stored on the blockchain vs what is stored at each participating nodes (franchises)
* how do we match real world employment contract and supplier/client contracts, and partners contracts, NDA on the blockchain?
* how do we manage roles? how to we allow for different profiles (freelancers, clients, investors, managers)?
* how do franchise store and share underlying heavyweight information attached to each entity? (work description, freelancers profile pictures, profile information, contact information, etc)? how do they ensure that only people having granted access to information share that information

## Description of the process

### conversion from fiat to tokens

ANYONE can issue token, but people only probably want to work for tokens that are redeemable at a franchise with which they have contractual relationship. 

When issuing token, a franchise (from an organisational network - multiple organisations can be participating concurrently) are promising redeeming against the store value in that denomination. Token have variable face value and also associated to one specific fiat currency. The token circulates and splits and combines in that currency, with the frontends showing equivalent values in the local currencies. 

Desired hourly rate are converted at estimated (current hourly rate) but actually computed in the main funding currency. 

Tokens can be put in an escrow (smart contract).

### Creation and approval of WorkUnit

WorkUnit can be created at anytime by anyone against any escrow (aka project). However, it must be approved by one of the escrow account owner to be redeemed into the tokens stored in that currency (conversion is computed at the moment of approval) AND only if the escrow is sufficiently funded to be for that approved work.

Disapproved work can be sent to arbitrage by the franchise (or network of franchises) that contracted with the client.

### conversion back to fiat

Redeeming is when the token finds its way back to the issuer and the issuer transfers out (in the real-world) the exact amount represented by that token (minus transaction fees) converted to the local currency available to the franchise and converted at the exchange rate (if necessary) at the moment it is redeemed.

A franchise can receive and redeem tokens of fiat currencies issued by another franchise in the network. Network is defined by legal entities that have entered real-world contracts with each others. In case of an imbalance of funds (one franchise is redeeming a larger net balance than other issuers) the other franchises are obligated by contractual obligations to transfer funds in a supplier/client relationship.

## Approach

Use the technologies developed for global blockchains to model the process described above to create a clear, well-defined API to enable consensus between independent but collaborating franchises of an organization. 

Establish a set of simplest (but not simpler) set of contracts that are able to enable individual nodes to share the necessary information and bridge with their own.

## Objects and messages

Token

* new()
  * issuer = source address
  * owner = destination address
* split()
* transfer(newOwnerId)
* currentOwner: address
* denomination: 3 character string (currency)
* amount: float
* issuer: address
* redeemed: false|true

Escrow / Retainer (represented as a smart contract address, lookup in franchise for information)

* deposit(token)
* approveForWork(address)
* close() (unspent tokens return to the address having deposited that token)
* owners : addresses
* members : addresses

Contribution / Workunit : address (can be used to lookup project information at the franchise)

* new() 
* approve(true/false)
  * has this been approved yet?
    * if unknown
     * is the source address an owners in the escrow for which this work unit is associated?
     * is the producer a member of the project?
     * is there sufficient funds in the escrow to redeem this?
     * if all above yes, approved = true 
* amount (amount, currency)
* state: unknown|approved|rejected|redeemed
* hash of the WorkUnit description (timesheet text snapshot hash)
