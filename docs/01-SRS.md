# Software Requirements Specification

## 1. Scope

This document defines the functional and non-functional requirements for the minimum viable product (MVP) of the Lifestyle Accountability Companion.

The MVP consists of six core features:

- Account management
- Goals overview
- Weekly planning
- Calendar builder with Google Calendar integration
- Text-based journaling
- Notifications

Capabilities beyond the MVP are outlined in the project README and will be specified when selected for development.

## 2. Functional Requirements

### 2.1 Account Management

**FR-01 — Email and Password Registration**

The system shall allow users to create an account using an email address and password.

Acceptance Criteria:
- Users can register using a valid email address.
- Passwords must satisfy defined security requirements.
- A six-digit verification code is sent to the provided email address.
- Registration is completed only after successful email verification.
- Duplicate accounts cannot be created using the same verified email address.
- Invalid registration details produce an appropriate error message.

**FR-02 — Email Verification**

The system shall verify email ownership through a one-time verification code during email-based registration.

Acceptance Criteria:
- Users can enter the verification code within the application.
- Verification codes expire after a defined period.
- Incorrect, expired or previously used codes are rejected.
- Users can request a new verification code.
- Requesting a new code invalidates the previous code.
- Verification attempts and code requests are rate-limited.

**FR-03 — Google Authentication**

The system shall allow users to register and authenticate using an existing Google account.

Acceptance Criteria:
- Users can create an application account using Sign in with Google.
- Registered users can authenticate using their Google account.
- Google-authenticated users are not required to create a password or complete separate email verification.
- Repeated authentication using the same Google identity does not create duplicate accounts.
- Failed or cancelled authentication attempts are handled appropriately.

**FR-04 — Login and Session Management**

The system shall allow registered users to securely sign in and sign out.

Acceptance Criteria:
- Users can authenticate using their email and password or Google account, according to their registered authentication method.
- Invalid credentials are rejected.
- Users remain authenticated across application sessions unless they sign out or their session becomes invalid.
- Users cannot access private application data without authentication.
- Users can securely sign out of their accounts.
- Additional authentication methods can only be linked after verifying ownership of the existing account.

**FR-05 — Password Recovery**

The system shall allow users registered through email and password to reset forgotten passwords.

Acceptance Criteria:
- Users can request a password reset through their registered email address.
- Password reset requests require secure identity verification.
- Users can create a new password that satisfies password security requirements.
- Previous passwords are no longer valid after a successful reset.

**FR-06 — Account Deletion**

The system shall allow users to delete their application accounts and associated personal application data.

Acceptance Criteria:
- Users must confirm account deletion and reauthenticate when required.
- Associated personal application data is deleted.
- Associated third-party authorizations are revoked where applicable.
- Existing application sessions are invalidated.
- The user's underlying Google or email account remains unaffected.

### 2.2 Goals Overview

**FR-07 — Current Situation**

The system shall allow users to document their current circumstances, habits and challenges as a starting point for personal development.

Acceptance Criteria:
- Users can describe their current situation across different areas of their lives.
- Users can identify areas they wish to improve.
- Users can view and update their current situation.
- Saved information persists across application sessions.

**FR-08 — Future Vision**

The system shall allow users to define where they want to be in the future.

Acceptance Criteria:
- Users can describe their desired future circumstances.
- Users can define personal aspirations across different areas of their lives.
- Users can view and update their future vision.
- Saved information persists across application sessions.

**FR-09 — Long-Term Goal Management**

The system shall allow users to establish and manage long-term goals based on their current situation and desired future.

Acceptance Criteria:
- Users can create, view, edit and archive long-term goals.
- Goals can be organized into user-defined life categories.
- Users can assign priorities and optional target dates to goals.
- Users can update the progress and completion status of goals.
- Archived goals remain associated with historical weekly plans.

**FR-10 — Goals Overview**

The system shall provide a centralized overview of the user's current situation, future vision and long-term goals.

Acceptance Criteria:
- Users can view their current situation and desired future in a dedicated section.
- Users can view their active goals, priorities and progress.
- The overview reflects changes made to goals and personal aspirations.
- The Goals Overview is accessible during weekly planning and serves as the foundation for establishing weekly objectives.

### 2.3 Weekly Planning

**FR-11 — Weekly Plan Management**

The system shall allow users to create, view, edit and delete weekly plans based on their Goals Overview.

Acceptance Criteria:
- Users can create a plan associated with a specific week.
- Users can reference their current situation, future vision and active long-term goals while creating a weekly plan.
- Users can retrieve previously created plans.
- Changes to weekly plans persist across application sessions.

**FR-12 — Weekly Objectives**

The system shall allow users to establish weekly objectives that contribute towards their long-term goals.

Acceptance Criteria:
- Users can add, edit and remove weekly objectives.
- Each weekly objective can be associated with one or more active long-term goals.
- Users can assign priorities to weekly objectives.
- Users can mark weekly objectives as completed or incomplete.
- Users can create standalone objectives for necessary weekly responsibilities that are not associated with a long-term goal.

**FR-13 — Task Management**

The system shall allow users to break weekly objectives into actionable tasks.

Acceptance Criteria:
- Users can create, edit and delete tasks.
- Tasks can be associated with weekly objectives.
- Users can mark tasks as completed or incomplete.
- Tasks are available for scheduling through the calendar builder.

**FR-14 — Weekly Review**

