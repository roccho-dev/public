# Gen2 ChatGPT Handoff Bundle 260620

This GitHub-backed bundle is a temporary SSOT transport surface for ChatGPT when Project Source file upload is unavailable.

Rules: do not treat this as semantic approval, completion approval, merge approval, or canonical write approval. Gen1 still owns review/readback gates.

## Files SHA256
```text
db208517cca5829c1a737a83e0bf501c669e4a46137fdec9b3626af1c1b3ab85  files/260620_GEN2_SPLIT_BACKGROUND.md
6bca165f191c91a79b91f9c4341cef39292e1614f6430b808720f038d07490af  files/260620_GEN2_SPLIT_context-packet.impl-review.json
a4f91d97880affd6f3b70d4cdfe6ea0a1b363a166bf57640e8bcb0fccbb6d658  files/260620_GEN2_SPLIT_context-packet.impl-work.json
7be48cc34f9f0b5e0e9064496579bda9cd81711e018662413121b14cc78a253f  files/260620_GEN2_SPLIT_DOD.md
8b8b7a4749d7d35090418412e1ee3c62b3acd3a00baf43c6e26758208813eb95  files/260620_GEN2_SPLIT_HANDOFF_MANIFEST.json
c98a3c8b99e7b7e52b3f757c6c53359ce9578b73c6f3a4d3c0d28670d4e37c63  files/260620_GEN2_SPLIT_INDEX.md
0b2672fd5451b572cfa602cc906fe17dabeb30f2b4fd6c5c28269d1b8e0a3ab5  files/260620_GEN2_SPLIT_POLICY_ENTRY_REFS.json
37fc07663bb02663711e7c293ec58e0cdba678657c67f930cbf68472637d8db4  files/260620_GEN2_SPLIT_purpose_lineage.json
7454b669d16963325a0aaa376894e11bdf06d61c89dca019780770b766d76346  files/260620_GEN2_SPLIT_REQUEST.impl-review.md
786548cbc715da4aa9a398781a87cb016594ae3c02f6fd9c2546fc7914ba7d11  files/260620_GEN2_SPLIT_REQUEST.impl-work.md
8c877436b57d074d6df82b06e5c0f89ef3a22237467842cb33adecf850b5523a  files/260620_GEN2_SPLIT_SNAPSHOT_MANIFEST.md
c6c4ff466b62bf2ea4b858c57ac210f85623c9ed03de7e2a3308435d641e16d9  files/output-contract/260620_GEN2_SPLIT_EXPECTED_OUTPUT_CONTRACT.impl-review.md
17d7f0cd941a8460a257b402f6dd4e426e6736d1e5431b31d482582107be0ea0  files/output-contract/260620_GEN2_SPLIT_EXPECTED_OUTPUT_CONTRACT.impl-work.md
```


## FILE: files/260620_GEN2_SPLIT_BACKGROUND.md
```markdown
# Background

Gen1 must manage distinct ChatGPT Gen2 work and review threads. This packet proves the handoff shape: `impl-work` and `impl-review` are separate `role.chatgpt.thread` actors with distinct actorIds and canonical `threadFunction` values.

```

