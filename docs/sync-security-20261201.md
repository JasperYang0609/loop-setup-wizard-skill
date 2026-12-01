# Source synchronization security delta — 2026-12-01

Scope: instructions and deterministic content validation only. The existing Q3, high-risk human approval, tool whitelist, four-block output and stop/escalation contracts remain intact.

Baseline: existing SKILL.md safety requirements and scripts/post_run_check.py.
Affected controls: A03/A08 source integrity; A06 bounded loop design; A10 missing runtime evidence fails closed.
Verification: post_run_check.py checks original invariants plus all seven operational contracts, draft-only claims and approval preservation. Mutation tests remove a contract or approval statement and must fail. No credentials, user records, runtime configuration, scheduler or new dependency is included.
Rollback: previous main commit 9104e836240f8236f5a64bf375817944b7b2d0c1; revert this scoped commit. No installed/runtime changes are made by this source sync.