The system shall allow users to review their weekly progress in relation to their long-term goals.

Acceptance Criteria:
- Users can review completed and incomplete weekly objectives and tasks.
- Users can identify which long-term goals their weekly activities supported.
- Users can record a reflection on their weekly progress and challenges.
- Previous weekly plans and reflections remain accessible when planning subsequent weeks.

### 2.4 Calendar Builder

**FR-15 — Daily Schedule Management**

The system shall allow users to create and manage daily schedules.

Acceptance Criteria:
- Users can create, edit and delete scheduled activities.
- Activities contain a title, start time and end time.
- Invalid time ranges are rejected.
- Scheduled activities are displayed on the corresponding date.

**FR-16 — Task Scheduling**

The system shall allow users to allocate tasks from their weekly plans to their daily schedules.

Acceptance Criteria:
- Users can select an existing task and assign it a time block.
- Scheduled tasks appear in the daily calendar.
- Users can reschedule or remove a task from the calendar without deleting the original task.

**FR-17 — Google Calendar Authorization**

The system shall allow users to connect and disconnect their Google Calendar accounts.

Acceptance Criteria:
- Users can authorize calendar access regardless of their application authentication method.
- Calendar access is requested with user consent.
- Signing in with Google does not automatically grant Google Calendar access.
- Users can disconnect their Google Calendar accounts without losing locally managed plans and journal entries.

**FR-18 — Google Calendar Integration**

The system shall allow users to import Google Calendar events and synchronize designated scheduled activities with Google Calendar.

Acceptance Criteria:
- Existing Google Calendar events can be retrieved and displayed.
- Users can export scheduled activities to Google Calendar.
- Exported activities can be updated or removed.
- Synchronization does not create duplicate events.
- Synchronization failures are communicated to the user.

### 2.5 Journaling

**FR-19 — Journal Entry Creation**

The system shall allow users to create text-based journal entries to document their experiences, thoughts, decisions and reflections.

Acceptance Criteria:
- Users can create journal entries at any time.
- Users can manually enter journal content.
- Each journal entry is automatically associated with a creation date and timestamp.
- Empty journal entries cannot be saved.
- Saved journal entries persist across application sessions.

**FR-20 — Journal Entry Management**

The system shall allow users to view, edit and delete their journal entries.

Acceptance Criteria:
- Users can access previously saved journal entries.
- Journal entries are displayed in chronological order.
- Users can modify existing journal entries.
- Users can delete journal entries after confirmation.
- Changes persist across application sessions.

### 2.6 Notifications

**FR-21 — Planning Reminders**

The system shall allow users to receive reminders for weekly and daily planning.

Acceptance Criteria:
- Users can configure recurring planning reminders.
- Users can modify or disable reminders.

**FR-22 — Scheduled Activity Reminders**

The system shall allow users to receive reminders for scheduled activities.

Acceptance Criteria:
- Reminders can be associated with scheduled activities.
- Reminders are updated when associated activities are rescheduled.
- Reminders are cancelled when associated activities are deleted.

**FR-23 — Journaling Reminders**

The system shall allow users to configure reminders for journaling and self-reflection.

Acceptance Criteria:
- Users can configure recurring journaling reminders.
- Users can modify or disable reminders.

**FR-24 — Notification Preferences**

The system shall allow users to manage their notification preferences.

Acceptance Criteria:
- Notification permissions are requested before notifications are delivered.
- Users can enable or disable individual reminder categories.
- Denying notification permissions does not prevent access to other application features.

## 3. Non-Functional Requirements

**NFR-01 — Security**

The system shall protect passwords, verification codes, authentication tokens and personal information from unauthorized access. Passwords shall not be stored in plaintext. Verification codes shall be securely generated and validated on the server.

**NFR-02 — Privacy**

Users shall only be able to access their own private application data. Access to external services and device capabilities shall require appropriate user consent.

**NFR-03 — Data Integrity**

The system shall preserve the consistency of saved goals, weekly objectives, plans, tasks, schedules and journal entries.

**NFR-04 — Reliability**

The system shall handle network failures, unavailable external services and unexpected errors without silently losing saved user data.

**NFR-05 — Usability**

The application shall provide a consistent and intuitive interface that minimizes friction when defining goals, planning, scheduling and journaling.

**NFR-06 — Accessibility**

The application shall support standard iOS accessibility features, including VoiceOver and Dynamic Type.

**NFR-07 — Performance**

The application shall remain responsive during network requests, data processing and synchronization.

**NFR-08 — Maintainability**

The application shall maintain clear separation between user interface logic, business logic, data persistence and external integrations.

**NFR-09 — Testability**

Core application behaviour shall be independently testable through automated tests.

## 4. Constraints

- The MVP shall be developed as a native iOS application.
- The application shall be developed using Swift and SwiftUI.
- Account registration and authentication shall support email and password authentication and Sign in with Google.
- Email-based registration shall require verification through a one-time email code.
- Google Calendar authorization shall operate independently of application authentication.
- Google Calendar integration shall operate within Google's authorization and API restrictions.
- Notifications shall comply with iOS permission requirements.
- Internet-dependent functionality shall communicate connectivity failures to the user.
- Weekly planning shall be based on the user's Goals Overview without requiring AI-generated plans.
- Journaling shall be text-based for the MVP.
- Audio recording, intelligent transcription, AI-powered behavioural analysis, RAG, predictive modelling and screen time monitoring are outside the MVP scope.
