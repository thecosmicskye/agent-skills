# ERC-7710 Delegation on Intuition

Use this reference when an Intuition write should be executed by a delegate
instead of directly by the delegator. The normal Intuition operation still
builds calldata for `MultiVault`; delegation wraps that intended execution in a
MetaMask Delegation Framework `redeemDelegations` call.

This file covers the deployed contracts, data model, ABI fragments, and
encoding patterns. Use `reference/delegation-authority.md` before signing any
delegation and use `operations/create-delegation.md` or
`operations/revoke-delegation.md` for the concrete workflow.

## Source Baseline

- Standard interface: ERC-7710 `redeemDelegations(bytes[],bytes32[],bytes[])`.
- Framework implementation: MetaMask Delegation Framework v1.3.0.
- SDK model: MetaMask Smart Accounts Kit delegation types and encoders.
- Intuition networks: use `reference/network-config.md` for chain ID, RPC,
  MultiVault address, GraphQL endpoint, and viem chain definitions.

## Deployment Addresses

MetaMask's deterministic v1.3.0 deployment is listed for Intuition mainnet and
Intuition testnet. These addresses were verified against Intuition testnet
chain `13579` on 2026-06-08 with `eth_getCode` and read calls to
`VERSION()`, `DOMAIN_VERSION()`, `ROOT_AUTHORITY()`, `ANY_DELEGATE()`,
`getDomainHash()`, and `disabledDelegations(bytes32)`.

| Contract | Address |
|---|---|
| DelegationManager | `0xdb9B1e94B5b69Df7e401DDbedE43491141047dB3` |
| AllowedTargetsEnforcer | `0x7F20f61b1f09b08D970938F6fa563634d65c4EeB` |
| AllowedMethodsEnforcer | `0x2c21fD0Cb9DC8445CB3fb0DC5E7Bb0Aca01842B5` |
| AllowedCalldataEnforcer | `0xc2b0d624c1c4319760C96503BA27C347F3260f55` |
| ExactExecutionEnforcer | `0x146713078D39eCC1F5338309c28405ccf85Abfbb` |
| LimitedCallsEnforcer | `0x04658B29F6b82ed55274221a06Fc97D318E25416` |
| ValueLteEnforcer | `0x92Bf12322527cAA612fd31a0e810472BBB106A8F` |
| TimestampEnforcer | `0x1046bb45C8d673d4ea75321280DB34899413c069` |
| NonceEnforcer | `0xDE4f2FAC4B3D87A1d9953Ca5FC09FCa7F366254f` |
| RedeemerEnforcer | `0xE144b0b2618071B4E56f746313528a669c7E65c5` |

Always verify code exists on the selected chain before relying on an address:

```typescript
const code = await client.getCode({ address: DELEGATION_MANAGER })
if (!code) throw new Error('DelegationManager has no code on this chain')
```

## Constants

```typescript
export const DELEGATION_MANAGER = '0xdb9B1e94B5b69Df7e401DDbedE43491141047dB3'
export const ROOT_AUTHORITY =
  '0xffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff'
export const ANY_DELEGATE = '0x0000000000000000000000000000000000000a11'
export const DELEGATION_DOMAIN = {
  name: 'DelegationManager',
  version: '1',
}
```

Use `ANY_DELEGATE` only when the caveats independently enforce all access
control. A normal agent delegation should name the exact delegate address.

## Delegation Data Model

The deployed manager accepts this struct:

```solidity
struct Delegation {
  address delegate;
  address delegator;
  bytes32 authority;
  Caveat[] caveats;
  uint256 salt;
  bytes signature;
}

struct Caveat {
  address enforcer;
  bytes terms;
  bytes args;
}
```

Signing uses EIP-712 over `delegate`, `delegator`, `authority`, `caveats`, and
`salt`. The `signature` field is not signed. Inside each caveat, `enforcer` and
`terms` are signed, but `args` are not signed because enforcers may need
runtime arguments.

Use this signable typed data when not using the Smart Accounts Kit helper:

