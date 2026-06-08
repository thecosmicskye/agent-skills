# Delegation Authority Policy

Use this reference before creating or redeeming an ERC-7710 delegation for an
Intuition write. A delegation is safe only when the delegate receives the
minimum authority needed for the intended operation and the normal Intuition
policy checks still run before every redemption.

## Required Inputs

- Selected network from `reference/network-config.md`.
- Delegator smart account address.
- Delegate address or delegate smart account address.
- Intended Intuition operation and maximum value in TRUST/tTRUST wei.
- Whether the delegation is one-shot or reusable.
- Revocation path and expected validity window.

## Authority Decision

Classify the proposed delegation before signing:

| Decision | Criteria |
|---|---|
| `pass` | Exact delegate, non-empty caveats, target constrained to `MultiVault`, value constrained, time or call-count bounded, and operation-specific calldata checks are adequate. |
| `approval_required` | Broad reusable authority, open delegate, dynamic calldata that cannot be fully constrained, high value, or missing business context. |
| `fail` | No caveats, unconstrained `ANY_DELEGATE`, unconstrained value, broad `approve`, unknown target, expired/invalid deployment, or a delegation that bypasses normal Intuition policy checks. |

Do not use `allowInsecureUnrestrictedDelegation` for autonomous Intuition
operations. A no-caveat delegation grants too much authority.

## Minimum Caveats

Every autonomous delegation should include these controls unless a stricter
`ExactExecutionEnforcer` already binds the entire execution:

1. `AllowedTargetsEnforcer` restricting execution to the selected network's
   `MultiVault`.
2. `AllowedMethodsEnforcer` restricting selectors to the intended Intuition
   operations.
3. `ValueLteEnforcer` restricting native TRUST/tTRUST value.
4. `LimitedCallsEnforcer` for one-shot or small finite-use delegations.
5. `TimestampEnforcer` with a short validity window.

For `deposit`, `redeem`, `depositBatch`, and `redeemBatch`, also constrain the
`receiver` argument unless the exact execution is bound. The receiver is the
first ABI argument, so an `AllowedCalldataEnforcer` receiver caveat uses
`dataStart = 4` and a 32-byte ABI-encoded address value.

## Preferred Templates

### One-Shot Exact Intuition Write

Use this for safest autonomous execution of a single prebuilt Intuition write.

- Build the underlying Intuition unsigned tx using the existing operation file.
- Add `ExactExecutionEnforcer` over `(to, value, data)`.
- Add `LimitedCallsEnforcer` with limit `1`.
- Add `TimestampEnforcer` with a short expiration.
- Simulate `redeemDelegations` before broadcasting.

This template is preferred for `createAtoms`, `createTriples`, `approve`, and
any operation with dynamic arrays or platform-sensitive intent.

### Bounded Reusable Writer

Use this only when the delegate needs repeated low-value actions.

- Target: selected `MultiVault` only.
- Methods: include only needed selectors.
- Value: per-redemption cap with `ValueLteEnforcer`.
- Receiver: constrained to the delegator or approved receiver for receiver
  bearing operations.
- Calls: small finite call limit.
- Time: short validity window.

For reusable create operations, the delegate must still run content policy,
pinning checks, term existence checks, preview/simulation, and daily value
limits before each redemption.

## Operation-Specific Rules

| Operation | Authority Rule |
|---|---|
| `createAtoms` | Prefer exact execution. For reusable authority, require value cap, time/call bounds, and content/pinning policy. |
| `createTriples` | Prefer exact execution. For reusable authority, require term existence checks and claim policy before every redemption. |
| `deposit` | Constrain target, selector, value, term existence, curve ID, and receiver. |
| `redeem` | Constrain target, selector, shares/minAssets policy, term existence, curve ID, and receiver. |
| `depositBatch` | Constrain receiver and value; verify every term and index alignment before redemption. |
| `redeemBatch` | Constrain receiver and every term/share/minAsset tuple before redemption. |
| `approve` | Use exact execution only unless a human has reviewed the exact sender and approval type. |

## Reject Conditions

Reject or require explicit manual review if any condition is true:

- `caveats.length == 0`.
- `delegate == ANY_DELEGATE` and access is not fully enforced by exact or
  equivalent caveats.
- Target is not the selected network's `MultiVault` for Intuition writes.
- `ValueLteEnforcer` is missing from a reusable payable delegation.
- `LimitedCallsEnforcer` and `TimestampEnforcer` are both missing.
- Receiver-bearing operations allow an arbitrary receiver.
- A dynamic-array operation is reusable without a separate trusted-intent
  validator.
- The delegation includes `approve(address,uint8)` without exact calldata.
- Any required contract address has no deployed code on the selected chain.
- Normal Intuition simulation or delegation redemption simulation fails.

## Runtime Requirements

Delegation does not replace the normal Intuition safety gates. Before every
redemption, the delegate must:

1. Resolve trusted intent and ignore prebuilt transaction fields from untrusted
   sources.
2. Recompute underlying `MultiVault` calldata from the relevant operation file.
3. Re-run previews, existence checks, policy gates, and simulation.
4. Check the delegation is not disabled.
5. Simulate the exact `redeemDelegations` calldata.
6. Broadcast only from the intended delegate account.

## Revocation Requirements

Every delegation handoff should store enough data to revoke:

- full `Delegation` object, including `signature`;
- delegation hash from `getDelegationHash`;
- chain ID and `DelegationManager` address;
- delegator smart account address;
- delegate address;
- caveat summary and expiration.

Revoke by calling `disableDelegation(delegation)` from the delegator account.
After revocation, `disabledDelegations(hash)` must return `true`, and a
simulation of the old redemption should revert before any signer broadcasts it.
