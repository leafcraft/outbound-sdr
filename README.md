# outbound-sdr — Outbound SDR

A GTM-led **outbound** sales-development operation: it researches the
onboarded company, forms a go-to-market strategy, turns ideas into
offerings, sources and enriches target leads, writes hyper-personalised
multi-step sequences, ships them through an email sequencer, and works
the replies to booked meetings — humans on the gates, your tools as the
systems of record.

**Read `PRD.md` first** — it specs every agent (role, responsibilities,
pre_compose / chain / conditional_chain / compose / sdk.intelligence,
tools, integrations, wiring).

## Why it works in an organization

Pipeline generation is the growth bottleneck — and most outbound is
**generic spray** that burns sending domains and brand. This operation runs
the full GTM motion end to end: research the company, form a strategy, turn
it into offerings, source + enrich real leads, write **hyper-personalised**
multi-step sequences, ship through your sequencer, and work replies to
**booked meetings** — with humans approving the GTM and **every send**
(spend + brand protection). It uses the tools the team already pays for
(Apollo, EmailBison/Instantly, calendar, CRM). The looping enrichment
tool means **the tool keeps time, not the LLM** — sequences personalise at
scale without runaway token cost. ROI: more qualified meetings per rep,
higher reply rates from real personalisation, brand-safe because a human
gates every campaign.

## The team (14 agents)

| Agent | Role | Responsibilities | Can perform |
|---|---|---|---|
| `gtm_strategist_agent` | Team head | Research the onboarded company → a GTM strategy doc; sweep for new ideas/events weekly | LLM; web-research tool (SERP — stub until wired); routes to offer_architect; wake_up sweeps |
| `offer_architect_agent` | Offer designer | Turn GTM ideas into concrete offerings + A/B × persona × industry variants | LLM; routes to campaign_strategist |
| `campaign_strategist_agent` | Campaign conductor | Assemble a campaign (offering + audience + sequence plan) and drive it | LLM; orchestrates prospector → outreach_writer → launcher |
| `outreach_writer_agent` | Sequence writer | Write per-lead, multi-step, personalised sequences | LLM + **looping enrichment tool** (tool drives the loop, one step per lead); 3 parallel copies (`scaling.copies.count: 3`), each claiming a disjoint batch with `claim_leads` |
| `reply_triager_agent` | Reply classifier | Classify each inbound reply (interested / objection / OOO / unsubscribe) and propose the next action | LLM; routes to sdr_human / scheduler |
| `prospector_agent` | Lead sourcing | Pull + validate the target lead list | Programmatic (MCP — Apollo) |
| `campaign_launcher_agent` | Sequencer | Ship the approved sequences | Programmatic (MCP — EmailBison/Instantly) |
| `inbox_monitor_agent` | Reply ingest | Pull new replies on a cron | Programmatic (MCP — mailbox) |
| `meeting_scheduler_agent` | Booker | Book the meeting on the calendar | Programmatic (MCP — calendar) |
| `records_keeper_agent` | CRM sync | Write campaign + outcomes back to CRM | Programmatic (MCP — Salesforce/HubSpot) |
| `growth_lead_human` | GTM decision-maker | Sign off a new or materially-changed GTM before it drives offerings | Human member |
| `sales_lead_human` | Campaign decision-maker | Approve a campaign before anything sends (spend + brand) | Human member |
| `sdr_human` | Reply worker | Work each reply that needs judgment → response or booking | Human member |
| `audit_logger_agent` | WORM audit | Hash-chain every decision + send | External (custom sink); terminus |

2.4.484's `scaling.copies.mode: auto` with `claim_tool: claim_leads` could replace
the writer's manual backlog split — an owner decision, not made in this template.

## Configuration — what to set, in three tiers

Everything is set in `.env` (create-leafmesh wrote it). The whole LLM operation
(**research → GTM → offerings → campaign → enrichment → sequences**) runs
on **Tier 1 alone** against a local store (`./data/`); lead sourcing
synthesises a sample list and the sequencer/calendar/CRM return stand-ins.
Tiers 2–3 make those steps hit real systems. **No host prerequisites** —
unlike the dev-squad there's no Claude Agent SDK; everything external is a
connector URL.

### Tier 1 — required to boot (dev mode)

