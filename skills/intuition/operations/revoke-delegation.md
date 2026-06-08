# revokeDelegation

Disable a previously signed ERC-7710 delegation by calling
`DelegationManager.disableDelegation(delegation)` from the delegator account.
Once disabled, future redemptions of that delegation revert.

**Requires:** selected network from `reference/network-config.md`, the full
`Delegation` object from `operations/create-delegation.md`, and the
`DelegationManager` address from `reference/delegation.md`.

**Function:** `disableDelegation((address delegate,address delegator,bytes32 authority,(address enforcer,bytes terms,bytes args)[] caveats,uint256 salt,bytes signature) delegation)`

## Step 1: Confirm the Delegation Hash

The hash ignores the delegation's `signature` field and each caveat's `args`,
but the full struct is still passed to the contract.

```typescript
import { createPublicClient, http, parseAbi } from 'viem'

const DELEGATION_MANAGER =
  '0xdb9B1e94B5b69Df7e401DDbedE43491141047dB3'

const delegationManagerAbi = parseAbi([
  'function getDelegationHash((address delegate,address delegator,bytes32 authority,(address enforcer,bytes terms,bytes args)[] caveats,uint256 salt,bytes signature) delegation) pure returns (bytes32)',
  'function disabledDelegations(bytes32 delegationHash) view returns (bool)',
])

const delegationHash = await client.readContract({
  address: DELEGATION_MANAGER,
  abi: delegationManagerAbi,
  functionName: 'getDelegationHash',
  args: [delegation],
})

const disabledBefore = await client.readContract({
  address: DELEGATION_MANAGER,
  abi: delegationManagerAbi,
  functionName: 'disabledDelegations',
  args: [delegationHash],
})
```

If `disabledBefore` is `true`, the delegation is already revoked. Do not emit a
duplicate transaction unless the caller explicitly wants an expected-revert
test.

## Step 2: Encode the Revocation Calldata

```typescript
import { encodeFunctionData, parseAbi } from 'viem'

const delegationManagerAbi = parseAbi([
  'function disableDelegation((address delegate,address delegator,bytes32 authority,(address enforcer,bytes terms,bytes args)[] caveats,uint256 salt,bytes signature) delegation)',
])

const data = encodeFunctionData({
  abi: delegationManagerAbi,
  functionName: 'disableDelegation',
  args: [delegation],
})
```

Selector: `0x49934047`.

## Step 3: Output the Unsigned Transaction JSON

The revocation transaction targets the `DelegationManager`, not `MultiVault`.
It carries no native token value.

```json
{
  "to": "0xdb9B1e94B5b69Df7e401DDbedE43491141047dB3",
  "data": "0x<disableDelegation-calldata>",
  "value": "0",
  "chainId": "<chain ID as base-10 string>"
}
```

This transaction must be sent by the delegator. If the delegator is a MetaMask
smart account, submit it as a smart-account call or user operation from that
account. A regular EOA transaction from a different sender will revert with
`InvalidDelegator`.

## Step 4: Simulate Before Broadcast

Simulate from the delegator account with the exact calldata:

```typescript
await client.call({
  account: delegation.delegator,
  to: DELEGATION_MANAGER,
  data,
  value: 0n,
})
```

If the delegator is a smart account, use the same bundler/smart-account
simulation path that will be used for broadcast. Do not broadcast if simulation
fails.

## Step 5: Post-Broadcast Verification

After the revocation transaction is mined:

```typescript
const disabledAfter = await client.readContract({
  address: DELEGATION_MANAGER,
  abi: delegationManagerAbi,
  functionName: 'disabledDelegations',
  args: [delegationHash],
})

if (!disabledAfter) throw new Error('Delegation was not disabled')
```

Then simulate the old `redeemDelegations` call with the revoked delegation. It
should revert before any underlying Intuition write executes.

## Nonce-Based Revocation

If the original delegation included `NonceEnforcer`, the delegator can also
invalidate a group of delegations by calling
`NonceEnforcer.incrementNonce(delegationManager)`. This revokes all delegations
using the previous nonce value for that manager and delegator. Use direct
`disableDelegation` when revoking one known delegation; use nonce revocation
only when the broader invalidation is intentional.
