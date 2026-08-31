Direct Mail Campaign Process Runbook
Overview
This page documents the end-to-end Direct Mail (DM) campaign process so the team can review, rerun, and QA the monthly workflow consistently.

Objective
Produce campaign-ready DM audience datasets by:

Creating enhanced policy ownership flags
Applying global suppressions
Splitting eligible records into campaign outputs
Step 0: Inputs and Monthly Scope
Use the current monthly snapshots of all required source tables and flags.

Required data domains
Account and client status data
Individual summary data
Policy data
Leads data
Source flags and engineered variables
Step 1: Create Enhanced Policy Flags
Process type: Engineered Variables

Goal
Create enhanced policy ownership flags at:

Individual level
Residence level
Lines of business (LOB)
Auto
Home
Life
Tables used
VW_STATIC_ACTIVE_ACCOUNT
VW_STATIC_ACTIVE_CLIENT
VW_STATIC_INDIV_SUMMARY
Output
Enhanced flags at both individual and residence level for all 3 LOBs.

Step 2: Apply Global Suppressions
Process type: Apply filters/suppressions

Goal
Remove records that are globally ineligible for mailing.

Suppression rules
Prison Flag (Residence level; raised to residence level in Mar'25)
Deceased (Individual level)
DNS (Residence level)
DMA Pander (Residence level)
Unmailable Address (Residence level)
Remove all 3-lines policy holders (and condition)
AMICA Cancel (or condition)
ACS Flag (Residence level; added in Apr'25)
Tables used
VW_STATIC_MU_POLICY
VW_STATIC_MU_LEADS
VW_STATIC_INDIV_SUMMARY
New variables / engineered variables
BRYANT_SOURCE_FLAG (added Apr 22, '25)
PROVIDENCE_SOURCE_FLAG (added Apr 22, '25)
Output
Globally suppressed dataset (Parquet).

Step 3: Campaign Split (High-Level)
Process type: Campaign logic and segmentation

Goal
Create campaign-level audience files from the suppression-cleansed base data.

Campaign logic (as documented)
Mutual / Auto-Home Campaigns
Auto_XS
Condition:

Notes: Raise identified Individual to Residence level.

Home_XS
Condition:

Notes: Raise identified Individual to Residence level.

Auto_WB
Condition:

Notes: Raise identified Individual to Residence level.

Home_WB
Condition:

Notes: Raise identified Individual to Residence level.

Auto_RN
Condition:

Notes: Raise identified Individual to Residence level.

Home_RN
Condition:

Notes: Raise identified Individual to Residence level.

BM
Condition:

Notes: Raise identified Individual to Residence level.

DS
Condition:

Notes: Raise identified Individual to Residence level.

Life Campaigns
Life_XS
Condition:

Notes: Raise identified Individual to Residence level.

Life_WB
Condition:

Notes: Raise identified Individual to Residence level.

Life_RN
Condition:

Notes: Raise identified Individual to Residence level.

Life_BM
Condition:

Notes: Raise identified Individual to Residence level.

Life_DS
Condition:

Notes: Raise identified Individual to Residence level.

Expected Outputs
Master file with all campaign-name tagged data (Parquet)
Campaign-specific Parquet files for eligible segments
Note: Original notes mention a smaller subset of campaign output files in one section. Reconfirm final expected output count before monthly run.

Monthly Run Checklist
 Confirm monthly source snapshot availability
 Rebuild enhanced policy flags (Individual + Residence)
 Apply all global suppressions in approved order
 Validate pre/post counts for each suppression
 Execute campaign split logic
 Validate final counts by campaign
 Verify Individual-to-Residence raise logic
 Publish Parquet outputs
 Record run metadata and QA sign-off
QA Controls (Recommended)
Track these metrics each month:

Input row counts by source
Suppression hit counts by rule
Final eligible population
Campaign-level counts
Distinct Individual count vs Residence count
Month-over-month deltas
Noted anomalies and decisions
Open Validation Items Before Restart
Confirm operator/syntax standardization (=, ==, null handling, precedence with & and |)
Confirm whether BM/DS are active for both Mutual and Life in current month
Reconcile documented campaign list vs expected output file list