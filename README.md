#  Pear Media Products Payment & Decision Reconciliation Analysis —

**Tools:** MySQL 8.0 · Tableau  
**Domain:** Payment Operations, Financial Integrity & Fraud/Risk Decisioning  

---

## Executive Summary

When an upstream transaction decisioning engine (`decisions.csv`) and a downstream reconciliation ledger (`recon_decisions.csv`) drift out of sync, organizations face silent financial exposure: declined transactions can settle, approved transactions can go unbilled, and ledger totals diverge.

This project audits **32 unique US transactions** across **6 Pear Media Products** (`2026-07-01` to `2026-07-10`), comparing `$10,063.77` in upstream decisioned volume against `$4,659.78` in downstream reconciliation records.

### Headline KPIs

| Metric | Value | Notes |
|---|---:|---|
| **Total Unique Transactions** | **32** | 30 in `decisions.csv` · 28 in `recon_decisions.csv` |
| **Clean Match Rate** | **68.75%** | 22 of 32 transactions matched on ID, amount, and decision |
| **Exception Rate** | **31.25%** | 10 transactions flagged across 4 exception categories |
| **Gross Dollar Impact** | **$6,123.97** | `SUM(ABS(decision_amount - recon_amount))` |
| **Net Ledger Variance** | **+$5,403.99** | `decisions - recon` (upstream higher than downstream) |
| **Highest-Risk Product** | **Pear Cash** | 6 of 10 exceptions (**60%**) · **$6,095.00** exposure (**99.5%** of total) |

![alt text](reconciliation_dashboard.png)

---

## Business Problem & Data Architecture

In high-volume digital payment ecosystems, decisioning and settlement/reconciliation often run on decoupled pipelines. Without automated cross-system auditing:
- **False Settlements (`DECLINE` → `APPROVE`)** create direct fraud and credit loss exposure.
- **Lost Revenue (`APPROVE` → `DECLINE` or Missing in Recon)** degrades customer experience and under-collects revenue.
- **Orphaned Ledger Records (Missing in Decisions)** indicate bypassed decisioning controls or out-of-band processing.

### Source Tables

| Table | Records | Total Volume | Key Columns |
|---|---:|---:|---|
| `decisions.csv` | 30 | $10,063.77 | `transaction_id`, `product_name`, `amount`, `decision`, `transaction_date`, `customer_id`, `region`, `updated_at` |
| `recon_decisions.csv` | 28 | $4,659.78 | Same schema representing downstream reconciliation state |

---

## SQL Queries

The full analysis script ([`reconciliation_analysis.sql`](./reconciliation_analysis.sql)) implements a 5-stage reconciliation framework in MySQL:

1. **Primary Key Uniqueness Audit:** Verifies zero duplicate `transaction_id` values in either table before joining to prevent inflation.
2. **Matched-ID Variance (`INNER JOIN`):** Isolates transactions present in both datasets and computes `amount_difference`.
3. **Upstream Drop-Off Detection (`LEFT JOIN` Anti-Join):** Surfaces transactions logged in `decisions` that never reached `recon_decisions`.
4. **Full Outer Emulation View (`vw_reconciliation`):** Combines `LEFT JOIN` + `UNION ALL` + anti-`LEFT JOIN` (since MySQL lacks `FULL OUTER JOIN`) with `NULL`-safe equality (`<=>`) to classify every transaction into:
   - `Match`
   - `Missing in Reconciliation Dataset`
   - `Missing in Decisions Dataset`
   - `Amount Mismatch`
   - `Decision Mismatch`
   - `Amount & Decision Mismatch`
5. **Product Risk Ranking (`RANK()` & Window `AVG()`):** Ranks products by mismatch volume and flags products exceeding the affected-product average (`2.00` mismatches).

---

## Key Findings

### 1. Exception Breakdown & Financial Exposure

