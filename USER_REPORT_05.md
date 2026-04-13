Phase 5: Student Module - Issue Reporting

1. Objective

Provide students with a frictionless, intuitive interface to report glitches with optional media evidence.

2. Logic & Submission Flow

The "Smart Report" Form

Category Selection: Dropdown for common issues (e.g., "Wi-Fi," "Broken Furniture," "Software Bug").

Description: Multi-line text field with a 500-character limit.

Media Upload: - Integration with image_picker.

Compress images before uploading to Firebase Storage to save bandwidth.

Store the resulting URL in the proofUrl field of the ticket.

Metadata: Automatically capture reportedBy (UID), location (if applicable), and createdAt.

Assignment Trigger

Once the addDoc to the tickets collection is successful, the Phase 3 Cloud Function (Auto-assignment) is triggered to find a staff member.

3. UI/UX Design

Multi-step "Wizard": Instead of one long form, use a 3-step wizard: (1) Category, (2) Details & Media, (3) Review & Submit.

Lottie Animations: A celebratory animation (e.g., a flying paper plane) upon successful submission.

Micro-Copy: "We've got your back! Our staff will look into this shortly."

4. Implementation Steps

Integrate image_picker and firebase_storage.

Create the ReportIssueScreen with a Stepper widget.

Implement form validation (Description must be > 10 chars).

Connect the submission button to TicketRepository.createTicket().