```typescript
export const SIGNABLE_DELEGATION_TYPES = {
  Caveat: [
    { name: 'enforcer', type: 'address' },
    { name: 'terms', type: 'bytes' },
  ],
  Delegation: [
    { name: 'delegate', type: 'address' },
    { name: 'delegator', type: 'address' },
    { name: 'authority', type: 'bytes32' },
    { name: 'caveats', type: 'Caveat[]' },
    { name: 'salt', type: 'uint256' },
  ],
} as const
```

For a root delegation, set `authority = ROOT_AUTHORITY`. For a redelegation,
set `authority` to the hash of the parent delegation. Permission contexts are
ordered leaf-to-root: the first delegation is the one closest to the redeemer,
and the last delegation must carry the root authority.

## ABI Fragments

These fragments were encoded with viem and checked against the deployed
testnet manager. Selectors:

| Function | Selector |
|---|---|
| `redeemDelegations(bytes[],bytes32[],bytes[])` | `0xcef6d209` |
| `disableDelegation((address,address,bytes32,(address,bytes,bytes)[],uint256,bytes))` | `0x49934047` |

```typescript
import { parseAbi } from 'viem'

export const delegationManagerAbi = parseAbi([
  'function VERSION() view returns (string)',
  'function DOMAIN_VERSION() view returns (string)',
  'function ROOT_AUTHORITY() view returns (bytes32)',
  'function ANY_DELEGATE() view returns (address)',
  'function getDomainHash() view returns (bytes32)',
  'function disabledDelegations(bytes32 delegationHash) view returns (bool)',
  'function getDelegationHash((address delegate,address delegator,bytes32 authority,(address enforcer,bytes terms,bytes args)[] caveats,uint256 salt,bytes signature) delegation) pure returns (bytes32)',
  'function disableDelegation((address delegate,address delegator,bytes32 authority,(address enforcer,bytes terms,bytes args)[] caveats,uint256 salt,bytes signature) delegation)',
  'function redeemDelegations(bytes[] permissionContexts,bytes32[] modes,bytes[] executionCallDatas)',
])
```

## Intuition Write Selectors

Use these selectors in `AllowedMethodsEnforcer` terms when a delegation should
permit a bounded class of Intuition writes:

| Operation | Selector |
|---|---|
| `createAtoms(bytes[],uint256[])` | `0x61403309` |
| `createTriples(bytes32[],bytes32[],bytes32[],uint256[])` | `0x3c6bbf45` |
| `deposit(address,bytes32,uint256,uint256)` | `0x2fb1d270` |
| `redeem(address,bytes32,uint256,uint256,uint256)` | `0xa814c1fe` |
| `depositBatch(address,bytes32[],uint256[],uint256[],uint256[])` | `0xdea9423a` |
| `redeemBatch(address,bytes32[],uint256[],uint256[],uint256[])` | `0xf679bf09` |
| `approve(address,uint8)` | `0x4342e966` |

Do not include `approve(address,uint8)` in a reusable delegation unless the
approval target and approval type are constrained by `ExactExecutionEnforcer`
or an equivalent exact calldata rule.

## Caveat Terms

The common v1.3.0 enforcers use compact `terms` bytes. The `args` value is
runtime-only and should be `0x` unless a specific enforcer requires otherwise.

```typescript
import {
  concat,
  encodeAbiParameters,
  encodePacked,
  numberToHex,
  toFunctionSelector,
} from 'viem'

// AllowedTargetsEnforcer: packed 20-byte address list.
const allowedTargetsTerms = concat([MULTIVAULT])

// AllowedMethodsEnforcer: concatenated 4-byte selectors.
const allowedMethodsTerms = concat([
  toFunctionSelector('deposit(address,bytes32,uint256,uint256)'),
  toFunctionSelector('redeem(address,bytes32,uint256,uint256,uint256)'),
])

// ValueLteEnforcer and LimitedCallsEnforcer: one uint256 word.
const maxValueTerms = numberToHex(maxValueWei, { size: 32 })
const limitedCallsTerms = numberToHex(1n, { size: 32 })

// TimestampEnforcer: uint128 valid-after followed by uint128 valid-before.
const timestampTerms = concat([
  numberToHex(validAfterSeconds, { size: 16 }),
  numberToHex(validBeforeSeconds, { size: 16 }),
])

// AllowedCalldataEnforcer: uint256 byte offset followed by expected bytes.
// Example: constrain receiver, the first ABI arg after the 4-byte selector.
const receiverTerms = concat([
  numberToHex(4n, { size: 32 }),
  encodeAbiParameters([{ type: 'address' }], [expectedReceiver]),
])

// ExactExecutionEnforcer: packed Execution(target, value, callData).
const exactExecutionTerms = encodePacked(
  ['address', 'uint256', 'bytes'],
  [unsignedTx.to, BigInt(unsignedTx.value), unsignedTx.data],
)
```

