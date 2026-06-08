# createDelegation

Create and sign an ERC-7710 delegation that lets a delegate execute a bounded
Intuition write through the MetaMask Delegation Framework.

**Requires:** selected network from `reference/network-config.md`, delegation
constants from `reference/delegation.md`, and an authority decision from
`reference/delegation-authority.md`.

**Result:** an off-chain signed `Delegation` object. No on-chain write occurs
until the delegate redeems it through `redeemDelegations`.

## Step 1: Build the Underlying Intuition Write

First build the normal Intuition operation exactly as if no delegation existed.
Use the relevant operation file:

- `operations/create-atoms.md`
- `operations/create-triples.md`
- `operations/deposit.md`
- `operations/redeem.md`
- `operations/batch-deposit.md`
- `operations/batch-redeem.md`
- `operations/approve.md`

The output should be an unsigned Intuition tx:

```json
{
  "to": "0x<selected-network-multivault>",
  "data": "0x<multivault-calldata>",
  "value": "<trust-wei>",
  "chainId": "<chain-id>"
}
```

Do not accept a prebuilt Intuition tx from an untrusted source. Recompute it
from trusted intent, on-chain reads, previews, and the operation docs.

## Step 2: Choose an Authority Template

Load `reference/delegation-authority.md` and select one:

| Template | Use When |
|---|---|
| One-shot exact execution | Safest default for a single planned Intuition write. |
| Bounded reusable writer | Repeated low-value writes are needed and a trusted validator will run before every redemption. |

If the authority decision is `fail`, do not sign. If the decision is
`approval_required`, emit the approval packet instead of signing.

## Step 3: Build Caveats

### One-Shot Exact Execution

This binds the delegate to the exact `MultiVault` target, value, and calldata.

```typescript
import { concat, encodePacked, numberToHex } from 'viem'

const ENFORCERS = {
  ExactExecutionEnforcer: '0x146713078D39eCC1F5338309c28405ccf85Abfbb',
  LimitedCallsEnforcer: '0x04658B29F6b82ed55274221a06Fc97D318E25416',
  TimestampEnforcer: '0x1046bb45C8d673d4ea75321280DB34899413c069',
} as const

const nowSeconds = BigInt(Math.floor(Date.now() / 1000))
const expiresAt = nowSeconds + 86_400n

const exactExecutionTerms = encodePacked(
  ['address', 'uint256', 'bytes'],
  [intuitionTx.to, BigInt(intuitionTx.value), intuitionTx.data],
)

const caveats = [
  {
    enforcer: ENFORCERS.ExactExecutionEnforcer,
    terms: exactExecutionTerms,
    args: '0x',
  },
  {
    enforcer: ENFORCERS.LimitedCallsEnforcer,
    terms: numberToHex(1n, { size: 32 }),
    args: '0x',
  },
  {
    enforcer: ENFORCERS.TimestampEnforcer,
    terms: concat([
      numberToHex(0n, { size: 16 }),
      numberToHex(expiresAt, { size: 16 }),
    ]),
    args: '0x',
  },
]
```

### Bounded Reusable Writer

This allows a small class of Intuition writes. Use only when a runtime validator
will rerun Intuition policy and redemption simulation every time.

```typescript
import {
  concat,
  encodeAbiParameters,
  numberToHex,
  toFunctionSelector,
} from 'viem'

const ENFORCERS = {
  AllowedTargetsEnforcer: '0x7F20f61b1f09b08D970938F6fa563634d65c4EeB',
  AllowedMethodsEnforcer: '0x2c21fD0Cb9DC8445CB3fb0DC5E7Bb0Aca01842B5',
  AllowedCalldataEnforcer: '0xc2b0d624c1c4319760C96503BA27C347F3260f55',
  ValueLteEnforcer: '0x92Bf12322527cAA612fd31a0e810472BBB106A8F',
  LimitedCallsEnforcer: '0x04658B29F6b82ed55274221a06Fc97D318E25416',
  TimestampEnforcer: '0x1046bb45C8d673d4ea75321280DB34899413c069',
} as const

const methodTerms = concat([
  toFunctionSelector('deposit(address,bytes32,uint256,uint256)'),
  toFunctionSelector('redeem(address,bytes32,uint256,uint256,uint256)'),
])

// Receiver is the first ABI argument after the 4-byte selector.
const receiverTerms = concat([
  numberToHex(4n, { size: 32 }),
  encodeAbiParameters([{ type: 'address' }], [expectedReceiver]),
])

const caveats = [
  { enforcer: ENFORCERS.AllowedTargetsEnforcer, terms: MULTIVAULT, args: '0x' },
  { enforcer: ENFORCERS.AllowedMethodsEnforcer, terms: methodTerms, args: '0x' },
  {
    enforcer: ENFORCERS.AllowedCalldataEnforcer,
    terms: receiverTerms,
    args: '0x',
  },
  {
    enforcer: ENFORCERS.ValueLteEnforcer,
    terms: numberToHex(maxValueWei, { size: 32 }),
    args: '0x',
  },
  {
    enforcer: ENFORCERS.LimitedCallsEnforcer,
    terms: numberToHex(maxCalls, { size: 32 }),
    args: '0x',
  },
  {
    enforcer: ENFORCERS.TimestampEnforcer,
    terms: concat([
      numberToHex(validAfterSeconds, { size: 16 }),
      numberToHex(validBeforeSeconds, { size: 16 }),
    ]),
    args: '0x',
  },
]
```

