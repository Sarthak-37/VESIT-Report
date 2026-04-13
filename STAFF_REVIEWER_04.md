Phase 4: Staff (Reviewer) Issue Management

1. Objective

Enable Staff members to view assigned issues, update ticket progress, communicate with students (via status updates), and resolve glitches.

2. Logic & State Management

Ticket Lifecycle (Staff Side)

Queue View: Staff sees a list of tickets where assignedTo == currentUser.uid.

Review Process: - Moving a ticket from assigned to in_review triggers an automatic status update for the student.

Resolution: Staff must provide a "Resolution Summary" (text) before marking a ticket as resolved.

Internal Notes: A private field in the ticket document for staff to leave notes for other staff or admins (not visible to students).

Data Requirements

resolutionSummary: String?

internalNotes: String?

reviewedAt: Timestamp?

status: Updated to in_review | resolved | escalated.

3. UI/UX Design

The "Work Desk": A clean, split-view dashboard. The left side shows the "Active Queue," and the right shows the "Issue Details" once selected.

Proof Viewer: If a student uploaded a screenshot, use a high-quality Hero transition to open the image in a full-screen interactive viewer (pinch-to-zoom).

Status Slider: A custom horizontal slider or toggle to change status, preventing accidental clicks (e.g., "Slide to Resolve").

Time Indicators: Show "Time since assignment" using a countdown or relative time (e.g., "Assigned 4h ago").

4. Implementation Steps

Create StaffDashboard with a filter for "My Active Issues."

Implement TicketDetailView specifically for Staff roles.

Add the updateTicketStatus method to TicketRepository.

Build the "Resolution Dialog" requiring a summary input.