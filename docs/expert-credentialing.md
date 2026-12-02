# Expert Credentialing Protocol – SSoT Checklist

**Version:** v1.0 – 20-10-2025  
*AI-agent steps describe the planned AI layer (designed, not built).*

This protocol sets one clear, multi-step process of legal, contractual and operational verification before an expert receives the "Active" status in Coretex Hub. It follows Expert Vetting. Meeting these steps is a precondition for assigning the expert to Jira tasks and integrating them into the SSoT.

## Step 1: Legal Verification

The **PolicyEODate** field holds the expiry date of the expert's E&O (Errors and Omissions) insurance policy. The Hub Lead (and, in the planned AI layer, an AI agent) checks that the date is in the future. Without a valid policy, credentialing can't be activated.

- **Field:** PolicyEODate (date, required, values: > today)
- **System:** HubSpot / CRM
- **Action:** Enter the E&O policy expiry date.
- **Who:** The expert uploads the document; the Hub Lead checks it.
- **Resulting state:** Field updated in the Contact record with a valid date.
- **Attachment:** PDF "#EO_Policy_<date>", max 10 MB.
- **Decision condition:** IF PolicyEODate < today THEN stop the workflow and escalate to Finance Ops.

## Step 2: Contract Verification

The **ContractSigned** field holds the status of the contract with the indemnification clause. Without a signed contract, the workflow can't continue.

- **Field:** ContractSigned (bool, required, values: true / false)
- **System:** HubSpot / CRM / Obsidian
- **Action:** Confirm that the contract with the indemnification clause has been signed.
- **Who:** Hub Lead or Legal Coordinator.
- **Resulting state:** Record marked "Contract Signed" = true.
- **Attachment:** PDF "#Contract_Signed_<date>".
- **Decision condition:** IF ContractSigned = false THEN stop the workflow and notify Legal.

## Step 3: Operational Verification

The **ExpertID** field is the expert's unique identifier in the SSoT. It lets the systems link the expert to their operational records and billing rate.

- **Field:** ExpertID (string, required, values: unique identifier, e.g. JANE-DO)
- **System:** CRM / HubSpot / Jira
- **Action:** Enter the unique ID and link it to the expert's rate in the SSoT.
- **Who:** Hub Lead or AI Ops Agent (planned).
- **Resulting state:** ExpertID registered and active in the SSoT.
- **Attachment:** Report "#ExpertID_Assignment_<date>".
- **Decision condition:** IF ExpertID = null THEN stop the workflow and alert the SSoT Administrator.

## Step 4: SSoT Activation

The **StatusCredentialing** field holds the expert's activation status after steps 1 to 3 are complete. "Active" allows assigning Jira tasks; any other value blocks it.

- **Field:** StatusCredentialing (string, required, values: ["Active", "Inactive"])
- **System:** HubSpot / CRM / Jira
- **Action:** Manually change the status to "Active" once the three previous conditions are met.
- **Who:** Hub Lead.
- **Resulting state:** The expert can be assigned to Jira tasks.
- **Attachment:** Activation log "#Status_Activation_<date>".
- **Decision condition:** IF StatusCredentialing ≠ "Active" THEN block task assignment in Jira.

## Error Handling / Exceptions

- Any of PolicyEODate, ContractSigned or ExpertID missing → the workflow stops and a completion task is created (automated by an AI agent in the planned AI layer).
- Invalid E&O policy date → alert to Legal and Finance Ops.
- Credentialing status not activated → Jira task assignment stays blocked.

## Field Mapping

| Document field | System | Field | Type | Values / Format |
| --- | --- | --- | --- | --- |
| PolicyEODate | HubSpot | Contact.PolicyEODate | date | > today |
| ContractSigned | HubSpot | Contact.ContractSigned | bool | true / false |
| ExpertID | CRM | Contact.ExpertID | string | unique identifier |
| StatusCredentialing | CRM | Contact.StatusCredentialing | string | Active / Inactive |

## Summary

Expert Credentialing protects Coretex legally and operationally and is a precondition for every expert assignment in Jira. Statuses are kept consistent between the CRM (HubSpot) and Jira; automated real-time sync was part of the planned AI layer. A missing "Active" status or any missing required field stops task assignment and raises a risk alert for the Hub Lead.

## FAQ

**Can an expert be activated automatically without legal verification?** No. The status requires a valid E&O policy and a signed contract.

**Can the Credentialing status be changed to "Active" manually?** Yes, but only after all conditions are met and the Hub Lead (Coretex Ops) approves.
