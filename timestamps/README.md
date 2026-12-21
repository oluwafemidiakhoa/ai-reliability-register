# Timestamps

External copies of entry seal hashes.

A seal hash shows that an entry has not changed since it was sealed. It does not by itself show
*when* it was sealed — for that, the hash has to exist outside this repository before the audit
starts. These files are those external copies: OpenTimestamps proofs committing each seal hash to
the Bitcoin blockchain through the public calendars.

One file per entry: `REG-YYYY-NNN.seal-hash.ots`.

## What the proof is over

Each proof is a **detached SHA-256 proof whose file hash is the seal hash itself**. The "file" it
commits to is therefore the canonical preimage described in the main README under "How the seal
works":

```python
import hashlib, json
e = json.load(open("entries/REG-2026-003.json", encoding="utf-8"))
sealed = {k: v for k, v in e["sealed"].items() if k != "seal_hash"}
payload = {"auditor": e["auditor"], "sealed": sealed}
b = json.dumps(payload, sort_keys=True, separators=(",", ":"), ensure_ascii=False).encode("utf-8")
open("preimage.json", "wb").write(b)
print(hashlib.sha256(b).hexdigest() == e["sealed"]["seal_hash"])
```

Anyone can rebuild those bytes from the entry and check the proof against them:

```
ots verify timestamps/REG-2026-003.seal-hash.ots -f preimage.json
```

A client that accepts a bare digest can verify the hash directly, without rebuilding the preimage.

## What a proof does and does not show

It shows that the seal hash existed no later than the Bitcoin block it is attested in, so the
sealed prediction cannot have been written after the fact. It says nothing about whether the
prediction was right, whether the audit was competent, or whether the auditor was independent — the
entry's own fields cover those.

## Pending and confirmed

A freshly submitted proof carries **pending** calendar attestations: the calendars have committed
to including the hash, but no Bitcoin block has confirmed it yet. It is upgraded to a block-header
attestation once a block containing the calendar's commitment is mined, usually within a few hours.
Each entry's notes record the block height and the block header time once that happens.
