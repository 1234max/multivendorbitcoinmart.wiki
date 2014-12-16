
# Marketplace features
SCAM provides a basic set of marketplace features that allows vendors to sell their products and buyers to buy them:  

**Registration, Profile & Login**
* Users sign up with a username, password and profile PIN (2FA to protect sensitive actions inside the market place)
* Users can edit their passwords/profile PIN and define PGP public keys in their profile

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
* The vendor either accepts it (entering a payout address) or declines it (with an additional message) with using its profile PIN.

**Rating**

## Admin interface

# Bitcoin (Multisig & BIP32)
