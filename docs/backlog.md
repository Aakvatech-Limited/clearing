# Clearing and Forwarding — Engineering Backlog

## CF-EXP-00: Optional export clearing and forwarding capability (v16)

**Status:** Planned · **Priority:** P1 · **Branch:** `version-16` · **Recorded:** 21-Dec-2026

### Product direction
Extend the existing import-focused Clearing application to handle export clearing and forwarding **without creating a second parallel application or duplicate end-to-end shipment DocType**. Existing import-only agencies must retain their current screens and processes by default. Companies/users that handle both import and export can activate and use both directions concurrently, with direction-specific validation, status progression, navigation and reporting.

### Existing v16 evidence and reuse-first design
Source inspection confirms:
- `Clearing File` already has `shipment_type = Import/Export`, `company`, `customer`, `shipper`, `mode_of_transport`, `carrier_name`, voyage, cargo, document, departure date, BL and customs declaration fields. It already supports EX1/EX2/EX3 and EXD codes. **Use this as the common central job.**
- Reuse `TRA Clearance`, `Port Clearance`, `Shipping Line Clearance`, `Clearing Document`, `Clearing Document Type`, `Clearing File Document`, `Cargo`, `Container Interchange`, `Container Location`, `Clearing Charges`, charge lines, `Clearing Services`, `Shipping Line`, `Shipper`, `Transporter`, `Clearing Settings` and ERPNext Customer/Supplier/Quotation/Sales Invoice/Purchase Invoice/Payment Entry/Journal Entry as appropriate, after checking each workflow's import assumptions.
- `Shipping Line Clearance` already contains container, seal, port-of-loading/discharge, voyage, weight and free-days fields, but its import-focused payment/delivery-order semantics must not be reused incorrectly for export booking or cargo gate-in.
- `Container Interchange` captures EIR-level information and is not a substitute for a multi-container operational event ledger.
- `Clearing Settings` currently only has clearing account tables; extend it safely or add company-specific settings **only if required**. Existing sites and import-only flows must migrate with no forced export setup.

**Schema decision gate:** Before adding any DocType, document its irreducible record grain, whether the transaction can be modeled as a child table or extension to an existing DocType, the permission/ownership needs, and why existing models cannot satisfy it. Provisional candidates, subject to this gate: individual shipment-container child records, per-container event/free-time records, and carrier rate enquiry/quotation/booking records where native ERPNext documents cannot cover the required lifecycle. Do not blindly introduce `Export Shipment Job`, `Shipment Document`, `Shipment Charges` or generic master duplicates.

### Functional delivery batches

#### CF-EXP-01 — Core direction-aware enablement (P0)
- Audit `Clearing File`, stages, hooks, scripts, reports and existing metadata for hard-coded import sequencing, inbound-only field labels or mandatory conditions.
- Keep a single `Clearing File` with Import/Export direction. Set default and feature availability from verified company-level or app-level configuration; import-only default and existing records must remain unchanged.
- Conditional tabs, field labels, stage actions, permission and validation by direction. Shared masters, charges, audit logs and accounting. Export must not trigger import-only delivery-order/clearance actions.
- Multi-company support: independent enablement and operational settings by company, server-side authorization and link validation. Mixed import/export dashboard filters.

#### CF-EXP-02 — Enquiry, quotation and carrier booking (P1)
- Record customer rate enquiry, origin/destination, incoterms, cargo, container types/quantities, requested sailing, service scope and validity.
- Obtain and compare supplier/carrier freight rates and local costs; quote customer with margin, currency and validity, using ERPNext Quotation where suitable.
- Customer acceptance, shipping-line booking reference, carrier, vessel/voyage, ETD/ETA, cutoff dates and booking confirmation. Avoid duplicate quotation/master DocTypes.

#### CF-EXP-03 — Container placement and stuffing (P1)
- Support several containers per clearing file; per-container size/type, empty pickup, depot, placement, location, stuffing, weights, verified gross mass (VGM), seal, EIR, haulier and gate events.
- Distinguish empty release, shipping-line/container release, loaded-cargo port gate-in and final BL/shipment release. Store actual event dates with evidence and owner.
- Idempotent event updates; no overwriting prior container history.

