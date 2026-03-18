# ERPNext Test Coverage Analysis

Analysis of the [frappe/erpnext](https://github.com/frappe/erpnext) test suite, identifying coverage gaps and proposing improvements.

---

## Summary

ERPNext has strong test coverage for core financial and inventory modules but significant gaps in CRM, HR/Payroll, Quality Management, and domain-specific apps (Healthcare, Education). Estimated overall coverage: **~60–70%** of business-critical doctypes.

---

## Current Coverage by Module

### Excellent Coverage

| Module | Key Test Files | Notable Scope |
|--------|---------------|---------------|
| **Accounts** | `test_sales_invoice.py` (154 KB), `test_purchase_invoice.py` (97 KB), `test_payment_entry.py` (66 KB), `test_journal_entry.py`, `test_budget.py`, `test_account.py` | Multi-currency, inter-company, GL entries, invoice discounting, party management |
| **Stock** | `test_stock_entry.py` (79 KB), `test_delivery_note.py` (87 KB), `test_stock_ledger_entry.py` (49 KB), `test_item.py` (35 KB), `test_batch.py`, `test_quality_inspection.py` | FIFO, serial/batch tracking, negative stock prevention, GL integration |
| **Manufacturing** | `test_work_order.py` (131 KB), `test_bom.py` (28 KB) | Material consumption, cost tracking, disassembly, BOM explosion |
| **Controllers** | `test_accounts_controller.py` (86 KB), `test_subcontracting_controller.py` (48 KB), `test_taxes_and_totals.py`, `test_distributed_discount.py`, `test_mapper.py` | Cross-module business logic, tax calculations, discount distribution, GL rounding |

### Good Coverage

| Module | Key Test Files | Gaps |
|--------|---------------|------|
| **Selling** | `test_sales_order.py` (92 KB), `test_quotation.py` (38 KB), `test_customer.py` (15 KB) | No tests for Price List, Pricing Rule edge cases, Credit Note workflows |
| **Buying** | `test_purchase_order.py` (49 KB), `test_supplier.py` (8 KB) | Purchase Receipt test file not confirmed; Material Request, RFQ untested |
| **Projects** | `test_project.py` (10 KB), `test_task.py` (6 KB) | Timesheet billing, project costing, budget tracking untested |

### Limited Coverage

| Module | Test Files | What's Missing |
|--------|-----------|----------------|
| **CRM** | `test_lead.py` (6 KB), `test_opportunity.py` (5.5 KB) | Deal, Contact, Campaign, Event, Newsletter doctypes have no tests |
| **Assets** | Unconfirmed | Asset depreciation schedules, disposal, transfers likely untested |
| **Subcontracting** | Controller-level only | Doctype-level tests for Subcontracting Order/Receipt not confirmed |

### Minimal or No Coverage

| Module | Status | Impact |
|--------|--------|--------|
| **HR** | No accessible test files | High — Employee lifecycle, leave management, attendance |
| **Payroll** | No accessible test files | Critical — Salary slips, statutory deductions, payroll entries |
| **Quality Management** | Only `test_quality_inspection.py` | 16 doctypes untested (Non Conformance, Quality Action, Quality Goal, etc.) |
| **Setup** | No test files found | 30+ master data doctypes (Company, Branch, Department, Designation, etc.) |
| **Support** | Not accessible | Issue tracker, SLA, Ticket workflows |
| **Healthcare** | Not in develop branch | Optional module — Patient, Appointment, Clinical Procedure |
| **Education** | Not in develop branch | Optional module — Student, Program, Course |
| **Regional** | Minimal | Country-specific tax/compliance rules untested |

---

## Proposed Improvements

The following areas offer the highest return on testing investment, ordered by business criticality.

---

### 1. HR Module — Employee Lifecycle

**Why:** HR is used by nearly all ERPNext deployments. Missing tests risk silent regressions in leave balance calculations, attendance records, and employee onboarding/offboarding workflows.

**What to add:**

```python
# erpnext/hr/doctype/employee/test_employee.py

class TestEmployee(IntegrationTestCase):
    def test_employee_creation_with_mandatory_fields(self):
        """New employee with required fields saves without error"""

    def test_employee_status_transitions(self):
        """Active → Left → Rejoined status transitions update correctly"""

    def test_date_of_joining_cannot_be_after_relieving_date(self):
        """Validation rejects relieving date before joining date"""

    def test_employee_reports_to_hierarchy(self):
        """Reports-To chain resolves without circular reference"""
```

```python
# erpnext/hr/doctype/leave_allocation/test_leave_allocation.py

class TestLeaveAllocation(IntegrationTestCase):
    def test_leave_balance_updates_on_allocation(self):
        """Allocating leaves increases available balance"""

    def test_cannot_allocate_beyond_max_allowed_days(self):
        """Allocation exceeding max days raises ValidationError"""

    def test_carry_forward_leaves_from_prior_period(self):
        """Carry-forward correctly adds to new period balance"""

    def test_leave_encashment_reduces_balance(self):
        """Encashing leaves deducts from available balance"""
```

---

### 2. Payroll Module — Salary Processing

**Why:** Payroll errors are high-stakes — incorrect salary slips affect employee trust and legal compliance. The payroll module has no confirmed test coverage.

**What to add:**

```python
# erpnext/payroll/doctype/salary_slip/test_salary_slip.py

class TestSalarySlip(IntegrationTestCase):
    def test_salary_slip_gross_equals_sum_of_earnings(self):
        """Gross pay equals sum of all earning components"""

    def test_net_pay_equals_gross_minus_deductions(self):
        """Net pay = gross - sum of deduction components"""

    def test_hra_exemption_calculated_correctly(self):
        """HRA exemption follows minimum-of-three rule"""

    def test_salary_slip_blocked_for_absent_days(self):
        """Absent days deduct proportional salary"""

    def test_payroll_entry_creates_gl_entries(self):
        """Submitting payroll entry posts correct GL entries for expense and liability"""

    def test_statutory_deductions_pf_esi(self):
        """PF and ESI deductions calculated at correct percentages"""
```

---

### 3. CRM Module — Deal and Pipeline Management

**Why:** CRM is often the entry point to the sales cycle. Only Lead and Opportunity have tests; Deal, Campaign, and Contact workflows are unverified.

**What to add:**

```python
# erpnext/crm/doctype/crm_deal/test_crm_deal.py

class TestCRMDeal(IntegrationTestCase):
    def test_deal_created_from_opportunity(self):
        """Converting a Qualified opportunity creates a Deal"""

    def test_deal_probability_updates_pipeline_value(self):
        """Changing probability recalculates weighted pipeline value"""

    def test_deal_owner_assignment_sends_notification(self):
        """Assigning a deal owner triggers assignment notification"""

    def test_closed_won_deal_links_sales_order(self):
        """Marking deal Closed Won allows linking to Sales Order"""

    def test_lost_deal_requires_reason(self):
        """Marking deal Lost without a reason raises ValidationError"""
```

```python
# erpnext/crm/doctype/crm_campaign/test_crm_campaign.py

class TestCRMCampaign(IntegrationTestCase):
    def test_campaign_lead_count_increments(self):
        """Adding lead to campaign updates campaign lead count"""

    def test_campaign_start_date_before_end_date(self):
        """Campaign with end date before start date fails validation"""
```

---

### 4. Quality Management — Workflow Coverage

**Why:** Quality Management has 16 doctypes but only Quality Inspection is tested. Non-conformance handling and corrective actions are critical for manufacturing customers.

**What to add:**

```python
# erpnext/quality_management/doctype/quality_non_conformance/test_quality_non_conformance.py

class TestQualityNonConformance(IntegrationTestCase):
    def test_non_conformance_created_from_failed_inspection(self):
        """Failed quality inspection can generate non-conformance report"""

    def test_non_conformance_status_transitions(self):
        """Open → Under Review → Closed status flow is enforced"""

    def test_corrective_action_linked_to_non_conformance(self):
        """Corrective action references parent non-conformance"""
```

```python
# erpnext/quality_management/doctype/quality_goal/test_quality_goal.py

class TestQualityGoal(IntegrationTestCase):
    def test_quality_goal_targets_are_numeric(self):
        """Non-numeric targets raise ValidationError"""

    def test_quality_goal_review_frequency_generates_reviews(self):
        """Daily/Weekly/Monthly frequency creates review records"""
```

---

### 5. Buying Module — Missing Core Doctypes

**Why:** Purchase Receipt and Material Request are core procurement doctypes. Their absence from confirmed test coverage is a risk.

**What to add:**

```python
# erpnext/buying/doctype/purchase_receipt/test_purchase_receipt.py

class TestPurchaseReceipt(IntegrationTestCase):
    def test_purchase_receipt_updates_stock_and_gl(self):
        """Submitting receipt increases stock qty and posts GL entries"""

    def test_partial_receipt_against_purchase_order(self):
        """Partial receipt leaves PO status as 'To Receive'"""

    def test_return_purchase_receipt_reverses_stock(self):
        """Return receipt reduces stock and reverses GL entries"""

    def test_rejected_qty_goes_to_rejected_warehouse(self):
        """Items in rejected qty route to the configured rejected warehouse"""
```

```python
# erpnext/stock/doctype/material_request/test_material_request.py

class TestMaterialRequest(IntegrationTestCase):
    def test_material_request_creates_purchase_order(self):
        """MR of type Purchase triggers PO creation workflow"""

    def test_material_request_creates_stock_entry_for_transfer(self):
        """MR of type Transfer triggers stock transfer entry"""

    def test_material_request_status_on_full_receipt(self):
        """MR status becomes 'Received' when all items are received"""
```

---

### 6. Setup Module — Master Data Validation

**Why:** The Setup module contains 30+ foundational master doctypes (Company, Department, Designation, etc.). Errors in these propagate everywhere.

**What to add:**

```python
# erpnext/setup/doctype/company/test_company.py

class TestCompany(IntegrationTestCase):
    def test_company_requires_default_currency(self):
        """Company without default currency fails validation"""

    def test_company_abbreviation_unique(self):
        """Duplicate abbreviation across companies raises error"""

    def test_deleting_company_with_transactions_blocked(self):
        """Company with posted transactions cannot be deleted"""

    def test_inter_company_accounts_created_on_save(self):
        """Saving company auto-creates inter-company receivable/payable accounts"""
```

---

### 7. Assets Module — Depreciation Schedules

**Why:** Asset depreciation is a complex, time-sensitive calculation. Silent regressions in depreciation schedules affect financial reporting.

**What to add:**

```python
# erpnext/assets/doctype/asset/test_asset_depreciation.py

class TestAssetDepreciation(IntegrationTestCase):
    def test_straight_line_depreciation_schedule(self):
        """SLM schedule has equal depreciation amounts each period"""

    def test_written_down_value_depreciation_decreases_over_time(self):
        """WDV depreciation amounts decrease each period"""

    def test_asset_value_does_not_go_below_salvage_value(self):
        """Accumulated depreciation never exceeds (cost - salvage value)"""

    def test_asset_disposal_posts_gain_or_loss_gl_entry(self):
        """Disposing asset below book value posts loss to P&L"""

    def test_asset_transfer_updates_location_and_cost_center(self):
        """Asset transfer changes location and reallocates cost center"""
```

---

### 8. Regional / Tax Compliance

**Why:** ERPNext serves customers across many countries. Regional tax logic (GST, VAT, TDS) is complex and highly regulated.

**What to add:**

- GST (India): Test e-invoice generation, HSN code validation, reverse charge applicability
- TDS (India): Test TDS rate selection, certificate generation, quarterly returns
- VAT (EU): Test tax-inclusive pricing, reverse charge on cross-border services
- WHT (various): Withholding tax calculation and GL entry posting

---

## Implementation Recommendations

### Short-term (next sprint)

1. **HR Leave Allocation and Leave Application** — Most commonly used, high regression risk
2. **Purchase Receipt** — Core procurement doctype, missing from confirmed coverage
3. **CRM Deal** — New doctype in recent CRM revamp, no tests at all
4. **Material Request** — Bridges inventory and procurement, multi-type logic is error-prone

### Medium-term (next quarter)

5. **Payroll (Salary Slip + Payroll Entry)** — High business impact, zero current coverage
6. **Quality Management workflows** — Complete the non-conformance → corrective action cycle
7. **Asset depreciation** — Critical for balance sheet accuracy
8. **Company/Setup master data** — Foundational; changes here break everything downstream

### Infrastructure Improvements

- **Add `coverage.py` to CI** — Track line/branch coverage per PR and block merges below a threshold
- **Enforce test file creation** for new doctypes — Add a CI check that every new `doctype/` directory includes a `test_*.py` file
- **Add edge-case tests for tax rounding** — Floating-point errors in tax calculations are a recurring source of bugs
- **Negative testing** — Many existing tests only cover the happy path. Add tests that assert `frappe.exceptions.ValidationError` is raised for invalid inputs

---

## Test File Size Reference

Existing test files ordered by size (a rough proxy for coverage depth):

| File | Size | Module |
|------|------|--------|
| `test_sales_invoice.py` | 154 KB | Accounts |
| `test_work_order.py` | 131 KB | Manufacturing |
| `test_purchase_invoice.py` | 97 KB | Accounts |
| `test_sales_order.py` | 92 KB | Selling |
| `test_delivery_note.py` | 87 KB | Stock |
| `test_accounts_controller.py` | 86 KB | Controllers |
| `test_stock_entry.py` | 79 KB | Stock |
| `test_payment_entry.py` | 66 KB | Accounts |
| `test_purchase_order.py` | 49 KB | Buying |
| `test_stock_ledger_entry.py` | 49 KB | Stock |
| `test_subcontracting_controller.py` | 48 KB | Controllers |
| `test_quotation.py` | 38 KB | Selling |
| `test_item.py` | 35 KB | Stock |
| `test_bom.py` | 28 KB | Manufacturing |
| `test_budget.py` | 22 KB | Accounts |
| `test_batch.py` | 21 KB | Stock |
| `test_journal_entry.py` | 19 KB | Accounts |

New test files for the proposed areas should aim for at least 20–30 KB of coverage to match the depth of existing tests in adjacent modules.
