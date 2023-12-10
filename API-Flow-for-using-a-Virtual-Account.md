Here's how to go about creating, and utilizing a virtual account on Tatum or on-chain ledger using the django-tatum client.

To create a blockchain deposit address on an Ethereum chain:

1. Generating an Ethereum Wallet
  To create an Ethereum wallet, follow these steps:

        if __name__ == "__main__":
            ethereum = EthereumWallet()
            eth_wallet = ethereum.generate_ethereum_wallet()
            print(eth_wallet)
  Running the code with python -m ethereum or python ethereum.py will generate a mnemonic and xpub, like this:
        {'xpub': 'your xpub', 'mnemonic': 'your mnemonic'}

2. Creating a Virtual Account
  To create a virtual account, you need to provide the generated xpub and the currency of the blockchain. Here's how to do it:

        if __name__ == "__main":
            tatum_virtual_account = TatumVirtualAccounts()
            data = {"currency": "ETH", "xpub": "input your extended public"}
            tvc = tatum_virtual_account.generate_virtual_account(data)
            print(tvc)
  Running the code with python -m account or python account.py will generate a virtual account alongside a virtual account ID.

3. Creating a Blockchain Address
  After generating the ID of the virtual account, you can create a blockchain address and link it to the virtual account:

        if __name__ == "__main__":
            tatum_blockchain_address = TatumBlockchainAdress()
            id = "input your ID"
            tba = tatum_blockchain_address.create_deposit_address(id)
            print(tba)
  Running the code with python -m blockcahin_address or python blockcahin_address.py will generate an Ethereum blockchain address, which contains:
        {'xpub': 'your xpub', 'derivationKey': 'your derivation key', 'address': 'your address will be generated', 'currency': 'ETH'}


NOTE: As of Dec 2023, the above can now be achieved by using the `TatumVirtualAccount.generate_virtual_account_as_deposit_address` method. 