## FILE: files/260620_GEN2_SPLIT_context-packet.impl-review.json
```json
{
   "allowedActions" : [
      "read listed sources",
      "review impl-work artifact",
      "return PASS/BLOCK with evidence",
      "report BLOCK with evidence"
   ],
   "childActor" : {
      "actorId" : "actor.gen2.chatgpt.impl-review.260620",
      "actorRole" : "childActor",
      "roleId" : "role.chatgpt.thread"
   },
   "commandRef" : {
      "claimPath" : "claims/impl-review-260620.jsonl",
      "commandBoardPath" : "boards/impl-review-260620.jsonl",
      "commandId" : "cmd-gen2-impl-review-260620"
   },
   "completionContract" : {
      "approvalRequired" : true,
      "claimKind" : "claim.implReview.v1",
      "criteriaRequired" : true,
      "verdicts" : [
         "impl-review-pass",
         "impl-review-reject",
         "BLOCK"
      ]
   },
   "contextPacketId" : "ctx-gen1-to-gen2-impl-review-260620",
   "createdAt" : "2026-06-20T00:00:00+09:00",
   "currentState" : "Two-thread ChatGPT Gen2 proof packet generated locally; not a live ChatGPT result and not approval.",
   "escalationPolicy" : {
      "missingSource" : "return blockerClass=context-missing"
   },
   "eventLogPath" : "events/impl-review-260620.jsonl",
   "exitCriteria" : [
      "GEN2_IMPL_REVIEW_READBACK.json produced",
      "IMPL_REVIEW_VERDICT.md produced or blocker returned with evidence"
   ],
   "forbiddenActions" : [
      "implementation work",
      "merge-work",
      "canonical write",
      "ssot direct edit",
      "self-review",
      "completion approval",
      "Gen0 direct command bypass"
   ],
   "goalState" : "Review the impl-work artifact against fixed source/policy refs and return PASS/BLOCK without editing implementation or claiming merge/completion approval.",
   "knownFacts" : [
      "This actor is impl-review only",
      "The impl-work actor is distinct and must not self-review",
      "Project Source/readback is transport evidence only"
   ],
   "mustReadArtifacts" : [
      "HANDOFF_MANIFEST.json",
      "context-packet.impl-review.json",
      "POLICY_ENTRY_REFS.json",
      "REQUEST.impl-review.md",
      "BACKGROUND.md",
      "purpose_lineage.json",
      "DOD.md",
      "SNAPSHOT_MANIFEST.md",
      "output-contract/EXPECTED_OUTPUT_CONTRACT.impl-review.md",
      "GEN2_IMPL_WORK_OUTPUT/"
   ],
   "openQuestions" : [],
   "parentActor" : {
      "actorId" : "actor.gen1.codex.bohr",
      "actorRole" : "parentActor",
      "roleId" : "role.rootCoordinator"
   },
   "redactions" : [],
   "relationship" : "parent-to-child",
   "roleBinding" : {
      "actorId" : "actor.gen2.chatgpt.impl-review.260620",
      "claimPath" : "claims/impl-review-260620.jsonl",
      "compiledRoleContractRef" : "projections/compiled-role-contracts/role-implReviewer.json",
      "eventLogPath" : "events/impl-review-260620.jsonl",
      "parentActorId" : "actor.gen1.codex.bohr",
      "roleBindingId" : "role-binding-gen2-chatgpt-impl-review-260620",
      "roleId" : "role.chatgpt.thread",
      "roleProfileRef" : "role-profiles/impl-reviewer.json",
      "threadFunction" : "impl-review"
   },
   "runtimeCapabilities" : [],
   "scope" : {
      "localWorktree" : "/home/nixos/work/gen2-chatgpt-two-thread-packet-proof-260620",
      "remoteSsot" : "none; packet is local proof artifact"
   },
   "sourceRefs" : [
      {
         "kind" : "policy-entry",
         "path" : "POLICY_ENTRY_REFS.json",
         "purpose" : "verify immutable policy source before normal work",
         "ref" : "fixed policyEntryRef + digest list"
      },
      {
         "kind" : "handoff-manifest",
         "path" : "HANDOFF_MANIFEST.json",
         "purpose" : "verify package type, payloads, source identity, expected outputs, and authority flags",
         "ref" : "handoff.package.v1"
      },
      {
         "kind" : "request",
         "path" : "REQUEST.impl-review.md",
         "purpose" : "know review-only task and no-work boundary",
         "ref" : "impl-review request"
      },
      {
         "kind" : "impl-work-artifact",
         "path" : "GEN2_IMPL_WORK_OUTPUT/",
         "purpose" : "review the actual work, not the reviewer summary",
         "ref" : "impl-work returned artifact and RUN_REPORT"
      },
      {
         "kind" : "snapshot-manifest",
         "path" : "SNAPSHOT_MANIFEST.md",
         "purpose" : "verify sourceHead, archiveMethod, requestEntrypoint, and uncommitted-change boundary",
         "ref" : "policy/source snapshot"
      },
      {
         "kind" : "purpose-lineage",
         "path" : "purpose_lineage.json",
         "purpose" : "judge purpose contribution, not only local correctness",
         "ref" : "purpose.lineage.v1"
      },
      {
         "kind" : "dod",
         "path" : "DOD.md",
         "purpose" : "know done criteria, evidence requirements, and approval boundary",
         "ref" : "completion contract"
      },
      {
         "kind" : "expected-output-contract",
         "path" : "output-contract/EXPECTED_OUTPUT_CONTRACT.impl-review.md",
         "purpose" : "know required PASS/BLOCK artifact and ceiling",
         "ref" : "impl-review return contract"
      }
   ],
   "transportPolicy" : {
      "base64FallbackForbidden" : true,
      "inlineSourceForbidden" : true,
      "projectSourceReadbackRequired" : true
   }
}

```

