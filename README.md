# Patrik Korec

**I automate repetitive work in sales and operations:** incoming leads, CRM, e-mail and reports, connected so teams stop copying data by hand. AI where it helps, a person approving what matters.

Founder of [Thrive Dev](https://thrivedev.co), Bratislava. Open to remote, part-time and B2B projects.

[Portfolio](https://patrik.thrivedev.co) · [LinkedIn](https://www.linkedin.com/in/patrik-korec-350611373) · info@thrivedev.co

## What I build

- **Integrations and AI agents:** a CRM with Gmail and Calendar OAuth, background jobs with retry on PostgreSQL, and a REST/MCP API that lets AI agents work under capability limits and approvals. 388 automated tests pass offline; CI runs them against PostgreSQL. *(Private repository; walk-through on request.)*
- **Automation workflows:** n8n lead intake with validation, scoring, duplicate detection and a Docker clean-room test (5 of 5 checks pass).
- **Data and research pipelines:** Python and TypeScript pipelines with scheduled GitHub Actions and Cloudflare Workers.
- **Firmware update reliability:** testing what happens when a device is interrupted while saving data or updating, with Zephyr, MCUboot and ZMS. On two nRF52840 boards at a public remote testbed, 95 of 100 injected resets caused silent corruption without a fix and 0 of 100 with it (software resets, not supply cuts). I reported two MCUboot bugs ([#3009](https://github.com/mcu-tools/mcuboot/issues/3009), [#3010](https://github.com/mcu-tools/mcuboot/issues/3010)); a maintainer fixed them in [#3011](https://github.com/mcu-tools/mcuboot/pull/3011).

## Repositories

| Repository | What it is | Visibility |
|---|---|---|
| thrive-os | CRM and AI agent API: Next.js, Prisma, PostgreSQL, Gmail/Calendar OAuth, MCP/REST | private |
| postagent | Python and React research pipeline with scheduled CI and a release gate | private |
| thrive-radar | Event and lead radar on Cloudflare Workers with LLM scoring | private |
| n8n-automation-portfolio | n8n lead-intake workflows with a Docker clean-room test | private |
| han-reader | ESP32 HAN smart-meter reader with a remote-hardware soak test | private |
| passlio | Multi-tenant machine-passport SaaS | private |
| workshop-os | Workshop management app | private |
| patrik-web | This portfolio site | private |

Private repositories can be walked through live on request. Public, cleaned-up versions are planned and will be listed here when they exist.

## Stack

TypeScript · Python · Next.js · Node.js · PostgreSQL · Prisma · Docker · GitHub Actions · Cloudflare · n8n · C / Zephyr

## About this profile

Most of my code is private, so this page links to written case studies and results rather than screenshots of code. Failed and negative test runs are kept alongside the passing ones.
