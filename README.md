# SignetRoom B2B SaaS Trust Center & security.txt Adoption Benchmark (Open Dataset)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25588203.svg)](https://doi.org/10.5281/zenodo.25588203)

> **Permanent citation (all versions):** `https://doi.org/10.5281/zenodo.25588203` (v1.0.0: `https://doi.org/10.5281/zenodo.25588204`)

[![SignetRoom Live Badge](https://signetroom.com/badge/signetroom.svg)](https://signetroom.com/badges) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

Open, reproducible dataset measuring public **security-transparency signals** (public trust center, RFC 9116 `security.txt`, HSTS, DMARC, CAA) across **75 B2B SaaS and cloud vendors**.

- **Snapshot (UTC):** `2026-12-22T22:25:05.407Z`
- **Sample:** 75 reachable / 75 attempted (0 unreachable)
- **Source:** Verbatim export of the live benchmark at [signetroom.com/benchmarks/b2b-trust-center-index](https://signetroom.com/benchmarks/b2b-trust-center-index) ([CSV](https://signetroom.com/benchmarks/b2b-trust-center-index.csv) · [JSON](https://signetroom.com/benchmarks/b2b-trust-center-index.json))
- **Files:** [`data/latest.csv`](data/latest.csv) (75 data rows) and [`data/latest.json`](data/latest.json)

## Key Findings (recomputed from `data/latest.csv`)

| Metric | Count | Share |
|---|---:|---:|
| Vendors audited (status `ok`) | 75 / 75 | 100% |
| **Reachable public trust center** | 47 / 75 | **62.7%** |
| **Valid RFC 9116 `/.well-known/security.txt`** | 52 / 75 | **69.3%** |
| HSTS header enforced | 64 / 75 | 85.3% |
| DMARC record present | 75 / 75 | 100% |
| DMARC `p=reject` | 50 / 75 | **66.7%** |
| CAA DNS record present | 35 / 75 | 46.7% |
| Grade A or B | 43 / 75 | 57.3% |

- **Public trust center but no `security.txt`:** 13 / 75 · **Neither a public trust center nor `security.txt`:** 10 / 75
- **Score:** mean **70.9**, median **75**, range **20–100**
- **Grade distribution:** A 30 · B 13 · C 11 · D 11 · F 10
- **Categories:** `b2b_saas` 18 · `devtools` 17 · `cloud_infra` 14 · `ai_ml` 13 · `security_compliance` 13

The shares above match the summary values published in the live JSON (`public_trust_pct` 62.7, `security_txt_pct` 69.3, `hsts_pct` 85.3, `dmarc_reject_pct` 66.7, `caa_pct` 46.7, `grade_ab_pct` 57.3).

## Methodology

Per the live benchmark page, an automated HTTP and DNS-over-HTTPS audit across 75 curated B2B SaaS companies checked public trust portal reachability, `/.well-known/security.txt` (RFC 9116 `Contact` field), `Strict-Transport-Security` headers, CAA DNS records, and `_dmarc` `p=reject`.

### Columns

| Column | Meaning |
|---|---|
| `domain`, `category` | Audited vendor domain and category label |
| `trust_url` | Trust center URL checked |
| `status` | `ok` if reachable |
| `has_public_trust` | Public trust center reachable |
| `has_security_txt` | Valid RFC 9116 `security.txt` found |
| `has_hsts` | HSTS header present |
| `has_dmarc`, `dmarc_reject` | DMARC record present / policy `p=reject` |
| `has_caa` | CAA DNS record present |
| `score`, `grade` | SignetRoom posture score (0–100) and letter grade |
| `scanned_at` | Scan timestamp (UTC) |

## Full Data Table (75 vendors, sorted by score)

| # | Domain | Category | Public trust center | security.txt | HSTS | DMARC record | DMARC p=reject | CAA | Score | Grade |
|---:|---|---|:---:|:---:|:---:|:---:|:---:|:---:|---:|:---:|
| 1 | anthropic.com | ai_ml | Yes | Yes | Yes | Yes | Yes | Yes | 100 | A |
| 2 | atlassian.com | b2b_saas | Yes | Yes | Yes | Yes | Yes | Yes | 100 | A |
| 3 | cloudflare.com | cloud_infra | Yes | Yes | Yes | Yes | Yes | Yes | 100 | A |
| 4 | databricks.com | cloud_infra | Yes | Yes | Yes | Yes | Yes | Yes | 100 | A |
| 5 | okta.com | security_compliance | Yes | Yes | Yes | Yes | Yes | Yes | 100 | A |
| 6 | openai.com | ai_ml | Yes | Yes | Yes | Yes | Yes | Yes | 100 | A |
| 7 | sentry.io | devtools | Yes | Yes | Yes | Yes | Yes | Yes | 100 | A |
| 8 | slack.com | b2b_saas | Yes | Yes | Yes | Yes | Yes | Yes | 100 | A |
| 9 | stripe.com | devtools | Yes | Yes | Yes | Yes | Yes | Yes | 100 | A |
| 10 | tailscale.com | cloud_infra | Yes | Yes | Yes | Yes | Yes | Yes | 100 | A |
| 11 | zoom.us | b2b_saas | Yes | Yes | Yes | Yes | Yes | Yes | 100 | A |
| 12 | 1password.com | security_compliance | Yes | Yes | Yes | Yes | No | Yes | 92 | A |
| 13 | docker.com | cloud_infra | Yes | Yes | Yes | Yes | No | Yes | 92 | A |
| 14 | github.com | devtools | Yes | Yes | Yes | Yes | No | Yes | 92 | A |
| 15 | miro.com | b2b_saas | Yes | Yes | Yes | Yes | No | Yes | 92 | A |
| 16 | postman.com | devtools | Yes | Yes | Yes | Yes | No | Yes | 92 | A |
| 17 | snyk.io | security_compliance | Yes | Yes | Yes | Yes | No | Yes | 92 | A |
| 18 | vercel.com | devtools | Yes | Yes | Yes | Yes | No | Yes | 92 | A |
| 19 | airtable.com | b2b_saas | Yes | Yes | Yes | Yes | Yes | No | 90 | A |
| 20 | canva.com | b2b_saas | Yes | Yes | Yes | Yes | Yes | No | 90 | A |
| 21 | circleci.com | devtools | Yes | Yes | Yes | Yes | Yes | No | 90 | A |
| 22 | confluent.io | cloud_infra | Yes | Yes | Yes | Yes | Yes | No | 90 | A |
| 23 | hubspot.com | b2b_saas | Yes | Yes | Yes | Yes | Yes | No | 90 | A |
| 24 | linear.app | b2b_saas | Yes | Yes | Yes | Yes | Yes | No | 90 | A |
| 25 | resend.com | devtools | Yes | Yes | Yes | Yes | Yes | No | 90 | A |
| 26 | supabase.com | devtools | Yes | Yes | Yes | Yes | Yes | No | 90 | A |
| 27 | vanta.com | security_compliance | Yes | Yes | Yes | Yes | Yes | No | 90 | A |
| 28 | zendesk.com | b2b_saas | Yes | Yes | Yes | Yes | Yes | No | 90 | A |
| 29 | digitalocean.com | cloud_infra | Yes | Yes | No | Yes | Yes | Yes | 85 | A |
| 30 | gitlab.com | devtools | Yes | Yes | No | Yes | Yes | Yes | 85 | A |
| 31 | asana.com | b2b_saas | Yes | Yes | Yes | Yes | No | No | 82 | B |
| 32 | auth0.com | security_compliance | Yes | Yes | Yes | Yes | No | No | 82 | B |
| 33 | cursor.com | ai_ml | Yes | Yes | Yes | Yes | No | No | 82 | B |
| 34 | box.com | b2b_saas | Yes | No | Yes | Yes | Yes | Yes | 75 | B |
| 35 | fastly.com | cloud_infra | Yes | No | Yes | Yes | Yes | Yes | 75 | B |
| 36 | launchdarkly.com | devtools | Yes | No | Yes | Yes | Yes | Yes | 75 | B |
| 37 | netlify.com | devtools | Yes | No | Yes | Yes | Yes | Yes | 75 | B |
| 38 | snowflake.com | cloud_infra | Yes | Yes | No | Yes | Yes | No | 75 | B |
| 39 | zscaler.com | security_compliance | Yes | No | Yes | Yes | Yes | Yes | 75 | B |
| 40 | dropbox.com | b2b_saas | No | Yes | Yes | Yes | Yes | Yes | 70 | B |
| 41 | neon.tech | devtools | No | Yes | Yes | Yes | Yes | Yes | 70 | B |
| 42 | perplexity.ai | ai_ml | No | Yes | Yes | Yes | Yes | Yes | 70 | B |
| 43 | render.com | cloud_infra | No | Yes | Yes | Yes | Yes | Yes | 70 | B |
| 44 | datadoghq.com | devtools | Yes | No | Yes | Yes | Yes | No | 65 | C |
| 45 | docusign.com | b2b_saas | Yes | No | Yes | Yes | Yes | No | 65 | C |
| 46 | drata.com | security_compliance | Yes | No | Yes | Yes | Yes | No | 65 | C |
| 47 | monday.com | b2b_saas | Yes | No | Yes | Yes | Yes | No | 65 | C |
| 48 | salesforce.com | b2b_saas | Yes | No | Yes | Yes | Yes | No | 65 | C |
| 49 | twilio.com | devtools | Yes | No | Yes | Yes | Yes | No | 65 | C |
| 50 | figma.com | b2b_saas | No | Yes | Yes | Yes | No | Yes | 62 | C |
| 51 | mistral.ai | ai_ml | No | Yes | Yes | Yes | No | Yes | 62 | C |
| 52 | clerk.com | security_compliance | No | Yes | Yes | Yes | Yes | No | 60 | C |
| 53 | crowdstrike.com | security_compliance | No | Yes | Yes | Yes | Yes | No | 60 | C |
| 54 | wiz.io | security_compliance | No | Yes | Yes | Yes | Yes | No | 60 | C |
| 55 | deepgram.com | ai_ml | No | Yes | Yes | Yes | No | No | 52 | D |
| 56 | elevenlabs.io | ai_ml | No | Yes | Yes | Yes | No | No | 52 | D |
| 57 | grafana.com | devtools | No | Yes | Yes | Yes | No | No | 52 | D |
| 58 | huggingface.co | ai_ml | No | Yes | Yes | Yes | No | No | 52 | D |
| 59 | intercom.com | b2b_saas | No | Yes | Yes | Yes | No | No | 52 | D |
| 60 | notion.so | b2b_saas | No | Yes | Yes | Yes | No | No | 52 | D |
| 61 | posthog.com | devtools | No | Yes | Yes | Yes | No | No | 52 | D |
| 62 | scale.com | ai_ml | No | Yes | Yes | Yes | No | No | 52 | D |
| 63 | mongodb.com | cloud_infra | Yes | No | No | Yes | Yes | No | 50 | D |
| 64 | bitwarden.com | security_compliance | No | No | Yes | Yes | Yes | Yes | 45 | D |
| 65 | elastic.co | cloud_infra | Yes | No | No | Yes | No | No | 42 | D |
| 66 | fly.io | cloud_infra | No | Yes | No | Yes | No | No | 37 | F |
| 67 | pinecone.io | ai_ml | No | No | Yes | Yes | No | Yes | 37 | F |
| 68 | paloaltonetworks.com | security_compliance | No | No | Yes | Yes | Yes | No | 35 | F |
| 69 | railway.app | cloud_infra | No | No | No | Yes | Yes | Yes | 30 | F |
| 70 | wandb.ai | ai_ml | No | No | No | Yes | Yes | Yes | 30 | F |
| 71 | cohere.com | ai_ml | No | No | Yes | Yes | No | No | 27 | F |
| 72 | replicate.com | ai_ml | No | No | Yes | Yes | No | No | 27 | F |
| 73 | hashicorp.com | cloud_infra | No | No | No | Yes | Yes | No | 20 | F |
| 74 | planetscale.com | devtools | No | No | No | Yes | Yes | No | 20 | F |
| 75 | workos.com | security_compliance | No | No | No | Yes | Yes | No | 20 | F |

## Honest Caveats

- These are **point-in-time, automated external checks** of public signals only. A vendor without a detectable public trust center may still operate a gated trust portal, share reports under NDA, or publish security information elsewhere.
- The `trust_url` column is the URL the scanner checked; a `false` value means that URL was not reachable as a public trust center at scan time.
- Results do **not** evaluate internal SOC 2 / ISO 27001 controls and do not substitute for vendor security due diligence.

## Run It Yourself

- **Live benchmark:** [signetroom.com/benchmarks/b2b-trust-center-index](https://signetroom.com/benchmarks/b2b-trust-center-index)
- **Free web scanner:** [signetroom.com](https://signetroom.com)
- **MIT CLI (npm):** `npx -y signetroom-cli example.com` ([signetroom-cli](https://github.com/karimdjermoun-svg/signetroom-cli))
- **GitHub Action:** [SignetRoom Cryptographic Posture Check](https://github.com/marketplace/actions/signetroom-cryptographic-posture-check)
- **Free tools:** [security.txt Generator](https://signetroom.com/tools/security-txt-generator) · [Subprocessor Diff](https://signetroom.com/tools/subprocessor-diff)
- **Live badges:** [signetroom.com/badges](https://signetroom.com/badges)
- **Full SlateRule suite:** [slaterule.com](https://slaterule.com)

## License

Dataset licensed under **CC BY 4.0** (see [`LICENSE`](LICENSE)). Attribution: SignetRoom (https://signetroom.com). Cite via [`CITATION.cff`](CITATION.cff).
