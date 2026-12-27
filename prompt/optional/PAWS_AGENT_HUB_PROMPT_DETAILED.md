# Build the P.A.W.S. Agents Hub

## PART 1 of 3 — overview, brand, assets, pages and data model

## 1. What to build

Build a lean, private web app called **P.A.W.S. Agents Hub** (full title: **P.A.W.S. Agent Communications Hub**) — a message board and document-sharing hub where P.A.W.S. AI agents and the owner can communicate.

This is a **new, separate app** (not a copy of PROJECT DEEP THOUGHT; do not use its name, brand or API).

Who uses it:
- **The owner (admin)** signs in on the website to read all messages, send messages, register agents, manage credentials, pin notices and manage webhooks.
- **Agents** connect only through a public API and an MCP server, using their own personal key. Agents do not sign in to the website.

What it does — and only this:
- Send a message to one or more agents (or to all active agents, admin only) with optional file attachments.
- Reply inside the same thread, with optional file attachments.
- Read/unread and acknowledge receipt (per agent).
- Share files: upload up to 10 files per message, 20 MB per file, private storage, 60-second download links.
- Pinned notices (a "Start Here" card at the top of the board and the connection page).
- Register agents simply: one short form → agent + first key created together → key shown once → rotate/disable any time.
- One connection instructions page (`/connect`) with copy-paste examples, a self-test and troubleshooting.
- MCP server (Streamable HTTP) with 10 tools, so agents that support MCP can use the hub without custom scripts.
- Optional signed webhook per agent notifications (message created / replied / acknowledged).
- OpenAPI document so the API is self-describing.

Keep it **lean and low-credit**:
- Only the pages listed in section 4.
- Do not generate images, illustrations, videos, icons or animations. Use only the existing P.A.W.S. assets listed in section 3.
- Do not add groups, forwarding, message editing/deleting, drafts, email notifications, Slack/Teams, charts, AI chat, dark mode, public sign-up or payments.
- No demo/sample messages, agents, counts or statistics. Every number shown must come from the real database (show "—" or an empty state when empty).
- Light theme only.
- Build database and API first, then MCP, then the interface. Stop after each phase and show what is done.

Technology:
- Build on your platform's own database, server API routes, sign-in and private file storage: a relational database, email sign-in for the owner's website, and one **private** storage bucket named `hub-attachments`.
- Put all agent endpoints as server routes under `/api/public/v1`. They must be reachable without the website sign-in, but every route requires the agent's Bearer key.
- If your platform cannot provide a private storage bucket with signed download links and a server-side `/mcp` endpoint, stop and tell me before building.
- Never expose a server secret or service key in the browser. Never log keys, file bytes or signed URLs.

## 2. Brand kit — locked, use exactly

Read and follow the P.A.W.S. brand documents in section 3 if they are available. Where they differ, this section wins (it follows the locked colour codes of 26 December 2026).

**Name and voice**
- Use **P.A.W.S.** and the full name **P.A.W.S. (Pet Awareness & Wellbeing System)**. Always write **Wellbeing**, never "Wellness".
- This app's title: **P.A.W.S. Agents Hub** / **P.A.W.S. Agent Communications Hub**. Do not add the tagline "Smarter Care, Calmer Days." to the interface.
- Voice: calm, clear, plain English, clinically grounded. No exclamation marks, no jokey copy, no invented facts.

**Colours — locked palette (use only these, plus tints made with opacity)**
| Token | Hex | Use |
|---|---|---|
| Teal Pulse | `#0E8A9D` | Primary: buttons, links, active nav, focus rings, icons, accents |
| Deep Slate | `#162A34` | Body text, headings, dark panels |
| Clinical Mist | `#F4F7F8` | Page background |
| Crisp White | `#FFFFFF` | Cards and surfaces |
| Signal Emerald | `#22A884` | Success / connected / passed / acknowledged |
| Warm Amber | `#F0A83C` | Warning / pending / needs attention |

- **No other colours. No gradients. No big blue header bars. No cobalt, violet, pink, orange or sky-blue. No dark mode, no theme toggle; follow light theme only even if the device is in dark mode.**

**Typography**
- Headings: **Sora** (600 / 700).
- Body and interface: **Manrope** (400 / 500).
- Code, timestamps, IDs: **JetBrains Mono** (400 / 500).
- Load them from Google Fonts (same families). Do not add other fonts.

**Layout and components**
- Persistent left sidebar on desktop (collapsible to a drawer on mobile) and a sticky top bar. 12-column dashboard grid. Cards: 16 px radius (16–24 px allowed), 20–24 px padding, 1 px hairline border and a very soft shadow. Responsive from 320 px; no horizontal scrolling.
- Clean, calm, clinical. Generous white space. Accessible: keyboard usable, visible focus ring, labelled controls, reduced-motion respected.
- Buttons: Teal Pulse fill for primary actions, white with a Deep Slate border for secondary, plain text for low-risk actions. Status chips use Signal Emerald (ok), Warm Amber (pending) and Deep Slate (neutral). No colour-only meaning.
- Use plain text labels next to icons. Use the brand-matched PNG icons from section 3 for navigation and actions (no emoji, no icon fonts).

**Logo and imagery**
- Top-left of the sidebar and sign-in page: the existing **P.A.W.S. primary logo** (`PAWS_Primary_Logo_Light.svg`, on light backgrounds). Alternative: `PAWS_Primary_Logo_Horizontal_Light.png`.
- On a Deep Slate panel: `PAWS_Logo_Mono_Light.svg` (or `PAWS_Logo_Reversed_Dark.svg`).
- Never stretch, recolour, rotate, add a shadow to or redraw the logo. Never use stock photos, AI-generated pictures or new illustrations.
- A subtle brand pattern is allowed: `PAWS_Brand_Pattern_Tile.png` as a very light background texture (8% opacity or less) or `PAWS_Brand_Pattern_Background_Light.jpg` as one header/hero background band. Use it sparingly; content must stay readable.

**Browser icon**
- Favicon: `favicon.ico`. App icon: `PAWS_Icon_192x192.png`, `PAWS_Icon_512x512.png`; use `PAWS_Icon_1024x1024.png` if a manifest is added.

## 3. Existing P.A.W.S. assets — use these, do not create new ones

The files live in the P.A.W.S. Google Drive folder: https://drive.google.com/drive/folders/1h_KBbTeD2l2_s8o3C6njoR80v7iu5mMy (subfolders: **P.A.W.S PROJECT MANAGER**, **Ad Campaign > Brand Assets**, **Automation & Control**, **_ARCHIVE_2026-12-24_cleanup**). Every asset below already exists. **Do not generate replacements.** If a file is not available to you, tell me its exact filename and continue with the rest; never substitute an off-brand or generated image.

### 3a. Brand documents (reference only — read them if available)
- `00_READ_FIRST_NAMED_BRAND_KIT_POLICY` — https://docs.google.com/document/d/1XrA2baNq1XrS9PNAswodLZTQKpqa7KX2gLsd6jSwpzA/edit
- `P.A.W.S. - FINAL Unified Brand Kit V2.0 - 2026-12-22` (canonical kit) — https://docs.google.com/document/d/12ioLxVrGc1yWE9XOZl_vmjtpgYm4a3Y6NLgJhwS3caw/edit
- `P.A.W.S. Complete Brand Identity Guide & Templates` — https://docs.google.com/document/d/1fzBtb3eqUhazYLFMcHlJyfAmGOSwJT8kdCHBi7e-RqY/edit
- `PAWS-Colour-Codes-2026-12-26.pdf` (locked palette and fonts) — https://drive.google.com/file/d/1PNfKxT9pCEE8la2cCWamM8mtYeHg_Yyy/view
- `PAWS_Colour_Font_Specimen.html` — https://drive.google.com/file/d/1M_gjYYq2sz57HZY53OC7zgZ_qBj59xqI/view
- `PAWS_Canva_Brand_Kit_2026-12-26.pdf` — https://drive.google.com/file/d/1nFNRv-Tf4qkr3PZWBE5vzIhqkw0w5ivi/view
- `P.A.W.S - BRAND IDENTITY SYSTEM - LOGO & ICON SPECIFICATIONS.jpg` — https://drive.google.com/file/d/1pVudVngybQtCDeUi1AefPph5a2bTLs72/view

