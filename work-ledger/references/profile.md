# Explicit private Profile context

Use this reference for a request to read or maintain the user's durable background,
responsibilities, focus, or role in a Project. Ordinary tasks, Events and Knowledge
keep their existing routes. No automatic imports, refresh, schedules or inference.

## Runtime and authorization

Check authorization for the current person, session and Vault before reading personal
context. Sharing a Vault with an Agent does not authorize forwarding its contents.
Probe the actual executable with `version` and `capabilities`. Require product
`work-ledger-cli`, CLI `>=0.11.0,<1.0.0`, protocol 1, commands `profile.show` and
`profile.update`, and all five features: `profile_context`, `profile_partial_update`,
`profile_compact_view`, `profile_reference_delta_validation`, `profile_full_default`.
Require `profile_contract.version=1`, `object_schema_versions=[1]`,
`vault_schema_versions=[8]`, `default_view=full`, and compact limits 5/160.
Profile requires an actual schema 8 Vault. Version alone never proves support:
0.11.3 release binaries lack Profile; the first release containing this implementation
will be assigned by the component release controller. Verified source artifacts must
be identified by commit and digest, not confused with that public 0.11.3 binary.

Missing features, an incompatible schema or a drifting stable executable go to
skill-setup with the explicit Profile outcome. Ordinary schema 7 work can continue.
Do not install, migrate or directly edit `Work/Profile.md` as a fallback.

## Read before interpreting

`work-ledger profile show` defaults to `--view full`. Missing Profile returns
`exists=false, profile=null, revision=null`; continue the original work without
creating anything or searching old Knowledge for an automatic replacement.

Compact is explicit: `profile show --view compact`. Each section returns
`items,total,omitted`; entries have `truncated`. If any relevant section omits entries
or truncates text, obtain a successful full read before making a responsibility or
focus judgment. On failure, say the context is incomplete and stop that judgment
or dependent update. Continue unrelated work. If full has a different revision,
use only that complete new version; never combine it with old compact entries.
The sixth entry can be the primary duty, and characters after 160 can say a role
is temporary. An apparent confirmed prefix never establishes either fact.

`confirmed` is stored provenance, not proof that the current text was confirmed.
If visible history changed the text without updating provenance, do not assert the
new text was user-confirmed. Verify an applicable statement when that matters;
never invent `by` or `at`. Neither full nor compact performs this semantic check.

## Explicit updates

1. Read full and its revision; establish the exact requested changes.
2. For changed text or project roles, explicitly supply applicable provenance.
   An authorized save of an unconfirmed inference remains `agent_summary` with
   `confirmation:{"state":"unconfirmed"}`. Remove old confirmation metadata.
   If the inference conflicts with the user's stated duties, ask about that
   specific conflict before writing it. Do not ask again for already authorized
   deterministic updates.
3. Obtain `operation new`; submit one absolute UTF-8 JSON request file through
   `profile update --request-file`. Do not add a Profile mutation to `apply`.
4. Report created/changed/no-op, revision, commit and push warning accurately.

First creation requires null `expected_revision` and at least one entry. This
example saves supplied context without claiming a user confirmation:

```json
{
  "schema_version": 1,
  "operation_id": "op-22222222-2222-4222-8222-222222222222",
  "source": {"agent": "codex", "surface": "cli"},
  "expected_revision": null,
  "changes": {"responsibilities": {"upsert": [{
    "id": "product-role", "text": "负责产品方向；对产品 B 仅临时支援。",
    "provenance": {"method": "user_statement", "sources": [],
      "confirmation": {"state": "unconfirmed"}}
  }]}}
}
```

Replace the example operation ID with the newly generated one. For later updates,
copy full's `data.revision` into `expected_revision` and include only changed
sections/entries. All unspecified fields remain unchanged. `provenance` is a
complete replacement; omitted children take defaults. `provenance:null` resets it
to unspecified/empty sources/unconfirmed. The CLI preserves old provenance when
only text is sent; the Skill must judge whether that old provenance still applies.

Each of background/responsibilities/focus/projects accepts `upsert` and `remove`.
An upsert requires an ID; new entries require text, and projects also require
`project_id`. Existing entries need a mutable field. Clear by explicitly listing
IDs in remove, including all IDs to empty a section. Neither `[]` nor null clears
a section. Entry IDs are unique across the Profile; moving requires a new ID.
Each Project has at most one role entry. Private and archived Projects are valid.

Text preserves spaces and Unicode, normalizing only CRLF/CR to LF. Limits: IDs
1–64 ASCII letters/digits/underscore/hyphen; text 1–2000 Unicode scalar values
and nonblank; 100 entries total; 20 sources per entry; 1 MiB request. Excess input
fails entirely without truncation. Unknown fields, duplicate keys, null child
provenance fields and malformed UTF-8 fail with VALIDATION.

Provenance method: unspecified/user_statement/agent_summary/imported. Sources have
kind event/knowledge/project/external/note, ref, optional revision and locator.
Internal references use stable IDs; revisions use sha256 format. External/note
strings are opaque, never fetched. Optional null and omitted source fields are
equivalent. Sources are sorted, preserving multiplicity. Ref/locator/external
revision are at most 2048 characters. Confirmed requires nonblank by (≤200) and
valid timezone-bearing RFC3339 at; unconfirmed forbids both fields.

References are compared within the same surviving entry ID using the full
kind/ref/revision/locator multiset. Unchanged historical dangling references can
remain and produce PROFILE_REFERENCE_UNRESOLVED. Reordering does not change the
object. New duplicates, a changed locator/revision or copying a dangling source
to a new entry require a currently valid target and fail atomically otherwise.
Full gives diagnostics; compact suppresses diagnostic detail but keeps warnings.

## Results and recovery

Update returns `operation_id`, data with `exists,created,changed,revision,
changed_paths,diagnostics`, git with `commit,push`, and warnings. It never returns
Profile text. No-op keeps revision/time/HEAD with NO_CHANGE and no commit. The same
operation and normalized request replay the historical result even if another
writer has since changed Profile; use show for current state. A changed request
with the same operation gives OPERATION_CONFLICT. A new operation with an old
revision gives CONFLICT, even if its intended value is now present.

On CONFLICT, full-read and reconsider intent; never blindly replace revision and
retry. A successful local commit with GIT_PUSH_PENDING/REMOTE_DIVERGED is already
saved; do not replay the mutation to repair push. Lost committed caches recover
data/revision/commit from Git; reconstructed push status reflects current pending
commits, not necessarily the original transient network result. Lost no-op caches
have no permanent replay guarantee. RECOVERY_REQUIRED means stop and follow the
shared recovery workflow. Show never repairs a pending transaction.

Profile is always private and has no Project ownership. Its updates do not create
Events or change tasks, Knowledge, reportability or schedules. Profile is excluded
from snapshot, both report facts audiences, report export, Knowledge lists and Web
Mirror projections. It is never accomplishment, completion or authorization
evidence. A separately authorized private writing perspective does not permit
private facts in reportable output. Git retains Profile history; private is not
encryption, and processes already authorized to read the whole Git repository can
access its blobs even though the Web projection never materializes them.
