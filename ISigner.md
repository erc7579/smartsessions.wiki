ISigner is a submodule that performs the verification of a signature issued by the signer of the ERC-4337 User Operation or ERC-1271 data.

For every signerId there is one and and only one ISigner. However, such an ISigner can be very complex. For example, there is MultiKey ISigner included in the repo, that allows configuring n of n signatures rule, where each of those signatures can be whether secp25*6*k1 (EOA) or secp256r1 (Passkey) signature.

ISigners are just algorithms. So they are stateless and they expect the configuration data for a given ISigner to be provided by the multiplexer (i.e. Smart Sessions Module) that stores it.

This allows ISigner submodules to be reusable across ERC-7579 ecosystem and even work as a standalone ERC-7579 module for Smart Accounts that choose to support them by storing configs in their storage.