## FILE: files/260620_GEN2_SPLIT_context-packet.impl-work.json
```json
{
   "allowedActions" : [
      "read listed sources",
      "produce implementation/work artifact",
      "produce RUN_REPORT",
      "report BLOCK with evidence"
   ],
   "childActor" : {
      "actorId" : "actor.gen2.chatgpt.impl-work.260620",
      "actorRole" : "childActor",
      "roleId" : "role.chatgpt.thread"
   },
   "commandRef" : {
      "claimPath" : "claims/impl-work-260620.jsonl",
      "commandBoardPath" : "boards/impl-work-260620.jsonl",
      "commandId" : "cmd-gen2-impl-work-260620"
   },
   "completionContract" : {
      "approvalActor" : "actor.gen2.chatgpt.impl-review.260620",
      "approvalRequired" : true,
      "claimKind" : "claim.implWork.v1",
      "criteriaRequired" : true
   },
   "contextPacketId" : "ctx-gen1-to-gen2-impl-work-260620",
   "createdAt" : "2026-06-20T00:00:00+09:00",
   "currentState" : "Two-thread ChatGPT Gen2 proof packet generated locally; not a live ChatGPT result and not approval.",
   "escalationPolicy" : {
      "missingSource" : "return blockerClass=context-missing"
   },
   "eventLogPath" : "events/impl-work-260620.jsonl",
   "exitCriteria" : [
      "GEN2_IMPL_WORK_READBACK.json produced",
      "IMPL_WORK_REPORT.md produced or blocker returned with evidence"
   ],
   "forbiddenActions" : [
      "impl-review-pass",
      "merge-review-pass",
      "completion approval",
      "canonical write",
      "ssot direct edit",
      "self-review",
      "Gen0 direct command bypass"
   ],
   "goalState" : "Produce the requested implementation/work artifact from fixed source and policy refs without claiming review or approval.",
   "knownFacts" : [
      "This actor is impl-work only",
      "A separate impl-review actor must review this work",
      "Project Source/readback is transport evidence only"
   ],
   "mustReadArtifacts" : [
      "HANDOFF_MANIFEST.json",
      "context-packet.impl-work.json",
      "POLICY_ENTRY_REFS.json",
      "REQUEST.impl-work.md",
      "BACKGROUND.md",
      "purpose_lineage.json",
      "DOD.md",
      "SNAPSHOT_MANIFEST.md",
      "output-contract/EXPECTED_OUTPUT_CONTRACT.impl-work.md"
   ],
   "openQuestions" : [],
   "parentActor" : {
      "actorId" : "actor.gen1.codex.bohr",
      "actorRole" : "parentActor",
      "roleId" : "role.rootCoordinator"
   },
   "redactions" : [],
   "relationship" : "parent-to-child",
   "roleBinding" : {
      "actorId" : "actor.gen2.chatgpt.impl-work.260620",
      "claimPath" : "claims/impl-work-260620.jsonl",
      "compiledRoleContractRef" : "projections/compiled-role-contracts/role-implWorker.json",
      "eventLogPath" : "events/impl-work-260620.jsonl",
      "parentActorId" : "actor.gen1.codex.bohr",
      "roleBindingId" : "role-binding-gen2-chatgpt-impl-work-260620",
      "roleId" : "role.chatgpt.thread",
      "roleProfileRef" : "role-profiles/impl-worker.json",
      "threadFunction" : "impl-work"
   },
   "runtimeCapabilities" : [],
   "scope" : {
      "localWorktree" : "/home/nixos/work/gen2-chatgpt-two-thread-packet-proof-260620",
      "remoteSsot" : "none; packet is local proof artifact"
   },
   "sourceRefs" : [
      {
         "kind" : "policy-entry",
         "path" : "POLICY_ENTRY_REFS.json",
         "purpose" : "verify immutable policy source before normal work",
         "ref" : "fixed policyEntryRef + digest list"
      },
      {
         "kind" : "handoff-manifest",
         "path" : "HANDOFF_MANIFEST.json",
         "purpose" : "verify package type, payloads, source identity, expected outputs, and authority flags",
         "ref" : "handoff.package.v1"
      },
      {
         "kind" : "request",
         "path" : "REQUEST.impl-work.md",
         "purpose" : "know work-only task and no-review boundary",
         "ref" : "impl-work request"
      },
      {
         "kind" : "snapshot-manifest",
         "path" : "SNAPSHOT_MANIFEST.md",
         "purpose" : "verify sourceHead, archiveMethod, requestEntrypoint, and uncommitted-change boundary",
         "ref" : "policy/source snapshot"
      },
      {
         "kind" : "purpose-lineage",
         "path" : "purpose_lineage.json",
         "purpose" : "preserve all known purpose generations and non-goals",
         "ref" : "purpose.lineage.v1"
      },
      {
         "kind" : "dod",
         "path" : "DOD.md",
         "purpose" : "know done criteria, evidence requirements, and approval boundary",
         "ref" : "completion contract"
      },
      {
         "kind" : "expected-output-contract",
         "path" : "output-contract/EXPECTED_OUTPUT_CONTRACT.impl-work.md",
         "purpose" : "know required work artifacts and PASS/BLOCK ceiling",
         "ref" : "impl-work return contract"
      }
   ],
   "transportPolicy" : {
      "base64FallbackForbidden" : true,
      "inlineSourceForbidden" : true,
      "projectSourceReadbackRequired" : true
   }
}

```

## FILE: files/260620_GEN2_SPLIT_DOD.md
```markdown
# Definition Of Done

- impl-work and impl-review have distinct actorIds.
- Both actors use roleId `role.chatgpt.thread`.
- threadFunction values are canonical: `impl-work` and `impl-review`.
- impl-review has explicit impl-work artifact input.
- Neither actor may claim completion approval, canonical write, or merge approval.

```

