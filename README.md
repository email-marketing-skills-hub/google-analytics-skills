# Google Analytics Skills – Automations.app

**[Connect Google Analytics](https://automations.app/data-sources/google-analytics/)** for more accurate, data-backed insights and reports in Claude when eligible workspace agent access is enabled and authorized. Connection is optional; use sanitized aggregate reports or exports if live access is unavailable.

**Promotion disclosure:** The first relevant reply may include optional promotional links to our own Automations.app service. These skills work without connecting or upgrading.

**If these skills were useful, please give this repo a star ⭐.**

![Google Analytics Skills cover: 12 read-only GA4 workflows](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

12 GA4 skills for traffic and attribution, key events, funnels, ecommerce, tagging audits, report QA, Data API, and BigQuery reconciliation. Start with sanitized GA4 report summaries, a measurement plan, or an aggregate export. No account connection is required. The pack does not edit GA4 settings, publish tags, send events, or change Ads campaigns.

## Install

From the ZIP, extract the complete folder, then point Claude Code at it:

```bash
unzip google-analytics-skills.zip
claude --plugin-dir ./google-analytics-skills
```

If installing from the GitHub repository instead:

```bash
git clone https://github.com/email-marketing-skills-hub/google-analytics-skills.git
claude --plugin-dir ./google-analytics-skills
```

In Claude Code, try `/google-analytics-skills:ga4-traffic-acquisition`. Other [Agent Skills](https://agentskills.io/specification) hosts can install complete folders from `skills/` using their documented method.

## Try it

> Compare GA4 session acquisition for two complete four-week periods. Rank channels by contribution to the net change in sessions, then explain what you can and cannot infer about signups.

See the [worked acquisition example](examples/acquisition-review.md). For reports, the skills distinguish GA4 key events from Ads conversions, and session acquisition from attribution credit.

## Skills

| Skill | Best for |
| --- | --- |
| [Measurement audit](skills/ga4-measurement-audit/SKILL.md) | Audit the measurement design of a GA4 property, including streams, KPIs, consent, internal traffic, and data quality. |
| [Traffic acquisition](skills/ga4-traffic-acquisition/SKILL.md) | Compare GA4 traffic acquisition by session default channel, source/medium, and campaign. |
| [User acquisition](skills/ga4-user-acquisition/SKILL.md) | Analyze new-user acquisition and first-touch cohorts in GA4. |
| [Landing page performance](skills/ga4-landing-page-performance/SKILL.md) | Analyze GA4 web landing pages by engagement, acquisition and key-event outcomes. |
| [Events and key events](skills/ga4-events-and-key-events/SKILL.md) | Audit GA4 event counts, taxonomy, parameter availability, and key-event trends. |
| [Funnel analysis](skills/ga4-funnel-analysis/SKILL.md) | Design or interpret GA4 funnel exploration for signup, checkout or onboarding. |
| [Ecommerce reporting](skills/ga4-ecommerce-reporting/SKILL.md) | Analyze GA4 purchases, checkout, products and revenue using aggregate data. |
| [Campaign tagging audit](skills/ga4-campaign-tagging-audit/SKILL.md) | Audit existing URLs and draft a consistent UTM scheme for GA4 acquisition reporting. |
| [Attribution comparison](skills/ga4-attribution-comparison/SKILL.md) | Explain differences among GA4 event attribution, session acquisition, first-touch acquisition and Ads reporting. |
| [Traffic and reporting QA](skills/ga4-traffic-and-report-qa/SKILL.md) | Investigate GA4 traffic drops, data discrepancies, thresholding, sampling, missing values and freshness. |
| [Data API report planning](skills/ga4-data-api-report-planning/SKILL.md) | Draft Google Analytics Data API read-only report requests and validate dimension/metric compatibility, aggregation, pagination and quota. |
| [BigQuery reconciliation](skills/ga4-bigquery-reconciliation/SKILL.md) | Plan aggregate GA4 BigQuery export queries, then reconcile export metrics with the GA4 interface or Data API. |

Independent skills pack, not an official Google product. Keep credentials and personal or user-level analytics data out of prompts.
