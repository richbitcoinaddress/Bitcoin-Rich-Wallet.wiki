Welcome to the Bitcoin-Rich-Wallet wiki!
List of tools/services for working with Hierarchical Deterministic Wallets, aka hd-wallets aka bip32 wallets.

Tools listed on this page can typically perform some form of key derivation and list hd-wallet addresses.

'''Warning: You should never give an online service your master extended private key (xprv) as they could use it to drain your entire wallet'''.  Even sharing an extended public key [[#Risks of Sharing an Extended Public Key (xpub)|entails risks]].  If using an online hosted javascript tool, be careful to work with it offline only.

See also [[Deterministic Wallet]].

=== Online Services ===
* [https://bitaps.com/bip32 bitaps.com/bip32]: BIP32 calculator. Calculate addresses and keys from BIP32 extended private or public keys.
* [https://bitaps.com/mnemonic bitaps.com/mnemonic]: Mnemonic tools. Create, verify or restore wallet using BIP39 mnemonic code. Split mnemonic with threshold secrets or combine secrets with Shamir secret sharing.
* [https://blockpath.com/wallets/new?action=appxpub Blockpath]: Automatically scan all derivation paths for an xPub/yPub/zPub and view the balance of each used address, or generate all addresses and export them as text.
* [http://bip32.org/ bip32.org]: A tool for displaying information derived from bip32 extended key, or nmenonic phrase.  Appears to list only the first address.
* [https://iancoleman.github.io/bip39/ Mnemonic Code Converter]:  A tool for listing keys and addresses from a bip39 mnemonic phrase.  The tool can be saved as a file and used without any internet connection.
* [https://webhdwallet.github.io/ WebHDWallet]: Implementing the Hierarchical Deterministic Wallet proposal BIP32, with the aim of creating easy to use, secure, and powerful tools for managing HD wallets and the funds within.
* [https://mybitprices.info/hd-wallet-addrs.html mybitprices.info]: A tool that can derive all used wallet addresses from an extended public key and can further lookup historic price information for all wallet transactions and create gain/loss reports.
* [https://jlopp.github.io/xpub-converter/ xpub version converter]: Convert an extended public key between xpub / ypub / zpub etc.

=== Offline Command-line software ===

* [https://github.com/trezor/python-mnemonic python-mnemonic]: Reference implementation of BIP-0039: Mnemonic code for generating deterministic keys
* [https://github.com/dan-da/hd-wallet-derive hd-wallet-derive]: A command-line tool that derives bip32 addresses and private keys from bip32 extended keys or mnemonic, and can generate new master keys as well.  Supports segwit (p2sh,bech32) and hundreds of altcoins.
* [https://github.com/dan-da/hd-wallet-addrs hd-wallet-addrs]: A command-line tool for finding bitcoin hd-wallet addresses that have actually received funds, including change addresses.  (note: key derivation occurs offline, but funds lookup requires internet connection.)
* [https://github.com/vbuterin/pybitcointools pybitcointools]: Simple, common-sense Bitcoin-themed Python ECC library.  by Vitalik Buterin.
* [https://github.com/trezor/python-trezor python-trezor]: Client side implementation for TREZOR-compatible Bitcoin hardware wallets.

=== Risks associated with sharing extended keys with a third party ===

==== Risks of Sharing an Extended Private Key (xprv) DO-NOT-DO-THIS!!! ====

# '''The recipient can spend (steal) all your wallet funds.'''
# The recipient can obtain all your wallet keys and addresses, private and public.
# The recipient can identify and view all your historic transactions.
# The recipient can link all your wallet transactions together, possibly linking anonymous transactions with those associated with your identity.

==== Risks of Sharing an Extended Public Key (xpub) ====

In general it is safest NOT to share an extended public key.

# The recipient can obtain all your wallet public keys and addresses, but not your private keys.
# The recipient can identify and view all your historic transactions.
# The recipient can link all your wallet transactions together, possibly linking anonymous transactions with those associated with your identity.
# If, and only if, the recipient ''also'' obtains a single private key from your wallet, the recipient can obtain all your private keys and steal your funds, just as if they had your xprv key.

[[Category:Wallets]]
