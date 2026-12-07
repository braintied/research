Created: 2026-11-29 16:10 ICT · Updated: 2026-11-29 · Version: 1

# What still runs on G's Mac, and where each piece goes

Source: `~/Library/LaunchAgents` (`com.braintied.*`, `ai.ora.*`, `ai.braintied.*`, `ai.galen.*`): 75 jobs. The raw
table is `2026-11-29-mac-launchd-inventory.tsv`, with label, state, keep-alive, schedule and command.

Destinations:
- **Inngest:** a scheduled function in cortex-worker (the fleet's one scheduler).
- **Service:** an always-on Fly app now, Hetzner later.
- **Host:** runs on whichever machine hosts sessions. It moves with the cloud operator.
- **Mac-only:** needs Apple software.
- **Retire:** already unloaded, so archive the plist.

Each move is proven running in the cloud before the Mac copy is unloaded. A deploy needs G's word.

## 1. Always-on services (15) → Fly now, Hetzner later

These are the ones that make the Mac a production server today. They go first.

| Job | What it is | Destination / note |
|---|---|---|
| ai.braintied.claude-max-bridge + claude-max-tunnel | serves the fleet through the Mac's Claude plan logins | service; logins from the vault (Track E broker). Highest risk if the Mac sleeps |
| ai.braintied.xai-oauth-bridge (+ xai-oauth-sync, hourly) | the same for Grok | service, plus Inngest for the sync |
| ai.ora.kimi-key-router | key router | service |
| com.braintied.plan-router | rotates the coding plans (Claude, Codex, Grok) | service, with shared state in Cortex (plan 2026-11-25 Phase 0.5) |
| com.braintied.watchtower-mission-runner | mission runner `mission-runner-1` (host mbp) | retire. The cloud runner `bt-coding-runner` replaces it |
| com.braintied.watchtower-manage | Watchtower manager | service, or fold into ora-watchtower |
| ai.ora.watchtower.term-host + term-host-tunnel | G's terminal door | host (operator) |
| com.braintied.kulti-workhorse | Kulti worker | service |
| com.braintied.utl20-build-runner, utl20-guide-agent | UTL20 runners | service |
| ai.galen.studio-video-runner | video runner | service; check whether it needs GPU or Mac media apps |
| com.braintied.ora-pgbouncer-proxy | local Postgres proxy for Mac clients | host: needed wherever sessions run |
| com.braintied.parlor-recover-brightdata | one-off recovery (KeepAlive on exit) | check whether it's finished, then retire |

## 2. Scheduled jobs (37) → Inngest in cortex-worker

Batched by area, so cloud runner tasks can move them once runner fixes #1882 and #1885 are live.

- **Watchtower:** capture-sweep (hourly), flush (5 min), grok-refresh (6 h), floor-snapshot (5 min; it reads this host's sessions, so it is host-bound until sessions move).
- **Cost and vendors:**
  - ai.ora.cost.sentigen-parity-check;
  - cost.vendor-monthly-sync;
  - cost-balance-probe;
  - higgsfield-credit-watch;
  - vendor-model-watch;
  - telnyx-port-watch;
  - vercel-fleet-audit;
  - spine-rates.
- **Security and hygiene:**
  - supabase-anon-exposure (already moving: ora-ai#1886);
  - credential-history-audit;
  - package-drift-audit;
  - parlor-migration-provenance;
  - vault-backup.
- **Knowledge and research:**
  - knowledge-embed-backfill;
  - prompt-craft-sync;
  - playa-art-ingest (hourly);
  - person-corpus-refresh-tucker;
  - mycelium-freshness;
  - session-verdict-sample;
  - capability-inventory-sync.
- **Agents and Kit:**
  - agent-qa (30 min);
  - kit-autopilot (2 min);
  - meeting-followup-runner (5 min);
  - openclaw-upgrade-lane;
  - travel-watch;
  - marketplace-watch;
  - mantra-portal-backup-health.
- **Sentigen:** sentigen-module-map-freshness, sentigen.recording-intake (check whether it reads local recordings).
- **Fleet:** ora-platform-refresh, land-plans (reads `~/.claude/plans`, so it moves with the plans), ai.galen.profile-regen.

Check each one for Mac paths (`~/...`) before moving it. A job that reads Mac files moves with the operator instead.

## 3. Host jobs (12): run wherever sessions run, so they move with the operator

agent-session-ingest, figma-mcp, marketplace-mcp, full-suite-poll, supervisor-daemons, launchd-coverage, worktree-prune,
repo-hygiene-audit, repo-cache-clean, log-rotate, locale-env, netuse.

## 4. Mac-only (4)

- **caffeinate, mac-timezone-report, tailscaled-user:** Mac housekeeping. They go away when the Mac stops being a server.
- **sentigen-apple-contacts-sync:** needs Apple Contacts. Move it to the agent laptop, or to CardDAV sync from iCloud.

## 5. Retire: already unloaded (7)

cloudflared-imessage, full-suite-nightly, kit-0, ai.ora.watchtower.pr-steward, ai.ora.watchtower.runner-1/2/3.
Archive the plists under `_archived/` (never delete).

## Order

1. The bridges and routers (Claude, xAI, Kimi, plan-router): the fleet depends on the Mac being awake for these.
2. The 37 scheduled jobs, as cloud runner tasks by area.
3. The remaining services.
4. Host jobs, when the operator is live.
5. Retire the unloaded plists.
