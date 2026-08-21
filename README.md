# 712clear: Solving the Unbounded Delegation Problem in Off-Chain Signed Messages

Author: mab.xyz
Reference url: https://github.com/mab-xyz/712clear

## The Problem

A signed message in the off-chain paradigm is a bearer instrument: it carries a user's authorization for some action, but does not inherently name the system that will act on it. Any party that holds the message and knows how to verify it can potentially present it to a compatible system and trigger an effect.

This creates a gap between the moment of signing and the moment of execution:

- The signer cannot easily know *which* systems will accept their signature
- The signer cannot easily know *what* those systems will do once they accept it
- There is no intrinsic binding between the message and the system that will consume it

The message is structurally well-defined — its fields, types, and intent are legible — but its *reach* is not. A message granting permission to transfer an asset could be accepted by one system, or by ten, depending on what is deployed and how those systems are written. The signer has no way to enumerate this from the message alone.

This is fundamentally different from a direct on-chain action, where the destination is explicit in the request and the effect can be precisely simulated before submission.

## Solutions

### Contextual Binding at Presentation Time

Rather than inferring the consumer from the message, require that the message always be presented alongside the transaction that will consume it. The signed message is not evaluated in isolation — it is evaluated as part of the full execution context.

This turns the simulation problem into a standard transaction simulation problem, which is well-understood. However, it requires dApps to supply the consuming transaction at the moment they request signing, and wallets to pass it through — changes to both sides of an entrenched integration boundary. In practice this is out of reach for the existing ecosystem without coordinated adoption effort. The tradeoff is also temporal: simulation would only be possible at the moment of submission, not at the moment of signing, which is typically when users most need to understand what they are authorizing.

### Explicit Declaration by the Signer

The signer declares at signing time which system they intend the message for. This declaration could be enforced structurally (the message can only be consumed by the named recipient) or could be advisory (the declaration is recorded but not cryptographically enforced, serving as an audit trail).

Structural enforcement eliminates the ambiguity entirely but requires adoption by consuming systems. Advisory declaration preserves flexibility but does not prevent misuse by a different consumer.

### Heuristic Attribution

Use observable signals in the message — field names, type structures, known address patterns, declared domain information — to probabilistically attribute the message to a likely consumer. Assign a confidence score rather than a definitive answer.

This is practical and deployable today without coordination across the ecosystem, but it trades precision for coverage. High-confidence attributions are useful; low-confidence attributions may be misleading.

## mab.xyz API

### Endpoint

```
POST /v1/typed-message/analyze
```

### Request

```json
{
  "signer": "0x...",
  "chain_id": 1,
  "typed_data": {
    "domain": {
      "name": "Uniswap Permit2",
      "version": "1",
      "chain_id": 1,
      "verifying_contract": "0x000000000022D473030F116dDEE9F6B43aC78BA3"
    },
    "primary_type": "PermitTransferFrom",
    "types": { "...": "..." },
    "message": { "...": "..." }
  },
  "context": {
    "origin_url": "https://app.uniswap.org",
    "submission_tx": {                   // optional: the tx that will consume this sig
      "to": "0x...",
      "data": "0x...",
      "value": "0"
    }
  }
}
```

### Response

```json
{
  "verdict": {
    "action": "BLOCK" | "WARN" | "ALLOW",
    "confidence": "HIGH" | "MEDIUM" | "LOW",
    "basis": "PATTERN_MATCH" | "SIMULATION" | "HEURISTIC"
  },
  "classification": {
    "protocol": "permit2" | "erc2612" | "seaport" | "cowswap" | "safe" | "unknown",
    "intent": "token-approval" | "token-transfer" | "order" | "multisig-execution" | "unknown"
  },
  "asset_impact": [
    {
      "kind": "APPROVAL" | "TRANSFER" | "REVOCATION",
      "asset": { "type": "ERC20", "address": "0x...", "symbol": "USDC", "decimals": 6 },
      "amount": "1000000000",
      "amount_display": "1000.00 USDC",
      "spender": { "address": "0x...", "label": "Uniswap UniversalRouter", "verified": true },
      "expiry": "2024-12-31T00:00:00Z"
    }
  ],
  "risks": [
    {
      "kind": "UNLIMITED_APPROVAL" | "UNVERIFIED_SPENDER" | "SUSPICIOUS_DOMAIN" | "KNOWN_DRAINER" | "...",
      "severity": "CRITICAL" | "HIGH" | "MEDIUM" | "LOW",
      "description": "This approval has no amount limit."
    }
  ],
  "human_summary": "You are approving Uniswap to spend up to 1000 USDC on your behalf, expiring in 30 days.",
  "consuming_contracts": [
    {
      "address": "0x...",
      "label": "Uniswap Permit2",
      "confidence": "HIGH",
      "basis": "verifyingContract field"
    }
  ]
}
```

### Design rationale

**`verdict.basis`** makes the confidence source explicit. A `PATTERN_MATCH` verdict means "we recognized this schema"; a `SIMULATION` verdict means "we executed the consuming transaction against a fork"; a `HEURISTIC` verdict means "we inferred from field structure." Callers can decide how much to trust each.

**`classification`** separates protocol identity from intent. A message can be Seaport (protocol) with order intent — two orthogonal labels that are both useful independently.

**`asset_impact`** is structured, not a human string. Each entry names the asset, the amount, the spender, and the direction. The `amount_display` string is for UI; the `amount` field is for programmatic use.

**`consuming_contracts`** addresses the hardest problem honestly: it returns the inferred set of contracts that would accept this signature, with a confidence level and the basis for the inference. It does not claim certainty it cannot have.

**`context.submission_tx`** is optional. When supplied and the service supports it, the `verdict.basis` can be `SIMULATION` rather than `PATTERN_MATCH`, giving higher fidelity at the cost of requiring the caller to know the downstream transaction in advance.
