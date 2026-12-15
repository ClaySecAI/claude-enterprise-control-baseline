# Changelog

Content changes to the baseline itself. Not to be confused with `automation/last-diff.md`, which is a raw diff of an upstream Anthropic source and gets cleared every run — entries land here only once a diff has actually been reviewed and turned into a doc change.

## 2026-12-15 — December 2026 Anthropic updates: connectors API, project tags, security posture, device flow OIDC

Six new control rows and three updates to existing rows, from platform and Claude Code release notes dated December 8-14, 2026.

### New control rows (coverage gaps)

- **1.22 Admin API for project tags** — New Admin API capability for tagging and tracking Claude Enterprise organization's usage and cost by project. Classified as L2 governance/tracking control. Reference: [Classify Claude Enterprise usage and cost with project tags](https://platform.claude.com/docs/en/manage-claude/admin-api#classify-claude-enterprise-usage-and-cost-with-project-tags)

- **1.23 IP allowlist via Admin API** — New Admin API capability (beta, Dec 9, 2026) to manage inbound IP allowlist for Claude Console or Enterprise organization. Different from 1.7 (outbound tenant restrictions). Reference: [Manage the IP allowlist with the Admin API](https://platform.claude.com/docs/en/manage-claude/admin-api#manage-the-ip-allowlist-with-the-admin-api)

- **1.24 Centralized Management** — Parent organizations can now create Admin API keys at `admin.claude.com` that work across all linked child organizations, out of beta as of Dec 8, 2026. Reference: [Centralized Management](https://platform.claude.com/docs/en/api/beta/organization)

- **2.17 Connectors API for admin management** — New Admin API endpoint set (beta, Dec 9, 2026) for inventory, versioning, and control of connector deployments. Requires Compliance Access Key with `read:compliance_org_data` scope. Reference: [Read connectors and connector requests](https://platform.claude.com/docs/en/manage-claude/admin-api#read-connectors-and-connector-requests)

- **5.8 Compliance API security posture** — New Admin API endpoint set (beta, Dec 9, 2026) for reviewing Claude Enterprise organization's security posture through detected risks and configuration states. Reference: [Security posture in the Compliance API](https://platform.claude.com/docs/en/manage-claude/compliance-security-posture)

- **4.45 Device flow OIDC authentication** — New managed settings keys `inferenceIdpOidc` and `ANTHROPIC_BASE_URL` for Claude Code device flow sign-in through identity provider, available from Claude Code v2.1.347+. Alternative to static API key auth. Reference: [IAM and enterprise auth](https://code.claude.com/docs/en/iam)

### Updates to existing control rows

- **1.9 Compliance Access Key scoping** — `read:compliance_org_data` scope can now read connectors and connector requests via the Connectors API (beta, Dec 9, 2026). Also noted: Console admin keys restricted as of Dec 9, 2026 to view/test telemetry destinations only; use Console, CLI, or service accounts to manage telemetry. Drafted bumped to 2026-12-15.

- **5.1 Compliance API Activity Feed** — Activity Feed now captures Microsoft Purview sensitivity labels (MIP labels) for files members upload to chats or projects (beta for Enterprise, Dec 9, 2026). Added CSF 2.0 citation DE.AE-03. Drafted bumped to 2026-12-15.

## [Unreleased]

Nothing yet. See `automation/README.md` for how upstream changes get surfaced.

## 2026-10-21 — last three panel paths (#7)

The verification note left three console paths unconfirmed. Each is now checked against a current support article. None was checked against a live tenant.

- **1.12 Spend limits:** the panel is Organization settings, Usage, with group and seat-tier limits on the **By group/tier** tab, per [Manage groups and group spend limits](https://support.claude.com/en/articles/13799932-manage-groups-and-group-spend-limits-on-enterprise-plans). The row now states the precedence: an individual limit overrides any group limit, and the org-wide limit is the hard ceiling. It also names the **Member limit from groups** setting that resolves a member in several limited groups, and recommends setting it deliberately.
- **1.13 Model training:** no current article documents a model-training toggle under Data and Privacy, so the earlier path is withdrawn. Anthropic does not train on Enterprise data by default, and the documented route to training is the opt-in [Development Partner Program](https://support.claude.com/en/articles/11174108-about-the-development-partner-program). That program is joined from the Console on prepaid billing, or through the account executive on invoice billing. The baseline value is now "not enrolled", and the Owner is `Anthropic (contract)`.
- **1.16 Pending invites:** the path is the Members page's **Pending** tab, not an Invites tab, per [Manage members](https://support.claude.com/en/articles/13133750-manage-members-on-team-and-enterprise-plans). That article states the 21-day expiry. The row now covers the two join paths that skip the invite list: invite links and member-to-member invites. Both are off by default on Enterprise, and the baseline leaves them off.

## 2026-10-21 — L1, L2 and L3 per surface (#18)

Accepted from `docs/proposals/18-per-surface-levels.md`. Sections 2 and 3 tagged each row with the level it first applied at, so neither surface said what a setting should be at the other levels, and Web had no L3 at all. Both now use the form section 4 already used.

- **Sections 2 and 3:** `Baseline value` and `Level` replaced by `L1`, `L2` and `L3` value columns, on all 34 rows across five tables. Each row's former baseline value is its value from its former level upward, unless L3 is now stricter. `—` means no requirement at that level. Every row's `Drafted` date is bumped, since each gained values it did not have.
- **New L3 values** are the most restrictive setting that still leaves the surface usable for a regulated workload. They are judgement, not upstream fact. Review them before adopting L3.
- **Profile levels** now says how each section expresses level.
- **Section 5 and the section 4 CI/CD rows** now say they apply at every level.
- **Claude in Chrome profile** keeps only 6.1 and 5.2, since 2.7 to 2.9 and 3.5 carry their own levels now.
- **`check_tables.py`** fails a control table in sections 2 to 4 that lacks `L1`, `L2` and `L3` columns, except the CI/CD table, so the form cannot regress.

## 2026-10-21 — Claude in Chrome profile (#17)

Accepted from `docs/proposals/17-claude-in-chrome-profile.md`. Every Claude in Chrome control was L2, so L1 said nothing about a surface that is on by default on Enterprise. A new **Claude in Chrome profile** table at the end of section 2 gives L1, L2 and L3 values for 2.7 to 2.9, 3.5, 6.1 and 5.2. No control moved or was renumbered, so the crosswalk is unchanged.

The proposal's three open questions, checked against [Claude in Chrome admin controls](https://support.claude.com/en/articles/13065128-claude-in-chrome-admin-controls) and Google's [Manage extensions in your enterprise](https://support.google.com/chrome/a/answer/7532015):

- **2.8** Allowlist versus blocklist: the blocklist applies "regardless of other settings", and one set of lists governs both Claude in Chrome and the Cowork built-in browser.
- **2.7** Role gating: two settings control the extension, the org toggle and a per-role capability on Enterprise custom roles. It does not inherit Cowork access.
- **6.1** Policy names: now named, with `ExtensionSettings` overriding the three `ExtensionInstall*` policies. The "not verifiable" warning is gone. Anthropic also documents a `forceLoginOrgUUID` Chrome policy that limits which organization the extension signs in to, now part of the L2 value.
- **3.5** The built-in browser is off by default on Enterprise and lives under Organization settings, Cowork.

## 2026-10-21 — open-issue content pass

Worked from the open issues, each against its primary source. One section per issue.

### 1.9, 5.1 Compliance API Activity Feed no longer carries names, retroactively (#27)

Per the [platform release notes](https://platform.claude.com/docs/en/release-notes/overview) for 2026-09-24 and [Understand the Activity object](https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed#understand-the-activity-object), `filename` and `title` on file, project document and artifact activities are now always null, empty or omitted, including on activities recorded before that date. Names are recoverable only through the metadata endpoints with a `read:compliance_user_data` key, and not at all once the item is deleted.

- **5.1** now says detections keyed on those fields return nothing silently, to key on the activity's `claude_file_*`, `claude_proj_doc_*` and `claude_artifact_version_*` IDs, and to resolve names at ingest if they matter.
- **1.9** kept `read:compliance_activities` as the right scope for the feed key and said what it no longer yields. It now recommends a separate, tightly held enrichment key over widening the feed key, since `read:compliance_user_data` reads every chat, file and session transcript.

### 2.10, 2.13 to 2.16, 5.7 New egress surfaces: artifact apps and wider OTel tool content (#28)

**Artifacts.** Read from the [artifacts admin guide](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans) and [Share artifacts](https://support.claude.com/en/articles/9547008-share-artifacts), not from the release note. The issue described Docs, Slides and Design as off by default on Enterprise until an owner turned them on, as the September release note did. The admin guide now says they "turn on by default on October 15, 2026", so the cheap default-off case no longer holds.

- **2.13** Artifact templates: verify state, since three of them are on by default now.
- **2.14** External sharing ("Anyone with the link"): off. Turning it off also kills existing public links.
- **2.15** Email invitations outside the organization: off. It is a separate setting from 2.14, with up to 50 outside invitees per artifact.
- **2.16** Artifact connectors: off unless needed. The admin guide says you cannot limit which apps artifacts reach.
- The Enterprise-defaults section now lists the template default as the third default commonly assumed safe.
- **2.10** Project sharing: per [Control project sharing](https://support.claude.com/en/articles/9927533-control-project-sharing-for-your-organization), the renamed setting is two toggles, Share projects and Public projects. Turning Share projects off does not revoke existing shares.

**OTel.** **5.7** is new: per [Claude Code monitoring](https://code.claude.com/docs/en/monitoring-usage) and the 2.1.283 changelog, `OTEL_LOG_TOOL_CONTENT=1` now also exports MCP tool, WebFetch and WebSearch results, with no new opt-in. The row covers the three content flags, their defaults and the 60 KB content cap. It recommends off unless the collector sits inside the data's trust boundary.

NIST mappings on the new rows are marked proposed.

### 4.44 and auto-mode notes: the starting mode changed, the classifier destination did not (#29)

The issue asked what the server-side classifier transmits before any row was written. Per [permission modes](https://code.claude.com/docs/en/permission-modes#server-side-classifier-review) and [classifier charges](https://code.claude.com/docs/en/auto-mode-classifier-billing), the server-side review runs "as part of the session's model requests". Those are the same requests, to the same provider, the session already makes, so the 2.1.278 default sends nothing to a new destination on Bedrock, Agent Platform or Foundry. That is a note, not a row, and the baseline does not set `CLAUDE_CODE_AUTO_MODE_SERVER`, which Anthropic documents as temporary. Neither page states what the review sees beyond the actions under review, so the note says to confirm with Anthropic before relying on it for a residency claim.

Reading those pages turned up a larger default change the issue did not name. From v2.1.283, interactive terminal and VS Code sessions **start** in auto mode on every plan and provider. A deployment that set neither `disableAutoMode` nor `permissions.defaultMode` moved from Manual to auto on upgrade. New row **4.44** pins `permissions.defaultMode` to `"default"` at every level, matching the value the section 9 reference policy already carried without a row.

### 10.1 NIST draft statuses re-checked; COSAiS renamed COSIS (#14)

Re-checked against NIST's own pages, which answered from a workstation even though `csrc.nist.gov` refuses CI.

- **[IR 8596](https://csrc.nist.gov/pubs/ir/8596/iprd)** is still the initial preliminary draft of 2025-12-16, with no initial public draft. [NIST IR 8607](https://doi.org/10.6028/NIST.IR.8607) (2026-08-03) summarizes the January workshop to inform the next draft.
- **The [overlay project](https://csrc.nist.gov/projects/cosais)** has published only its concept paper and the January predictive AI annotated outline. The Q3 FY2026 target for full public drafts passed without one, so 8605B has not reached public draft. The re-mapping pass that sections 10.2 and 10.6 commit to is not yet due, and no follow-up issue is needed.
- **Renamed:** on 2026-10-20 the project became "SP 800-53 Control Overlays for Super Intelligence Systems" (COSIS), following a 2026-09-29 executive order. NIST says previously issued publications are unchanged. Section 10.1 records the rename and says to expect later volumes under the new name.

### The four "not verified, treat as open" items, closed (#6)

Each was settled against Anthropic's own pages and recorded where it applies, so the open list in the verification section is now empty.

1. **Claude Tag in OTel: a stated gap, new 7.8.** The [audit page](https://claude.com/docs/claude-tag/admins/audit) lists four trails and OpenTelemetry is not one, with "no per-action log of every task and who asked". The section 3 Slack paragraph points there.
2. **Keep Awake: 3.18 (row updated) and 7.3.** It is documented now: it stops idle sleep so scheduled tasks run on an unattended machine. Desktop's `keepAwakeEnabled` turns it off, but it is documented on the [third-party Desktop configuration](https://claude.com/docs/third-party/claude-desktop/configuration) page, so the row says to confirm a Team or Enterprise sign-in honors it. The `caffeinate` claim and behavior on a locked screen remain undocumented, and 7.3 records them as such. 3.4 drops the sentence, since Keep Awake is not Dispatch-specific.
3. **Outlook Graph consent: section 3, Claude for Microsoft 365.** Confirmed by [Use Claude for Outlook](https://claude.com/docs/office-agents/outlook): a separate, tenant-wide Global Administrator consent to `Mail.ReadWrite`, `Calendars.Read`, `User.Read` and `offline_access`, with no `Mail.Send`. The own-Entra-app alternative is described, and it is required in GCC High, DoD and 21Vianet.
4. **Server-managed version floor: section 4, Delivery mechanism.** [Server-managed settings](https://code.claude.com/docs/en/server-managed-settings) documents no single floor, and the 4.43 floor clears every per-feature version it names. More consequential, and now stated, are the cases where the fetch is skipped and no server policy applies: `apiKeyHelper` or Workload Identity credentials, Console API keys, a `CLAUDE_CODE_USE_*` or non-default `ANTHROPIC_BASE_URL` export, and Cowork in the desktop app. The MCP sentence is corrected too: `allowedMcpServers`, `deniedMcpServers` and, from v2.1.259, `managedMcpServers` can be delivered; only `managed-mcp.json` and its exclusive control need MDM.

### Console panel paths re-confirmed (#7)

Every panel path in sections 1 to 3 was checked against its cited article, or a better current one. The verification section's caveat now lists only what stayed unconfirmed.

- **2.6** New Enterprise organizations start with Allow network egress **off**, per [Create and edit files](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude). The row had given package managers only as the default, which is the Team default. The baseline value is now off.
- **3.7** The panel is Plugins & skills, and the state is "Available to install".
- **2.11** The setting is **Rate chats** under Data and Privacy.
- **2.9** The toggle is **Password managers** under Claude in Chrome.
- **1.18** Exact path and values for Shortened session length.
- **1.17** Out of beta for Enterprise as of 2026-10-20, so "(beta)" is dropped here and in 6.3.
- **1.3** Reference now points at the members article (path confirmed, no date bump).
- **Unconfirmed:** 1.12, 1.13 and 1.16, which no current article states. Nothing was checked against a live tenant.

### Section 5 Cowork OTel default narrowed (found during #7, no issue)

The 2026-09-12 correction said Cowork sends metadata only by default. Per [Cowork monitoring](https://claude.com/docs/cowork/monitoring), that holds for current Claude Desktop versions only: some older first-party versions send prompt text, model responses and tool details when `otlpContentCapture` is unset. The paragraph now says to deploy `otlpContentCapture: []` through MDM to guarantee metadata only, and that `workspace.host_paths` is sent regardless.

## 2026-10-21 — organization webhooks, MCP filtering behavior, sandbox namespace settings

Four changes detected from Anthropic's October 2026 releases.

### 1.21 Organization webhooks (Admin API, new control)

Anthropic added `/v1/organizations/webhooks` endpoints (beta) to the Admin API. Organizations can now register webhooks to receive POST notifications when Anthropic restricts or bans a user profile, and when restrictions or bans end. This provides a real-time monitoring path alongside the scheduled compliance API. Added as L2 control with `Anthropic + SIEM` ownership. Reference: [Admin API reference](https://platform.claude.com/docs/en/api/beta/organization).

### 3.10 `managed-mcp.json` / `managedMcpServers` filtering behavior change

As of Claude Code 2.1.305, stdio MCP servers with `${VAR}` only in the `env` field are no longer filtered and will load on upgrade. Previously these were excluded. Row updated to clarify the new behavior and note that `deniedMcpServers` can be used to block specific servers if needed.

### 4.2 `allowManagedPermissionRulesOnly` interaction with plugins clarified

As of Claude Code 2.1.305, when `allowManagedPermissionRulesOnly` is set to `true`, plugins mounted by path from Claude Desktop no longer retain their own `allowed-tools` settings. Row Drafted date updated to reflect this behavior clarification.

### `sandbox.allowNestedUserNamespaces` documented as a weakening key

Claude Code 2.1.305 added `sandbox.allowNestedUserNamespaces` (Linux only, default `false`), which allows sandboxed commands to create user namespaces for isolation-bypass techniques used by Chromium and rootless podman. Documented in the weakening keys reference section with recommendation to pin to `false` for all baseline levels to maintain filesystem protection.

## 2026-10-17 — model restriction corrected, and a version floor under every managed setting

Both findings came out of triaging the three outstanding watcher issues (#20, #21, #23). Closes #25 and #26.

### 4.30 `availableModels` did not do what the row implied

The row promised a pinned model set. Per [model configuration](https://code.claude.com/docs/en/model-config) it delivered neither half of that:

- **An entry permits later releases.** A version prefix "also matches later model IDs that extend it", and a family alias is looser still. Anthropic's version history records `sonnet` starting to resolve to Sonnet 5.5 at v2.1.284 and `haiku` to Haiku 5.5 at v2.1.293 — and the section 9 reference policy shipped `["sonnet", "haiku"]`. **Any fleet running this document's own reference policy took both new models without a configuration change.** That is the defect, and it was ours, not Anthropic's.
- **Default escaped the allowlist.** A user could pick Default in `/model` and land outside the list. `enforceAvailableModels` (v2.1.175+) binds Default to it; the baseline never mentioned the key.

Rewritten as a five-key set: 4.30 `availableModels` (version prefixes, not aliases), 4.40 `enforceAvailableModels`, 4.41 `deniedModels`, 4.42 `availableModelsMatch`, 4.43 `requiredMinimumVersion`. The reference policy and `examples/managed-settings.json` now pin `claude-sonnet-5-5` and `claude-haiku-5-5` with `enforceAvailableModels: true`.

Recorded alongside: where the allowlist actually reaches (`/model`, `--model`, `ANTHROPIC_MODEL`, resume, the per-alias `ANTHROPIC_DEFAULT_*_MODEL` variables, `/fast`, subagent and teammate models), that `deniedModels` and `availableModelsMatch` bind Default whether or not `enforceAvailableModels` is set, and that pinning carries a standing review obligation — Sonnet 4.5 retires on the Claude API on 2026-11-30.

### 4.43 `requiredMinimumVersion`, because managed policy keeps failing open

Four instances of the same failure shape, drawn from the three issues: a managed setting silently not applying, with nothing reported.

| Version | Silently not applying below it |
|---|---|
| 2.1.277 | one malformed `strictKnownMarketplaces` or `blockedMarketplaces` entry disabled the **whole** marketplace policy |
| 2.1.283 | managed `sandbox` settings ignored **entirely** when one nested value was invalid |
| 2.1.283 | `deniedModels` and `availableModelsMatch` ignored outright |
| 2.1.289 | four permission-rule bypasses, including Bash deny rules missed behind an environment-variable prefix such as `TZ="$HOME" rm -rf build` |

This document asserts `sandbox` behaviour in thirty places and `strictKnownMarketplaces` in three; below those versions the assertions did not hold. The floor is **2.1.289**, the highest version any claim here depends on, and a client below it exits at startup rather than warning.

### Honest limits

`deniedModels` and `availableModelsMatch` are **not yet in the published settings schema** — a `--refresh` on 2026-10-17 returned a byte-identical inventory. `check_settings.py` skips unrecognised top-level keys, so 4.41 and 4.42 pass CI unvalidated; I confirmed that by substituting a nonsense key and watching it pass. They are verified against Anthropic's documentation only, are noted as such in the document, and are deliberately kept out of the section 9 reference policy. Re-run `--refresh` once SchemaStore catches up.

New rows are numbered 4.40 to 4.43 rather than continuing from 4.32, because 4.33 to 4.39 were already taken by the CI/CD rows. Row numbers are stable identifiers here; renumbering would have invalidated existing citations, so the gap stands.

## 2026-10-17 — Trust Center baseline recorded, drafting-job credentials documented

- Advanced the tracked source snapshots to the 2026-10-12 watcher run, which had opened a PR that was never merged. Main's snapshots had fallen behind the ones the watcher fetched, so the same upstream diff was being re-reported every week.
- Committed [`automation/state/trust-center-resources.txt`](automation/state/trust-center-resources.txt) as a 23-byte snapshot reading only "Anthropic Trust Center". That is the outcome `automation/README.md` predicted for this source: `trust.anthropic.com` is a SafeBase-style portal rendered client-side, so the text extractor recovers almost nothing. The near-empty snapshot is recorded deliberately — it is a finding about the source rather than a fetch to retry, and committing it stops the watcher taking the "New source tracked" path on every run. **Trust Center content still needs a human to read the portal directly; the watcher cannot see it.**
- Documented all three credential forms the `draft` job accepts, with input names verified against the action's own `action.yml` rather than recalled: workload identity federation (`anthropic_federation_rule_id` + `anthropic_organization_id`, with `id-token: write`), `claude_code_oauth_token`, and the static `anthropic_api_key` the workflow currently wires. Federation is recommended first because it stores no secret at all, which is the control the baseline gives at 1.19 — the repository should meet its own guidance.

## 2026-09-27 — setting keys validated against the published schema

The companion to the NIST validator, and the half with sharper consequences. A wrong NIST identifier embarrasses the document in an assessment; a wrong setting key silently fails to harden a fleet, because an unrecognised key in managed settings is simply not applied and nothing warns you. The 2026-09-12 pass checked the 32 section 4 keys by hand once and then made no arrangement to keep checking, while Anthropic ships Claude Code changes continuously.

- Added [`automation/check_settings.py`](automation/check_settings.py). Validates every cited setting key against [`automation/state/settings-keys.json`](automation/state/settings-keys.json), generated from the published schema: 142 top-level properties, 591 total key paths, 187 carrying an enum. Runs offline in CI; `--refresh` regenerates it, preferring the canonical SchemaStore URL and falling back to SchemaStore's GitHub copy when the canonical host is unreachable.
- **The nesting check is the point.** `allowManagedHooksOnly` at the top level and `permissions.allowManagedHooksOnly` are different settings and only one exists. A wrong path reports the right one — `sandbox.denyRead` fails with "schema has `sandbox.filesystem.denyRead`".
- Also validates every value in `examples/managed-settings.json` against its key's enum, and enforces that section 9's reference policy and that file are still identical — an equivalence the document asserts and nothing previously checked.
- Wired into `validate.yml` alongside the other two, added to the `draft` job's pre-commit gate and its post-action backstop, and `examples/**` now triggers validation.
- Current state: 79 cited keys and example values checked, zero problems. That independently confirms the hand-checked claim from 2026-09-12 rather than restating it.

Two limits, documented in [`automation/README.md`](automation/README.md) and the same shape as the NIST validator's: it cannot tell whether a pinned value is the right hardening choice, only that the schema permits it; and a bare key whose first segment is not a real top-level property is skipped rather than flagged, which keeps ordinary backticked prose from being misread as a settings key at the cost of missing that form of error.

## 2026-09-27 — Anthropic first-party security documentation

Four Anthropic security documents were reviewed: *Identity & Access Controls* and *Anthropic's Enterprise Security Posture* (both 2026-05-15, Trust Center resources), the *C4G FedRAMP Secure Configuration Guide* v2.1 (2026-07-16, marked intended for public release), and *Best Practice Guide: Claude Code for Public Sector* (January 2026). They are the first primary sources this baseline has had that were written by Anthropic for security reviewers rather than for administrators.

**Two controls were missing entirely.**

- **1.18 Session lifetime.** Administrators can set a maximum organization session lifetime, after which users re-authenticate through the IdP. SCIM deprovisioning or admin removal revokes OAuth tokens and ends active web sessions. There is no per-user concurrent-session limit, which is worth knowing rather than assuming.
- **1.19 Workload identity federation.** Non-interactive Claude Platform access can authenticate through OIDC federation — AWS IAM roles, GCP service accounts, Azure/Entra workload identities, Kubernetes service accounts, GitHub Actions — instead of a static API key. GA, and nowhere in this document until now.

**Corrections and sharpening.**

- **6.2 was incomplete in a way that mattered.** Conditional Access signals are not passed through to Claude: CA evaluates at authentication and there is no continuous signal, so a device falling out of compliance mid-session is not re-evaluated until 1.18 forces re-authentication. Setting a session lifetime is what bounds the blast radius of a CA policy. Also recorded: no ABAC, no per-conversation ACLs, no native JIT elevation.
- **2.10.** Per-resource sharing for Projects and Skills targets Claude accounts, not IdP groups, so a share does not track group membership and will not follow a mover or leaver the way SCIM does. Access reviews must cover shares separately from roles.
- **1.6.** A domain is owned by exactly one parent organization. Multiple organizations on one domain — an information barrier between business units, for example — must be linked under that parent.
- **10.5 narrowed rather than repeated.** Workload identity federation genuinely closes the *service* half of the non-human identity gap, so IA-9 now applies there. What remains is the *agent* half: an agent inside a user's session still inherits that identity wholesale, with no accountability boundary between what the human asked for and what the agent did.
- **Section 6 is no longer an outside reading.** Anthropic's own documentation states that content policy is enforced in the customer's DLP, SASE or CASB layer, and its public-sector guidance draws the same boundary as a shared-responsibility table. The section now cites that rather than arguing for it.

**10.6, the FedRAMP question, is answered.** There is a separate authorized path — Claude for Government, a distinct offering with its own authorization package, role model, and materially different behaviour — and the commercial tenant is not it. For Claude Code the federal pattern is the local CLI routed to Bedrock GovCloud or Vertex AI in FedRAMP High regions. This baseline does not cover C4G and now says so explicitly, pointing readers to Anthropic's own C4G guide instead of attempting to absorb a second product.

**Deliberately excluded.** A fifth document reviewed in the same batch carried no distribution marking and read as internal architecture material. Nothing from it was used, and it is not named here. The four cited above are referenced by title and date rather than URL, because they are distributed as documents rather than published at stable web addresses.

Counts regenerated: 450 SP 800-53 citations across 74 distinct written references, 168 CSF 2.0 citations across 23 subcategories, 100 control rows.

## 2026-09-27 — track the Anthropic Trust Center as a watcher source

Added `https://trust.anthropic.com/resources` to `automation/sources.json` as a fourth tracked source, mapped to all surfaces.

It is not a changelog, so it will not diff on a predictable cadence. It is tracked because its published security documentation bears on controls across every surface, and because the baseline currently cites the Trust Center root as the reference for 1.13 (model training) — a portal root standing in for a specific setting, which is a weak citation that better source material may let us replace.

The first run takes the watcher's "New source tracked" path, which lands a content preview in the issue body rather than a diff. That preview is the mechanism that matters here: the Trust Center is unreachable from some networks, and routing it through the watcher is how its content becomes readable to a reviewer who cannot fetch it directly. Expect the extractor to recover little if the portal renders client-side; a near-empty snapshot is a finding to record, not a failure to retry.

## 2026-09-27 — triage of watcher issues #2 and #20

First real triage of watcher output, done by hand because the `draft` job still cannot run (#3). Every claim below was verified against Anthropic's own current documentation on `platform.claude.com`, not taken from the release-notes diff.

**Corrected — the scope name in 1.9 was wrong.** The baseline recommended `read:org_audit` for SIEM consumers. That is not a selectable scope: the four offered at key creation are `read:compliance_activities`, `read:compliance_user_data`, `read:compliance_org_data` and `delete:compliance_user_data`. `read:org_audit` appears only inside an example error message in Anthropic's docs. Anyone who followed this row would have failed to create the key. Also added the warning that `read:compliance_user_data` is much broader than its name suggests — it reads every chat, file, project and session transcript in every linked organization.

**Updated — 5.2 understated session coverage badly.** The row claimed Cowork and Claude Code. The endpoints cover **Cowork, Claude Code, Claude Science, Claude for Microsoft 365, and Claude in Chrome**, local and remote, stable for the first three and beta for the last two.

**Resolved — 7.1.** The contested Cowork audit-coverage question is answered: coverage is stable and documented, and the practitioner guide that claimed exclusion was describing a state that no longer holds. The SOX/HIPAA/PCI-DSS/SOC 2 scoping caveat is withdrawn. Two narrower items replace it: beta status for Claude Science and Claude in Chrome, and the fact that the 1.8 toggle silently and unrecoverably destroys local-session evidence while off.

**New control — 1.17, Inference hooks (beta).** Anthropic POSTs each governed prompt to an AI security server the organization operates and waits for an allow/deny verdict before inference. This is the only inline prompt control Anthropic offers; everything else in this baseline is preventive configuration or after-the-fact audit. RBAC capability gating renumbered 1.17 → 1.18.

**Corrected — 6.3 and 6.4, which this repository added eight days ago.** Both said nothing in the Anthropic console inspects prompt content. Inference hooks does. The rows now state where the two genuinely do not overlap: hooks do not cover Bedrock or Vertex, never receive raw file or image bytes (so a screenshot of a document is not inspected), and can only allow or deny, never redact.

**Added — marketplace policy version floor.** Claude Code 2.1.277 fixed one malformed `strictKnownMarketplaces` or `blockedMarketplaces` entry silently disabling the entire enterprise marketplace policy. Below that version a single typo in 4.5 or 4.6 turns marketplace curation off with no error and no UI indication.

**Reviewed and skipped:** the 2.1.278 auto-mode server-side classifier default (`CLAUDE_CODE_AUTO_MODE_SERVER`) is a billing and overhead change, not a security control; AGENTS.md support in 2.1.277 is already covered by the existing rules-file scanning guidance, which lists it; Salesforce in Claude and Claude Docs are new plugins governed by the existing 2.1 connector catalog and 3.7 plugin-state controls; #2's entire diff was a single bug fix to git permission prompts.

Counts regenerated: 439 SP 800-53 citations, 162 CSF 2.0 citations across 23 subcategories, 98 control rows.

## 2026-09-19 — section 6, supporting security layers (customer-owned)

The `Owner` column showed that 21 of 59 levelled rows are configured outside any Anthropic panel. This adds the controls that have no Anthropic half at all, and so had nowhere to live and were simply absent. Verified by search against the previous revision: `DLP`, `CASB`, `SSPM`, `ExtensionInstall`, `Chrome Enterprise` and `force-install` each returned zero matches; `shadow-AI` returned one, in passing.

- New **section 6** with six controls: 6.1 browser extension install control, 6.2 identity provider enforcement posture, 6.3 endpoint DLP on prompt content, 6.4 network DLP and inline inspection, 6.5 CASB / sanctioned-tenant enforcement, 6.6 shadow-AI discovery. Plus 6.7, what the layer costs you if absent, as a dependency chain rather than a list, and 6.8 on which crosswalk families are satisfied here rather than by the vendor.
- **6.1 is the one that changes an existing claim.** The Anthropic org toggle in 2.7 governs the Chrome extension for managed accounts; it does not govern whether a user can install it under a personal one. Blocking unmanaged install is a browser-fleet policy and is what actually bounds 7.2.
- Sections 6 through 10 renumbered to 7 through 11. All cross-references updated and verified: every numbered section reference in the document now resolves to a real heading.
- Counts regenerated by the validator: 433 SP 800-53 citations across 72 distinct written references, 158 CSF 2.0 citations across 23 distinct subcategories. The new subcategory is `PR.DS-02`, on 6.4.

**Verification status of the new rows.** These are generic security controls rather than Anthropic product claims, so they do not depend on Anthropic documentation. But `chromeenterprise.google`, `support.google.com`, `admx.help` and `learn.microsoft.com` were all unreachable when this was drafted, so the Chrome `ExtensionInstall` policy family is named from general practice and is flagged inline as requiring confirmation against a browser enterprise policy reference before deployment. No vendor documentation URLs were invented; the Reference column points at internal standards, in the style 3.16 already used.

Closes the second half of #19.

## 2026-09-19 — `Owner` column: who implements each control

The document is organised by Anthropic product surface, which quietly implied every control is an Anthropic setting. Many are not. Those were present but scattered as implementation notes — the egress proxy in 1.7, MDM in 3.11 and 3.15 and 3.17, EDR in 3.16, the IdP dependency in 1.1, SIEM throughout section 5 — so they read as incidental rather than as a layer with its own owners.

- Added an `Owner` column to every control table except section 4's setting baseline, whose ownership is uniform (MDM managed preferences, Windows registry, or server-managed settings) and is stated in prose instead. The CI/CD rows at the end of section 4 do carry it.
- 59 rows classified against a controlled vocabulary: `Anthropic`, `IdP`, `MDM`, `Network`, `Endpoint`, `Browser fleet`, `SIEM`, `CI/CD`, `DNS`, `Process`, with `X + Y` meaning both halves are required and the control is incomplete with either alone.
- **21 of 59 levelled rows are not configured in an Anthropic panel at all.** That number is the substance of the change: a reader who adopts only what the admin console offers has implemented about two thirds of this baseline, and none of what 6.2 identifies as holding the rest up.
- Noted in the new section that several families in the 9.3 crosswalk — SI-3 and SI-4 for EDR, SC-7 for egress, SC-28 for encryption at rest, AU-6 for log review — are satisfied by customer infrastructure rather than by any Anthropic setting, which the control identifiers alone do not reveal.

No control's substance changed, so no `Drafted` date moved. This records who configures each control, not what it should be set to.

First half of #19. The controls that are missing entirely rather than merely scattered — DLP, browser extension install blocklisting, CASB, shadow-AI discovery — still have no home and are the second half.

## 2026-09-18 — watcher reaches `main` only through review

The two watcher stages were separate workflows joined by an issue, and that handoff had never once worked. Stage 1 fired on schedule on 2026-09-14, detected a real change and opened an issue; Stage 2 produced no run at all — not a skipped one, none. GitHub does not fire workflow triggers for events raised with the repository's own `GITHUB_TOKEN`, so the issue was inert, and both halves looked healthy from the Actions tab. The contrast that identified it: twelve issues created the same week through the API with a user token each produced a Stage 2 run, correctly skipped by the label guard.

- Merged both stages into `watch-anthropic-updates.yml` as dependent jobs of one run. A job dependency involves no event, so the restriction does not apply. `workflow_dispatch` and `repository_dispatch` are suppressed the same way and would not have helped.
- **The watcher no longer pushes to `main`.** Snapshots go to a `watch/upstream-<date>-<run>` branch and reach `main` only through a reviewed pull request. This is what lets `main` carry a protection ruleset, and it makes "a security baseline must not rewrite itself unreviewed" structural rather than aspirational — previously the snapshot half of that promise was a direct push.
- The snapshot PR is opened by the `check` job, before any model runs. It has to advance even when nothing is baseline-relevant, or the same diff re-reports weekly forever; opening it early means that still happens when the `draft` job fails or `ANTHROPIC_API_KEY` is unset. An unconfigured repository degrades to "you get told what changed", not to silence.
- The `draft` job now adds its changes to that same branch and updates the PR body, rather than opening a second PR. On a no-op it comments and leaves the PR open, since the snapshot still wants merging.
- Added a post-action re-validation step running both validators, so a push that does not pass fails the job rather than resting on the prompt having been obeyed.
- Removed `draft-baseline-update.yml`.
- Dropped the path filters from `validate.yml`. A required status check that only runs for some paths never reports on the others, and a check that never reports blocks a pull request forever. Both validators take under a second, so this makes `tables` safe to mark required in a ruleset.

One consequence of the same token restriction remains and is documented rather than worked around: because the `check` job opens the PR with `GITHUB_TOKEN`, `validate.yml` will not auto-run on it. The content is still validated inside the `draft` job, but the PR's own check sits unreported until someone pushes to the branch or closes and reopens it.

## 2026-09-17 — NIST identifiers validated in CI

The verification pass on 2026-09-12 checked every NIST citation by hand and then made no arrangement to keep checking. Stage 2 proposes crosswalk mappings unattended on a small model, and `check_tables.py` validates structure only — it passes a row citing a control that does not exist. That is the one failure mode this repository's central claim cannot survive, so it is now checked by machine on every change.

- Added [`automation/check_nist.py`](automation/check_nist.py). Validates every SP 800-53 Rev 5 and CSF 2.0 identifier under `docs/` against an ID inventory generated from NIST's own OSCAL catalogs. Runs offline against the committed [`automation/state/nist-ids.json`](automation/state/nist-ids.json); `--refresh` regenerates that inventory when NIST publishes a new catalog release.
- Wired into [`validate.yml`](.github/workflows/validate.yml) alongside `check_tables.py`, and added to Stage 2's pre-commit gate. Stage 2 is told not to run `--refresh`, since rewriting the inventory is not what a failing check means.
- **Fixed a bug that made Stage 2's existing validation step unreachable.** Its `--allowedTools` list had no `Bash(python3:*)` entry, so the instruction to run `check_tables.py` before opening a PR could never have executed. Both validators are now runnable there.
- Current counts, produced by the validator rather than asserted: 401 SP 800-53 citations across 72 distinct written references, 149 CSF 2.0 citations across 22 distinct subcategories, all resolving. The prior hand count of "396" in the verification section was stale; the figure is now generated.
- Corrected the CSF 2.0 sourcing claim. That count was attributed to NIST's CPRT export, but CPRT sits on `csrc.nist.gov`, which returns 403 to automated clients and cannot be used from CI. NIST's `usnistgov/oscal-content` repository carries CSF 2.0 alongside SP 800-53 and is reachable, so both catalogs now come from there. The 185-subcategory figure is confirmed correct against it.
- `AC-2j` is now recognised as a statement-part reference rather than treated as a control ID, and reported separately so it stays deliberate.
- Bumped `actions/checkout` from v4 to v5 across all three workflows; v4 pins Node 20, which GitHub has deprecated.

Known limits, documented in [`automation/README.md`](automation/README.md): the validator cannot detect a real-but-wrong mapping (`IA-8`, `IA-5(1)` and `SI-10` all exist and are all wrong for the things they get cited for), and an identifier whose family letters are not a real 800-53 family is skipped rather than flagged.

## 2026-09-12 — `Drafted` column added

Every control row now carries a `Drafted` date: the date that row's substance was last authored against upstream documentation. It is not a "verified on" date and makes no claim about current accuracy.

Its purpose is triage for the automation. When the watcher surfaces an upstream change dated *D*, rows drafted before *D* were written without knowledge of it and are the revision candidates, and a capability with no row at all is a coverage gap wanting a new control. Without the dates, every run would have to re-reason about the whole document to work out what is new.

- 64 rows at 2026-09-11 (original drafting), 27 at 2026-09-12 (substance rewritten in the verification pass below). Rows where only a reference URL changed kept their original date.
- Rule going forward: bump a row's date only when its substance changes. Link, typo, and NIST-identifier fixes do not bump it. New rows are stamped with the day they are added.
- [`automation/check_tables.py`](automation/check_tables.py) enforces table structure and date format; [`validate.yml`](.github/workflows/validate.yml) runs it on every PR, since Stage 2 edits these tables unattended.
- Stage 2's prompt now uses the dates for triage and is told never to backfill dates onto rows it did not edit.

## 2026-09-12 — first verification pass

Every control setting, framework identifier, and link re-checked against primary sources. The document had never been verified row by row before this.

**Wrong, now corrected**

- **Claude in Chrome default flipped.** Anthropic turns it on by default from 2026-09-10 unless previously disabled. The baseline said "off (Enterprise default)", which under-warned. (2.7, intro)
- **Computer Use is available**, not absent as the intro claimed. Dispatch is the genuinely unavailable one, and is Pro/Max limited beta rather than Team. (intro, 3.4)
- **RBAC capability list was incomplete**: 14 claimed, 19 documented, with several names wrong, and the seven admin permission areas omitted entirely. Propagation is up to 15 minutes, not 5. (1.17)
- **Cowork telemetry claim was inverted.** Events are metadata-only by default; prompt text requires opting in via `otlpContentCapture`. The cited `excludePromptFromTelemetry` setting does not exist. (section 5)
- **`managed-mcp.json` attributed to the wrong surface.** It governs Claude Code; Desktop/Cowork uses `managedMcpServers`. "Exclusive control" also overstated it. (3.10)
- **"Global instructions" is a per-user setting**, not the org-wide control the doc described. The org control is organization instructions. (3.6, 3.9)
- **"Chrome-to-Cowork bridge" does not exist** as a toggle; the Cowork control is Built-in browser, and Claude in Chrome is its own section, not under Connectors. (3.5)
- **Plugin states were wrong**: four states, not three, including `Required`; marketplace repos must be private or internal. (3.7)
- **CVEs misattributed.** Both are real and accurately described but are Claude Code CVEs, not Claude Desktop. (3.17)
- **`claude-code-action` v1 has no `allowed_tools` / `disallowed_tools` / `max_turns` inputs** — those are v0.x. v1 uses `claude_args`. (4.35–4.37)
- **Auto-mode guidance was outdated and partly wrong.** The `"$defaults"` sentinel now merges with built-ins, and `environment` is not specially safe. Added `hard_deny` and `classifyAllShell`. (section 4 traps)
- **Console panel locations corrected** throughout sections 1–3; the doc repeatedly said "Console" where the surface is claude.ai Organization settings.
- **NIST fixes**: `AC-2(j)` is not valid Rev 5 notation (now `AC-2j`); `IA-8` covers non-organizational users and was wrong for employee SSO; `IA-5(1)` is Password-based Authentication and was wrong for API key rotation; `SA-15` appeared in the 9.3 crosswalk but in none of the rows it summarized.
- **Five dead links replaced, ~10 changed slugs updated.**

**Checked and found correct**

All 32 Claude Code setting keys exist in the published schema with correct nesting and enums. 396 of 397 SP 800-53 citations valid. All 22 CSF 2.0 subcategories valid. The "1,196 controls across 20 families" figure is exact. Section 8 matches `examples/managed-settings.json`. Managed-settings paths, MDM domain, and registry key all correct.

**Added**

- `managedSourcesBehavior: "merge"` warning — without it, a server-managed + MDM deployment silently applies only one source.
- Six sandbox weakening keys the baseline never pinned (`filesystem.disabled`, `ignoreViolations`, `enableWeakerNetworkIsolation`, `credentials.allowPlaintextInject`, `network.deniedDomains`, `network.strictAllowlist`), each described from the schema's own `description` field, with the `enableWeakerNetworkIsolation` / TLS-inspection conflict against 1.7 called out.

**Self-corrections within this pass**

The first draft of the weakening-keys table inferred three descriptions from key names — the same failure mode this pass exists to catch. Corrected against the schema: `ignoreViolations` is an object (a map of command patterns to exempted paths), not a boolean, so "pin to `false`" was a type error and the hardened state is to omit it; `enableWeakerNetworkIsolation` is macOS-only and specifically governs access to the system TLS trust service, not network isolation generally; `strictAllowlist` is marked UNDOCUMENTED in the schema and is now flagged as such. The 22 CSF 2.0 subcategories, initially checked from recall, were re-checked against NIST's CPRT export. `IA-2(2)` no longer silently replaces the removed `IA-8` without noting that both MFA enhancements depend on the IdP. The 1.17 gating table was updated to the corrected capability names.

## 2026-09-11

- Initial publication: baseline document, NIST SP 800-53 Rev 5 / CSF 2.0 crosswalk, `examples/managed-settings.json`.
