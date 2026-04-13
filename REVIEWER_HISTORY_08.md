Phase 8: Staff History & Performance Tab

1. Objective

Allow staff members to look back at resolved issues for reference and track their own productivity.

2. Logic

Query: Filter tickets where assignedTo == currentUser.uid AND status == resolved.

Search: Allow searching history by keywords in the description or ticket ID.

3. UI/UX Design

Compact List: Use list tiles with "Date Resolved" and "Student Name."

Search Bar: A sticky top search bar with a "Filter by Date" option.

Achievement Badges: (Optional premium feature) Display badges like "Quick Responder" if average resolution time is < 24h.

4. Implementation Steps

Create StaffHistoryScreen.

Implement date-range filtering logic.

Reuse the TicketDetailView from Phase 4 for viewing old reports.