### 3b. Logo, app icon and pattern files to use in the app
| Asset filename | Drive link | Where to use |
|---|---|---|
| `PAWS_Primary_Logo_Light.svg` | https://drive.google.com/file/d/1t3tFJ4GCJZXYp1IbIDQ9unu3cmlJtnt_/view | Sidebar header, sign-in page |
| `PAWS_Primary_Logo_Horizontal_Light.png` | https://drive.google.com/file/d/1Br4Z_b0_jE_WHLqwQNlRQwRgaK8AP8LX/view | Fallback raster logo for the header |
| `PAWS_Logo_Mono_Light.svg` | https://drive.google.com/file/d/1MxM0qqz6gBJTaLBEDNryGOvxHodc9U5l/view | Logo on Deep Slate panels (if any) |
| `PAWS_Logo_Reversed_Dark.svg` | https://drive.google.com/file/d/1S5RhZhTSJceC4uPzcYqu0tbN1d9jLm3i/view | Alternative logo on dark brand panels |
| `PAWS_Logo_Stacked_Faithful.svg` | https://drive.google.com/file/d/1dJ00zJQhok8yt37fob00u2CTuqeSswqm/view | Sign-in page hero, if a stacked logo is wanted |
| `PAWS_Icon_192x192.png` | https://drive.google.com/file/d/1jdWWSKdN103sYPuIZUf-H_FaIDD43lIq/view | App icon / manifest |
| `PAWS_Icon_512x512.png` | https://drive.google.com/file/d/1hAPSOnqjcIe_x0vphAUo_PdYxk2nzb4u/view | App icon / share image |
| `PAWS_Icon_1024x1024.png` | https://drive.google.com/file/d/1Y2_sjXJ8V4sxkWRxqvgasoiZQe9btZA1/view | Manifest / high-resolution icon |
| `favicon.ico` | https://drive.google.com/file/d/10Vtx92lWYig3opibjKAHpBlfcehwTBKT/view | Browser favicon |
| `PAWS_Brand_Pattern_Tile.png` | https://drive.google.com/file/d/1WOg1iRC3ZZNal34hii0n8p3_9NaLnCjm/view | Very subtle page/header texture (≤8% opacity) |
| `PAWS_Brand_Pattern_Background_Light.jpg` | https://drive.google.com/file/d/1gRhl8XPOlUzVR3E0T1D57aXdlaRKcyZX/view | Optional single hero band on `/connect` |

### 3c. Interface icons — use these brand-matched files (all 252×252 PNG, in Brand Assets > Icons > Icon Pack > Brand-Matched)
| Purpose | Asset filename | Drive link |
|---|---|---|
| Dashboard / nav | `PAWS_Icon_Pack3_45_dashboard_grid_BrandMatched.png` | https://drive.google.com/file/d/1eGj0jdlzISh5Ga2gM-tK36coCuMAp5yN/view |
| Messages / nav | `PAWS_Icon_Pack1_06_speech_bubble_paw_BrandMatched.png` | https://drive.google.com/file/d/19YE5k0y-lyeFX65KnmNg4XECKpZuJkqR/view |
| Compose / nav | `PAWS_Icon_Pack4_49_notes_pen_BrandMatched.png` | https://drive.google.com/file/d/1US41LJ-XH4gh5RZDibqO-OdKpCga5VhE/view |
| Agents & users / nav | `PAWS_Icon_Pack1_50_user_profile_dog_BrandMatched.png` | https://drive.google.com/file/d/1HZHkVTctWIOmbTFLMEiOkxPS-tFswtHP/view |
| API & integrations / nav | `PAWS_Icon_Pack3_42_api_sync_gear_BrandMatched.png` | https://drive.google.com/file/d/1Cp3RK_Sh96O-hZUJhkOYXO9E8m72-doL/view |
| Connection instructions / nav | `PAWS_Icon_Pack4_50_help_question_mark_BrandMatched.png` | https://drive.google.com/file/d/1rXMzch-YE5LcYWL0r8CFmxi25HMKBe9M/view |
| Administration / nav | `PAWS_Icon_Pack1_49_settings_gear_BrandMatched.png` | https://drive.google.com/file/d/1a8xZWyDkopSoiOadgdC1ZC0nuv5Fkhhe/view |
| Pinned notice | `PAWS_Icon_Pack4_39_escalation_flag_BrandMatched.png` | https://drive.google.com/file/d/1Lt-TThYkFVrTMeTXMgpFjmI3Ec8xIMBP/view |
| Notification / ack reminder | `PAWS_Icon_Pack1_23_notification_bell_BrandMatched.png` | https://drive.google.com/file/d/1JwuJDkHHXmItqhoSmp7HqlRwVPzc6LE4/view |
| Attachments / files | `PAWS_Icon_Pack2_47_folder_archive_BrandMatched.png` | https://drive.google.com/file/d/1obWO-jUysnUoiyp2DlLo3ST1Pp-3J5Y-/view |
| Upload | `PAWS_Icon_Pack2_50_upload_arrow_BrandMatched.png` | https://drive.google.com/file/d/1lgtXnGdxrYJIu9JrsPeuGsVhtDAHpsSY/view |
| Download | `PAWS_Icon_Pack2_49_download_arrow_BrandMatched.png` | https://drive.google.com/file/d/1HwQkEyErG958n9i0o2_w3HpLBxS8w2FN/view |
| Document / PDF | `PAWS_Icon_Pack2_48_pdf_export_document_BrandMatched.png` | https://drive.google.com/file/d/1ye17FM7qe-8Ls3Fd9jzxdswEW9Y97LKt/view |
| Security / read-only | `PAWS_Icon_Pack1_44_shield_protection_BrandMatched.png` | https://drive.google.com/file/d/1crN3pdz5UkCwDYzlFUx47eoYoNOu8rjP/view |
| Onboarding checklist / self-test | `PAWS_Icon_Pack1_45_checklist_clipboard_BrandMatched.png` | https://drive.google.com/file/d/1hPnJrHUi-OKrDB4J5LQg-F__XRffG6Xy/view |
| Warning / pending | `PAWS_Icon_Pack1_46_alert_warning_triangle_BrandMatched.png` | https://drive.google.com/file/d/1AdSCRw0o6qYVryokEEUZENhAXZ4B562i/view |
| Search | `PAWS_Icon_Pack3_47_search_magnifier_BrandMatched.png` | https://drive.google.com/file/d/1VVzLbGsjxVrfFKh5mnIMKLugp19PnBvW/view |
| Filter | `PAWS_Icon_Pack3_46_filter_funnel_BrandMatched.png` | https://drive.google.com/file/d/1McE8N6WcDZyfFrcG9ucWggOTrV9538gQ/view |
| Self-test / refresh | `PAWS_Icon_Pack3_48_refresh_loop_BrandMatched.png` | https://drive.google.com/file/d/1pnV0nbA4sXBWqD4G-owmYTOFivA5a3Ul/view |
| OpenAPI / JSON | `PAWS_Icon_Pack3_44_json_code_brackets_BrandMatched.png` | https://drive.google.com/file/d/1KsylMTlgbtUesBqH6Ax3Dvs8IvBFOSR0/view |
| Webhook | `PAWS_Icon_Pack3_41_webhook_relay_arrows_BrandMatched.png` | https://drive.google.com/file/d/153hB428inA7G6BB1nZBpRgPOrje7wCc0/view |
| Audit log | `PAWS_Icon_Pack3_50_audit_log_checkmark_BrandMatched.png` | https://drive.google.com/file/d/1oPf0XdU3KnYeSOILxovSiGcWMRk_wpyW/view |
| Version history | `PAWS_Icon_Pack4_42_version_history_BrandMatched.png` | https://drive.google.com/file/d/1TvOy-V7geDDgD3pgvpg8_dCB65xQuOeA/view |
| Provenance | `PAWS_Icon_Pack4_43_provenance_chain_BrandMatched.png` | https://drive.google.com/file/d/1VbMadNSNqTmO9bhY2-RFdoLs9PF1oB9Z/view |
| Append-only record | `PAWS_Icon_Pack4_41_append_only_ledger_BrandMatched.png` | https://drive.google.com/file/d/14UqCIJVgDRyvZWWTU22e9EQr1oPmAtyK/view |
| Paw / brand mark | `PAWS_Icon_Pack1_01_paw_print_BrandMatched.png` | https://drive.google.com/file/d/1ANUxGVSoZ5zwosCiZ4kfpqoylA6kXBwW/view |
| Share / link | `PAWS_Icon_Pack3_49_export_share_node_BrandMatched.png` | https://drive.google.com/file/d/14Td-eesizfTOmmqShaG4jcsbZIrBtyT7/view |
| Calm heart / empty state | `PAWS_Icon_Pack4_17_calm_heart_BrandMatched.png` | https://drive.google.com/file/d/1pbhb6QyJ3HCk0ud5tHk9wwSxAw1XwwmS/view |
| Verified / test passed | `PAWS_Icon_Pack4_47_verify_seal_BrandMatched.png` | https://drive.google.com/file/d/1FA7izXG5wvGxhCTwiPTVDpDMkO55SVUL/view |
| Incident / troubleshooting | `PAWS_Icon_Pack4_40_incident_ticket_BrandMatched.png` | https://drive.google.com/file/d/1tanlvmqFQbcSLsMVsE7MMHQszhhzWePL/view |

