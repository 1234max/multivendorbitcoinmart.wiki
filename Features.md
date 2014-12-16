
# Marketplace features
SCAM provides a basic set of marketplace features that allows vendors to sell their products and buyers to buy them:  

**Registration, Profile & Login**
* Users sign up with a username, password and profile PIN (2FA to protect sensitive actions inside the market place)
* Users log in by entering username, password and solving a captcha
* Users can edit their passwords/profile PIN, define a PGP public key and a BIP32 key in their profile

**Become vendor**
* Every user without current orders is allowed to become a vendor
* For now, no setup fee for vendors is in place, but could be easily added. 
* If the user has defined a PGP key (required for vendors), he can upgrade his profile by clicking 'become a vendor'
* Before he can create listings, he needs to set his BIP32 bitcoin key (see further below)

**Products & shipping options**
* Before creating products, a vendor needs to create at least one shipping option (with name & price)
* He creates products (with name, description, price, image, shipping options, ...) that are hidden (only accessible with URL) or displayed immediately in the public listing.

**Order lifecycle**
* Buyers see all public listings on the frontpage and can sort & filter the products (searchable by 'tags' that can be defined on products)
* Buyers can see the rating & feedbacks of vendors on the vendor pages
* Before a buyer can order products, he needs to define a BIP32 public key in his profile (see further below)
* If a buyer decides to order a product, an unconfirmed order (product, shipping option & amount) is created
* Buyer confirms this order by entering the shipping info (which is encrypted with the vendor's public key on the server side), a bitcoin refund address (only used for disputes) and his profile pin
* The vendor receives the confirmed order and decides if he's able to fulfill it. No up-front ("finalize early") payments are possible at the moment, we always use full escrow.
* The vendor either accepts it (entering a payout address) or declines it (with an additional message), both with entering the profile PIN.
* If accepted, a bitcoin multisig transaction for buyer, vendor and admin (2 of 3) is created for the order
* The buyer now pays the required funds on the multisig address. SCAM automatically picks up the payments (is notified by `bitcoind` for new bitcoin transactions) and sets the order to 'paid'
* The vendor now ships the goods and marks the order as 'shipped' by (offline) signing the multisig transaction with its private key. The shipping info is wiped at this moment.
* The buyer receives the goods and marks the order as 'received' by (offline) signing and broadcasting the transaction. SCAM automatically picks up the transaction and releases the funds to the vendor.
* As soon as the order is paid, one of the parties can raise a dispute that an admin has to resolve (see Admin interface below)

**Rating & Wiping**
* After an order is completed, the buyer has the possibility to rate the vendor (1-5) and leave an optional comment (buyer rating is not implemented)
* 14 days after completion of the order, the order can be deleted.

## Admin interface
* Admin users log in using a challenge-response authentication by signing a random message with a bitcoin private key, whose public key is stored in the store database (using `set-admin`)
* Admins see the open disputes (that either buyer or vendor has raised during the order lifecycle) and solve them by...
* ... discussing the dispute by leaving messages (same as buyer/vendor can)
* ... crafting a new transaction that pays a certain amount to buyer & vendor

# Bitcoin integration
SCAM integrates bitcoin payments using multisig transactions so that bitcoin funds never have to be stored on the market place (no live wallet needed). It further facilitates & secures shopping by integrating [BIP32 hierarchical keys](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki).

## Multisig transactions

## BIP32 hierarchical keys
