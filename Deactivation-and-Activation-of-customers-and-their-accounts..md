NOTE: Account deactivation is not the same as Account disabling. This page discusses the Account deactivation/Activation process.


To deactivate a customer, all their existing accounts must first be deactivated.
Only zero-balanced virtual accounts can be deactivated. Beware that even negative balanced accounts cannot be deactivated. The balance has to be exactly zero.

Some other complications arise from enabling a previously disabled customer.
1. When you deactivate a customer, all their virtual accounts are deactivated (see above).
2. When you activate a customer, their virtual accounts remain deactivated but remain on the Tatum ledger. 
3. There is currently no way to retrieve the list of deactivated accounts from Tatum even though they are on the Tatun ledger (weird right), so hopefully your customer's details are safe in a database somewhere. This is crucial because the current way to activate an account is by passing in the account ID. So, since you cannot retrieve it from Tatum, best to have it handy, and tied to the correct customer.
4. If this is too much of a hassle, you can simply create new virtual accounts for the re-activated customer. do this if there is no crucial underlying reliance on the value of the customer's virtual account address in your system.