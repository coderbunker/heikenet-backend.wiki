
## Challenges / things that need to be covered

* currency conversion: we have the fiat in possession and should only convert when redeeming the tokens representing that fiat
* how do track work done and how do we convert/reward to token?
* how do we escrow funds?
* how do we authorize/revoke franchises?
* what happens when we close a project?

## Description of the process

ANYONE can issue token, but people only probably want to work for tokens that are redeemable at a franchise with which they have contractual relationship. 

When issuing token, they are promising redeeming against the store value in that denomination. The token circulates and splits and combines in that currency, with the frontends showing equivalent values in the local currencies. Hourly rate are estimates and set in the main funding currency. 

Redeeming is when the token finds its way back to the issuer and the issuer transfers out (in the real-world) the exact amount represented by that token (minus transaction fees).

Tokens can be put in an escrow (smart contract).

WorkUnit can be created by anyone but must be approved by one of the escrow owner to be redeemed into tokens.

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

Escrow / Retainer (represented as a smart contract address)

* deposit(token)
* approveForWork(address)
* close() (unspent tokens return to the address having deposited that token)
* projectId (lookup in franchise for information)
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
* WorkId : address
* amount (amount, currency)
* state: unknown|approved|rejected|redeemed
