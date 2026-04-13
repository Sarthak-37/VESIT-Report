Phase 3: Issue Allocation & Escalation

1. Objective

Automate the distribution of tickets to Staff and provide a mechanism for Admins to handle "stuck" or high-priority issues.

2. Logic

Auto-Assignment Algorithm

When a student submits a ticket, a Cloud Function checks for the Staff member with the lowest current "Active Load" (tickets in progress).

If no staff is available, the ticket is marked as Unassigned.

Escalation Logic

Timer-based: If a ticket remains Open for > 48 hours, the status changes to Escalated.

Manual: Staff can click "Escalate to Admin" if they lack the permissions to solve the glitch.

3. UI/UX Design

Admin "Escalation Hub": A high-contrast list showing tickets with a "Urgent" pulsing red border.

Action Buttons: "Re-assign," "Force Close," or "Message Staff."

4. Implementation Steps

Define TicketStatus enum: pending, assigned, in_review, resolved, escalated.

Implement the "Assignment Logic" in the TicketRepository.

Create the Admin Escalation View.