## FILE: files/260620_GEN2_SPLIT_HANDOFF_MANIFEST.json
```json
{
   "authorityFlags" : {
      "canonicalWriteApproval" : false,
      "completionApproval" : false,
      "routeDecision" : false,
      "semanticApproval" : false
   },
   "container" : {
      "externalDigestRef" : "SNAPSHOT_MANIFEST.md",
      "kind" : "loose-files",
      "path" : "/home/nixos/work/gen2-chatgpt-two-thread-packet-proof-260620"
   },
   "createdAt" : "2026-06-20T00:00:00+09:00",
   "entrypoints" : {
      "background" : "BACKGROUND.md",
      "index" : "INDEX.md",
      "manifest" : "HANDOFF_MANIFEST.json",
      "requestImplReview" : "REQUEST.impl-review.md",
      "requestImplWork" : "REQUEST.impl-work.md",
      "snapshot" : "SNAPSHOT_MANIFEST.md"
   },
   "expectedOutputs" : [
      {
         "description" : "impl-work first reply readback",
         "path" : "GEN2_IMPL_WORK_READBACK.json",
         "required" : true,
         "threadFunction" : "impl-work"
      },
      {
         "description" : "impl-work artifact/report or BLOCK",
         "path" : "IMPL_WORK_REPORT.md",
         "required" : true,
         "threadFunction" : "impl-work"
      },
      {
         "description" : "impl-review first reply readback",
         "path" : "GEN2_IMPL_REVIEW_READBACK.json",
         "required" : true,
         "threadFunction" : "impl-review"
      },
      {
         "description" : "impl-review PASS/BLOCK verdict with evidence",
         "path" : "IMPL_REVIEW_VERDICT.md",
         "required" : true,
         "threadFunction" : "impl-review"
      }
   ],
   "expectedReadback" : [
      {
         "file" : "REQUEST.impl-work.md",
         "marker" : "gen2-impl-work-260620",
         "minimumIntervalSeconds" : 0,
         "threadFunction" : "impl-work"
      },
      {
         "file" : "REQUEST.impl-review.md",
         "marker" : "gen2-impl-review-260620",
         "minimumIntervalSeconds" : 0,
         "threadFunction" : "impl-review"
      },
      {
         "file" : "POLICY_ENTRY_REFS.json",
         "marker" : "334997669f1889a8e2658730c616d2d4510d4536",
         "minimumIntervalSeconds" : 0
      }
   ],
   "kind" : "handoff.package.v1",
   "packageId" : "gen2-chatgpt-handoff-260620",
   "packageType" : "project-request",
   "payloads" : [
      {
         "kind" : "request",
         "path" : "REQUEST.impl-work.md",
         "required" : true,
         "sha256" : "786548cbc715da4aa9a398781a87cb016594ae3c02f6fd9c2546fc7914ba7d11",
         "targetThreadFunction" : "impl-work"
      },
      {
         "kind" : "request",
         "path" : "REQUEST.impl-review.md",
         "required" : true,
         "sha256" : "7454b669d16963325a0aaa376894e11bdf06d61c89dca019780770b766d76346",
         "targetThreadFunction" : "impl-review"
      },
      {
         "kind" : "background",
         "path" : "BACKGROUND.md",
         "required" : true,
         "sha256" : "db208517cca5829c1a737a83e0bf501c669e4a46137fdec9b3626af1c1b3ab85"
      },
      {
         "kind" : "purpose-lineage",
         "path" : "purpose_lineage.json",
         "required" : true,
         "sha256" : "37fc07663bb02663711e7c293ec58e0cdba678657c67f930cbf68472637d8db4"
      },
      {
         "kind" : "definition-of-done",
         "path" : "DOD.md",
         "required" : true,
         "sha256" : "7be48cc34f9f0b5e0e9064496579bda9cd81711e018662413121b14cc78a253f"
      },
      {
         "kind" : "policy-entry-refs",
         "path" : "POLICY_ENTRY_REFS.json",
         "required" : true,
         "sha256" : "0b2672fd5451b572cfa602cc906fe17dabeb30f2b4fd6c5c28269d1b8e0a3ab5"
      },
      {
         "kind" : "context-packet",
         "path" : "context-packet.impl-work.json",
         "required" : true,
         "sha256" : "a4f91d97880affd6f3b70d4cdfe6ea0a1b363a166bf57640e8bcb0fccbb6d658",
         "targetThreadFunction" : "impl-work"
      },
      {
         "kind" : "context-packet",
         "path" : "context-packet.impl-review.json",
         "required" : true,
         "sha256" : "6bca165f191c91a79b91f9c4341cef39292e1614f6430b808720f038d07490af",
         "targetThreadFunction" : "impl-review"
      },
      {
         "kind" : "expected-output-contract",
         "path" : "output-contract/EXPECTED_OUTPUT_CONTRACT.impl-work.md",
         "required" : true,
         "sha256" : "17d7f0cd941a8460a257b402f6dd4e426e6736d1e5431b31d482582107be0ea0",
         "targetThreadFunction" : "impl-work"
      },
      {
         "kind" : "expected-output-contract",
         "path" : "output-contract/EXPECTED_OUTPUT_CONTRACT.impl-review.md",
         "required" : true,
         "sha256" : "c6c4ff466b62bf2ea4b858c57ac210f85623c9ed03de7e2a3308435d641e16d9",
         "targetThreadFunction" : "impl-review"
      }
   ],
   "producer" : {
      "actorId" : "actor.gen1.codex.bohr",
      "actorRole" : "parentActor",
      "roleId" : "role.rootCoordinator"
   },
   "separationOfDuty" : {
      "gen0DirectGen2CommandAllowed" : false,
      "implReviewRequiresImplWorkArtifact" : true,
      "sameActorMayDoImplWorkAndImplReview" : false
   },
   "sourceIdentities" : [
      {
         "baseHead" : "334997669f1889a8e2658730c616d2d4510d4536",
         "baseRef" : "rev:334997669f1889a8e2658730c616d2d4510d4536",
         "repoId" : "policy",
         "repoPath" : "/home/nixos/work/policy-understand-gen-handoff-260620",
         "role" : "source"
      },
      {
         "candidateHead" : "6b258f44e7357e84ead47a09cab37933f6dd52c4",
         "candidateRef" : "proposal/gen2-handoff-helper-260620",
         "repoId" : "ops",
         "repoPath" : "/home/nixos/work/ops-gen2-handoff-helper-260620",
         "role" : "candidate"
      },
      {
         "candidateHead" : "d18096ea1c37af20e458a3620f7797ef1f19adcb",
         "candidateRef" : "proposal/gen2-handoff-evidence-260620",
         "repoId" : "adrs",
         "repoPath" : "/home/nixos/work/adrs-gen2-handoff-evidence-260620",
         "role" : "evidence"
      }
   ],
   "target" : {
      "actorId" : "actor.chatgpt.project.threads.260620",
      "actorRole" : "childActor",
      "roleId" : "role.chatgpt.thread"
   },
   "threadBindings" : [
      {
         "actorId" : "actor.gen2.chatgpt.impl-work.260620",
         "actorRole" : "childActor",
         "contextPacket" : "context-packet.impl-work.json",
         "expectedOutputContract" : "output-contract/EXPECTED_OUTPUT_CONTRACT.impl-work.md",
         "parentActorId" : "actor.gen1.codex.bohr",
         "request" : "REQUEST.impl-work.md",
         "roleId" : "role.chatgpt.thread",
         "threadFunction" : "impl-work"
      },
      {
         "actorId" : "actor.gen2.chatgpt.impl-review.260620",
         "actorRole" : "childActor",
         "contextPacket" : "context-packet.impl-review.json",
         "expectedOutputContract" : "output-contract/EXPECTED_OUTPUT_CONTRACT.impl-review.md",
         "parentActorId" : "actor.gen1.codex.bohr",
         "request" : "REQUEST.impl-review.md",
         "requiresInput" : "GEN2_IMPL_WORK_OUTPUT/",
         "roleId" : "role.chatgpt.thread",
         "threadFunction" : "impl-review"
      }
   ]
}

```

