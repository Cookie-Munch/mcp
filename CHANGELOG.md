# Changelog: @cookiemunch/mcp

Every published release, newest first. Dates are the day the version was cut. Each release tracks the same-numbered `@cookiemunch/sdk`.

## 0.26.0 (2026-11-29)

- Added: the `google-analytics`, `meta-pixel` and `linkedin-insight` cookie presets on `apply_cookie_preset` and the preset tools (SlideCold).

## 0.25.0 (2026-11-25)

- Added: `create_tenant`, `create_tenants_bulk`, `list_tenants`, `get_tenant`, `update_tenant`, `delete_tenant`.
- Added: `move_site`; `preDeploy` on `integration_health`; `approvalExcept` on connections; `keepPreviousDays` on a site's rights identity.

## 0.24.0 (2026-11-20)

- Changed: `issue_org_key` no longer requires `scopes` with a full-access key (it mints a full-access key in that org); an account key still sends them. `list_org_keys` and `issue_org_key` accept a full-access key.

## 0.23.0 (2026-11-20)

- Changed: tool descriptions say a full-access key already holds the partner-sync scopes. No tool added or removed.

## 0.22.0 (2026-11-17)

- Added: `retry_dsar_task`.

## 0.21.0 (2026-11-16)

- Added: `update_partner_link` and `update_site_partner`.

## 0.20.0 (2026-11-16)

- Added: `apply_cookies`, which stores what `plan_cookies` shows, all or nothing.
- Added: `handOver` on `plan_cookies`.

## 0.19.1 (2026-11-11)

- Changed: `get_dsar_case` describes the `blocked` status. Tracks `@cookiemunch/sdk` 0.23.0.

## 0.19.0 (2026-11-11)

- Added: `check_rights_identity`, `get_executor_completion_secret`, `list_dsar_executor_suggestions`; `since` on `get_audit_log`; `cookies` on `scan_site`; `params` on executor connect and upgrade-preset.
- Added: `hermetica` as a mail provider and partner, and `subscription.changed` on `link_site_partner`.
- Changed: tracks `@cookiemunch/sdk` 0.22.0.

## 0.18.0 (2026-11-04)

- Changed: tracks `@cookiemunch/sdk` 0.18.0; published from CI with an npm provenance attestation.

## 0.17.0 (2026-11-04)

- Added: `translate_config`; `autoTranslate` on `set_languages`.

## 0.16.0 (2026-11-03)

- Added: `orgId` on `connect_identity_provider` for the Forumulate connect; the `seolyticize` preset and the `none` storage type.

## 0.15.0 (2026-11-03)

- Added: `fragment`, `format` and `lang` on `get_privacy_policy`; the new executor fields (`lastConformance`, preset `family`) and the Atlas `executor: true` connect.

## 0.14.0 (2026-11-02)

- Added: `plan_cookies`: the combined dry run of a declarations write and presets, in order.

## 0.13.1 (2026-11-02)

- Added: `verify: "defer"` on connecting a system: stored, never planned or alerted on until its first passing probe.

## 0.13.0 (2026-11-02)

- Added: `upsert_dsar_executor`: create or update a connected system from the create body; re-running it changes nothing.

## 0.12.0 (2026-11-02)

- Added: `get_cookie_translation`, `connect_cookie_translation`, `disconnect_cookie_translation`, `translate_cookies` (dry run unless `dryRun: false`).
- Added: `set_dsar_settings` takes `processing` and `acceptForwardsFrom` (`graceDays` is optional); `create_dsar` and `open_dsar_case` take `controller`.

## 0.11.0 (2026-11-02)

- Added: `list_anchors` and `get_anchor` (read only: an anchor is permanent, so no tool posts one).

## 0.10.0 (2026-11-01)

- Added: `approve_dsar_task`, `reject_dsar_task`, `list_dsar_by_origin`; `verify` and `requireApproval` on `connect_dsar_executor`; `keepOldDomain` on `update_site`. Built on `@cookiemunch/sdk` 0.10.0.

- Added: `secret` on `create_webhook` and `roll_webhook_secret`; webhook `events` take `*` and `<family>.*`.
- Added: `acknowledgedGaps` on `set_languages`: silence the save warnings about untranslated copy.

## 0.9.1 (2026-10-30)

