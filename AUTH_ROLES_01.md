Phase 1: Authentication & RBAC System

1. Objective

Implement a secure Firebase-backed authentication system that redirects users to specific dashboards based on their role: student, staff, or admin.

2. Logic & Data Model

User Schema (Firestore: /users/{uid})

uid: String

email: String

displayName: String

role: Enum (student | staff | admin)

isActive: Boolean

createdAt: Timestamp

fcmToken: String (for notifications)

Guard Logic

Root Wrapper: A StreamBuilder listens to authStateChanges.

Role Guard: Once authenticated, fetch the user document. If isActive == false, redirect to an "Account Inactive" screen.

Redirection: - Student -> /student/dashboard

Staff -> /staff/dashboard

Admin -> /admin/dashboard

3. UI/UX Design (Premium Aesthetics)

Visuals: Use a "Glassmorphic" login card over a subtle mesh gradient background.

Micro-interactions: - Shimmer effects on the "Login" button while loading.

Haptic feedback on failed password attempts.

Components:

CustomTextField: Soft borders, prefix icons, and clear-text buttons.

RoleBadge: A subtle glowing chip indicating the user's current context.

4. Implementation Steps

Initialize Firebase Auth and Firestore.

Create AuthRepository for Sign-in/Sign-out.

Build the LandingPage with role-based routing logic.

Implement "Forgot Password" and "Email Verification" flows.