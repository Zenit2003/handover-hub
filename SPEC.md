# Handover Hub: Light Spec

Status: Draft v0.1
Owner: Franco
Purpose: practice project for the Anthropic course "Claude Code in Action". Domain inspired by a sales-to-customer-success handover, with no company data.

## 1. Vision

Handover Hub is a small web app that manages the transfer of a newly signed client from Sales to Customer Success. When a contract is signed, a Handover Page is created automatically. Sales completes it and submits it, ownership moves to the CSM, and a draft Success Plan is created for the client.

## 2. Roles

| Role | Can do |
|---|---|
| Sales | See and fill their own Handover Pages while in Draft. Submit them. |
| CSM | See Handover Pages only after Submit. Edit them once they own them. |
| Admin | See everything. Mark contracts as signed (used to simulate the trigger). |

Authentication is out of scope. Use seeded users and a role switcher in the UI.

## 3. Objects and states

### Contract
Fields: id, clientName, contractValue, startDate, endDate, services (list), salesOwner, status.
States: `PENDING` then `SIGNED`.

### HandoverPage
Fields:
- Auto-ingested (read-only for everyone): clientName, contractValue, startDate, endDate, services, salesOwner.
- Manual (editable): clientGoals, keyStakeholders, risks, specialTerms, expectations.
- Control: status, owner, submittedAt.

States: `DRAFT` then `SUBMITTED`.
- DRAFT: owner = Sales user. Visible to Sales and Admin only.
- SUBMITTED: owner = CSM assigned to the account. Visible to CSM, Sales (read-only) and Admin.

### SuccessPlanDraft
Fields: id, handoverId, accountId, csmId, status (`DRAFT`), createdAt.
Created when a Handover Page is submitted.

## 4. Main flows

1. **Contract signed.** An Admin marks a Contract as SIGNED. The system creates a HandoverPage in DRAFT, owned by the Sales owner, with auto-ingested fields copied from the Contract.
2. **Sales fills the page.** Sales views the ingested fields (read-only) and fills the manual fields. Progress is saved as a draft.
3. **Sales submits.** The system validates required manual fields. If valid, the page becomes SUBMITTED, ownership moves to the CSM, and Sales fields are locked.
4. **CSM takes over.** The CSM can now see the page and edit the manual fields.
5. **Plan draft created.** On submit, a SuccessPlanDraft is created and linked to the right account and CSM.

## 5. Business rules and acceptance criteria

**R1. Automatic creation**
- Given a Contract in PENDING, when an Admin marks it SIGNED, then exactly one HandoverPage in DRAFT exists for that Contract.
- Given a Contract already SIGNED, when it is marked SIGNED again, then no second HandoverPage is created.

**R2. Auto-ingested fields are read-only**
- Given a HandoverPage in any state, when any user tries to edit an auto-ingested field, then the change is rejected.

**R3. Manual fields entry**
- Given a HandoverPage in DRAFT, when the Sales owner saves manual fields, then the values persist and the page stays in DRAFT.

**R4. Submit validation**
- Given a DRAFT page with a missing required field (clientGoals, keyStakeholders), when Sales submits, then the submit is rejected and the missing fields are listed.

**R5. Submit transfers ownership**
- Given a valid DRAFT page, when Sales submits, then status = SUBMITTED, owner = the account's CSM, and submittedAt is set.

**R6. Lock after submit**
- Given a SUBMITTED page, when Sales tries to edit a manual field, then the change is rejected.

**R7. CSM edits after submit**
- Given a SUBMITTED page, when the owning CSM edits a manual field, then the change persists.

**R8. CSM visibility**
- Given a page in DRAFT, when a CSM requests it, then access is denied (not found).
- Given a page in SUBMITTED, when its CSM requests it, then it is returned.

**R9. Plan draft**
- Given a page that becomes SUBMITTED, then one SuccessPlanDraft exists, linked to the same account and the same CSM as the page owner.

## 6. Integrations

None in v1. The Contract data is seeded. The "signed" event is triggered by an Admin button, which simulates an external CRM.

## 7. Out of scope (v1)

Real authentication, email notifications, file attachments, multi-language, audit history UI.

## 8. Open questions

1. Is the SuccessPlanDraft created at the end of the handover (current assumption) or when the CSM starts the plan? Keep the creation point isolated in one function so it is easy to move.
2. Can the CSM send a page back to Sales? Candidate for the final course challenge.
3. Which manual fields are required? Current assumption: clientGoals and keyStakeholders.