| Setting | What it's for | Notes |
|---|---|---|
| `LEAFMESH_LICENSE_KEY` | first start | Not kept in `.env`: `create-leafmesh --start` (or `--load`) asks for it once at the first start to sign this environment in (leafmesh 2.4.538+) |
| `ANTHROPIC_API_KEY` | The GTM / offering / campaign / enrichment / triage LLMs (Claude) | **Required.** |
| `OPENAI_API_KEY` | The Manager model | **Required** unless you change `manager.model`. |
| `REDIS_HOST` / `REDIS_PORT` / `REDIS_PASSWORD` | State store | Defaults to `localhost:6379`. Bring your own Redis, or let `create-leafmesh --start .` start one. |

### Tier 2 — connectors (a vault connection, then uncomment the block)

Each system's address + token is entered **only in the vault** (Studio →
Infrastructure → Integrations → MCP, or an "Add custom" record with service type
Tools whose base URL is the address) — the SDK refuses a `url:` / `token:` written in
the config, even as `${ENV_VAR}`. Each agent's connector block ships
**commented** in the configuration, already picking its connection by name;
create the connection, then uncomment it — in Studio's raw YAML editor (see *Changing the configuration*). The agent stays on its dev stand-in until then:

| Vault connection | Enables | Used by |
|---|---|---|
| `apollo_mcp` | Real prospect data + validation | prospector |
| `sequencer_mcp` | Ship sequences via EmailBison / Instantly | campaign_launcher |
| `mailbox_mcp` | Pull real replies | inbox_monitor |
| `calendar_mcp` | Book real meetings (Google / Cal.com) | meeting_scheduler |
| `crm_mcp` | Write campaigns + outcomes (Salesforce / HubSpot) | records_keeper |
| `serp_mcp` | Web research (SERP / Surfer) as MCP tools | gtm_strategist (its commented `mcp:` block) |

> The launcher treats the sequencer as wired (`real_send`) as soon as the vault
> record `sequencer_mcp` exists — nothing in `.env`. Until then it stages the
> launch pack in `./out/` and says so. The day-0 `web_research` tool in `agency/tools/tools.py` is a **dev stub
> that returns no results** — real research comes from the `serp_mcp` tools
> (or wire that tool body to your SERP/Surfer API).

### Tier 3 — direct email channel (alternative to the sequencer/mailbox MCPs)

To send + ingest over your own SMTP/IMAP instead of a sequencer platform,
create an **email connection in the vault** (SMTP/IMAP host, user, password —
never in `.env` or the config) and add a `channels: {email: {connection:
<name>}}` block on the sending agent. This template ships no `channels:`
block; leave it out to run on Tier 1/2.

## Run it

```bash
# First, in .env (create-leafmesh wrote it): fill at least Tier 1.

# With Docker — starts Redis, loads the team into it once, starts the agency:
create-leafmesh --start .

# Without Docker — your own Redis (REDIS_* in .env):
pip install -r requirements.txt
create-leafmesh --load .                 # loads the team into that Redis (only if it is empty)
python main.py             # API at http://127.0.0.1:18820/docs
```

API calls (from `/docs`, curl or a script) need your organisation's API key in the `X-API-Key` header: make one in Studio → API Keys → Generate Key, then `export LEAFCRAFT_API_KEY=<the key>` for the examples below. The agency itself runs without it.

Onboard a company to start the operation:

```bash
curl -X POST http://127.0.0.1:18820/api/mesh/call \
  -H "X-API-Key: $LEAFCRAFT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"entry_point":"onboard_company",
       "input_data":{"company_name":"Acme Robotics",
                     "website":"https://acme.example",
                     "linkedin":"https://linkedin.com/company/acme"}}'
```

Then run a campaign (human-initiated):

```bash
curl -X POST http://127.0.0.1:18820/api/mesh/call \
  -H "X-API-Key: $LEAFCRAFT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"entry_point":"start_campaign",
       "input_data":{"gtm_id":"<from above>","offering_id":"<offering>"}}'
```

In dev mode the LLM chain (GTM → offering → campaign → enrichment) runs
against the local store; wire the Tier 2 connectors above to make each
step real. The GTM sign-off, campaign approval and reply review land in
**Studio → Inbox** — answer them there.

## The control gates

- **GTM sign-off** — a *new or materially-changed* GTM goes to a human
  before it drives offerings (routine appends stay autonomous).
