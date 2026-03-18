# ERPNext Test Coverage Analysis

Analysis of the [frappe/erpnext](https://github.com/frappe/erpnext) test suite, identifying coverage gaps and proposing improvements.

---

## Summary

ERPNext has strong test coverage for core financial and inventory modules but significant gaps in Manufacturing (50+ doctypes with only 2 tested), Projects, CRM, HR/Payroll, Quality Management, and domain-specific apps (Healthcare, Education). Estimated overall coverage: **~55–65%** of business-critical doctypes.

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
| **Buying** | `test_purchase_order.py` (49 KB), `test_purchase_receipt.py` (165 KB), `test_supplier_quotation.py`, `test_request_for_quotation.py` | Supplier Scorecard, Buying Settings, Customer Number at Supplier untested |

### Limited Coverage

| Module | Test Files | What's Missing |
|--------|-----------|----------------|
| **CRM** | `test_lead.py` (6 KB), `test_opportunity.py` (5.5 KB) | Deal, Contact, Campaign, Event, Newsletter doctypes have no tests |
| **Assets** | Unconfirmed | Asset depreciation schedules, disposal, transfers likely untested |
| **Subcontracting** | Controller-level only | Doctype-level tests for Subcontracting Order/Receipt not confirmed |

### Limited Coverage

| Module | Test Files | What's Missing |
|--------|-----------|----------------|
| **Manufacturing** | `test_work_order.py` (131 KB), `test_bom.py` (28 KB) | 50+ doctypes total — Production Plan, Job Card, Workstation, Routing, Operation, BOM Creator, BOM Update Tool all untested |
| **Projects** | `test_task.py` (6 KB) | Project itself has no test; Timesheet, Project Template, Activity Cost, Activity Type all untested |
| **Support** | `test_issue.py` (23 KB) | SLA enforcement, Warranty Claim, SLA pause/fulfillment triggers untested |
| **CRM** | `test_lead.py` (6 KB), `test_opportunity.py` (5.5 KB) | Deal, Contract, Appointment, Campaign, Prospect, Prospect Lead — no tests (27 doctypes total) |
| **Assets** | No test files found | Depreciation schedules, asset disposal, transfers — all untested |

### Minimal or No Coverage

| Module | Status | Impact |
|--------|--------|--------|
| **HR** | No test files found | High — Employee lifecycle, leave management, attendance |
| **Payroll** | No test files found | Critical — Salary slips, statutory deductions, payroll entries |
| **Quality Management** | Only `test_quality_inspection.py` | 16 doctypes untested (Non Conformance, Quality Action, Quality Goal, etc.) |
| **Setup** | No test files found | 30+ master data doctypes (Company, Branch, Department, Designation, etc.) |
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

### 5. Manufacturing Module — Production Planning and Shop Floor

**Why:** Manufacturing has 50+ doctypes but only Work Order and BOM have substantial tests. Production Plan, Job Card, Workstation, and Routing are core to the manufacturing workflow and are entirely untested.

**What to add:**

```python
# erpnext/manufacturing/doctype/production_plan/test_production_plan.py

class TestProductionPlan(IntegrationTestCase):
    def test_production_plan_creates_work_orders(self):
        """Submitting production plan generates work orders for each planned item"""

    def test_production_plan_respects_existing_stock(self):
        """Existing stock reduces qty planned for production"""

    def test_production_plan_material_request_for_raw_materials(self):
        """Production plan creates material requests for shortfalls"""

    def test_production_plan_with_sub_assembly(self):
        """Multi-level BOM correctly plans sub-assembly production"""
```

```python
# erpnext/manufacturing/doctype/job_card/test_job_card.py

class TestJobCard(IntegrationTestCase):
    def test_job_card_tracks_time_against_work_order(self):
        """Time logged on job card accumulates against work order operation"""

    def test_job_card_completion_updates_work_order_status(self):
        """Completing last job card moves work order to In Process"""

    def test_scrap_from_job_card_posts_stock_entry(self):
        """Scrap qty on job card generates stock entry to scrap warehouse"""
```

---

### 6. Projects Module — Project and Timesheet

**Why:** Only `test_task.py` exists for the Projects module. The `Project` doctype itself has no tests, and Timesheet billing (linking time to invoices) is a common source of errors.

**What to add:**

```python
# erpnext/projects/doctype/project/test_project.py

class TestProject(IntegrationTestCase):
    def test_project_status_updates_on_task_completion(self):
        """Project status becomes Completed when all tasks are closed"""

    def test_project_costing_sums_timesheet_hours(self):
        """Project actual cost reflects hours logged across timesheets"""

    def test_project_budget_overrun_raises_warning(self):
        """Exceeding project budget triggers a configurable alert"""
```

```python
# erpnext/projects/doctype/timesheet/test_timesheet.py

class TestTimesheet(IntegrationTestCase):
    def test_timesheet_links_to_project_and_task(self):
        """Timesheet detail correctly links to parent project and task"""

    def test_timesheet_billing_creates_sales_invoice_row(self):
        """Billing a timesheet creates a corresponding Sales Invoice line"""

    def test_overlapping_timesheet_entries_raise_validation(self):
        """Two time log entries for the same employee that overlap raise ValidationError"""

    def test_timesheet_costing_uses_activity_cost(self):
        """Costing amount uses Activity Cost rate for the employee's role"""
```

---

### 7. Setup Module — Master Data Validation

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

### 9. Assets Module — Depreciation Schedules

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

1. **HR Leave Allocation and Leave Application** — Used by all deployments, zero current coverage
2. **CRM Deal** — New doctype in recent CRM revamp, zero tests
3. **Manufacturing: Production Plan + Job Card** — 50+ doctypes in module, only 2 tested
4. **Projects: Project + Timesheet** — Core doctype (`Project`) has no test file at all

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
| `test_purchase_receipt.py` | 165 KB | Stock |
| `test_journal_entry.py` | 19 KB | Accounts |

New test files for the proposed areas should aim for at least 20–30 KB of coverage to match the depth of existing tests in adjacent modules.
