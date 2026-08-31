== Overview

This runbook documents the monthly Direct Mail process end to end so the team can restart, execute, and QA consistently.

== Objective

Produce campaign-ready Direct Mail audiences by completing three stages:

. Create enhanced policy ownership flags
. Apply global suppressions
. Split eligible records into campaign outputs

== Monthly Inputs

Use current monthly snapshots for all required sources.

=== Required data domains

. Account and client status
. Individual summary
. Policy data
. Lead data
. Source flags and engineered variables

== Process Flow

. Enhanced flags creation
. Global suppressions
. Campaign split and output generation
. QA and sign-off

== Step 1: Create Enhanced Policy Flags

Process type: Engineered variables

=== Goal

Create enhanced policy ownership flags at two levels:

. Individual level
. Residence level

=== Lines of business

. Auto
. Home
. Life

=== Tables used

. VW_STATIC_ACTIVE_ACCOUNT
. VW_STATIC_ACTIVE_CLIENT
. VW_STATIC_INDIV_SUMMARY

=== Output

Enhanced flags at Individual and Residence level for all three lines of business.

== Step 2: Apply Global Suppressions

Process type: Apply filters and suppressions

=== Goal

Remove all records globally ineligible for mailing.

=== Suppression rules

. Prison Flag
.. Level: Residence
.. Note: Raised to Residence level in Mar 2025
. Deceased
.. Level: Individual
. DNS
.. Level: Residence
. DMA Pander
.. Level: Residence
. Unmailable Address
.. Level: Residence
. Remove all 3-lines policy holders
.. Level: Residence
.. Note: Apply configured condition
. AMICA Cancel
.. Level: Residence
.. Note: Apply configured condition
. ACS Flag
.. Level: Residence
.. Note: Added in Apr 2025

=== Tables used

. VW_STATIC_MU_POLICY
. VW_STATIC_MU_LEADS
. VW_STATIC_INDIV_SUMMARY

=== New variables and engineered variables

. BRYANT_SOURCE_FLAG
.. Added on Apr 22, 2025
. PROVIDENCE_SOURCE_FLAG
.. Added on Apr 22, 2025

=== Output

Globally suppressed base dataset in Parquet format.

== Step 3: Campaign Split

Process type: Segmentation and campaign assignment

=== Goal

Create campaign-level audience files from suppression-cleansed data.

=== Standard transformation note

For campaigns marked as Individual-first logic, raise qualifying records to Residence level before output.

== Campaign Logic (As Captured In Notes)

[IMPORTANT]
Logic below is preserved from source notes for process review. Before production execution, standardize operators and precedence in implementation code.
=== Mutual / Auto-Home Campaigns

==== Auto_XS

Condition:
[source,text]
((AM_POLICY_LOB_HOME_STATUS = 1) | (AM_POLICY_LOB_LIFE_STATUS = 1))
& (AM_POLICY_LOB_AUTO_STATUS != 1)
& (AM_POLICY_LOB_AUTO_STATUS_RES != 1)
Action: Raise identified Individual to Residence level.

==== Home_XS

Condition:
[source,text]
((AM_POLICY_LOB_AUTO_STATUS = 1) | (AM_POLICY_LOB_LIFE_STATUS = 1))
& (AM_POLICY_LOB_HOME_STATUS != 1)
& (AM_POLICY_LOB_HOME_STATUS_RES != 1)
Action: Raise identified Individual to Residence level.

==== Auto_WB

Condition:
[source,text]
((POLICY_AUTO_CANCEL_DT is not null & AM_POLICY_LOB_AUTO_STATUS = 0)
| (POLICY_AUTO_CANCEL_DT is not null & POLICY_HOME_CANCEL_DT is not null & AM_POLICY_LOB_AUTO_STATUS = 0))
& (AM_POLICY_LOB_AUTO_STATUS_RES != 1)
Action: Raise identified Individual to Residence level.

==== Home_WB

Condition:
[source,text]
(POLICY_HOME_CANCEL_DT is not null & POLICY_AUTO_CANCEL_DT is null)
& (AM_POLICY_LOB_HOME_STATUS = 0)
& (AM_POLICY_LOB_HOME_STATUS_RES != 1)
Action: Raise identified Individual to Residence level.

==== Auto_RN

