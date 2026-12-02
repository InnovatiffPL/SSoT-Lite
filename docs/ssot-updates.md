# SSoT Updates Protocol

**Version:** v1.0 – 20-10-2025  
*AI-agent steps describe the planned AI layer (designed, not built).*

This protocol keeps data consistent between Trello, the CRM and Jira and sets procedural rules that prevent discrepancies when project information is entered and validated. It defines the role of each system in the SSoT model: Trello as the gateway (data entry point), the CRM as the master record, Jira as the execution layer.

## Step 1: Trello Rule (Data Entry Point)

The **TrelloDataEntry** field covers the initial entry of key data (price, fees, SOW, contracts) on the project card in Trello, which acts as the SSoT gateway.

- **Field:** TrelloDataEntry (string, required, values: ["Complete", "Incomplete"])
- **System:** Trello
- **Action:** Enter all financial values and documents in Trello custom fields.
- **Who:** Project Coordinator or AI Agent (planned).
- **Resulting state:** SSoT card marked "Ready for Sync".
- **Attachment:** PDF/ZIP "#Trello_Package_<date>".
- **Decision condition:** IF any fields or attachments are missing THEN block the workflow and request the missing data.

## Step 2: Contracts and Access Rule

The **AgreementComplianceDocs** field requires two core attachments: the Client Contract and the Expert Contract. This is the checkpoint for starting a project.

- **Field:** AgreementComplianceDocs (string, required, values: ["Both Attached", "One Missing", "Both Missing"])
- **System:** Trello / CRM
- **Action:** Check that all legal attachments are on the Trello card.
- **Who:** Hub Lead or Legal Ops.
- **Resulting state:** Status fields updated in the CRM record.
- **Attachment:** "#Client_and_Expert_Contracts_<date>".
- **Decision condition:** IF AgreementComplianceDocs ≠ "Both Attached" THEN block Jira task assignment.

## Step 3: Sync and Validation Rule (AI Agent, planned)

The **AIDatasyncStatus** field covers syncing data between Trello (gateway), the CRM (master) and Jira (execution). The AI agent compares all values and, if they don't match, blocks the workflow until they are corrected manually.

- **Field:** AIDatasyncStatus (string, required, values: ["Synced", "Mismatch", "Pending"])
- **System:** AI Layer / CRM / Trello / Jira
- **Action:** Validate the data and correct differences between systems.
- **Who:** AI Sync Agent (planned).
- **Resulting state:** Records updated and consistent across systems.
- **Attachment:** "#AI_Validation_Report_<date>".
- **Decision condition:** IF AIDatasyncStatus = "Mismatch" THEN block the Jira task and notify the Data Designer.

## Step 4: Project Finalisation Rule

The **ProjectFinalizationProof** field covers the proof of delivery exported from Jira (time tracking, throughput) to Trello. It is the final confirmation of the value delivered, the basis for the Performance Fee (VBP).

- **Field:** ProjectFinalizationProof (bool, required, values: true / false)
- **System:** Jira / Trello
- **Action:** Export the final data (CSV/XML) and archive it in Trello.
- **Who:** Project Manager or AI Value Agent (planned).
- **Resulting state:** Final data archive marked in the Trello repository.
- **Attachment:** "#Project_Finalisation_<date>.csv".
- **Decision condition:** IF ProjectFinalizationProof = false THEN stop the workflow and escalate to Hub Ops.

## Error Handling / Exceptions

- CRM and Trello data don't match → the record is flagged for manual verification.
- Contracts or insurance policy missing from attachments → the project can't start.
- Final data export has errors or the value (VBP) report is missing → an alert and a review report are created (automated by an AI agent in the planned AI layer).

## Field Mapping

| Document field | System | Field | Type | Values / Format |
| --- | --- | --- | --- | --- |
| TrelloDataEntry | Trello | Card.DataStatus | string | Complete / Incomplete |
| AgreementComplianceDocs | Trello / CRM | Deal.ContractAttachments | string | Both Attached / One Missing / Both Missing |
| AIDatasyncStatus | AI Layer | Sync.Status | string | Synced / Mismatch / Pending |
| ProjectFinalizationProof | Jira | Project.FinalProof | bool | true / false |

## Summary

SSoT Updates sets the integration rules between Trello (gateway), the CRM (master) and Jira (execution). Any mismatch between systems stops the workflow and notifies the Hub operators. In the planned AI layer, an AI sync agent would detect mismatches automatically.

## FAQ

**Can a project start without attached contracts?** No. The AgreementComplianceDocs fields are mandatory.

**Can AI fix data inconsistencies automatically?** In the original v1.0 design, yes: in a "Strict Sync" mode the AI would reconcile the CRM and Trello in real time. Open question: for fee and contract data, blocking and manual correction is the safer default (see Design Notes in the main README).
