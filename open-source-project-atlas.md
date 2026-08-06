# Open-source project atlas

This is a **pre-researched map of real open-source projects**, organized by the problem they solve. Use it before searching the web from scratch.

It is a shortlist of possible foundations—not a recommendation to deploy one without checking its current releases, license, security posture, and fit.

## How Codex should use this page

1. Match a new app idea to one or two categories below.
2. Inspect the listed candidates first.
3. Check the repository's current activity, license, architecture, documentation, and integration points.
4. Search beyond this page only if no candidate fits well enough.

Suggested prompt:

> Read `open-source-project-atlas.md`. For my idea—[idea]—identify the most relevant projects, inspect their current repositories, and recommend whether to adopt, extend, integrate, or use them only as reference. Explain the evidence and risks.

## Business operations: ERP, CRM, invoicing

| Project | What it is a starting point for | Repository / site |
| --- | --- | --- |
| ERPNext | Broad business system: accounting, CRM, sales, inventory, projects, HR | [GitHub](https://github.com/frappe/erpnext) |
| Dolibarr | Small-business ERP and CRM: contacts, proposals, invoices, orders, stock | [GitHub](https://github.com/Dolibarr/dolibarr) |
| Odoo Community | Modular business applications and a framework for custom modules | [GitHub](https://github.com/odoo/odoo) |
| EspoCRM | Customer relationship management and sales workflow | [GitHub](https://github.com/espocrm/espocrm) |
| Invoice Ninja | Client invoicing, quotes, expenses, and payment collection | [GitHub](https://github.com/invoiceninja/invoiceninja) |
| Invoice Collector | Automated retrieval and organization of invoices from email, portals, and APIs | [GitHub](https://github.com/invoice-collector/invoice-collector) |
| Paperless-ngx | OCR, tagging, searchable archiving, and storage of invoices and other documents | [GitHub](https://github.com/paperless-ngx/paperless-ngx) |
| Akaunting | Small-business accounting and invoicing | [GitHub](https://github.com/akaunting/akaunting) |

## Work, clients, support, and collaboration

| Project | What it is a starting point for | Repository / site |
| --- | --- | --- |
| Plane | Project and issue management | [GitHub](https://github.com/makeplane/plane) |
| OpenProject | Project planning, work packages, and team collaboration | [GitHub](https://github.com/opf/openproject) |
| Vikunja | Task and project management | [GitHub](https://github.com/go-vikunja/vikunja) |
| Zammad | Help desk and customer support tickets | [GitHub](https://github.com/zammad/zammad) |
| Chatwoot | Customer messaging and support inbox | [GitHub](https://github.com/chatwoot/chatwoot) |
| Cal.com | Scheduling and booking workflows | [GitHub](https://github.com/calcom/cal.com) |

## Websites, portals, content, and commerce

| Project | What it is a starting point for | Repository / site |
| --- | --- | --- |
| WordPress | Content-led sites, memberships, and broad plugin ecosystems | [GitHub](https://github.com/WordPress/wordpress-develop) |
| Drupal | Structured-content and organization-scale websites | [GitHub](https://github.com/drupal/drupal) |
| Joomla | PHP-based websites and content management, including multilingual and structured sites | [GitHub](https://github.com/joomla/joomla-cms) |
| Directus | Data platform and headless CMS on top of a SQL database | [GitHub](https://github.com/directus/directus) |
| Strapi | Headless CMS and custom content APIs | [GitHub](https://github.com/strapi/strapi) |
| Medusa | Custom, headless e-commerce | [GitHub](https://github.com/medusajs/medusa) |
| Saleor | API-first e-commerce | [GitHub](https://github.com/saleor/saleor) |
| WooCommerce | Commerce built around WordPress | [GitHub](https://github.com/woocommerce/woocommerce) |

## Internal tools, workflows, and automation

| Project | What it is a starting point for | Repository / site |
| --- | --- | --- |
| n8n | Workflow automation and integration orchestration | [GitHub](https://github.com/n8n-io/n8n) |
| Activepieces | Workflow automation | [GitHub](https://github.com/activepieces/activepieces) |
| Postiz | Social-media publishing, scheduling, and analytics | [GitHub](https://github.com/gitroomhq/postiz-app) |
| Appsmith | Internal tools and data-connected applications | [GitHub](https://github.com/appsmithorg/appsmith) |
| ToolJet | Internal tools and operational dashboards | [GitHub](https://github.com/ToolJet/ToolJet) |
| Budibase | Business apps and forms over existing data | [GitHub](https://github.com/Budibase/budibase) |
| Formbricks | Surveys, feedback, and product research | [GitHub](https://github.com/formbricks/formbricks) |
| Baserow | No-code data workspace for operational databases, client portals, and lightweight internal apps | [GitHub](https://github.com/baserow/baserow) |

## Documents, signatures, and marketing

| Project | What it is a starting point for | Repository / site |
| --- | --- | --- |
| Documenso | Self-hosted e-signature workflows for proposals, agreements, and client forms | [GitHub](https://github.com/documenso/documenso) |
| Mautic | Marketing automation, email campaigns, lead nurturing, and audience segmentation | [GitHub](https://github.com/mautic/mautic) |

## VPS deployment and AI-assisted operations

| Project | What it is a starting point for | Repository / site |
| --- | --- | --- |
| Coolify | Hosting Docker containers and Compose stacks on a VPS, with Git deployments, domains, HTTPS, environment variables, databases, and logs | [GitHub](https://github.com/coollabsio/coolify) |
| CapRover | A simpler Docker-based platform for deploying and managing applications and databases on a VPS | [GitHub](https://github.com/caprover/caprover) |
| HostKit | Experimental agent-directed deployment and operations over SSH/MCP, using standard Linux services | [HostKit](https://hostkit.dev/) |
| ServerMind | AI-guided, self-hosted Linux VPS monitoring and guarded operations in plain language | [ServerMind](https://servermind.dev/) |

**Recommended use:** Run Coolify as the deployment layer on a VPS. It can host separate containers or Compose stacks for services such as Postiz, Invoice Collector, Paperless-ngx, and their databases. Use ServerMind primarily for read-only diagnosis and monitoring; review and explicitly enable any change controls. Treat HostKit as experimental and keep it off production systems until it has been separately security-reviewed.

## VPS infrastructure providers (not open source)

These companies provide the virtual servers on which Coolify and its Docker workloads run. They are not alternatives to Coolify.

| Provider | When it is a good fit | Site |
| --- | --- | --- |
| Hostinger VPS | Simplest initial setup; offers a Coolify VPS template as well as templates for several atlas projects | [Hostinger VPS](https://www.hostinger.com/vps-hosting) |
| Hetzner Cloud | Strong price-to-performance for European workloads; a practical default when you are comfortable managing a Linux VPS | [Hetzner Cloud](https://www.hetzner.com/cloud/) |
| DigitalOcean Droplets | Clear documentation, managed cloud add-ons, and globally distributed regions | [DigitalOcean Droplets](https://www.digitalocean.com/products/droplets) |
| Scaleway Instances | European cloud regions and data-residency-oriented workloads | [Scaleway Instances](https://www.scaleway.com/en/virtual-instances/) |

**Recommended use:** Start with Hostinger if its preinstalled Coolify template and support experience are valuable. Choose Hetzner Cloud for a cost-conscious EU deployment, or DigitalOcean if its documentation and wider managed-service ecosystem matter more. Confirm current region availability, backup options, and total monthly price before selecting a provider.

## Knowledge, files, and team communication

| Project | What it is a starting point for | Repository / site |
| --- | --- | --- |
| Outline | Team knowledge base and documentation | [GitHub](https://github.com/outline/outline) |
| BookStack | Simple, structured documentation wiki | [GitHub](https://github.com/BookStackApp/BookStack) |
| Wiki.js | Flexible self-hosted wiki | [GitHub](https://github.com/requarks/wiki) |
| Nextcloud | File sharing, collaboration, and groupware | [GitHub](https://github.com/nextcloud/server) |
| Linkwarden | Collaborative bookmarking, research annotation, and preservation of useful web sources | [GitHub](https://github.com/linkwarden/linkwarden) |
| Mattermost | Team chat and collaboration | [GitHub](https://github.com/mattermost/mattermost) |
| Zulip | Topic-based team communication | [GitHub](https://github.com/zulip/zulip) |

## Related local-first tool (not open source)

| Tool | What it is useful for | Site |
| --- | --- | --- |
| Obsidian | Local Markdown knowledge base, personal research, and project notes | [Obsidian](https://obsidian.md/) |

Obsidian is free to use and stores notes locally, but its application code is proprietary; it is included as a companion tool rather than an open-source foundation.

## Identity, access, and security foundations

| Project | What it is a starting point for | Repository / site |
| --- | --- | --- |
| Keycloak | Identity, SSO, users, roles, OAuth/OIDC/SAML | [GitHub](https://github.com/keycloak/keycloak) |
| Zitadel | Identity and access management | [GitHub](https://github.com/zitadel/zitadel) |
| Authentik | Self-hosted identity provider and SSO | [GitHub](https://github.com/goauthentik/authentik) |
| Authelia | Authentication and authorization layer for self-hosted apps | [GitHub](https://github.com/authelia/authelia) |
| Vaultwarden | Lightweight, self-hosted Bitwarden-compatible password and secret sharing | [GitHub](https://github.com/dani-garcia/vaultwarden) |

## Data, analytics, and AI-enabled apps

| Project | What it is a starting point for | Repository / site |
| --- | --- | --- |
| Metabase | Business intelligence and dashboards | [GitHub](https://github.com/metabase/metabase) |
| Apache Superset | Exploratory analytics and dashboards | [GitHub](https://github.com/apache/superset) |
| Grafana | Metrics, operational dashboards, and alerting | [GitHub](https://github.com/grafana/grafana) |
| Dify | AI application and workflow platform | [GitHub](https://github.com/langgenius/dify) |
| Flowise | Visual LLM and agent workflow builder | [GitHub](https://github.com/FlowiseAI/Flowise) |
| Open WebUI | Self-hosted interface for LLMs | [GitHub](https://github.com/open-webui/open-webui) |

## LLM knowledge bases and AI-assisted wikis

| Project | What it is a starting point for | Repository / site |
| --- | --- | --- |
| WeKnora | An LLM knowledge platform that combines document retrieval, agents, and a self-maintaining wiki | [GitHub](https://github.com/Tencent/WeKnora) |
| Open WebUI | A self-hosted LLM interface with Knowledge Bases; supports either full-document context or RAG retrieval and can sync a folder or remote source | [Knowledge docs](https://docs.openwebui.com/features/workspace/knowledge/) |
| AnythingLLM | A relatively simple, private workspace-based LLM and document knowledge base | [GitHub](https://github.com/Mintplex-Labs/anything-llm) |
| RAGFlow | A heavier RAG engine with strong document extraction, intended for complex PDFs, tables, and scanned sources | [GitHub](https://github.com/infiniflow/ragflow) |

**Recommended use:** Keep this Markdown wiki as the editable source of truth. Use Open WebUI as an optional chat interface over it when the collection grows or when you want to ask questions across many pages and documents. Start in full-context or direct-file mode for small, precise Markdown pages; enable RAG only for a large or unstructured collection. WeKnora is the closest ready-made "LLM wiki" option, while RAGFlow is better suited to document-heavy research than to maintaining the atlas itself.

## Trading, markets, and portfolio tracking

| Project | What it is a starting point for | Repository / site |
| --- | --- | --- |
| OpenBB | Financial data integration and research for analysts, quants, dashboards, and AI agents | [GitHub](https://github.com/OpenBB-finance/OpenBB) |
| LEAN | Algorithm research, backtesting, and live trading across equities, forex, options, and crypto | [GitHub](https://github.com/QuantConnect/Lean) |
| NautilusTrader | Advanced event-driven research, backtesting, and live trading across FX, equities, futures, options, and crypto | [GitHub](https://github.com/nautechsystems/nautilus_trader) |
| Freqtrade | Crypto strategy development, backtesting, dry-run, and exchange automation | [GitHub](https://github.com/freqtrade/freqtrade) |
| Hummingbot | Crypto market-making and automated strategies across centralized and decentralized exchanges | [GitHub](https://github.com/hummingbot/hummingbot) |
| OctoBot | Visual crypto strategy automation, backtesting, paper trading, and exchange integrations | [GitHub](https://github.com/Drakkar-Software/OctoBot) |
| Ghostfolio | Self-hosted portfolio tracking for stocks, ETFs, and crypto | [GitHub](https://github.com/ghostfolio/ghostfolio) |
| rotki | Privacy-focused crypto portfolio tracking, analytics, and accounting | [GitHub](https://github.com/rotki/rotki) |

**Recommended use:** Start with OpenBB and Ghostfolio for research and tracking. Use LEAN or Freqtrade only in backtesting and paper/dry-run modes until a strategy has been independently validated. For any live integration, use exchange or broker API keys with trading-only permissions, no withdrawal permission, strict position limits, and independent monitoring.

## Developer and application foundations

| Project | What it is a starting point for | Repository / site |
| --- | --- | --- |
| Supabase | Backend platform: database, auth, storage, realtime APIs | [GitHub](https://github.com/supabase/supabase) |
| Appwrite | Backend platform: auth, data, storage, functions | [GitHub](https://github.com/appwrite/appwrite) |
| PocketBase | Compact backend for small products and prototypes | [GitHub](https://github.com/pocketbase/pocketbase) |
| Django | Full-featured Python web application framework | [GitHub](https://github.com/django/django) |
| Laravel | Full-featured PHP web application framework | [GitHub](https://github.com/laravel/laravel) |
| Next.js | React application framework | [GitHub](https://github.com/vercel/next.js) |
| Typst | Programmable typesetting for reports, documents, and PDF generation | [GitHub](https://github.com/typst/typst) |

## Backups and system operations

| Project | What it is a starting point for | Repository / site |
| --- | --- | --- |
| Restic | Encrypted, deduplicated backups to local or cloud storage; especially practical for Windows and Docker data | [GitHub](https://github.com/restic/restic) |
| BorgBackup | Encrypted, compressed, deduplicated backups; especially strong for Linux and SSH-accessible backup servers | [GitHub](https://github.com/borgbackup/borg) |
| Uptime Kuma | Self-hosted service, endpoint, certificate, and Docker-container monitoring with notifications | [GitHub](https://github.com/louislam/uptime-kuma) |

## Rules before selecting a foundation

- Read the actual license in the repository; do not infer it from this page.
- Validate maintenance from recent releases, commits, issue responses, and dependency posture.
- Prefer configuration, APIs, extensions, or modules over a deep source-code fork.
- Confirm the data model supports client separation, permissions, export, backups, and future integrations.
- Treat projects with source-available or open-core licensing separately from fully permissive open source.

## Keep this atlas useful

Add only projects that are mature enough to be plausible starting points. Put project-specific investigations and decisions in separate pages; this remains the broad landscape.

For wider discovery, use [Awesome-Selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted), then add genuinely useful discoveries here after review.
