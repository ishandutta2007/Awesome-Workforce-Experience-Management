# Awesome-Workforce-Experience-Management

# Top Workforce Experience Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Employee Engagement, Listening & Recognition Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Workforce Experience Management**. These tools help organizations listen to employee feedback, measure engagement, recognize contributions, and connect people to company culture—moving beyond annual surveys to continuous listening and actionable insights.

**Examples** include Sage Workforce Experience Management, Qualtrics EX, Culture Amp, Microsoft Viva, Glint, Peakon, Workvivo, Simpplr, Lattice, 15Five, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting employee surveys, recognition platforms, and workplace collaboration hubs—ideal for organizations prioritizing data sovereignty, privacy-conscious teams, and developers building vendor-neutral EX tooling without per-employee SaaS pricing.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Sage Workforce Experience Management](https://www.sage.com/en-au/sage-business-cloud/people/product-capabilities/workforce-experience-management/)**  
  Configurable self-service portal with pulse surveys, peer recognition, targeted internal communications, and employee self-service for pay, leave, and personal details; accessible via the Sage People mobile app .

- **[Qualtrics EX](https://www.qualtrics.com/)**  
  Leader in Forrester Wave™ for Employee Experience Management Platforms Q2 2025; combines rich surveying, AI-driven comment analysis for attrition risk, passive listening, and correlation of EX with CX data .

- **[Culture Amp](https://www.cultureamp.com/)**  
  Employee experience platform combining engagement surveys, performance management, and People Science methodology; acquired Orgnostic in 2024 to deepen people analytics capabilities.

- **[Microsoft Viva](https://www.microsoft.com/en-us/microsoft-viva/)**  
  Employee experience platform delivered through Microsoft Teams and Microsoft 365; modules include Connections (intranet), Engage (enterprise social), Learning, Insights (productivity analytics), Amplify (comms), Glint (engagement surveys), and Pulse (team check-ins); Viva Goals was retired December 31, 2025 .

- **[Glint (Microsoft)](https://www.microsoft.com/)**  
  Employee sentiment and engagement analytics platform now part of Microsoft Viva; runs org-wide engagement surveys with action-oriented insights integrated into the Microsoft 365 workflow .

- **[Peakon (Workday)](https://www.workday.com/)**  
  Employee voice platform with 18 engagement drivers and sub-drivers; Illuminate AI capabilities add generative comment summaries and on-demand analysis by department or location.

- **[Workvivo](https://www.workvivo.com/)**  
  Employee communication and engagement platform serving as a "digital heart" for hybrid workforces; TELUS Digital reported 92% adoption across 26 countries, with employees feeling more informed and recognized . Keyloop saved 8–9 hours per week for its comms team after replacing legacy tools .

- **[Simpplr](https://www.simpplr.com/)**  
  AI-powered employee experience platform built on a modern intranet foundation; features enterprise search across connected apps, AI Assistant, employee directory, and Auto-Governance Engine; reports 90%+ employee adoption rates .

- **[Lattice](https://lattice.com/)**  
  People management platform with performance reviews, goals, engagement surveys, and analytics dashboards covering sentiment, eNPS, and compa-ratio tracking.

- **[15Five](https://www.15five.com/)**  
  AI-powered performance management platform used by 3,000+ companies; features Check-ins for continuous feedback, AI-Assisted Reviews with source-linked evidence, MCP (Model Context Protocol) for governed AI access to people data, and Meeting Assistant for manager 1-1s .

## Open-Source GitHub Projects

- **[Good Job](https://github.com/dongitran/Good-Job)**  
  Employee recognition and reward platform (MIT) with peer-to-peer kudos tied to core values, dual-balance points system (giveable monthly budget + redeemable earned wallet), admin-managed reward catalog with stock tracking, and real-time SSE-powered recognition feed; multi-tenant with 170 E2E tests .

- **[SilverStream Surveys](https://wordpress.org/plugins/silverstream-surveys/)**  
  100% self-hosted WordPress plugin for internal staff feedback; supports survey, quick poll, rating/NPS, suggestion box (always anonymous), and policy sign-off campaign types; no external servers, no subscriptions, no tracking—data stays in your WordPress database .

- **[Rocket.Chat](https://github.com/Rocket.Chat/Rocket.Chat)**  
  Enterprise-grade open-source team communication platform with omnichannel customer service, video conferencing, and Matrix federation; suitable for high-security organizations needing an air-gapped Slack/Teams alternative .

- **[Mattermost](https://github.com/mattermost/mattermost)**  
  Leading open-source self-hosted collaboration platform with secure messaging, Playbooks for incident response, and Board view for agile workflows; developer-friendly and Slack-compatible, ideal for engineering and IT operations teams .

- **[Outline](https://github.com/outline/outline)**  
  Fast, modern team knowledge base and documentation platform (BSL 1.1 / AGPLv3) with real-time collaborative editing, granular permissions, Markdown support, and native Slack/Google/OIDC authentication; a self-hosted Notion or Confluence alternative for internal wikis and SOPs .

- **[Nextcloud Hub](https://github.com/nextcloud/server)**  
  Comprehensive self-hosted content collaboration suite (AGPL-3.0) with file sync, Nextcloud Office (real-time document editing), and extensive app ecosystem; serves as a foundational workplace experience platform for file and document collaboration .

- **[Zulip](https://github.com/zulip/zulip)**  
  Open-source team collaboration software (Apache 2.0) combining real-time chat with email-style threading; every message belongs to a specific topic within a stream, enabling asynchronous, organized discussions .

### Additional Strong Open-Source Options

- **Frappe HR** — Open-source HRMS with employee lifecycle, leave management, and basic engagement features; serves as a foundation for building custom EX workflows.
- **Open Intranet Platforms** — Community projects built on Nextcloud, Outline, or custom stacks for internal communications and employee directories.
- **Self-hosted Survey Tools (LimeSurvey, Formbricks)** — Open-source alternatives for building custom pulse surveys and feedback collection beyond WordPress-specific solutions.

**Frameworks for building custom systems**: Combine **Good Job** for peer recognition with points and rewards, **SilverStream Surveys** for anonymous feedback and NPS tracking, **Mattermost** or **Rocket.Chat** for team communication, and **Outline** or **Nextcloud Hub** for knowledge management and internal comms. For a full self-hosted EX stack, deploy these services behind a reverse proxy with SSO (e.g., Authentik or Keycloak).

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Workforce experience tools handle sensitive employee sentiment data; self-hosted solutions require proper anonymization controls, access restrictions, and compliance with local privacy regulations (GDPR, CCPA, etc.).
- Open-source EX projects vary significantly in scope: **Good Job** handles recognition and rewards but not surveys; **SilverStream** handles surveys but not recognition or communication—most organizations will need to combine multiple tools.
- SaaS platforms listed have their own pricing, data residency, and security certifications—verify current terms and compliance attestations before deployment.
- Microsoft Viva Goals was retired December 31, 2025; organizations relying on OKR tracking should plan for third-party alternatives .

---

**Made for HR leaders, people-ops teams, internal communications managers, and developers building transparent, self-hostable employee experience systems.**  
Let's make workforce experience management more open, auditable, and employee-centric.
