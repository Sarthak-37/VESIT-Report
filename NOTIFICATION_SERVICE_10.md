Phase 10: Unified Notification Service

1. Objective

Ensure all stakeholders stay informed via push notifications for status changes, assignments, and escalations.

2. Logic & Cloud Functions

Notification Triggers

On Create (Student): Notify Admins (New Issue).

On Assigned (Admin/System): Notify Staff (New Task).

On Status Change (Staff): Notify Student (Your ticket is in review/resolved).

On Escalation: Notify Admins (Urgent Attention).

Payload Structure

title: Context-specific (e.g., "Issue Resolved!")

body: Short summary.

data: Includes ticketId to enable "Deep Linking" (tapping notification opens the specific ticket).

3. UI/UX Design

Notification Center: An in-app "Inbox" for users who missed push notifications.

Unread Indicators: Red dots on the navigation bar icon.

Settings: Toggle for "Push Notifications" and "Email Alerts."

4. Implementation Steps

Setup firebase_messaging.

Request permissions on app launch.

Implement onMessage (foreground) and onMessageOpenedApp (deep linking) handlers.

(Optional) Create Node.js Cloud Functions to send notifications based on Firestore onUpdate triggers.