#### CF-EXP-04 — TRA export procedures and port operations (P1)
- Reuse existing `TRA Clearance`, `Port Clearance`, document types/attachments, supplier charges and payments. Support export declaration (EX1/EX2/EX3 when appropriate), TANCIS references, relevant permits and TRA release, with explicit direction-aware checks.
- Record port requirements, booking and VGM cutoffs, port billing, payment verification and terminal gate-in/acceptance; external integration optional, manual auditable progression first.
- Avoid describing any external TRA/port API as connected without tested access.

#### CF-EXP-05 — Vessel departure, BL and shipment completion (P1)
- Draft BL review, release mode (original, telex, sea waybill), BL number and evidence, load-on-board/departure confirmation, and customer release controls.
- Track pending actions separately from operational milestone dates; avoid interpreting import delivery status as export loading.
- Completion/closure gates configurable by service scope; do not block legitimate partial-service jobs on irrelevant steps.

#### CF-EXP-06 — Container free time and alerts (P0)
- Track shipping-line/container-level free time (e.g. 21/30 days) with negotiated overrides, start event/date, expiry computation, calendar/inclusive counting policy, stopping event, detention exposure and actual liability.
- Do **not** assume free time always begins at placement or ends at port gate-in. Support separate rules for equipment detention, terminal storage and demurrage as contractually relevant, with auditability.
- Scheduled alerts for configured thresholds (suggested 7/3/1/0 days), overdue escalation, responsible operator, customer notices when enabled, quiet/no-duplicate notifications, company/user isolation.
- Recompute safely when dates/terms change and show alert acknowledgment/history.

#### CF-EXP-07 — DSR, KPIs and direction-aware reporting (P1)
- Daily status report sourced from clearing file/container milestones: customer, booking, vessel, shipment, each container, placement, stuffing, TRA, port gate-in, BL, invoicing, free-day remaining, owner, next action, delayed reason.
- Internal/customer-specific filters and authorized export/email delivery; no cross-customer leakage. Import/export/combined views.
- Role-permission-aware number cards: pending bookings, TRA release, gate-in, BL, expiring/overdue free time, completed-unbilled jobs, cost exposure, gross margin. Charts with defined grain, time basis, filters and source fields.
- Assess and integrate app entry, Dock, Sidebar, Workspace, Number Cards, Dashboard Charts and Dashboard, following target v16 UI exports; reuse existing correct artifacts.

#### CF-EXP-08 — Invoicing, reconciliation and profitability (P1)
- Reuse `Clearing Charges` and ERPNext receivable/payable/payment flows, but audit import-specific auto-charge aggregation before adding export fee types.
- Support charge quotation vs actual costs, pass-through disbursements, customer invoice preparation, milestone/advance/final billing when configured, unbilled exceptions, multi-currency and per-shipment/container profitability.
- Avoid duplicate invoices on retry and never silently mutate submitted ledgers.

#### CF-EXP-09 — Permissions, migration, onboarding and acceptance (P0)
- Version-16-specific fixtures/patches consistent with the repo's metadata ownership; verify no regression for legacy import records, documents, charges or reports.
- Role-aware direction visibility, company isolation, document/customer data permissions, deadline scheduling security and audited manual overrides.
- Automated tests for import-only (default), export-only and both-enabled companies, multi-container and cross-company scenarios, alerts, invoicing idempotency and free-time edge cases.
- Clean install and base-to-head migration on disposable Frappe v16 sites; first-use onboarding for import-only and both-enabled agents. Assess navigation, charts, dashboards, and deployment metadata under Aakvatech PR governance.
- `pyproject.toml` on inspected `version-16` does **not** currently declare `[tool.bench.frappe-dependencies]`; reconcile packaging/app dependencies in the feature PR before marking it ready for merge.

### Acceptance criteria
1. Existing import-only deployment behaves as before with export disabled and no mandatory export setup or orphaned nav shortcuts.
2. A company can enable export alongside import, create either direction in the same Clearing File model, and carry through the correct milestones independently.
3. Multi-container jobs preserve container-level events, free-time calculations and expiry alert history; missed/late steps are visible in DSR.
4. Existing TRA, port, document, shipping and financial DocTypes are reused or extended wherever semantics fit; any new DocType has an explicit design/reuse justification.
5. Export booking through stuffing, TRA/port release, gate-in, BL, shipment close and invoicing produces auditable events without confusing import-only stages.
6. Import/export dashboards, permissions, reports and navigation are verified; live external API integrations remain marked pending until tested.
7. No production branch changes or implementation claims until code PR and test evidence exist.

**Status note:** This backlog is requirements/design only, not an implemented export feature.