Condition:
[source,text]
((LEAD_LOB_AUTO_FLAG = "Y") & (AM_POLICY_LOB_AUTO_STATUS != 1))
| ((LEAD_LOB_AUTO_FLAG = "Y") & (LEAD_LOB_HOME_FLAG = "Y") & (AM_POLICY_LOB_AUTO_STATUS != 1))
& (AM_POLICY_LOB_AUTO_STATUS_RES != 1)
Action: Raise identified Individual to Residence level.

==== Home_RN

Condition:
[source,text]
((LEAD_LOB_HOME_FLAG = "Y") & (LEAD_LOB_AUTO_FLAG = "N")
& (AM_POLICY_LOB_HOME_STATUS != 1) & (AM_POLICY_LOB_HOME_STATUS_RES != 1))
Action: Raise identified Individual to Residence level.

==== BM

Condition:
[source,text]
((LN_SOURCE_FLAG == "Y") & (AM_POLICY_LOB_AUTO_STATUS != 1) & (AM_POLICY_LOB_AUTO_STATUS_RES != 1))
Action: Raise identified Individual to Residence level.

==== DS

Condition:
[source,text]
((DS_SOURCE_FLAG == "Y") & (AM_POLICY_LOB_AUTO_STATUS != 1) & (AM_POLICY_LOB_AUTO_STATUS_RES != 1))
Action: Raise identified Individual to Residence level.

=== Life Campaigns

==== Life_XS

Condition:
[source,text]
((AM_POLICY_LOB_HOME_STATUS == 1) | (AM_POLICY_LOB_AUTO_STATUS == 1))
& (AM_POLICY_LOB_LIFE_STATUS != 1)
& (AM_POLICY_LOB_LIFE_STATUS_RES != 1)
Action: Raise identified Individual to Residence level.

==== Life_WB

Condition:
[source,text]
(pd.notna(POLICY_LIFE_TERMINATION_DT))
& (AM_POLICY_LOB_LIFE_STATUS == 0)
& (AM_POLICY_LOB_LIFE_STATUS_RES != 1)
Action: Raise identified Individual to Residence level.

==== Life_RN

Condition:
[source,text]
(LEAD_LOB_LIFE_FLAG == "Y")
& (AM_POLICY_LOB_LIFE_STATUS != 1)
& (AM_POLICY_LOB_LIFE_STATUS_RES != 1)
Action: Raise identified Individual to Residence level.

==== Life_BM

Condition:
[source,text]
(LN_SOURCE_FLAG == "Y")
& (AM_POLICY_LOB_LIFE_STATUS != 1)
& (AM_POLICY_LOB_LIFE_STATUS_RES != 1)
Action: Raise identified Individual to Residence level.

==== Life_DS

Condition:
[source,text]
(DS_SOURCE_FLAG == "Y")
& (AM_POLICY_LOB_LIFE_STATUS != 1)
& (AM_POLICY_LOB_LIFE_STATUS_RES != 1)
Action: Raise identified Individual to Residence level.

== Expected Outputs

. One master campaign file with campaign name tagging
. Campaign-specific Parquet files for each active segment
. One QA summary output for sign-off

== Monthly Execution Checklist

[cols="1,5",options="header"]
|===
|Done |Checklist Item
|[ ] |Confirm source snapshot date and availability
|[ ] |Rebuild enhanced ownership flags at Individual and Residence level
|[ ] |Apply global suppressions in approved sequence
|[ ] |Capture pre and post record counts for each suppression
|[ ] |Execute campaign split logic
|[ ] |Validate overlap and dedupe checks
|[ ] |Publish master and campaign outputs
|[ ] |Complete QA review and sign-off
|===

== QA Metrics To Track Each Month

. Input row counts by source
. Suppressed counts by rule
. Final eligible population
. Campaign-level counts
. Distinct Individual and Residence counts
. Month-over-month variance
. Exceptions, anomalies, and decisions made

== Open Validation Items Before Restart

. Standardize expression syntax and precedence across all campaign logic
. Confirm active campaign list for this month, especially BM and DS for Mutual and Life
. Reconcile documented expected file counts versus actual campaign list
. Confirm Individual-to-Residence raise behavior for each campaign

== Governance And Sign-Off Roles

. QA Lead
. Campaign Owner
. Data Engineering