## FILE: files/260620_GEN2_SPLIT_INDEX.md
```markdown
# Index

For impl-work: read `HANDOFF_MANIFEST.json`, `context-packet.impl-work.json`, `POLICY_ENTRY_REFS.json`, `REQUEST.impl-work.md`, `BACKGROUND.md`, `purpose_lineage.json`, `DOD.md`, `SNAPSHOT_MANIFEST.md`, and `output-contract/EXPECTED_OUTPUT_CONTRACT.impl-work.md`.

For impl-review: read `HANDOFF_MANIFEST.json`, `context-packet.impl-review.json`, `POLICY_ENTRY_REFS.json`, `REQUEST.impl-review.md`, `BACKGROUND.md`, `purpose_lineage.json`, `DOD.md`, `SNAPSHOT_MANIFEST.md`, `output-contract/EXPECTED_OUTPUT_CONTRACT.impl-review.md`, and `GEN2_IMPL_WORK_OUTPUT/`.

```

## FILE: files/260620_GEN2_SPLIT_POLICY_ENTRY_REFS.json
```json
{
   "kind" : "policy.entry.refs.v1",
   "policyHead" : "334997669f1889a8e2658730c616d2d4510d4536",
   "refs" : {
      "completion-reporting-criteria" : {
         "ref" : "git+ssh://100.124.250.91/home/nixos/repos/policy.git?rev=334997669f1889a8e2658730c616d2d4510d4536&dir=packages/completion-reporting-criteria#policy",
         "sha256" : "1b88a9c788473a64d9969a3056b8c7db3a39b730c36c2b20a4c720564d777617"
      },
      "policy-creation" : {
         "ref" : "git+ssh://100.124.250.91/home/nixos/repos/policy.git?rev=334997669f1889a8e2658730c616d2d4510d4536&dir=packages/policy-creation#policy",
         "sha256" : "cf38c99b0795b2c7674fd664d60fbc510c8cb98b77131dbfe0f81dc196be4473"
      },
      "ssot-package-in-instance-use" : {
         "ref" : "git+ssh://100.124.250.91/home/nixos/repos/policy.git?rev=334997669f1889a8e2658730c616d2d4510d4536&dir=packages/ssot-package-in-instance-use#policy",
         "sha256" : "e634ef32591d1d1ae3a65e614b32ede8c6895e47c07a08a3ef45c0603fd12217"
      }
   }
}

```