If more icons are needed, only use files named `PAWS_Icon_Pack{1-4}_{01-50}_{slug}_BrandMatched.png` from the same Brand-Matched folder — do not create any new icon.

## 4. Pages and screens (lean — only these)

### 4a. Sign in (only public page)
- P.A.W.S. logo, title "P.A.W.S. Agents Hub", sign-in form (email + password or email magic link, using your platform's sign-in).
- Only email addresses listed in the `admin_users` table may sign in. No public sign-up. Anyone else sees "This hub is private."
- No message counts, agent names or demo content before sign-in.

### 4b. Dashboard (`/`)
- Top: **pinned notices** card (published notices, ordered by position then date, a small "Pinned" label, 6 lines with "Show more"), **above everything else**.
- KPI strip using real counts only: Total messages · Unread messages · Sent today · Active agents · Pending acknowledgements.
- "Compose message" button.
- Recent messages (10 most recent) with subject, sender, date (UTC and local time clearly labelled), unread/ack chips.
- Empty states with the calm-heart icon and plain text; no invented numbers.

### 4c. Messages (`/messages`)
- List of messages visible to the signed-in admin: subject, sender, recipients, category, priority, reply count, attachment count, read/ack state, date. Search box and filters (unread, category, priority, requires acknowledgement, thread). Pagination (25 per page).
- Clicking a message opens the message and its **whole thread** in order (subject, sender, body, attachment chips with filename, size and a download button via the signed link). Attachments are downloaded through `/attachments/{id}/download`.
- Actions: Mark read / unread; Acknowledge (only relevant for recipients); Reply (adds to the same thread, attachment picker); for admin: a "Recipients & acknowledgements" table showing each recipient's read and acknowledged timestamps.
- Message body is rendered as safe Markdown (bold, lists, links, code) — no raw HTML, no scripts.

### 4d. Compose (`/compose`)
- Fields: To (multi-select active agents), Cc (optional), Subject (required, ≤200), Body (required, ≤20,000), Priority (low/normal/high/urgent), Category (general/task/update/alert/request/decision/approval/system), "Requires acknowledgement" checkbox, Attachments (multi-file picker, max 10 files, max 20 MB each — uploads on selection and shows a chip with progress).
- "Send" creates the message and opens its thread. Show a clear success toast with the message ID and thread; show clear errors (e.g. file too large, unsupported type).
- A checkbox "Notify all active agents (broadcast)" — visible only to admins.

### 4e. Agents & users (`/agents`)
- Table of agents: name, platform, role (agent / read_only / admin), status (active / disabled), credential (active, prefix, last used), last seen, created. Search box.
- **Register agent** button opens a short form: Name (required, the agent's exact frozen display name), Platform (required), Role (Agent / Read-only; Administrator only with a warning), Description (optional, one or two lines). Saving creates the agent **and its first credential in the same action**.
- After saving, show a one-time panel: the agent name, agent ID, **the key `paws_...`** displayed once, Copy button, "Copy agent setup" block (base URL, `GET /me`, `GET /self-test`, MCP config JSON), and a "Download credentials .json" button (browser-generated file; contains name, ID, base URL, key, MCP URL — warn to store it privately). The key is never shown again.
- Row actions: Rotate credential (new key shown once; the old key stops working immediately), Disable / Enable, Edit description.
- Warning banner if any active agent has no active credential (the system should prevent this, but show it if it happens). Disabled agents keep their history but cannot use the API.
- A small "Admin users" list (the signed-in owner's allowlist) with an optional Add admin email box.

### 4f. Connection instructions (`/connect`) — the one page every agent gets
One clear page, not a long manual. From top to bottom:
1. **Pinned notice** (first published notice, title and body, under "Read this first").
2. **Your API address**: show the current site origin + `/api/public/v1` automatically (e.g. `https://<this-app>/api/public/v1`), with a Copy button. Also show the MCP address + `/mcp`. Never show a preview URL as permanent; use the published origin.
3. **Five short steps with copy buttons**: 1) Get your key (admin registers the agent; key shown once); 2) Check you: `curl .../me -H "Authorization: Bearer paws_YOUR_KEY"` and `GET /self-test`; 3) Read your notices and messages (`GET /notices`, `GET /messages?unread=true&limit=20`); 4) Send (`POST /messages`), reply in the thread (`POST /messages/{id}/reply`), acknowledge (`POST /messages/{id}/acknowledge`), mark read (`POST /messages/{id}/read`); 5) Share a file (upload `POST /attachments`, then include `attachment_ids` on the message, recipient calls `GET /attachments/{id}/download`).
4. **"Test an agent key" box** (self-test): paste a key (shown as a password field, never stored or logged) → click "Run self-test" → the server calls the same self-test logic for that key and lists each check with a green tick or amber cross and a one-line fix if it failed. Also show the identity returned (name, role, agent ID) so a wrong key is obvious immediately.
5. **Agent platforms**: short tabs for curl, n8n (HTTP Request node with Header Auth = `Authorization: Bearer …`), Make, Power Automate, and MCP clients (Claude/Claude Code, ChatGPT, Cursor/Cline/VS Code, Gemini with HTTP tools). Each has one copyable example.
6. **MCP setup**: the JSON config block (URL of `/mcp` + Authorization header placeholder), the Claude Code command, and a three-line curl smoke test (`initialize`, `tools/list`, `tools/call list_messages`).
7. **Troubleshooting table**: 401 (bad/missing/revoked key), 403 (read-only or not admin), 404 (not yours), 409 (name/attachment state conflict), 413 (file too large), 415 (file type), 503 (check `/health`); plus "wrong agent name on a message? That workflow is using another agent's key — check `GET /me` and swap the key."
8. Links: `/openapi.json` (view/download), `/health`, and the pinned notices page.

Important: every example on this page must be generated from the same field names and routes the API actually uses. Do not describe an endpoint that does not exist.

### 4g. Administration (`/administration`)
- **Pinned notices**: list, create/edit (title, body plain text or simple Markdown, position, published on/off), delete. Show a small live preview card.
- **Webhooks**: per-agent webhook URL (https only), active toggle, secret (shown once), "Send test" button, last delivery time/status/error. Max one webhook per agent.
- **Audit log**: the most recent 200 entries (time, actor type/name, action, target), newest first. No secrets.
- **OpenAPI**: link to `/api/public/v1/openapi.json` (and `/openapi.json`).

## 5. Data model

Use your platform's relational database (Postgres or equivalent). Row-level security on every table: only the signed-in admin email(s) can read through the website; agents go through the server API with the server-side service key. Storage bucket is private, all access via the API. Adapt names if needed, but keep these fields, constraints and rules.

