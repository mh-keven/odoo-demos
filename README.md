# Odoo Custom Module Demos — Hussnain Maqbool (Keven Paul)

> **Status:** Self-initiated demo / portfolio project by Hussnain Maqbool (Keven Paul). Not built for a client, and no client results are claimed. Test on a demo database before any production use; view/model names can differ slightly between Odoo versions.

Three small, problem-based Odoo modules built to show how I approach
business problems with custom development — not a feature list, and not
fake client work.

| Demo | Business problem | What it proves |
|---|---|---|
| [Low Stock Alert & Purchase Suggestion](low_stock_purchase_suggestion/) | Stock runs out before anyone notices; reordering is manual and late | Cron jobs, custom model, vendor grouping, draft RFQ creation, security/access |
| [Sales Approval Workflow](sales_approval_workflow/) | Big discounts / high-value quotes get confirmed without manager control | Workflow override, groups/permissions, configurable thresholds, activities, chatter |
| [Overdue Invoice Follow-Up](overdue_invoice_followup/) | Overdue invoices are chased late, inconsistently, or twice | Staged automation, mail templates, duplicate-send protection, pause control |

## How to use this folder
- Each module folder is a standard Odoo add-on (`__manifest__.py`, `models/`,
  `views/`, `security/`, `data/`) plus its own `README.md` (GitHub-ready),
  `LINKEDIN_FEATURED.md` (copy-paste Featured text) and `SCREENSHOTS.md`
  (exact demo data + shots to capture).
- `LINKEDIN_FEATURED_ALL.md` — all three Featured entries in one place.
- `HOW_TO_DEMO_AND_SCREENSHOT.md` — install order, demo data, screenshot checklist.

## Honest scope
These are focused demos/skeletons with real logic, not production-hardened
products. Before client use I would add: multi-company/warehouse rules,
tests on the client's exact Odoo version, translations, and edge-case
handling agreed in scoping.