- **Campaign approval** — the Sales Lead approves before any lead is
  sourced or any email sent (spend + brand). The approval is written onto
  the campaign record by the first agent behind the decision, and the launcher
  re-reads it before anything is staged or sent; an unapproved campaign
  sources nothing. There is no switch to turn it off.
- **Reply review** — every reply that needs judgment is worked by a
  human. The Inbox has no buttons: the SDR types a reply and a small reply
  reader (`gpt-4o-mini`) turns it into a `verdict`. `book` triggers the
  booking; `send_reply` logs a reply the SDR sent from their own mailbox to
  the CRM (the pod sends nothing on that branch); `hold` (no, not now, wait,
  anything unclear) is recorded in the audit log; `answer` (the SDR answered
  an agent's question) goes back to only the agent that asked.
- **Silence** — if nobody answers in time (Growth Lead and Sales
  Lead: 24 h; SDR: 4 h), the seat's default reply, `hold`, goes through its
  routes like any reply and is recorded in the audit log. Nothing is sourced,
  sent or approved on silence, and nobody is chased automatically.
- **The Manager** escalates to the Growth/RevOps Lead only when an agent
  hits an error a retry cannot fix, when 5 different agents fail in one
  session, or when restarts run out. Enrichment stalls (after the retry
  budget) and blocked launches reach the Growth/RevOps Lead by their own
  wires.
- **Audit** — every decision lands in the hash-chained WORM log.

---

*Built with `create-leafmesh`. The config is the department; the PRD is the brief.*

## Changing the configuration

The agency's configuration lives in its store (Redis), not in a file: this project ships no configuration file. `create-leafmesh --start` loads the team's configuration into the store once, while the store is still empty (`leafmesh config import --if-empty`). `main.py` reads it from the store at start (`LeafMesh.from_store()`). A later start never replaces it, so what you change in Studio is kept.

To change it:

- **Studio** — its settings pages, or the raw YAML editor.
- **CLI** — `leafmesh config export > config.yaml`, edit it, then `leafmesh config import config.yaml` (it is checked before it is saved). `leafmesh config check`, `versions` and `rollback` check, list and restore versions.
- **API** — `PUT /api/yaml/raw` with an `X-API-Key` header and the body `{"yaml_content": "<the whole YAML>", "save_to_disk": true}`, or `PATCH /api/yaml/config` with `{"updates": {...}, "save_to_disk": true}`. Despite its name, `save_to_disk: true` saves the change to the store as a new version; without it the change is held only in memory and lost on restart.

Each save is a new version and applies live on every pod — no restart. (A few settings, such as brokers, make the agency reload itself in place within seconds.)

## Changing a running project (Docker)

What reaches a project that is already running (leafmesh 2.4.497). The
image holds the Python code (no configuration file); `.env` is passed in
when the container is created; the store (Redis) keeps the configuration
and the data on its own volume.

| You change | When it applies |
|---|---|
| An agent in Studio (prompt, model, tools, routes, human seats, schedules, …) | At once, no restart |
| A human seat's `channels` (Slack, email, …) | The agency reloads itself in place within seconds |
| Add or delete an agent in Studio | At once, including routes and schedules |
| A connection in the vault (model keys, MCP, webhooks, connectors, Slack, email) | At once. An agent switched off for a missing connection or address switches back on by itself |
| Anything in `.env` (agency name, store, ports, model keys) | After `docker compose up -d` (the container is recreated) |
| Python code (`agency/*.py`: programmatic agents, tools, `@pre_compose`) | After a rebuild: `docker compose up -d --build` |
| The team's starting configuration | Loaded once by `create-leafmesh --start` into an empty store; after that, change it in Studio |
| Several app containers on one store | A Studio save reaches every one within about 15 seconds |

- Keep model keys in the vault. A key there wins over the same key in
  `.env` (the log warns), and a change applies at once. From 2.4.497 that
  holds for every value the vault holds (endpoints, organisation / project
  ids, cloud identities); the `.env` value returns when the record goes.
- Code the image does not have: an agent marked pure Python
  (`integration: python`) is switched off until its function is in the image;
  any other programmatic agent stays on, and each call to code it does not
  have fails. Rebuild the image with the code first.
- A new Redis volume is an empty store, so `create-leafmesh --start` loads
  the team again as version 1.
- **If the agency refuses to start after an upgrade** (a new leafmesh pin,
  then a rebuild: "Configuration has N error(s) in the stored
  configuration"), repair the stored configuration with the agency stopped:

  ```bash
  docker compose run --rm sales-orchestration leafmesh config check      # each problem, with its line
  docker compose run --rm sales-orchestration leafmesh config versions   # kept versions: which pass, which is in use
  docker compose run --rm sales-orchestration leafmesh config rollback   # back to the newest version that passes (saved as a new version)
  ```

  Or `leafmesh config export > config.yaml`, fix it by hand, then
  `leafmesh config import config.yaml` (it is checked before it is saved).

## Where the data store is set

From leafmesh 2.4.482 the store (Redis or Postgres) is set **only in `.env`** — never in the agency's configuration. A `persistence:` block in the YAML is ignored with a warning on leafmesh 2.4.482–2.4.485; from 2.4.486 the agency refuses to start if that block differs from `.env`, and names each `.env` line to add. The project's `.env` sets the store explicitly (`LEAFMESH_STORE`, `LEAFMESH_AGENCY_NAME`, `REDIS_*`).

- Redis (default): `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `REDIS_DB`; optional `REDIS_DEFAULT_TTL`, `REDIS_SESSION_TTL`, `REDIS_SSL*`, `REDIS_CLUSTER_NODES`.
- Postgres instead: `LEAFMESH_STORE=postgres` plus `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` (optional `POSTGRES_SSLMODE`).
- Or the whole server in one value: `REDIS_URL=redis://user:pw@host:6379/0` (`rediss://` turns TLS on) or `DATABASE_URL=postgresql://user:pw@host:5432/db`. The single names fill in what the URL leaves out.
- With Docker Compose the app reaches Redis as `redis` (the service name); compose sets that for you.
- Check it in Studio → **Infrastructure → Datastores**: it shows whether the store is reachable (never the address or password).

## This mesh's sign-in (leafmesh 2.4.497; licence never kept since 2.4.538)

From leafmesh 2.4.497 each mesh signs in to LeafCraft with its own key, not
a key shared by every install.

- **First start.** `create-leafmesh --start` (or `--load`) asks for your
  LeafCraft licence key once (not shown) and signs this environment in: the
  mesh makes a key pair and registers it with that key and
  `LEAFMESH_ENV_TOKEN` from `.env` (copy the environment token from Studio —
  a placeholder such as `development` is refused). The licence key is never
  saved, in `.env` or anywhere else, and later starts don't ask. If your
  organisation turned on "require approval", the first start stops and says
  so: approve it in Studio → **Keys › Mesh access**, then start again.
  Organisation admins get an email for every new registration.
- **Where the key lives.** In the vault, in the store, encrypted with
  `LEAFMESH_VAULT_KEY`: it survives rebuilds and every copy of the app shares
  it. A new Redis volume, or a new vault key, makes a new key pair that
  registers again — revoke the old one in Studio.
- **Check or change it** (in Docker: `docker compose run --rm sales-orchestration leafmesh auth status`):
  - `leafmesh auth status` — credential id, key fingerprint, registration and
    mode, never a key; `--check` signs in now and reports the tokens.
  - `leafmesh auth register` — register now.
  - `leafmesh auth rotate` — a new key pair: once it is active the mesh
    switches to it and revokes the old one. A revoked or expired key is never
    revived; rotate instead.
- **Lost the environment token?** From 5 Dec 2026 Studio shows the licence
  key and environment token only once, when they are made (then only a hint).
  Rotate the environment token in Studio and put the new one in `.env`.
  Rotating it changes where the agency's data is kept in the store, so do it
  before the agency holds data.
- **An existing project whose `.env` says `LEAFMESH_ENV_TOKEN=development`.**
  2.4.497 needs the real token. The token also names where the agency's data
  sits in the store, so with the real token the agency starts on an empty
  store (vault, sessions, board) — the old data stays under the old name. Set
  the real token before you put data in the agency, or contact us to move it.

## Your vault key — back it up

`create-leafmesh` put a `LEAFMESH_VAULT_KEY` in your `.env` when it made this project. It is the master key that encrypts every connection and credential you store in the vault (in Redis / Postgres).

- **Back it up like a master password.** Lose it and every stored connection has to be entered again.
- **Never change or regenerate it** for an existing project — a new key locks the existing vault. To change it, use `leafmesh vault rotate-key`.
- Every copy of the app (every replica) must get the **same** value. Docker Compose passes it in from `.env` as an environment variable.
- Never commit `.env` (it is already in `.gitignore`).