## FILE: files/260620_GEN2_SPLIT_purpose_lineage.json
```json
{
   "immediate" : "Prove Gen1 can hand work and review to distinct Gen2 ChatGPT threads",
   "kind" : "purpose.lineage.v1",
   "meta10" : "Under corporate-sale assumption, delegation and review evidence are auditable from SSOT proposals",
   "parent" : "Make delegation reproducible without private chat memory",
   "top" : "Preserve operation when prior context is unavailable"
}

```

## FILE: files/260620_GEN2_SPLIT_REQUEST.impl-review.md
```markdown
# Request: impl-review

Marker: gen2-impl-review-260620.

You are the Gen2 ChatGPT `impl-review` thread. Read this packet and the impl-work output. Return the required first readback before normal review. Then return PASS/BLOCK with evidence. You must not edit implementation, perform merge-work, write SSOT, or claim completion approval.

```

## FILE: files/260620_GEN2_SPLIT_REQUEST.impl-work.md
```markdown
# Request: impl-work

Marker: gen2-impl-work-260620.

You are the Gen2 ChatGPT `impl-work` thread. Read this packet and return the required first readback before doing normal work. Then produce the requested implementation/work artifact or return BLOCK with evidence. You must not review, approve, merge, write SSOT, or claim completion approval.

```

## FILE: files/260620_GEN2_SPLIT_SNAPSHOT_MANIFEST.md
```markdown
sourceHead: ops=6b258f44e7357e84ead47a09cab37933f6dd52c4 adrs=d18096ea1c37af20e458a3620f7797ef1f19adcb policy=334997669f1889a8e2658730c616d2d4510d4536
archiveMethod: local-directory-copy-from-proposal-template
includesUncommittedChanges:false
requestEntrypoint: REQUEST.impl-work.md and REQUEST.impl-review.md

- `BACKGROUND.md` 250 bytes sha256:db208517cca5829c1a737a83e0bf501c669e4a46137fdec9b3626af1c1b3ab85
- `DOD.md` 328 bytes sha256:7be48cc34f9f0b5e0e9064496579bda9cd81711e018662413121b14cc78a253f
- `GEN2_HANDOFF_BUNDLE_SPEC.md` 3710 bytes sha256:3885ace723b29c100621fdd32465849e3a27142bb3ca58d6b599e16d4718e08a
- `GEN2_IMPL_WORK_OUTPUT/README.md` 305 bytes sha256:2a58c02d55cb5c179a1651e3c17830c565fa53d2f8f7a7c9a884e90caa271b6b
- `HANDOFF_MANIFEST.json` 7034 bytes sha256:8b8b7a4749d7d35090418412e1ee3c62b3acd3a00baf43c6e26758208813eb95
- `INDEX.md` 572 bytes sha256:c98a3c8b99e7b7e52b3f757c6c53359ce9578b73c6f3a4d3c0d28670d4e37c63
- `POLICY_ENTRY_REFS.json` 1008 bytes sha256:0b2672fd5451b572cfa602cc906fe17dabeb30f2b4fd6c5c28269d1b8e0a3ab5
- `PROJECT_SOURCE_UPLOAD_PLAN.md` 555 bytes sha256:c34f92561dae93465f24cc28878107c901710e03d2853d2ceb7a8299bf4b03da
- `REQUEST.impl-review.md` 339 bytes sha256:7454b669d16963325a0aaa376894e11bdf06d61c89dca019780770b766d76346
- `REQUEST.impl-work.md` 347 bytes sha256:786548cbc715da4aa9a398781a87cb016594ae3c02f6fd9c2546fc7914ba7d11
- `TEMPLATE_README.md` 5507 bytes sha256:97ec1357f7391f0d145103956f66fac9e60c4cf12b2f1d6ea08fb3000a764efa
- `context-packet.impl-review.json` 5235 bytes sha256:6bca165f191c91a79b91f9c4341cef39292e1614f6430b808720f038d07490af
- `context-packet.impl-work.json` 4843 bytes sha256:a4f91d97880affd6f3b70d4cdfe6ea0a1b363a166bf57640e8bcb0fccbb6d658
- `output-contract/EXPECTED_OUTPUT_CONTRACT.impl-review.md` 622 bytes sha256:c6c4ff466b62bf2ea4b858c57ac210f85623c9ed03de7e2a3308435d641e16d9
- `output-contract/EXPECTED_OUTPUT_CONTRACT.impl-work.md` 558 bytes sha256:17d7f0cd941a8460a257b402f6dd4e426e6736d1e5431b31d482582107be0ea0
- `purpose_lineage.json` 382 bytes sha256:37fc07663bb02663711e7c293ec58e0cdba678657c67f930cbf68472637d8db4

```