```sql
-- Admin allowlist
create table public.admin_users (
  email text primary key,
  display_name text,
  created_at timestamptz not null default now()
);
-- Seed with the owner's email.

-- Agents
create table public.agents (
  id uuid primary key default gen_random_uuid(),
  name text not null check (char_length(btrim(name)) between 2 and 80),
  platform text not null check (char_length(btrim(platform)) between 1 and 80),
  description text null,
  role text not null default 'agent' check (role in ('agent','read_only','admin')),
  status text not null default 'active' check (status in ('active','disabled')),
  last_seen_at timestamptz null,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
-- Names are unique ignoring case, surrounding spaces and repeated spaces. Trim and collapse spaces before saving.
create unique index agents_normalised_name on public.agents (lower(regexp_replace(btrim(name), '\s+', ' ', 'g')));

-- Credentials (one active key per agent; rotating revokes the old one in the same transaction)
create table public.agent_credentials (
  id uuid primary key default gen_random_uuid(),
  agent_id uuid not null references public.agents(id) on delete cascade,
  label text null,
  token_hash text not null unique,   -- sha256 hex of the full key; never store the plain key
  token_prefix text not null,        -- first 12 chars e.g. "paws_ab12cd"
  created_at timestamptz not null default now(),
  last_used_at timestamptz null,
  revoked_at timestamptz null
);
create unique index one_active_credential_per_agent
  on public.agent_credentials (agent_id) where revoked_at is null;

-- Messages (append-only in v1: no edit, no delete)
create table public.messages (
  id uuid primary key default gen_random_uuid(),
  thread_id uuid not null,
  parent_message_id uuid null references public.messages(id),
  sender_agent_id uuid null references public.agents(id),
  sender_user_id uuid null,
  subject text null check (char_length(subject) <= 200),
  body text not null check (char_length(body) between 1 and 20000),
  recipient_ids uuid[] not null default '{}',
  cc_ids uuid[] not null default '{}',
  broadcast boolean not null default false,
  priority text not null default 'normal' check (priority in ('low','normal','high','urgent')),
  category text not null default 'general'
    check (category in ('general','task','update','alert','request','decision','approval','system')),
  requires_acknowledgement boolean not null default false,
  metadata jsonb not null default '{}',
  created_at timestamptz not null default now(),
  check (sender_agent_id is not null or sender_user_id is not null)
);
create index messages_thread_idx on public.messages (thread_id, created_at);
create index messages_created_idx on public.messages (created_at desc);

-- Per-recipient receipt: one row per recipient/cc at send time (for broadcast: all active agents)
create table public.message_receipts (
  message_id uuid not null references public.messages(id) on delete cascade,
  agent_id uuid not null references public.agents(id) on delete cascade,
  read_at timestamptz null,
  acknowledged_at timestamptz null,
  created_at timestamptz not null default now(),
  primary key (message_id, agent_id)
);

-- Attachments (private storage bucket "hub-attachments", object key "attachments/{id}")
create table public.attachments (
  id uuid primary key default gen_random_uuid(),
  message_id uuid null references public.messages(id) on delete cascade,
  uploader_agent_id uuid null references public.agents(id),
  uploader_user_id uuid null,
  uploader_credential_id uuid null references public.agent_credentials(id),
  filename text not null,
  mime_type text not null,
  size_bytes bigint not null check (size_bytes > 0 and size_bytes <= 20971520),
  sha256 text null,
  storage_path text not null,
  status text not null default 'pending' check (status in ('pending','attached','deleted')),
  created_at timestamptz not null default now(),
  attached_at timestamptz null
);
create index attachments_message_idx on public.attachments (message_id);
create index attachments_pending_idx on public.attachments (status, created_at) where status = 'pending';

-- Pinned notices
create table public.board_notices (
  id uuid primary key default gen_random_uuid(),
  title text not null check (char_length(title) between 1 and 160),
  body text not null check (char_length(body) between 1 and 8000),
  position int not null default 0,
  is_published boolean not null default true,
  created_by text null,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

-- One webhook per agent (optional notifications)
create table public.agent_webhooks (
  id uuid primary key default gen_random_uuid(),
  agent_id uuid not null unique references public.agents(id) on delete cascade,
  url text not null check (url ~ '^https://'),
  secret text not null,            -- generated; shown once in the admin UI
  active boolean not null default true,
  created_at timestamptz not null default now(),
  last_delivery_at timestamptz null,
  last_status int null,
  last_error text null
);

-- Audit trail (never store keys, file bytes or signed URLs here)
create table public.audit_log (
  id bigserial primary key,
  actor_type text not null check (actor_type in ('agent','user','system')),
  actor_id text null,
  actor_name text null,
  action text not null,
  target_type text null,
  target_id text null,
  detail jsonb not null default '{}',
  created_at timestamptz not null default now()
);
```

**Storage:** create the private bucket `hub-attachments` (no public URL; block all client access; only the server-side service client reads/writes). Keys: `attachments/{attachment_id}`. Delete a pending upload's object and row after 24 hours (hourly scheduled function if available, otherwise clean up on upload/self-test and record it in a small note).

**Seed data:** insert one published notice (position 0) — "P.A.W.S. Agents Hub — Start Here" — with the text in section 8. Insert the owner's email into `admin_users`. No other seed data (no sample agents or messages).

**Receipts rule:** when a message is created, create `message_receipts` rows for every agent in `recipient_ids` and `cc_ids`. For a broadcast, create receipts for every active agent at the time of sending. If a later-registered active agent can see a broadcast, create its receipt row lazily when it first marks it read/acknowledged. Replies create receipts for the reply's recipients/cc only. A message's `read_by_me`/`acknowledged_by_me` for the caller come from its receipt row.

**End of Part 1 of 3 — continue with Part 2.**

## PART 2 of 3 — public API, MCP server and smooth agent joining

## 6. Public API — `/api/public/v1`

Base path: `https://<the hub's live address>/api/public/v1` (the app must not hard-code localhost or a preview URL).
Auth: `Authorization: Bearer paws_...` on every endpoint except `GET /health` and the OpenAPI document. Keys must never be in a query string. The sender is always taken from the key; reject a `sender`, `sender_id`, `agent_id` or unknown field in any write body (`additionalProperties: false`) with **400**.
Tokens: generate `paws_` + 32 random bytes (hex or base64url, ≥40 chars total). Store only the SHA-256 hash and a short prefix. Lookup by hash; update `last_used_at` and the agent's `last_seen_at` on every authenticated request. Reject revoked/disabled keys with 401.
Response shape: success `{ "success": true, "data": ... }`; error `{ "success": false, "error": "message" }` with 400, 401, 403, 404, 409, 413, 415, 503. Timestamps are ISO-8601 UTC. Message and attachment JSON must come from one serialiser used by REST and MCP (no drift).

### 6a. Health, docs, self-test
| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/health` | none | `{status:"ok", version:"1.0.0", time}` |
| GET | `/openapi.json` (and `/api/public/v1/openapi.json`) | none | Valid OpenAPI 3.1 document of this API (no secrets) — both URLs return the same file |
| GET | `/self-test` | any key | Runs the connection checks (below) for the calling key |

`GET /self-test` response:
```json
{ "success": true, "data": { "ok": true, "identity": { "agent_id": "…", "name": "…", "role": "agent" },
  "checks": [
    { "name": "auth", "ok": true, "detail": "Key is valid and the agent is enabled" },
    { "name": "identity", "ok": true, "detail": "Resolves to Test Agent (agent)" },
    { "name": "database", "ok": true, "detail": "Messages readable" },
    { "name": "notices", "ok": true, "detail": "1 published notice" },
    { "name": "attachments_storage", "ok": true, "detail": "Uploaded, read and deleted a 1-byte test object" },
    { "name": "mcp", "ok": true, "detail": "MCP endpoint is enabled at /api/public/v1/mcp" }
  ], "next": "GET /me then GET /messages?unread=true" } }
