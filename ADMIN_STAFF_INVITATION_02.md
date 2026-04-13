Phase 2: Admin - Staff Invitation System

1. Objective

Allow Admins to invite Staff members via email and manage the status of all users (Active/Inactive).

2. Logic

The "Invite" Flow

Admin enters a staff email.

System creates a document in /invitations/ with a unique inviteCode.

(Optional) Trigger a Cloud Function to send a professional invitation email.

When the staff member signs up using that email, the system checks the invitations collection and auto-assigns the staff role.

User Management

List View: Admin sees a searchable list of all users with "Toggle" switches for isActive.

Update Logic: Changing isActive to false triggers a global sign-out for that UID.

3. UI/UX Design

Admin Dashboard Bento-Grid: Small cards showing "Total Students," "Active Staff," and "Pending Invites."

Staff List: Use a Slidable widget to reveal "Deactivate" or "Edit" actions.

Feedback: "Success" SnackBar with a celebration haptic on successful invitation.

4. Implementation Steps

Create AdminRepository for user fetching and updates.

Build InviteStaffScreen with email validation.

Build UserManagementScreen with search/filter by role.