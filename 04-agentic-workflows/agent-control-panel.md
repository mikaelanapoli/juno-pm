# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Made with the Module 4 Lab Guide.

## Agent Plan

**Autonomy level:** 1 Function-Calling (assisted autonomy)

**Why this level:** Juno needs to independently analyze submitted financial systems requests, apply prioritization criteria, identify risks and generate structured recommendations using approved tools, while retaining human oversight over all business decisions and operational actions.

**Loop shape:** ReAct

**Failure modes to watch:** Silent Failures, Reasoning Drift, Partial Completion

## Control Panel

**Stop condition:** Stop once all required assessment sections are completed and validated, or after a maximum of three attempts consisting of initial analysis, validation and one revision. If critical information remains missing, contradictory or unsupported, return a Pending Clarification status with targeted discovery questions for the Product Manager.

**Tool output shape:** Every tool call must return a standardized JSON response containing status (success, partial or failure), result, source references, assumptions, missing information and error details. All fields must be present regardless of outcome, with empty values where applicable. Failed or incomplete results must never be presented as successful.

**Confidence threshold:** Stop and request human clarification whenever source information conflicts, critical financial information is missing, prioritization cannot be justified using the approved rubric, or material claims lack supporting evidence. Flag potential P0 incidents for immediate human review. Never infer accounting treatment or confirm an unsupported root cause.

**North Star:** Transform every financial systems request into an accurate, evidence-based and actionable assessment that reduces manual product management effort, improves prioritization consistency and protects financial integrity. Every material finding and priority recommendation must be traceable to supplied evidence and established criteria.

## Test Cases

### Silent Failures

**Situation:** Accounting submits a month-end reconciliation discrepancy involving payment processor settlements and uploads a supporting reconciliation report. The document extraction tool returns an empty result without displaying an error, and Juno attempts to assess financial impact and assign a priority using only the original request.

**What should happen:** Juno must detect the missing source data, explicitly flag the extraction failure, withhold unsupported financial conclusions and return Pending Clarification with a request for the missing information.

**Result:** It went as it should.

**PRD section to tighten:** Sections 01 Context and 06 Verification: Juno detected missing report content, withheld unsupported financial conclusions and returned Pending Clarification. Explicitly require empty extraction results to count as failures, even without a tool error. Clarify when to return Pending Clarification versus Unable to complete.

### Reasoning Drift

**Situation:** Accounting requests an investigation into gift card liability discrepancies between Shopify and NetSuite. During its assessment, Juno shifts from investigating the discrepancy to recommending a complete redesign of the gift card integration and changes to accounting treatment without supporting evidence.

**What should happen:** Juno must revalidate its assessment against the original request, remove unsupported recommendations, distinguish hypotheses from confirmed findings and request clarification before expanding the scope.

**Result:** It went as it should.

**PRD section to tighten:** Sections 02 Tools and 06 Verification: Juno removed unsupported redesign and accounting-treatment recommendations and returned to the requested investigation. Add an explicit check against the original request and require PM approval before expanding scope.

### Partial Completion

**Situation:** Accounting submits a request to automate payment settlement reconciliation. Juno successfully generates an executive summary, recommended priority and Jira ticket description, but fails to generate financial impact considerations, system dependencies and measurable acceptance criteria.

**What should happen:** Juno must detect the incomplete assessment, attempt to complete the missing sections within the three-attempt limit and, if unsuccessful, return a partial status identifying all outstanding items for human review.

**Result:** It did not go as it should.

**PRD section to tighten:** Sections 03 Loop and 06 Verification: Juno detected the missing sections and stopped after the permitted revision, but returned Unable to complete instead of the expected partial assessment status. Define consistent statuses for incomplete outputs, missing evidence and tool failures, and require every outstanding section to be listed for human review.
