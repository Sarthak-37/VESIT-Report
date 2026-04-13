Phase 6: Student Module - Ticket Tracking & Timeline

1. Objective

Allow students to monitor the status of their reports via a visual timeline, providing transparency and reducing "Where is my fix?" inquiries.

2. Logic

The Timeline Engine

For each ticket, the app calculates:

Created: createdAt

Reviewed: First time status changed to in_review.

Resolved: resolvedAt timestamp.

Duration: Calculated string (e.g., "Resolved in 2 days").

Real-time Sync

Use Firestore snapshots to update the timeline instantly if a Staff member moves the needle.

3. UI/UX Design

Timeline Widget: Vertical line with dots representing stages. Completed stages are highlighted in the primary theme color.

Status Chips: Glow-effect chips:

Pending: Amber

In Review: Blue

Resolved: Emerald

Escalated: Pulse Red

Empty State: A beautiful illustration if the student has no tickets yet.

4. Implementation Steps

Create MyTicketsScreen fetching documents where reportedBy == currentUser.uid.

Build the TicketTimelineComponent.

Implement a "Refresh" capability using LiquidPullToRefresh.