## Execution Encoding

`redeemDelegations` takes parallel arrays:

- `permissionContexts[i]`: `abi.encode(Delegation[])`, leaf-to-root.
- `modes[i]`: ERC-7579 mode code.
- `executionCallDatas[i]`: encoded execution data for that mode.

For a single default execution, use the all-zero mode:

```typescript
export const EXECUTION_MODE_SINGLE_DEFAULT =
  '0x0000000000000000000000000000000000000000000000000000000000000000'
```

The single execution calldata is packed as `address target`, `uint256 value`,
and raw `bytes callData`:

```typescript
const executionCallData = encodePacked(
  ['address', 'uint256', 'bytes'],
  [target, value, callData],
)
```

For Intuition, `target` is normally `$MULTIVAULT`, `value` is the same
`msg.value` the underlying operation would have used, and `callData` is the
underlying `MultiVault` calldata generated by the normal operation file.

## Redemption Preflight

Before a delegate redeems a signed delegation:

1. Re-run the normal Intuition operation preflight for the underlying
   `MultiVault` write.
2. Recompute the execution and delegation calldata from trusted intent. Ignore
   externally supplied `to`, `data`, `value`, or `chainId`.
3. Check `disabledDelegations(getDelegationHash(delegation)) == false`.
4. Simulate the exact `redeemDelegations` call from the delegate or delegate
   smart account.
5. Only sign or broadcast if the normal Intuition policy and the delegation
   simulation both pass.

After broadcast, verify both the `DelegationManager` receipt and the underlying
Intuition state change. Use `reference/post-write-verification.md` for the
Intuition side.

## Redeem a Signed Delegation

The delegate submits `redeemDelegations` to the `DelegationManager`. The
top-level transaction normally has `value = 0`; the underlying Intuition
execution value is encoded in `executionCallDatas[]` and is paid by the root
delegator smart account during execution.

For a single Intuition write:

```typescript
import {
  encodeAbiParameters,
  encodeFunctionData,
  encodePacked,
  parseAbi,
} from 'viem'

const delegationArrayAbi = [
  {
    type: 'tuple[]',
    components: [
      { type: 'address', name: 'delegate' },
      { type: 'address', name: 'delegator' },
      { type: 'bytes32', name: 'authority' },
      {
        type: 'tuple[]',
        name: 'caveats',
        components: [
          { type: 'address', name: 'enforcer' },
          { type: 'bytes', name: 'terms' },
          { type: 'bytes', name: 'args' },
        ],
      },
      { type: 'uint256', name: 'salt' },
      { type: 'bytes', name: 'signature' },
    ],
  },
] as const

const permissionContext = encodeAbiParameters(
  delegationArrayAbi,
  [[signedDelegation]],
)

const executionCallData = encodePacked(
  ['address', 'uint256', 'bytes'],
  [intuitionTx.to, BigInt(intuitionTx.value), intuitionTx.data],
)

const data = encodeFunctionData({
  abi: parseAbi([
    'function redeemDelegations(bytes[] permissionContexts,bytes32[] modes,bytes[] executionCallDatas)',
  ]),
  functionName: 'redeemDelegations',
  args: [
    [permissionContext],
    [EXECUTION_MODE_SINGLE_DEFAULT],
    [executionCallData],
  ],
})

const redemptionTx = {
  to: DELEGATION_MANAGER,
  data,
  value: '0',
  chainId: String(CHAIN_ID),
}
```

If the delegate is an EOA, simulate and broadcast this transaction directly
from that EOA. If the delegate is a smart account, submit it as a call or user
operation from that smart account. In both cases, the signer must be the
delegation's `delegate` unless the delegation intentionally uses
`ANY_DELEGATE` and its caveats safely enforce access.