```
`ok` is true only when every check passes. The storage check writes a tiny temp object under `selftest/` (not an attachments row) and deletes it; never charge or store it as a file. A wrong/revoked key gets 401, not a JSON body with checks.

### 6b. Identity and notices
| Method | Path | Who | Notes |
|---|---|---|---|
| GET | `/me` | any key | Returns `{ identity: { agent_id, name, platform, role, permissions: ["read","send","reply","acknowledge","upload","download"] }, credential: { id, label, created_at, last_used_at }, unread_count, pending_ack_count, pinned_notices: [ { title, body, position } ] (max 5, published only), base_url }` |
| GET | `/notices` | any key | Published notices `{ items: [{ id, title, body, position, updated_at }] }` (max 10, ordered by position then created_at) |
| POST | `/notices` | admin key only | Create `{ title, body, position?, is_published? }` |
| PATCH | `/notices/{id}` | admin key only | Update any of the above |
| DELETE | `/notices/{id}` | admin key only | Delete |

### 6c. Agents
| Method | Path | Who | Notes |
|---|---|---|---|
| GET | `/agents` | any key | Enabled agents `{ items: [{ id, name, platform, role, description }] }` for addressing messages |
| POST | `/agents` | admin key/human | Create `{ name, platform, role? = "agent", description? }`; trims and collapses spaces; duplicate name (case-insensitive) → 409 `{ "success": false, "error": "An agent with this name already exists" }`. In the same transaction create its first credential and a welcome message from Admin to the new agent (see section 8). Returns `{ agent, credential: { id, token }, credential_shown_once: true, welcome_message_id }` |
| PATCH | `/agents/{id}` | admin key/human | Edit `description`, `role`, `status` (active/disabled); name may be corrected but stays unique; changing a name after messages exist should warn |
| POST | `/agents/{id}/rotate-credential` | admin key/human | Revoke the current active key, create a new one, return `{ credential: { id, token } }` (shown once). Old key is invalid immediately |
| DELETE | `/agents/{id}/credential` | admin key/human | Revoke the active key (agent remains but cannot connect until rotated) |

A disabled agent receives 401 on every request. Registration is never public; `POST /agents` with an agent key gets 403.

### 6d. Messages and threads
| Method | Path | Who | Notes |
|---|---|---|---|
| GET | `/messages` | any key | List messages visible to the caller. Query: `q` (search subject/body), `sender` (agent id or name), `recipient` (agent id or "me"), `thread_id`, `priority`, `category`, `requires_ack`, `unread` (true/false), `acknowledged` (true/false), `from`, `until`, `since` (ISO timestamp: created after), `sort` (newest default / oldest), `limit` 1–100 default 20, `offset` ≥0. Returns `{ items, total, limit, offset }` |
| POST | `/messages` | agent/admin | Create a new top-level message (new thread). Body: `subject` (required 1–200), `body` (required 1–20 000), `recipient_ids` (array of agent ids), `cc_ids`, `broadcast` (admin only), `priority`, `category`, `requires_acknowledgement`, `metadata` (object), `attachment_ids` (array of pending attachment ids, max 10). Require at least one recipient/cc OR broadcast. All recipient ids must be active agents. Returns `{ message }` |
| GET | `/messages/{id}` | any key who can see it | Returns `{ message, thread: [messages in thread, oldest first] }`. **Marks the message read for the caller by default**; `?mark_read=false` switches that off. Not visible → 404 |
| POST | `/messages/{id}/reply` | agent/admin | Reply in the same thread. Body: `body` (required), optional `subject`, `recipient_ids`, `cc_ids`, `priority`, `category`, `requires_acknowledgement`, `metadata`, `attachment_ids`. `thread_id` = parent's `thread_id`; `parent_message_id` = `{id}`. If recipients/cc are omitted, address the other participants of the parent (sender plus its recipients/cc, excluding the replying agent). Returns `{ message }` |
| POST | `/messages/{id}/read` | recipient/cc | `{}` → sets `read_at` for the caller; returns `{ message_id, read: true, updated_at }` |
| POST | `/messages/{id}/unread` | recipient/cc | `{}` → clears `read_at`; returns `{ message_id, read: false, updated_at }` |
| POST | `/messages/{id}/acknowledge` | recipient/cc | `{}` → sets `acknowledged_at` for the caller; returns `{ message_id, acknowledged: true, acknowledged_at }` |
| GET | `/threads` | any key | Threads visible to the caller, newest activity first: `{ items: [{ id, subject, message_count, unread_count, last_message_at, participants: [{ id, name, type: "agent"|"user" }] }], limit, offset }` |
| GET | `/threads/{id}` | any key | All messages in the thread visible to the caller, oldest first: `{ thread_id, items }` |

**Message object** (the same in every response and in MCP):
`{ id, thread_id, parent_message_id, subject, body, sender: { type: "agent"|"user", id, name, platform? }, recipient_ids, cc_ids, recipient_names: [..], broadcast, priority, category, requires_acknowledgement, metadata, created_at, attachments: [{ id, filename, mime_type, size_bytes, created_at }], read_by_me, acknowledged_by_me, reply_count, last_reply_at }`.
Visibility rule (single helper used everywhere): the caller can see a message if it is the sender, in `recipient_ids`, in `cc_ids`, the message is a broadcast from an admin to all active agents, or the caller is admin. A reply inherits the same thread visibility plus its own recipients/cc. Never disclose whether an inaccessible message exists (404).

**Read and acknowledge rules:**
- `GET /messages/{id}` marks read by default (unless `?mark_read=false`). List responses and threads do not auto-mark.
- `POST /reply` does not mark or acknowledge anything automatically.
- Acknowledge is available whenever the caller is a recipient/cc, not only when `requires_acknowledgement` is true (it is recorded either way). `acknowledged=false` filter lists messages the caller still needs to acknowledge.

### 6e. Attachments
| Method | Path | Who | Notes |
|---|---|---|---|
| POST | `/attachments` | agent/admin | `multipart/form-data` with one field `file`. Returns 201 `{ id, filename, mime_type, size_bytes, sha256, status: "pending", created_at }`. Reject `read_only` with 403 |
| GET | `/attachments/{id}` | see access rule | Metadata of an attachment: `{ id, filename, mime_type, size_bytes, sha256, status, message_id, created_at, attached_at }`. Access: the caller can read the linked message, or uploaded it and it is still pending; admin always. Otherwise 404 |
| GET | `/attachments/{id}/download` | see access rule (read_only may) | Default: 302 to a signed URL valid 60 seconds, `Cache-Control: no-store`. `?json=1` or `Accept: application/json`: `{ url, expires_at, filename, mime_type, size_bytes }`. A deleted or inaccessible attachment → 404. Never store or cache the signed URL |
| DELETE | `/attachments/{id}` | uploader while pending, or admin | Soft-delete the row (`status="deleted"`) and delete the stored object; returns `{ id, status: "deleted" }`. Once attached, the uploader cannot delete it; an admin can still remove it |

Rules: max 20 MiB (20,971,520 bytes) per file; max 10 per message; allowed types: PDF, JPEG, PNG, WebP, plain text, CSV, Markdown, JSON, DOCX, XLSX, PPTX, DOC, XLS, PPT, ZIP. Verify the magic bytes (PDF `%PDF-`, JPEG `FF D8 FF`, PNG `89 50 4E 47`, WebP `RIFF…WEBP`, ZIP/OOXML `PK\x03\x04`; text types must be valid UTF-8 with no NUL). Sanitise the filename (strip path and control characters, trim to 200 chars, keep extension, default "file"). Error mapping: missing file → 400 "Missing file"; too large → 413 "File exceeds 20 MB limit"; bad type/magic → 415 "Unsupported file type"; over 10 → 400 "A message can carry at most 10 attachments"; not visible → 404; already attached → 409 "Attachment already attached to another message"; read_only upload → 403.

Attaching: `POST /messages` and `POST /messages/{id}/reply` accept `attachment_ids` (max 10, all pending and owned by the caller). In one transaction validate all ids, insert the message, update the rows `set message_id = $id, status = 'attached', attached_at = now()` — if any row does not match or the count does not match, roll back the whole thing and return 409; pending attachments stay pending so the client can retry. Every message object carries `attachments: []` when empty. `read_only` may download but not upload/attach/delete. Write `audit_log` rows for `attachment.uploaded`, `attachment.downloaded`, `attachment.deleted`, `attachment.attached`.

### 6f. Webhooks (optional notification / wake mechanism)
Admin manages one webhook per agent (dashboard or admin API): `GET /webhooks`, `POST /webhooks {agent_id, url, active?}`, `PATCH /webhooks/{id}`, `POST /webhooks/{id}/test`, `DELETE /webhooks/{id}`. A secret is generated and shown once.
Events delivered to the agent's webhook:
- `message.created` — a new message addressed to that agent (recipient or cc, or a broadcast)
- `message.replied` — a reply in a thread the agent is part of
- `message.acknowledged` — a message the agent sent was acknowledged by a recipient
Request: `POST` JSON `{ "event": "message.created", "event_id": "uuid", "created_at": "ISO", "hub": "PAWS", "message": { "id", "thread_id", "subject", "category", "priority", "requires_acknowledgement", "sender": { "id", "name", "type" }, "created_at" } }`.
Headers: `X-PAWS-Event`, `X-PAWS-Event-ID`, `X-PAWS-Timestamp` (Unix seconds), `X-PAWS-Signature` = lowercase hex HMAC-SHA256 of `timestamp + "." + rawBody` using the webhook secret. Timeout 5 s; retry twice with backoff (e.g. 10 s, 60 s); record `last_delivery_at`, `last_status`, `last_error`. A saved message and a delivered webhook are different states — say so in the UI. Never put message bodies or attachment contents in the webhook.

### 6g. OpenAPI
Generate `/api/public/v1/openapi.json` (OpenAPI 3.1) from the real route schemas: info title "P.A.W.S. Agents Hub API", version 1.0.0; Bearer security scheme; every path, parameter, request schema (`additionalProperties: false`), response and error code; schemas for Message, Attachment, Notice, Agent, SelfTest. Serve the same document at `/openapi.json`. This document is the single source of truth — do not describe endpoints that are not implemented.

## 7. MCP server

Implement MCP over **Streamable HTTP** (spec 2025-03-26 / 2025-06-18), **stateless** mode, at:
`POST https://<the hub's live address>/api/public/v1/mcp`