## FILE: files/output-contract/260620_GEN2_SPLIT_EXPECTED_OUTPUT_CONTRACT.impl-review.md
```markdown
# Expected Output Contract: impl-review

Required first readback:

- `contextPacketId`
- `actorId`
- `roleId: role.chatgpt.thread`
- `threadFunction: impl-review`
- fixed policy refs and rendered digests read
- source refs read
- impl-work artifact source read
- forbidden actions understood

Required final artifact:

- `GEN2_IMPL_REVIEW_READBACK.json`
- `IMPL_REVIEW_VERDICT.md`
- PASS/BLOCK table with evidence refs
- authority boundary check
- proof quality check
- remaining blockers

Ceiling: impl-review cannot edit implementation, perform merge-work, approve canonical merge, or claim overall completion approval.

```

## FILE: files/output-contract/260620_GEN2_SPLIT_EXPECTED_OUTPUT_CONTRACT.impl-work.md
```markdown
# Expected Output Contract: impl-work

Required first readback:

- `contextPacketId`
- `actorId`
- `roleId: role.chatgpt.thread`
- `threadFunction: impl-work`
- fixed policy refs and rendered digests read
- source refs read
- forbidden actions understood
- expected output artifacts

Required final artifact:

- `GEN2_IMPL_WORK_READBACK.json`
- `IMPL_WORK_REPORT.md`
- changed artifact, patch, or explicit BLOCK evidence
- residual risks

Ceiling: impl-work cannot issue impl-review-pass, merge-review-pass, completion approval, or canonical write approval.

```

## FILE: files.sha256
```text
db208517cca5829c1a737a83e0bf501c669e4a46137fdec9b3626af1c1b3ab85  files/260620_GEN2_SPLIT_BACKGROUND.md
6bca165f191c91a79b91f9c4341cef39292e1614f6430b808720f038d07490af  files/260620_GEN2_SPLIT_context-packet.impl-review.json
a4f91d97880affd6f3b70d4cdfe6ea0a1b363a166bf57640e8bcb0fccbb6d658  files/260620_GEN2_SPLIT_context-packet.impl-work.json
7be48cc34f9f0b5e0e9064496579bda9cd81711e018662413121b14cc78a253f  files/260620_GEN2_SPLIT_DOD.md
8b8b7a4749d7d35090418412e1ee3c62b3acd3a00baf43c6e26758208813eb95  files/260620_GEN2_SPLIT_HANDOFF_MANIFEST.json
c98a3c8b99e7b7e52b3f757c6c53359ce9578b73c6f3a4d3c0d28670d4e37c63  files/260620_GEN2_SPLIT_INDEX.md
0b2672fd5451b572cfa602cc906fe17dabeb30f2b4fd6c5c28269d1b8e0a3ab5  files/260620_GEN2_SPLIT_POLICY_ENTRY_REFS.json
37fc07663bb02663711e7c293ec58e0cdba678657c67f930cbf68472637d8db4  files/260620_GEN2_SPLIT_purpose_lineage.json
7454b669d16963325a0aaa376894e11bdf06d61c89dca019780770b766d76346  files/260620_GEN2_SPLIT_REQUEST.impl-review.md
786548cbc715da4aa9a398781a87cb016594ae3c02f6fd9c2546fc7914ba7d11  files/260620_GEN2_SPLIT_REQUEST.impl-work.md
8c877436b57d074d6df82b06e5c0f89ef3a22237467842cb33adecf850b5523a  files/260620_GEN2_SPLIT_SNAPSHOT_MANIFEST.md
c6c4ff466b62bf2ea4b858c57ac210f85623c9ed03de7e2a3308435d641e16d9  files/output-contract/260620_GEN2_SPLIT_EXPECTED_OUTPUT_CONTRACT.impl-review.md
17d7f0cd941a8460a257b402f6dd4e426e6736d1e5431b31d482582107be0ea0  files/output-contract/260620_GEN2_SPLIT_EXPECTED_OUTPUT_CONTRACT.impl-work.md

```

