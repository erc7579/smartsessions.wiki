# Smart Sessions

Smart Sessions Module is a ERC-7579 Validator Module, whose main purpose is to allow permissioned validation of ERC-4337 User Operations and ERC-1271 Signatures.

Smart Sessions Module is designed to support DApps requesting permissions from users via ERC-7715 standard flow.

The obvious use case for permissioned userOps validation is Session Keys. Smart Sessions Module allows configuring sophisticated permissions for sessions by stacking several kinds of Submodules together.

However, the Smart Sessions Module is capable of unlocking more functionality than just session keys, i.e. subscriptions, ownership, and others.

Smart Sessions Module ensures additional security by allowing to check attestations from Module Registry for every Submodule involved in the configuration of a Permission.

Smart Sessions ships equipped with submodules that unlock the vast majority of existing use cases. However, if there’s no perfect match for your use case amongst pre-built submodules, feel free to build your own according to the interface specifications.

## Permission Structure

Permission consists of:

- ISigner: performs signature verification. More info.
- Policies: introduce limitations (i.e. when the permission is valid and what is it allowed to do)
    - ERC-4337 Policies
        - UserOp Policies: enforce limitations that are going to be applied to all userOps (i.e. the general Permissions expiry timeframe). More info.
        - Action Policies: enforce limitations that apply based on a specific action that UserOp is executing. More Info.
    - ERC-1271 Policies: scope the verification of ERC-1271 signatures. More info.

## Smart Session validation flow

// diagram
