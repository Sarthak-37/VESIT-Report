Phase 9: Admin Ticket Management & Transfers

1. Objective

Provide Admins with "God Mode" over all tickets to resolve disputes, transfer issues between staff, or terminate stuck tickets.

2. Logic

Manual Override: Admin can update the assignedTo field of any ticket. This triggers a notification to the NEW staff member and the OLD staff member.

Termination: Admin can set status to closed_by_admin if an issue is deemed invalid.

3. UI/UX Design

Transfer Dialog: A searchable list of active staff members to select as the new assignee.

Admin Badge: A distinct border or icon on tickets currently being handled by an admin to signify high-level intervention.

4. Implementation Steps

Create GlobalTicketRegistry (List of all tickets).

Implement reassignTicket(ticketId, newStaffId) method.

Build the "Ticket Management Action Sheet."