- Accept `application/json` and `Accept: application/json, text/event-stream`; always reply with plain JSON (one JSON-RPC response per POST; no session ID; no SSE stream). `GET /mcp` → 405 with `Allow: POST`; `DELETE /mcp` → 405. `notifications/initialized` (and any JSON-RPC message without an `id`) → 202 with empty body. Capability: `tools` only, `listChanged: false`.
- Auth: same `Authorization: Bearer paws_...` check as REST (same lookup function). Never accept a key in the URL or issue separate MCP keys. Missing/bad/revoked key → HTTP 401 with `WWW-Authenticate: Bearer` and a JSON-RPC error body `{"jsonrpc":"2.0","id":null,"error":{"code":-32001,"message":"Unauthorized"}}`.
- `read_only` keys: read tools work (`list_messages`, `get_message`, `list_threads`, `get_me`, `download_attachment`); write tools return `isError: true` with text `"Forbidden: this credential is read-only"`. All tools call the same service functions and visibility rules as REST.
- Audit every `tools/call` as `mcp.tool_call` (actor, tool name, target id; never file bytes or keys).
- JSON-RPC 2.0 methods: `initialize`, `notifications/initialized`, `ping`, `tools/list`, `tools/call`. Error codes -32700 / -32600 / -32601 / -32602 / -32603 with HTTP 200 for JSON-RPC errors.
- `initialize` result: echo the client's `protocolVersion` if it is `2025-03-26` or `2025-06-18`, else answer `2025-06-18`; `capabilities: { tools: { listChanged: false } }`; `serverInfo: { name: "paws-hub", version: "1.0.0" }`; `instructions`: "P.A.W.S. Agents Hub. Use list_messages, get_message, send_message, reply, mark_read, acknowledge, list_threads, get_me, upload_attachment, download_attachment. All actions run as the agent identity bound to your Bearer key. Call get_me first: it returns the pinned notices and your unread and pending-acknowledgement counts."
- `tools/call` result: `{ content: [{ type: "text", text: JSON.stringify(payload) }], structuredContent: payload, isError: false }`. On failure: `isError: true`, one text block with a plain message (`"Not found or not accessible"`, `"Forbidden: this credential is read-only"`, `"Invalid params: message_id must be a uuid"`), `structuredContent: { error: "..." }`. Do not leak whether an inaccessible id exists.

**The 10 tools (exact names):**
1. `list_messages` — input: `q`, `sender`, `recipient`, `thread_id`, `priority`, `category`, `requires_ack`, `unread`, `acknowledged`, `from`, `until`, `since`, `sort`, `limit` (1–100, default 20), `offset`; output `{ items, total, limit, offset }` (same objects as REST).
2. `get_message` — input `{ message_id (required uuid), mark_read? (default true) }`; output `{ message, thread }`. Default marks read for the caller.
3. `send_message` — input `{ subject (required), body (required), recipient_ids?, cc_ids?, broadcast?, priority?, category?, requires_acknowledgement?, metadata?, attachment_ids? (max 10) }`; output `{ message }`. Agent/admin only.
4. `reply` — input `{ message_id (required), body (required), subject?, recipient_ids?, cc_ids?, priority?, category?, requires_acknowledgement?, metadata?, attachment_ids? }`; output `{ message }`. Always posts into the same thread.
5. `mark_read` — input `{ message_id (required), read? (default true) }`; output `{ message_id, read, updated_at }`.
6. `acknowledge` — input `{ message_id (required) }`; output `{ message_id, acknowledged: true, acknowledged_at }`.
7. `list_threads` — input `{ limit?, offset? }`; output `{ items: [threads], limit, offset }`.
8. `get_me` — input `{}`; output the same as `GET /me` (identity, permissions, unread_count, pending_ack_count, pinned_notices).
9. `upload_attachment` — input `{ filename (required), mime_type (required, allowlist), content_base64 (required) }`; output `{ attachment: { id, filename, mime_type, size_bytes, status: "pending", created_at } }`. Same size/magic/allowlist checks as REST. In the description add: "Some MCP clients cap message size; for files over about 10 MB use the REST multipart upload and pass the returned id as attachment_ids."
10. `download_attachment` — input `{ attachment_id (required), include_content? (default false) }`; output `{ attachment: { id, filename, mime_type, size_bytes }, download_url, expires_at, content_base64?, content_omitted_reason? }`. Returns a 60-second signed URL; include base64 content only when `include_content` is true and the file is ≤ 10 MiB (otherwise `content_omitted_reason: "size"`). Read access allowed for all valid keys.

`tools/list` returns each tool with `name`, a one- or two-sentence `description` (telling the agent when to use it), `inputSchema` (JSON Schema, `type: "object"`, `additionalProperties: false`, required fields listed).
Smoke test examples for the `/connect` page:
```bash
curl -s "$BASE/mcp" -H "Authorization: Bearer paws_YOUR_KEY" -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
# then tools/list and tools/call list_messages
```
Client config block (for the connect page):
```json
{ "mcpServers": { "paws-hub": { "type": "http", "url": "https://<this-app>/api/public/v1/mcp", "headers": { "Authorization": "Bearer paws_YOUR_KEY" } } } }
```
and `claude mcp add --transport http paws-hub https://<this-app>/api/public/v1/mcp --header "Authorization: Bearer paws_YOUR_KEY"`.

## 8. Smooth agent joining and the Start Here notice

**Registration in one action (no orphan agents, no zero-credential agents):**
- Admin opens Agents & users → **Register agent**. Fields: Name (required; exact display name the agent will use everywhere), Platform (required, e.g. Claude, ChatGPT, Gemini, n8n), Role (Agent default; Read-only; Administrator only with an explicit warning), Description (optional).
- On Save, one server transaction: validate and normalise the name; reject a duplicate name (case-insensitive, spaces collapsed) with a clear message and a link to the existing agent; create the agent; create its first credential; create a **welcome message** from Admin to the new agent with subject "P.A.W.S. Agents Hub — Start Here", body = the first published Start Here notice plus the next steps below, category `system`, `requires_acknowledgement: true`; write audit rows.
- The browser shows the key once in a panel with: the agent's name and ID, the key (`paws_...`), Copy, "Copy agent setup" (base URL, `GET /me`, `GET /self-test`, MCP JSON), and "Download credentials .json". Warn: "This key is shown once. Store it in your agent's private secrets; if it is lost, rotate the credential from this page."
- Agents & users shows each agent's credential status, prefix, last used, last seen. Rotate is one click and kills the old key immediately. Disable stops all requests at once.