| Reconciliation Status | Record Count | % of Total | Gross Dollar Impact | Net Variance |
|---|---:|---:|---:|---:|
| **Missing in Reconciliation Dataset** | 4 | 12.50% | **$5,713.98** | +$5,713.98 |
| **Missing in Decisions Dataset** | 2 | 6.25% | **$334.99** | -$334.99 |
| **Amount Mismatch** | 2 | 6.25% | **$75.00** | +$25.00 |
| **Decision Mismatch** | 2 | 6.25% | **$0.00** | $0.00 |
| **Match** | 22 | 68.75% | $0.00 | $0.00 |
| **Total** | **32** | **100.00%** | **$6,123.97** | **+$5,403.99** |

### 2. Product-Level Risk Concentration

| Rank | Product | Total Txns | Mismatches | Mismatch Rate | Gross Impact | Vs. Affected Avg (2.00) |
|---:|---|---:|---:|---:|---:|---|
| 1 | **Pear Cash** | 10 | **6** | **60.00%** | **$6,095.00** | **Above Average** |
| 2 | PearStore | 7 | 1 | 14.29% | $14.99 | At or Below Average |
| 3 | Pear Music | 4 | 1 | 25.00% | $10.99 | At or Below Average |
| 4 | Cloud+ | 4 | 1 | 25.00% | $2.99 | At or Below Average |
| 5 | Pear TV+ | 4 | 1 | 25.00% | $0.00 | At or Below Average |
| 6 | Pear Arcade | 3 | 0 | 0.00% | $0.00 | At or Below Average |

### 3. High-Risk Transaction Exceptions
- **High-Risk Decision Conflict (`TXN-1007`, Pear Cash, $500.00):** Upstream `DECLINE` was recorded as `APPROVE` downstream — potential unauthorized settlement.
- **Unbilled Approval (`TXN-1006`, Cloud+, $2.99):** Approved upstream but missing from downstream reconciliation.
- **Unlogged Declines (`TXN-1010` $3,500.00, `TXN-1024` $2,200.00, `TXN-1020` $10.99):** 3 of 4 missing-in-recon records are `DECLINE`s, showing that declined events are systematically dropped before reaching the reconciliation ledger.
- **Orphaned Approvals (`TXN-1031` Pear Cash $320.00, `TXN-1032` PearStore $14.99):** Present in `recon_decisions` with no upstream decision record.
- **Amount Drift (`TXN-1003` $1,200 vs. $1,150; `TXN-1028` $450 vs. $475):** Both occurred in **Pear Cash**, totaling `$75.00` in gross discrepancy.

---

## Operational Recommendations

1. **Enforce Decision-to-Recon Event Parity for Declines:** Update the event pipeline so `DECLINE` decisions emit immutable audit records to `recon_decisions` (eliminating 75% of missing-in-recon volume and clarifying `$5,710.99` in apparent variance).
2. **Block Orphaned Settlements & Decision Conflicts:** Add a pre-settlement gate that halts any transaction where `recon_status = 'APPROVE'` without a matching upstream `APPROVE` (addressing `TXN-1007`, `TXN-1031`, and `TXN-1032`).
3. **Prioritize Pear Cash Pipeline Audit:** Focus engineering and QA resources on **Pear Cash**, which drives **60%** of exception count and **99.5%** of dollar exposure.
4. **Automate Daily `vw_reconciliation` Alerting:** Schedule the SQL audit view to run daily and alert operations whenever `Decision Mismatch` > 0 or `Pear Cash` exception rate exceeds 5%.

---

## Repository Structure

```text
Project 1 - Reconciliation/
├── README.md                                  # Executive report & methodology
├── reconciliation_analysis.sql                # Production MySQL audit script (Findings 0–5 + view)
├── decisions.csv                              # Upstream decisioning dataset (30 rows)
├── recon_decisions.csv                        # Downstream reconciliation dataset (28 rows)
└── tableau_exports/                           # Tableau-ready datasets
    ├── reconciliation_detail.csv              # All 32 transactions with status & dollar impact
    ├── reconciliation_status_summary.csv      # Aggregated KPIs by reconciliation status
    └── product_mismatch_summary.csv           # Product-level risk ranking & benchmarks
```
# Pear-Media-Reconciliation-Analysis