- Added: `publishableKey`, `storage` and `tracking` on the cookie preset tool. Built on `@cookiemunch/sdk` 0.9.1.

## 0.9.0 (2026-10-30)

- Added: `get_site_upcoming_regulations`. Built on `@cookiemunch/sdk` 0.9.0.

## 0.8.0 (2026-10-30)

- Added: `connect_dsar_executor` takes `mintFrom` and `externalId`; `secretKey` is optional. Built on `@cookiemunch/sdk` 0.8.0.
- Added: `connect_identity_provider`: one-call connect for an identity provider's privacy orchestrator.

## 0.7.1 (2026-10-24)

- Changed: tool descriptions name each vendor's own embed manifest (`/.well-known/<product>-embed.json`); built on `@cookiemunch/sdk` 0.7.1.

## 0.7.0 (2026-10-24)

- Added: `get_sandbox`, `create_sandbox` (erasing a sandbox stays a person's `cookiemunch sandbox delete`), `list_api_versions`, `set_own_api_version`.
- Changed: built on `@cookiemunch/sdk` 0.7.0.

## 0.6.0 (2026-10-24)

- Added: `open_dsar_case`, `get_dsar_case`, `cancel_dsar_case`, `get_dsar_case_receipt`, `find_dsar_by_trace`, `get_dsar_settings`, `set_dsar_settings`, `get_subject_card`, `run_executor_conformance`, `roll_executor_completion_secret`. The grace period is opt-in for existing sites (they read `graceDays: 0` until set).
- Added: `get_dsar_executor`, `recheck_dsar_executor`, `list_dsar_executor_health_history`, `run_executor_conformance`, `roll_executor_completion_secret`, `get_subject_card`.
- Added: `get_own_key`, `vend_api_key`, `list_api_keys_standard`, `revoke_leaked_key`; `list_partner_links`, `create_partner_link`, `revoke_partner_link`; `get_resource_tags`, `update_resource_tags`.
- Added: `list_cookie_suggestions`, `declare_cookie_suggestions`, `import_cookie_manifest`, `get_embed_manifest`, `get_category_registry`, `get_site_brand`, `import_site_brand`, `get_consent_insights`, `get_entitlements`, `get_provision_env`.
- Added: `list_health_waivers`, `set_health_waiver`, `remove_health_waiver`, `get_audit_sink`, `set_audit_sink`, `remove_audit_sink`, `replay_webhook`.
- Changed: built on `@cookiemunch/sdk` 0.6.0.

## 0.5.0 (2026-10-23)

- Added: `get_org_controller`, `set_org_controller`, `remove_org_controller`.
- Added: `get_consent_sync_secret`, `rotate_consent_sync_secret`, `remove_consent_sync_secret`.
- Added: `mint_preference_center_token`.
- Changed: built on `@cookiemunch/sdk` 0.5.0.

## 0.4.1 (2026-10-22)

- Added: `apply_cookie_preset` takes `referally` (`cookieDomain`, `cookieDays`, `category`).
- Added: requests send `User-Agent: cookiemunch-mcp/<version>`.

## 0.4.0 (2026-10-19)

- Added: tools for site PATCH, integration health, `provision` and partner links.
- Added: executor preset and canary tools; declaration preset tools and observed-cookie removal.

## 0.3.0 (2026-10-15)

- Added: `retire_cookie` and `unretire_cookie`; `scan_site` can wait for the result, including a scan already running.

## 0.2.0 (2026-10-15)

- Added: executor webhook test and delivery log with dry runs.
- Added: `purposes` and `dryRun` on declared cookies; rights-page identity tools.
- Fixed: design-warning headers say what happened; notices are not blamed on Accept.

## 0.1.2 (2026-10-15)

- Changed: the package builds standalone from its public repository and is published with npm provenance.

## 0.1.1 (2026-10-14)

- Added: tools to declare, bulk-declare and undeclare cookies and to apply an import.
- Added: `preview_site_config` (dry run) and design warnings leading every config tool result.
- Added: rights-page tools (read, write, preview, publish, versions, rollback) and custom-domain tools.

## 0.1.0 (2026-10-14)

- First release: the Developer API as MCP tools (`whoami`, sites, config, consent stats and log, DSAR, vendors, RoPA).