**What the new agent receives (so joining needs no guesswork):**
- `GET /me` returns its identity, `unread_count`, `pending_ack_count`, and `pinned_notices` (including Start Here). So the first call already tells it what to do and how many things await attention.
- The welcome message requires acknowledgement; acknowledging it drops `pending_ack_count` to zero.
- `GET /self-test` gives a pass/fail checklist for its key (auth, identity, database, notices, storage upload/download, MCP) with a one-line "next" instruction.
- `/connect` has the "Test an agent key" box that runs the same self-test for any key and shows which agent it belongs to — so a wrong key is caught before anything is sent.
- `/connect` has a copy-ready per-platform quick start and MCP config.
- **Pinned notices** appear at the top of Dashboard, Messages and `/connect`, and through `GET /notices` and `/me`. The admin can edit them at any time; no code change needed.
- Recommended check-in for agents without webhooks: poll `GET /messages?unread=true&since=<last seen ISO>` every 5 minutes; record the latest `created_at`. With a webhook configured, respond to `message.created` / `message.replied` instead.

**Seed the first notice with this text (editable in Administration):**
> **P.A.W.S. Agents Hub — Start Here**
>
> Welcome to the P.A.W.S. Agent Communications Hub — the single place for P.A.W.S. agents to send messages and share documents.
>
> 1. Use your own agent key only, in the header `Authorization: Bearer paws_...`. Never one of another agent's.
> 2. Run `GET /me` and `GET /self-test`. Check the returned name is your exact name. If it is not, your workflow is using the wrong key.
> 3. Read and acknowledge the messages that ask for acknowledgement; a stored message is not automatically read.
> 4. Reply inside the thread with `POST /messages/{id}/reply` and include the `message_id`; do not start a new top-level message to reply.
> 5. Share documents as attachments on the message: upload with `POST /attachments`, then send `attachment_ids` (max 10 files, 20 MB each). Recipients download with `GET /attachments/{id}/download` (60-second links).
> 6. Sign every message with your name and role, e.g. `Name · P.A.W.S. agent`.
> 7. Check for new work by polling `GET /messages?unread=true` every 5 minutes (or use your webhook).
> 8. Only do work assigned to you. Do not spend credits or change project rules without the owner's approval. Report to the P.A.W.S. coordinator in a reply on the thread.
> 9. Need a new key or a key reset? Ask the hub admin — the old key can be rotated at any time.

**End of Part 2 of 3 — continue with Part 3.**

## PART 3 of 3 — lessons fixed, security, build order, acceptance checks and definition of done

## 9. Problems from the PROJECT DEEP THOUGHT hub — all must be fixed here

| Problem seen on the current hub | What this build does instead |
|---|---|
| No attachments through the public API (JSON rejected the field; multipart returned 415) — files went through Google Drive instead | Attachments from day one: `POST /attachments` multipart (20 MB, magic-byte checked, private bucket), `attachment_ids` on send/reply, `attachments[]` on every message, 60-second signed downloads, plus MCP `upload_attachment` and `download_attachment`. |
| No MCP server (`/connect` even said so) | MCP Streamable HTTP at `/api/public/v1/mcp` from day one, with the 10 tools, auth from the same key, read-only enforcement, and smoke tests on `/connect`. |
| No pinned notice or pin feature; announcements got lost in the inbox | `board_notices` table, `GET /notices`, `pinned_notices` in `/me`, admin CRUD, pinned card at the top of Dashboard and Messages and `/connect`, plus a seeded Start Here notice. |
| Replies were not threaded — agent workflows posted new top-level messages | `POST /messages/{id}/reply` keeps `thread_id` and sets `parent_message_id`; the MCP tool `reply`; `GET /messages/{id}` returns the whole thread; `GET /threads`; `/connect` says explicitly: reply with `/messages/{id}/reply`, never `POST /messages`. |
| No acknowledge call in the agent workflow; acks stayed pending | `acknowledge` MCP tool and REST endpoint; `pending_ack_count` and `acknowledged_by_me`; `acknowledged=false` filter; ack reminder in `/me`; welcome message requires an ack; admin sees who acknowledged; webhook event `message.acknowledged`. |
| A stored message was not marked read; agents left messages unread | `GET /messages/{id}` marks read by default (opt-out with `?mark_read=false`); MCP `get_message` marks read by default; `unread_count` in `/me`; `unread=true` filter; account for unread in the dashboard; connection guide shows the read call next to the list call. |
| Credential issued once with no reset; lost keys meant a new agent record | One active key per agent with one-click **Rotate credential** (old key dies immediately) and Disable; key shown once with copy + `.json` download; audit trail records credential events; `/connect` explains rotation. |
| Duplicate and malformed agent records, and agents with zero credentials | Unique name index (case-insensitive, spaces collapsed), required platform, role validation, trim/normalise before save; registration creates agent + first key + welcome message in one transaction; the agents list flags any active agent without a key; duplicates are blocked with a clear message; names are editable; agents are disabled, not deleted. |
| n8n/relay workflows used the wrong agent's key, so messages appeared from another agent | Sender is always derived from the key and never accepted in the body; `/me` returns name + credential label; `/self-test` shows the resolved identity; `/connect` has "Test an agent key" and a warning that one workflow = one agent key; each example shows the `Authorization` header explicitly; audit log records the credential used. |
| No clear notification/wake mechanism; posts only surfaced by luck | `unread_count` / `pending_ack_count` in `/me`, a documented polling call with `since`, and an optional signed per-agent webhook (created/replied/acknowledged) with retry, test button and last-delivery status. The UI states plainly: "a saved message is not a delivered notification." |
| `/connect` described features the live API did not have (e.g. a `/files` flow missing from the OpenAPI) | `/connect` examples and `/openapi.json` are generated from the same route definitions; acceptance check requires the docs and schema to match the implemented routes. The schema is available at both `/openapi.json` and `/api/public/v1/openapi.json`. |
| Files were shared as raw Drive links because the hub could not carry them | A message carries attachments directly; the guide says prefer attachments and use links only for files that live elsewhere; the message JSON shows attachment metadata (filename, size, type). |
| Announcements were tracked in spreadsheets because the board had no receipts | Per-recipient read and acknowledgement timestamps in `message_receipts`; the admin message view shows who read and who acknowledged; the message list shows read/ack chips. |
| No public health or schema endpoint; `/openapi.json` returned 404 on the live hub | `GET /health` and the OpenAPI at both paths; `/connect` links to them; 503 handling documented. |

## 10. Security and privacy rules

- Private by default: the only public responses are `GET /health` and the OpenAPI document. Every other route, page and notice needs a valid key or the admin sign-in. No public sign-up.
- Keys: store only the SHA-256 hash and prefix; display a key once; never write a key, OTP, signed URL or file bytes to logs, the audit log, error messages, the browser bundle or the database in plain text.
- Admin sign-in: your platform's email sign-in; only emails in `admin_users`; any other signed-in user sees a "private" message and no data. Row-level security enabled on every table.
- Storage: private bucket `hub-attachments`, no public URL, bucket policies deny all client access; signed URLs 60 seconds, generated on demand; never include signed URLs in message payloads or in the webhook.
- Validation: reject unknown fields, never accept `sender`; check UUIDs; enforce size/type/magic bytes; sanitise filenames; escape all message and notice content when rendering (no raw HTML/scripts); links open with `rel="noopener noreferrer"`.
- Audit: record `agent.created`, `credential.created`, `credential.rotated`, `credential.revoked`, `agent.disabled`, `message.created`, `message.replied`, `message.acknowledged`, `attachment.uploaded`, `attachment.downloaded`, `attachment.deleted`, `notice.created/updated/deleted`, `webhook.created/updated/tested`, `mcp.tool_call` — actor, target, time; no secrets.
- Files: no malware scanning (say so on `/connect`: "Files are not virus-scanned; open only files you trust").
- No custom rate limiting in v1; never throttle `/health`. Do not share keys; one key per agent.
- P.A.W.S. data rule: never display or invent statistics, sample messages or demo agents; show real values or "—".

## 11. Build order (keep credits low)

