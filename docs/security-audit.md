# Security audit data: executor

<!-- wtfm:revision -->

> Documents **v1.4.0-beta.0** (`98d606bd`) · Doc revision **1** · Updated 2026-12-03
> Latest change: Add the post-quantum cryptography (PQC) review

<!-- /wtfm:revision -->

Documents **v1.4.0-beta.0** · Collected 2026-12-03

> This page lists what automated checks observed. It is not a penetration test or a guarantee. Secret values are never shown.

## Summary

- High: **24**
- Medium: **104**
- Low: **35**

## Checks performed

- Text files scanned for secret-like strings: 2381
- Security policy (`SECURITY.md`): missing
- GitHub Actions workflows reviewed: 11
- Lockfiles: package.json: bun.lock

## Findings

| Severity | Check                             | Location                                                                    | Note                                                                                   |
| -------- | --------------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| high     | `secret-string:openai-style-key`  | `packages/plugins/openapi/src/sdk/health-check-redaction.test.ts:45`        | possible openai style key (value not shown)                                            |
| high     | `secret-string:slack-token`       | `packages/core/sdk/src/oauth-helpers.test.ts:625`                           | possible slack token (value not shown)                                                 |
| high     | `secret-string:slack-token`       | `packages/core/sdk/src/oauth-helpers.test.ts:643`                           | possible slack token (value not shown)                                                 |
| high     | `secret-string:slack-token`       | `packages/core/sdk/src/oauth-helpers.test.ts:660`                           | possible slack token (value not shown)                                                 |
| high     | `secret-string:slack-token`       | `packages/core/sdk/src/oauth-helpers.test.ts:677`                           | possible slack token (value not shown)                                                 |
| high     | `secret-string:slack-token`       | `packages/core/sdk/src/oauth-helpers.test.ts:720`                           | possible slack token (value not shown)                                                 |
| high     | `secret-string:slack-token`       | `packages/core/sdk/src/oauth-helpers.test.ts:1432`                          | possible slack token (value not shown)                                                 |
| high     | `secret-string:url-credentials`   | `apps/cli/CHANGELOG.md:232`                                                 | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `apps/cloud/drizzle.config.ts:9`                                            | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `apps/cloud/scripts/dev-db.ts:142`                                          | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `apps/cloud/scripts/dev-db.ts:187`                                          | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `apps/cloud/src/auth/user-store-error.node.test.ts:52`                      | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `apps/cloud/src/db/dev-db-socket-concurrency.node.test.ts:62`               | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `apps/cloud/vitest.config.ts:24`                                            | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `apps/cloud/wrangler.jsonc:103`                                             | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `e2e/scripts/boot-stack.ts:36`                                              | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `e2e/setup/cloud.boot.ts:102`                                               | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `packages/core/fumadb/test/shared.ts:48`                                    | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `packages/core/fumadb/test/shared.ts:90`                                    | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `packages/kernel/runtime-dynamic-worker/src/integration.test.ts:63`         | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `packages/kernel/runtime-dynamic-worker/wrangler.jsonc:12`                  | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `packages/plugins/graphql/src/sdk/introspect.ts:279`                        | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `tests/migration/service-split-postgres-cli.test.ts:303`                    | possible url credentials (value not shown)                                             |
| high     | `secret-string:url-credentials`   | `tests/migration/service-split-postgres-cli.test.ts:337`                    | possible url credentials (value not shown)                                             |
| med      | `docker-root`                     | `e2e/desk/Dockerfile`                                                       | container runs as root (no non-root USER)                                              |
| med      | `docker-root`                     | `e2e/desktop-packaged/linux-vm/Dockerfile`                                  | container runs as root (no non-root USER)                                              |
| med      | `pipe-to-shell`                   | `e2e/desk/Dockerfile:17`                                                    | downloads and runs a script in one step                                                |
| med      | `secret-string:secret-assignment` | `apps/cli/src/device-login.test.ts:115`                                     | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/cloud/src/observability/browser-traces.test.ts:60`                    | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/cloud/src/observability/observability.test.ts:415`                    | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/cloud/src/observability/observability.test.ts:468`                    | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/cloud/src/observability/redact-span-urls.test.ts:51`                  | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/cloud/src/observability/redact-span-urls.test.ts:146`                 | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/cloud/src/observability/redact-span-urls.test.ts:191`                 | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/cloud/src/observability/redact-span-urls.test.ts:301`                 | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/admin/admin-escalation.node.test.ts:81`             | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/admin/admin-users.node.test.ts:63`                  | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/admin/invites.node.test.ts:42`                      | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/admin/invites.node.test.ts:49`                      | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/admin/invites.node.test.ts:64`                      | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/admin/invites.node.test.ts:85`                      | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/auth/better-auth.test.ts:45`                        | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/auth/better-auth.test.ts:71`                        | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/auth/better-auth.test.ts:95`                        | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/auth/better-auth.test.ts:147`                       | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/auth/member-directory.test.ts:39`                   | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/auth/member-directory.test.ts:57`                   | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/auth/sso.test.ts:291`                               | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/auth/sso.test.ts:307`                               | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/first-run.node.test.ts:51`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/first-run.node.test.ts:71`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/integrations-mcp.test.ts:104`                       | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/mcp/mcp-oauth.test.ts:94`                           | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/mcp/mcp.test.ts:37`                                 | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/multi-user.test.ts:53`                              | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/telemetry.test.ts:93`                               | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `apps/host-selfhost/src/telemetry.test.ts:143`                              | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `e2e/desktop-packaged/supervised-regressions.test.ts:595`                   | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `e2e/local/cli-call-logged-out.test.ts:69`                                  | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `e2e/local/stdio-mcp-edit-ui.test.ts:33`                                    | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `e2e/local/stdio-mcp.test.ts:46`                                            | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `e2e/scenarios/first-party-oauth.test.ts:156`                               | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `e2e/scenarios/microsoft-graph-default.test.ts:116`                         | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `e2e/selfhost/mcp-request-headers-add.test.ts:34`                           | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `e2e/src/clients/opencode.ts:61`                                            | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `e2e/targets/cloud.ts:109`                                                  | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `e2e/targets/selfhost.ts:132`                                               | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/fumadb/test/shared.ts:96`                                    | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/health-response-sample-redaction.test.ts:23`         | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/health-response-sample-redaction.test.ts:46`         | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/health-response-sample-redaction.test.ts:78`         | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/health-response-sample-redaction.test.ts:80`         | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/health-response-sample-redaction.test.ts:85`         | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-discovery.test.ts:723`                         | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-ema.test.ts:432`                               | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-ema.test.ts:452`                               | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-ema.test.ts:475`                               | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-first-party.test.ts:309`                       | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-first-party.test.ts:390`                       | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-first-party.test.ts:482`                       | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:338`                           | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:652`                           | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:691`                           | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:740`                           | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:753`                           | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:838`                           | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:857`                           | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:964`                           | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:1047`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:1312`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:1851`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:1856`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:1867`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:1873`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:1881`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:1892`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:1899`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:1910`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:1917`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:1929`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-helpers.test.ts:1937`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-list-clients.test.ts:34`                       | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-list-clients.test.ts:62`                       | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-list-clients.test.ts:72`                       | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-list-clients.test.ts:162`                      | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-list-clients.test.ts:171`                      | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-remove-client.test.ts:44`                      | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-remove-client.test.ts:84`                      | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-remove-client.test.ts:93`                      | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-remove-client.test.ts:130`                     | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-remove-client.test.ts:170`                     | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-remove-client.test.ts:471`                     | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/oauth-remove-client.test.ts:488`                     | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/platform-view.test.ts:500`                           | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/platform-view.test.ts:600`                           | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/plugin-after-commit.test.ts:232`                     | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/telemetry-url-redaction.test.ts:155`                 | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/telemetry-url-redaction.test.ts:210`                 | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/core/sdk/src/telemetry-url-redaction.test.ts:290`                 | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/plugins/graphql/src/sdk/introspect-credential-logging.test.ts:26` | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/plugins/graphql/src/sdk/plugin.test.ts:911`                       | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/plugins/mcp/src/sdk/connection-pool-key.test.ts:30`               | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/plugins/mcp/src/sdk/invoke.test.ts:55`                            | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/plugins/mcp/src/sdk/plugin.test.ts:1673`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/plugins/mcp/src/sdk/plugin.test.ts:1707`                          | possible secret assignment (value not shown)                                           |
| med      | `secret-string:secret-assignment` | `packages/react/src/api/tracing.test.ts:20`                                 | possible secret assignment (value not shown)                                           |
| med      | `workflow-no-permissions`         | `.github/workflows/ci.yml`                                                  | no top-level permissions block (default token scope may be broad)                      |
| med      | `workflow-no-permissions`         | `.github/workflows/deploy.yml`                                              | no top-level permissions block (default token scope may be broad)                      |
| low      | `no-security-policy`              | `-`                                                                         | no SECURITY.md (how to report a vulnerability is undocumented)                         |
| low      | `workflow-unpinned-action`        | `.github/workflows/ci.yml:40`                                               | third-party action dorny/paths-filter pinned to 'v3', not a commit SHA                 |
| low      | `workflow-unpinned-action`        | `.github/workflows/ci.yml:86`                                               | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/ci.yml:109`                                              | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/ci.yml:137`                                              | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/ci.yml:183`                                              | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/ci.yml:261`                                              | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/ci.yml:348`                                              | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/ci.yml:381`                                              | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/ci.yml:465`                                              | third-party action useblacksmith/setup-docker-builder pinned to 'v1', not a commit SHA |
| low      | `workflow-unpinned-action`        | `.github/workflows/ci.yml:468`                                              | third-party action useblacksmith/build-push-action pinned to 'v2', not a commit SHA    |
| low      | `workflow-unpinned-action`        | `.github/workflows/deploy.yml:30`                                           | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/deploy.yml:78`                                           | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/deploy.yml:134`                                          | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/graph-slices.yml:27`                                     | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/pkg-pr-new.yml:47`                                       | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/pkg-pr-new.yml:106`                                      | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/preview-sweep.yml:36`                                    | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/preview.yml:44`                                          | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/preview.yml:114`                                         | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/publish-desktop.yml:96`                                  | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/publish-desktop.yml:283`                                 | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/publish-executor-package.yml:50`                         | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/publish-selfhost-docker.yml:51`                          | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/publish-selfhost-docker.yml:136`                         | third-party action useblacksmith/setup-docker-builder pinned to 'v1', not a commit SHA |
| low      | `workflow-unpinned-action`        | `.github/workflows/publish-selfhost-docker.yml:139`                         | third-party action docker/login-action pinned to 'v3', not a commit SHA                |
| low      | `workflow-unpinned-action`        | `.github/workflows/publish-selfhost-docker.yml:147`                         | third-party action useblacksmith/build-push-action pinned to 'v2', not a commit SHA    |
| low      | `workflow-unpinned-action`        | `.github/workflows/publish-selfhost-docker.yml:209`                         | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/publish-selfhost-docker.yml:244`                         | third-party action docker/login-action pinned to 'v3', not a commit SHA                |
| low      | `workflow-unpinned-action`        | `.github/workflows/publish-selfhost-docker.yml:305`                         | third-party action docker/setup-buildx-action pinned to 'v3', not a commit SHA         |
| low      | `workflow-unpinned-action`        | `.github/workflows/publish-selfhost-docker.yml:308`                         | third-party action docker/login-action pinned to 'v3', not a commit SHA                |
| low      | `workflow-unpinned-action`        | `.github/workflows/publish-selfhost-docker.yml:362`                         | third-party action docker/setup-buildx-action pinned to 'v3', not a commit SHA         |
| low      | `workflow-unpinned-action`        | `.github/workflows/publish-selfhost-docker.yml:366`                         | third-party action docker/login-action pinned to 'v3', not a commit SHA                |
| low      | `workflow-unpinned-action`        | `.github/workflows/release.yml:45`                                          | third-party action oven-sh/setup-bun pinned to 'v2', not a commit SHA                  |
| low      | `workflow-unpinned-action`        | `.github/workflows/release.yml:67`                                          | third-party action changesets/action pinned to 'v1', not a commit SHA                  |

### Review of the findings

A spot check of the high findings found only test fixtures, documentation examples, and local development defaults (for example a `postgres:postgres@127.0.0.1` connection string for a disposable dev database). No live credential was found. The medium and low findings come from the upstream code base and were not reviewed one by one in this change.

## Dependency audit

Not run. Re-run with `--run-audits` to query ecosystem advisory databases (uses the network).

## Post-quantum cryptography (PQC)

Reviewed 2026-12-03 against NSA advisory PP-26-4956, "Immediate Actions to Push Toward Post-Quantum" (2 December 2026), and CNSA 2.0.

### Shared reverse proxy (user-facing TLS)

Visitors reach this project only through the shared nginx reverse proxy (nginx 1.29, OpenSSL 3.5). The proxy terminates TLS with this http-level policy:

| Setting                       | Value                                                                                    |
| ----------------------------- | ---------------------------------------------------------------------------------------- |
| Protocols                     | TLS 1.3 only                                                                             |
| Key-exchange groups, in order | `SecP384r1MLKEM1024:X25519MLKEM768:X25519:secp384r1`                                     |
| Server cipher preference      | off (TLS 1.3 suites)                                                                     |
| Session tickets               | off                                                                                      |
| Audit                         | Each TLS request logs the negotiated group (`$ssl_curve`) to find classical-only clients |

Observed with an OpenSSL 3.5 client on 2026-12-03:

| Client offer                         | Result                                          |
| ------------------------------------ | ----------------------------------------------- |
| Default (`X25519MLKEM768`, `X25519`) | TLS 1.3, `X25519MLKEM768` (hybrid ML-KEM)       |
| `SecP384r1MLKEM1024` first           | TLS 1.3, `SecP384r1MLKEM1024` (CNSA 2.0 hybrid) |
| `X25519` only (classical client)     | TLS 1.3, `X25519` (fallback kept on purpose)    |
| TLS 1.2                              | Refused (protocol version alert)                |

Certificates are not part of this change. A separate task reissues them as ECDSA P-384.

### Self-host deployment

- The self-host image (`apps/host-selfhost/Dockerfile`: Bun build stages, distroless Debian 12 runtime) terminates TLS inside the container on its listener. A Bun preload, kept in a separate private repository, supplies the certificate. Bun uses its bundled BoringSSL, not the runtime image's OpenSSL 3.0, so the old base-image OpenSSL is not on the TLS path.
- Observed on 2026-12-03 with an OpenSSL 3.5 client on the private Docker network: `X25519MLKEM768` negotiated; the `X25519` classical fallback works. TLS 1.2 is still accepted with ECDHE and AEAD ciphers only, because `Bun.serve` ignores `minVersion`.
- The only client of that listener is the proxy above. It pins `proxy_ssl_protocols TLSv1.3` and verifies the certificate against a private CA. So the TLS 1.2 fallback is not used in practice.
- Code check: no `rejectUnauthorized: false` and no `NODE_TLS_REJECT_UNAUTHORIZED` in shipped code. `packages/core/sdk/src/testing/id-jag-test-support.ts` makes RSA-2048 keys for tests only. The OpenAPI fixtures contain `TLSv1` strings as API data only.

### Open items (triage)

- Enforce TLS 1.3 on the in-container listener when Bun honours `minVersion` on `Bun.serve`. Re-test with `openssl s_client -tls1_2` after each Bun upgrade.
- A second ingress path for tailnet clients runs on another host whose nginx uses OpenSSL 3.0. Clients on that path get `X25519` only until that host moves to OpenSSL 3.5 or passes TLS through to the proxy above.

## Reporting a vulnerability

See `SECURITY.md` if present. If it is missing, open a private security advisory on the repository host instead of a public issue.
