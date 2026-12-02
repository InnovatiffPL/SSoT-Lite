# Expert Vetting Protocol – SSoT Checklist

**Version:** v1.0 – 20-10-2025  
*AI-agent steps describe the planned AI layer (designed, not built).*

This protocol sets one consistent process for assessing, verifying and approving experts for subject-matter competence and fit with the VBP/TS-ROI logic (Coretex IP). It is required before the Credentialing stage, and its results are recorded in the SSoT (CRM, Obsidian).

## Step 1: Initial Qualification (CRM)

The **CandidateApplication** field represents the application form completed by the expert. The input data is pulled into the Contact record in the CRM, which starts the creation of a new candidate.

- **Field:** CandidateApplication (string, required, values: ["Submitted", "Incomplete"])
- **System:** CRM / HubSpot
- **Action:** Enter the expert's formal application form into the system.
- **Who:** Expert or HR Coordinator.
- **Resulting state:** New Contact record created with Vetting Status = "New Candidate".
- **Attachment:** PDF form "#Vetting_Application_<date>".
- **Decision condition:** IF the form is missing or fields are incomplete THEN stop the workflow and notify the coordinator.

## Step 2: IP Validation (Obsidian)

The **IPValidationRecord** field records the comparison of the expert's competences with the Coretex IP Templates and the VBP/TS-ROI logic, to check whether the expert's experience and specialisation fit Coretex's knowledge base.

- **Field:** IPValidationRecord (string, required, values: ["Compliant", "Non-compliant"])
- **System:** Obsidian
- **Action:** Verify the expert's competences against the Coretex IP Templates.
- **Who:** Hub Lead or AI Knowledge Agent (planned).
- **Resulting state:** Comparison record saved in the Obsidian knowledge vault.
- **Attachment:** "#IP_Check_Report_<date>".
- **Decision condition:** IF IPValidationRecord ≠ "Compliant" THEN block the workflow and notify the Vetting Lead.

## Step 3: Competence Assessment (Interview)

The **CompetenceInterviewForm** field holds the subject-matter assessment, which evaluates knowledge, experience and the ability to apply the TS-ROI logic (e.g. analysing "Freed Time_H"). The score decides whether the expert moves on.

- **Field:** CompetenceInterviewForm (string, required, values: ["Passed", "Failed"])
- **System:** Obsidian / CRM
- **Action:** Conduct the interview and complete the competence assessment form.
- **Who:** Evaluator (Vetting Specialist).
- **Resulting state:** Assessment result entered in the vetting form (SSoT).
- **Attachment:** "#Interview_Form_<date>".
- **Decision condition:** IF CompetenceInterviewForm = "Failed" THEN the workflow stops at the vetting stage.

## Step 4: Subject-Matter Approval (CRM)

The **VettingStatus** field holds the final vetting result, entered manually by the Hub Lead after a positive assessment. Only the status "Approved (Subject-Matter)" lets the expert move on to Credentialing.

- **Field:** VettingStatus (string, required, values: ["New Candidate", "Approved (Subject-Matter)", "Rejected"])
- **System:** CRM / SSoT
- **Action:** Update the Contact record with the vetting result.
- **Who:** Hub Lead (Coretex Ops Lead).
- **Resulting state:** Status updated in the CRM record.
- **Attachment:** "#Vetting_Report_<date>".
- **Decision condition:** IF VettingStatus ≠ "Approved (Subject-Matter)" THEN block the Credentialing stage.

## Error Handling / Exceptions

- Missing application form or incomplete data → the workflow stops and a follow-up task is created for the candidate (automated by an AI agent in the planned AI layer).
- IPValidationRecord = "Non-compliant" → escalation to the Hub Lead.
- Failed interview or missing assessment report → vetting is paused and the Vetting Lead is notified.

## Field Mapping

| Document field | System | Field | Type | Values / Format |
| --- | --- | --- | --- | --- |
| CandidateApplication | CRM | Contact.ApplicationForm | string | Submitted / Incomplete |
| IPValidationRecord | Obsidian | Knowledge.IPValidation | string | Compliant / Non-compliant |
| CompetenceInterviewForm | Obsidian | Form.CompetenceEval | string | Passed / Failed |
| VettingStatus | CRM | Contact.StatusVetting | string | New Candidate / Approved (Subject-Matter) / Rejected |

## Summary

Expert vetting is a precondition for Credentialing and requires a four-step validation of competence, fit with Coretex IP and subject-matter approval. Linking the fields between the CRM and Obsidian keeps the data consistent in the SSoT. Without the "Approved (Subject-Matter)" status, the next stages in Jira and HubSpot stay blocked.

## FAQ

**Can AI carry out a partial competence assessment?** Planned: yes, if the CompetenceInterviewForm is automated in Obsidian.

**Can an expert reapply after rejection?** Yes, after 7 days, provided the data is completed or the IP set is re-assessed.