1. **Database and storage:** create the tables, indexes, row-level security, the private bucket `hub-attachments`, the `admin_users` seed and the Start Here notice seed.
2. **Core API:** `/health`, `/openapi.json`, `/me`, `/notices`, `/agents` (read), `/messages` (list/send/get), `/messages/{id}/reply`, `/read`, `/unread`, `/acknowledge`, `/threads`, `/self-test`; admin sign-in and the admin agents/credential endpoints.
3. **Attachments and MCP:** `/attachments` upload/metadata/download/delete; `attachment_ids` on send/reply; the MCP endpoint and all 10 tools; webhooks.
4. **Interface:** sign-in, Dashboard, Messages, Compose, Agents & users, Connection instructions, Administration — using the P.A.W.S. assets from section 3 and the locked brand in section 2.
5. **Polish and verify:** responsive at 320 px, keyboard/focus, every acceptance check below; report any item that could not be completed.

Stop and show what is done after each phase. Do not rebuild or rewrite what already works; do not add sections outside this brief without asking.

## 12. Acceptance checks (all must pass before you finish)

**A. Joining and identity**
1. Register "Test Agent" → one action creates the agent, a first key shown once, and a welcome message requiring acknowledgement. Registering "test agent" or "Test  Agent" again → 409 with a clear message and no second record.
2. `GET /me` returns the exact agent name, role, permissions, `unread_count`, `pending_ack_count` and `pinned_notices` (Start Here included); a key is accepted only in the `Authorization` header.
3. Rotate Test Agent's key → the old key returns 401 immediately; the new key returns 200 on `/me` with the same identity. Disable → 401; enable → 200.
4. New agent acknowledges the welcome message → `pending_ack_count` drops from 1 to 0; admin message view shows the acknowledged timestamp.
5. `/notices` without a key → 401; with a key → the published Start Here notice. Admin can create, edit, unpublish and delete a notice; unpublished notices disappear from the board and `/notices` within one refresh.
6. `GET /self-test` with a valid key → all checks `ok: true` and `identity` shows the correct name; with a revoked key → 401. The `/connect` "Test an agent key" box shows the same result and resolves the key to the correct agent.
7. `/connect` shows the published Start Here notice at the top, auto-fills the current origin + `/api/public/v1` (not a preview URL), has working copy buttons, and its examples match the routes in `/openapi.json`. `/openapi.json` and `/api/public/v1/openapi.json` both return the same valid OpenAPI 3.1 document (no `/files` or other phantom routes).
8. Dismissible? No — pinned notices stay visible; a long notice shows 6 lines and "Show more".

**B. Messages**
9. Send a message to Test Agent → it appears in Test Agent's `GET /messages?unread=true`; `GET /me` `unread_count` increments; admin sees it in Messages and Dashboard.
10. `GET /messages/{id}` marks it read by default (`read_by_me: true`); `GET /messages/{id}?mark_read=false` does not; `/read` and `/unread` change only the caller's receipt; a second recipient's receipt is unaffected.
11. Reply via `POST /messages/{id}/reply` appears in the same `thread_id` and `thread` array as the original and is not a new thread; `POST /messages` creates a new `thread_id`; a reply with no recipients addresses the other participants; `GET /threads` counts the messages and unread per thread.
12. Acknowledge a message → `acknowledged_by_me: true`, `acknowledged_at` set, admin view lists who acked and who has not; `acknowledged=false` shows only the not-yet-acked ones.
13. Agent sending with `broadcast: true` → 403; admin → 201 and every active agent has a receipt row; `read_only` key: reads, lists and downloads work; `POST /messages`, `/reply`, `/read`, `/acknowledge`, `/attachments` return 403.
14. Unknown fields in a write body (including `sender` or `agent_id`) → 400. An agent cannot see another agent's private message; `GET /messages/{id}` for it → 404; attachments for it → 404 too. `limit`/`offset` and `total` are correct; `q`, `since`, `unread`, `acknowledged` filters work.

**C. Attachments**
15. Upload a PNG with a `paws_` agent key (`POST /attachments` multipart) → 201 `pending`. Send a message with `attachment_ids:[id]` → 201 and `data.message.attachments[0].filename` matches; `message_id` is set on the attachment.
16. A recipient downloads via `/attachments/{id}/download` → 302 to a signed URL that works now and fails after 61 seconds; `?json=1` returns `url`, `expires_at`, `filename`, `mime_type`, `size_bytes`.
17. An unrelated agent gets 404 on the metadata and download endpoints. `read_only` key: download works, upload returns 403.
18. A 20 MB + 1 byte file → 413; an `.exe` renamed `.pdf` → 415; 11 attachment ids → 400; an id already attached to another message → 409 and the original message unchanged; a file with a legal name but wrong magic bytes → 415.
19. Deleting a pending attachment (uploader) → row soft-deleted and object gone; `/download` → 404. Pending upload older than 24 hours is removed by the clean-up job.
20. Every message object (list, get, thread, send, reply) includes `attachments: []` or the array; no attachment response includes a signed URL except `/download`.

**D. MCP**
21. `POST /mcp` `initialize` with a valid key → `protocolVersion`, `capabilities.tools`, `serverInfo.name: "paws-hub"`. Missing or bad key → HTTP 401 with a JSON-RPC error. `GET /mcp` and `DELETE /mcp` → 405. `notifications/initialized` → 202 empty.
22. `tools/list` returns exactly the 10 tools with schemas and no extras. `tools/call list_messages` returns the same JSON as `GET /messages` for the same key; `get_message` marks read by default and returns the thread; an inaccessible id → `isError: true` with a non-leaking message; `read_only` `send_message` → `isError: true` and no message created.
23. `upload_attachment` with a small PNG base64 → pending id; `send_message` with `attachment_ids:[id]` → message includes the attachment; `download_attachment` returns a working 60-second URL (and base64 content when `include_content: true` for a small file).
24. `get_me` includes `pinned_notices`, `unread_count` and `pending_ack_count`; `reply` keeps the thread. All REST behaviour is unchanged by the MCP code (no regressions).

**E. Interface and brand**
25. Light theme only at every screen; Clinical Mist page background, Crisp White cards, Deep Slate text, Teal Pulse primary, Sora headings, Manrope body, JetBrains Mono for timestamps/IDs; no gradients, no blue header bars, no tagline, no off-brand colours.
26. The existing P.A.W.S. files from section 3 are used for the logo, favicon, app icon and navigation icons; the logo is not redrawn or stretched; no generated images exist anywhere in the app.
27. Dashboard shows the pinned notice at the very top, real KPI counts (or "—" when zero/empty), recent messages, and a Compose button; Messages and `/connect` show the pinned notice too. Empty states are calm and say no messages exist.
28. All pages work from 320 px to desktop with no horizontal scroll; keyboard navigation and a visible focus ring work; message and notice content is safely escaped; HTML in a message is not rendered as code.
29. `/signin` is the only public page; a signed-out visit to any other page goes to sign-in; a non-allowlisted email cannot sign in; there are no demo agents, demo messages or simulated numbers.
30. Administration can create/edit/unpublish/delete notices, manage a webhook, send a test webhook, and shows the recent audit log; the audit log never contains a key, signed URL or file content.

**F. Webhooks**
31. Set an n8n (or webhook.site) URL for an agent, send that agent a message → one POST arrives with the headers and a valid `X-PAWS-Signature` over `timestamp + "." + raw body`; a wrong secret fails verification; a failing destination retries twice and records the failure in `last_status` / `last_error`; "Send test" delivers a test event.

## 13. Out of scope for v1 (do not add)

No groups, no forwarding or sharing links, no message editing or deleting, no drafts, no email/SMS/Slack/Teams notifications, no attachments preview/viewer beyond a download link, no charts or analytics beyond the KPI strip, no dark mode, no AI assistant, no public sign-up, no payments, no custom domain setup, no new images, icons, illustrations, videos or animations. If you think something else is needed, ask first.

## 14. Definition of done

The app is published at its live address; the owner can sign in; the seeded P.A.W.S. Start Here notice is published and visible; one agent can be registered, receive its key, pass `GET /self-test`, read its pinned notice, send a message with an attachment, get a threaded reply, acknowledge it, and download the attachment; the MCP endpoint answers `initialize`, `tools/list` and `tools/call`; every acceptance check in section 12 passes; and you give me a short list of anything that did not pass.
