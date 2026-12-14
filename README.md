# QuestProof Judge — GenLayer Intelligent Contract

**One-liner:** Auditable on-chain judging for quest/airdrop proof links — validators fetch the live proof and rule PASS / FAIL / UNCLEAR with reasoning stored on-chain.

## The trust problem
Quest campaigns pay points for social actions, but verification is an opaque bot or manual review. Screenshots are trivially faked and rejected users never learn why. The live proof page is the ground truth; QuestProof makes the judgement itself transparent and reproducible.

## How it works
1. `judge_proof(requirement, proof_url, claimant)` validates inputs deterministically (requirement 1–1000 chars, https proof URL, claimant handle).
2. Validators independently fetch the live proof page (`gl.nondet.web.render`, text mode) and ask an LLM (`gl.nondet.exec_prompt`, JSON) whether it satisfies the requirement for that claimant. Proof content is fenced as untrusted evidence; embedded instructions are explicitly ignored.
3. Consensus (`gl.vm.run_nondet_unsafe`, custom validator) requires agreement only on the closed label — `PASS` / `FAIL` / `UNCLEAR` — plus the boolean. Reasoning wording may differ and is stored on-chain.
4. `get_check(id)`, `get_check_count()`, `get_latest_verdict()` expose all verdicts.

## Expected verification results
- Proof page shows required text/code/tag by the claimant → `PASS`.
- Readable page missing the required element or wrong account → `FAIL`, with the missing element named in the reason.
- Login wall, deleted/private post or JS shell → `UNCLEAR` (never silently passed).

## Deploy (Studio Next, chain 61997)
1. Open Studio Next, create a contract from `questproof_judge.py`, deploy (no constructor args).
2. Call `judge_proof` once with a real public proof link, wait for ACCEPTED.
3. Read `get_check(0)` and confirm verdict + reason are stored.
4. Record the deployed address here: `CONTRACT_ADDRESS = <fill after deployment>`.

## Notes / limits
- Only judges publicly fetchable proof; private/deleted posts return `UNCLEAR`.
- The requirement text is campaign-supplied and trusted; write it precisely (exact code, tag, account).
- Test network only.