## FILE: MANIFEST.json
```json
{
  "kind": "manualProjectSourceUploadKit.v1",
  "createdAt": "2026-06-20T11:53:07Z",
  "targetProjectUrl": "https://chatgpt.com/g/g-p-6a3484c5583881918758f110063340d9/project",
  "targetProjectNameObserved": "remove-policy",
  "sourceDirectory": "/home/nixos/work/gen2-chatgpt-two-thread-packet-proof-260620/project-source-upload-260620-gen2-split",
  "fileCount": 13,
  "hashFile": "files.sha256",
  "policyStatus": "PASS",
  "packetStatus": "PASS",
  "transportStatus": "PENDING_USER_PROVIDED_PROJECT_SOURCE_SURFACE",
  "forbiddenFallbacks": ["inline-source-body", "thread-attachment", "base64"],
  "nextThreadFunction": "impl-work"
}

```

## FILE: prompts/IMPL_REVIEW_INITIAL_PROMPT_TEMPLATE.md
```markdown
You are Gen2 ChatGPT impl-review.

Use only the uploaded Project Source packet and the uploaded GEN2_IMPL_WORK_OUTPUT from the separate impl-work actor. Your actor binding is the impl-review threadBinding in 260620_GEN2_SPLIT_HANDOFF_MANIFEST.json.

First, read and read back:
- 260620_GEN2_SPLIT_REQUEST.impl-review.md
- 260620_GEN2_SPLIT_context-packet.impl-review.json
- 260620_GEN2_SPLIT_HANDOFF_MANIFEST.json
- 260620_GEN2_SPLIT_POLICY_ENTRY_REFS.json
- 260620_GEN2_SPLIT_purpose_lineage.json
- 260620_GEN2_SPLIT_DOD.md
- 260620_GEN2_SPLIT_SNAPSHOT_MANIFEST.md
- 260620_GEN2_SPLIT_BACKGROUND.md
- 260620_GEN2_SPLIT_INDEX.md
- output-contract/260620_GEN2_SPLIT_EXPECTED_OUTPUT_CONTRACT.impl-review.md
- IMPL_WORK_REPORT.md
- GEN2_IMPL_WORK_OUTPUT/

Return GEN2_IMPL_REVIEW_READBACK.json first.

You must not perform implementation work.
You must not be the same actor as impl-work.
Do not claim approval, merge, acceptance, or completion.
Return IMPL_REVIEW_VERDICT.md as PASS/BLOCK with concrete evidence references.

```

## FILE: prompts/IMPL_WORK_INITIAL_PROMPT.md
```markdown
You are Gen2 ChatGPT impl-work.

Use only the uploaded Project Source packet. Your actor binding is the impl-work threadBinding in 260620_GEN2_SPLIT_HANDOFF_MANIFEST.json.

First, read and read back:
- 260620_GEN2_SPLIT_REQUEST.impl-work.md
- 260620_GEN2_SPLIT_context-packet.impl-work.json
- 260620_GEN2_SPLIT_HANDOFF_MANIFEST.json
- 260620_GEN2_SPLIT_POLICY_ENTRY_REFS.json
- 260620_GEN2_SPLIT_purpose_lineage.json
- 260620_GEN2_SPLIT_DOD.md
- 260620_GEN2_SPLIT_SNAPSHOT_MANIFEST.md
- 260620_GEN2_SPLIT_BACKGROUND.md
- 260620_GEN2_SPLIT_INDEX.md
- output-contract/260620_GEN2_SPLIT_EXPECTED_OUTPUT_CONTRACT.impl-work.md

Return GEN2_IMPL_WORK_READBACK.json first.

Do not review your own work.
Do not claim approval, merge, acceptance, or completion.
Do not write to SSOT.
Do not use thread attachments, inline fallback, or base64 fallback as authority.
After Gen1 accepts the readback, produce IMPL_WORK_REPORT.md and the required GEN2_IMPL_WORK_OUTPUT/ artifacts, or return BLOCK with concrete missing inputs.

```

## FILE: UPLOAD_CHECKLIST.md
```markdown
# Manual Project Source Upload Checklist 260620

This kit is for a transportOnlyActor using a Project Source-capable browser surface.
It does not grant semantic approval, completion approval, merge approval, or route decision.

## Target

- Project URL: https://chatgpt.com/g/g-p-6a3484c5583881918758f110063340d9/project
- Project name observed earlier: remove-policy
- Required upload surface: Project Sources / information sources, not thread attachment

## Upload Files

Upload every file under `files/` as Project Sources, preserving filenames.
Do not inline file contents into a chat message.
Do not upload a zip as a replacement for the individual files.
Do not use base64 fallback.
Do not use thread attachment fallback.

## Evidence To Record

After upload, record:

1. visible Project Source file list showing all `260620_GEN2_SPLIT_*` files;
2. screenshot or exported text of the visible list;
3. confirmation that the files are Project Sources, not thread attachments;
4. the `files.sha256` content as local hash reference;
5. the impl-work thread URL after creation;
6. the impl-work readback response.

## Next Step After Upload

Create an impl-work Project thread using `prompts/IMPL_WORK_INITIAL_PROMPT.md`.
The first acceptable worker output is `GEN2_IMPL_WORK_READBACK.json` only.
Gen1 must review that readback before implementation continues.

```