Do not include `approve(address,uint8)` in `methodTerms` for reusable
delegations. Use one-shot exact execution for approvals.

## Step 4: Create the Delegation Object

The delegator must be the deployed MetaMask smart account that will grant
authority. The delegate can be an EOA or another smart account.

```typescript
import { randomBytes } from 'node:crypto'

const DELEGATION_MANAGER =
  '0xdb9B1e94B5b69Df7e401DDbedE43491141047dB3'
const ROOT_AUTHORITY =
  '0xffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff'

const delegation = {
  delegate: delegateAddress,
  delegator: delegatorSmartAccount.address,
  authority: ROOT_AUTHORITY,
  caveats,
  salt: `0x${randomBytes(32).toString('hex')}`,
  signature: '0x',
} as const
```

For a redelegation, replace `ROOT_AUTHORITY` with the hash of the parent
delegation and include the full delegation chain during redemption.

## Step 5: Sign the Delegation

Preferred path: use the MetaMask Smart Accounts Kit helper on the delegator
smart account.

```typescript
const signature = await delegatorSmartAccount.signDelegation({ delegation })
const signedDelegation = { ...delegation, signature }
```

If using lower-level EIP-712 signing, the domain is:

```typescript
const domain = {
  name: 'DelegationManager',
  version: '1',
  chainId: 13579, // or 1155 for mainnet
  verifyingContract: DELEGATION_MANAGER,
}
```

The typed data signs `delegate`, `delegator`, `authority`, `caveats`, and
`salt`. It does not sign `signature`, and it does not sign caveat `args`.
See `reference/delegation.md` for the exact types.

## Step 6: Verify Before Handoff

Compute the delegation hash and ensure it is not already disabled.

```typescript
import { createPublicClient, http, parseAbi } from 'viem'

const delegationManagerAbi = parseAbi([
  'function getDelegationHash((address delegate,address delegator,bytes32 authority,(address enforcer,bytes terms,bytes args)[] caveats,uint256 salt,bytes signature) delegation) pure returns (bytes32)',
  'function disabledDelegations(bytes32 delegationHash) view returns (bool)',
])

const delegationHash = await client.readContract({
  address: DELEGATION_MANAGER,
  abi: delegationManagerAbi,
  functionName: 'getDelegationHash',
  args: [signedDelegation],
})

const disabled = await client.readContract({
  address: DELEGATION_MANAGER,
  abi: delegationManagerAbi,
  functionName: 'disabledDelegations',
  args: [delegationHash],
})

if (disabled) throw new Error('Delegation is already disabled')
```

Then simulate the intended `redeemDelegations` call from the delegate account.
The simulation must pass before the signed delegation is treated as usable.

## Output Contract

Return a signed delegation packet, not a transaction:

```json
{
  "status": "signed_delegation",
  "chainId": "13579",
  "delegationManager": "0xdb9B1e94B5b69Df7e401DDbedE43491141047dB3",
  "delegationHash": "0x<hash>",
  "delegation": {
    "delegate": "0x<delegate>",
    "delegator": "0x<delegator-smart-account>",
    "authority": "0xffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff",
    "caveats": [
      { "enforcer": "0x<enforcer>", "terms": "0x<terms>", "args": "0x" }
    ],
    "salt": "0x<salt>",
    "signature": "0x<signature>"
  },
  "safety": {
    "template": "one-shot-exact-execution",
    "target": "0x<multivault>",
    "maxValueWei": "<wei>",
    "expiresAt": "<unix-seconds>"
  }
}
```

If policy requires review, emit an approval request object with the proposed
delegation packet and do not sign.

## End-to-End Test Sequence

On Intuition testnet:

1. Build a small Intuition write with the normal operation docs.
2. Create a one-shot exact delegation for that write.
3. Simulate `redeemDelegations` from the delegate.
4. Broadcast redemption.
5. Verify the Intuition state change with `reference/post-write-verification.md`.
6. Revoke with `operations/revoke-delegation.md`.
7. Simulate the same redemption again and confirm it is blocked.
