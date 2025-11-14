## Use Case Diagram
**User use cases**

**UC1: OAuth Login / Registration**

Description: Allows a user to log in using Google or GitHub OAuth. If the user is logging in for the first time, an account is automatically created.

Actors: User, OAuthSystem

Precondition: User is not logged in.

Main Flow:
1. User clicks "Sign in with Google" or "Sign in with GitHub"
2. System redirects user to the OAuth provider’s authentication page.
3. User completes authentication with the provider.
4. Provider returns an authentication token to the system.
5. System verifies the token.
6. If the user is new, a new account is created automatically.
7. User is redirected to role selection (UC2).

Postcondition: User is authenticated and has an account in the system.

Alternate Flows:
- If authentication fails, the system displays an error message and allows retry.

**UC2: Select Role**

Description: Allows the user to select a role on registration: Doctor or Patient.

Actors: User

Precondition: User has successfully logged in via OAuth (UC1).

Main Flow:
1. System detects that the user is logging in for the first time.
2. System displays a choice for role selection (Doctor or Patient).
3. User selects a role.
4. System saves the role selection.
5. System triggers role-specific onboarding (UC3).

Postcondition: User role is set in the system.

Alternate Flows:
- If the user closes the window or exits, the system saves no role selection; the user will be prompted again on next login.

**UC3: Onboarding**

Description: Collects role-specific information and preferences for first-time users.

Actors: User

Precondition: User has selected a role (UC2).

Main Flow (Doctor):
1. User enters professional information (specialization, clinic address, years of experience,working hours,contact info).
2. User sets availability for appointments.
3. System saves the information.

Main Flow (Patient):
1. User enters basic medical information (date of birth, medical conditions, current medications,allergies,emergency contact).
2. User sets consent preferences for recording and sharing notes.
3. System saves the information.

Postcondition: User profile is partially initialized and ready for regular use.

**UC4: View Profile**

Description: Allows the user to view their account information and profile data.

Actors: User

Precondition: User is logged in.

Main Flow:
1. User navigates to the profile page.
2. System displays stored user information, including role and onboarding details.

Postcondition: User can see all current profile information.

Alternate Flows:
- If profile data is incomplete, the system highlights missing sections.

**UC5: Edit Profile**

Description: Allows the user to update personal information, such as name, contact info, or basic profile details.

Actors: User

Precondition: User is logged in.

Main Flow:
1. User opens the profile editing interface.
2. User modifies available fields.
3. System validates changes.
4. System saves updated information.

Postcondition: Profile information is updated and visible in the profile page.

Alternate Flows:
- If invalid data is entered , system displays a validation error.


**UC6: Logout**

Description: Allows the user to securely end their session.

Actors: User

Precondition: User is logged in.

Main Flow:
1. User selects the “Logout” option.
2. System terminates the session.
3. User is redirected to the login page.

Postcondition: User is logged out and must authenticate again to access the system.

Alternate Flows:
- If logout fails due to network issues, system displays an error and allows retry.

**UC7: Select Patient**

Description: Doctor selects a patient to view their details and optionally access past visit history before starting a new session.

Actors: Doctor

Precondition: Doctor is logged in.

Main Flow:
1. Doctor searches or selects a patient from their list.
2. System displays patient profile and visit history.
3. Doctor decides whether to start a new visit or review past notes.

Postcondition: Doctor has access to patient details and visit history.

Alternate Flows:
- If the patient does not exist in the system, doctor is prompted to add a new patient profile.

**UC8: Review Past Notes**

Description: Allows the doctor to view finalized notes, transcripts, and summaries from past visits.

Actors: Doctor

Precondition: Doctor has access to at least one past visit.

Main Flow:
1. Doctor opens patient’s visit history.
2. System displays past visit records with timestamps and summaries.
3. Doctor selects a specific visit to view its final note and transcript.

Postcondition: Doctor has reviewed past visit information.

Alternate Flows:
- If no previous notes exist, the system displays “No previous visits found.”

**UC9: Start Visit**

Description: Creates a new visit record linked to a patient.

Actors: Doctor

Precondition: Doctor is logged in and has selected a patient.

Main Flow:
1. Doctor selects “Start Visit.”
2. System creates a new visit record with a timestamp and patient ID.
3. System prompts for recording consent.

Postcondition: A new visit record is initialized and ready for recording.

Alternate Flows:
- If patient consent is missing, the visit cannot start and a warning is shown.

**UC10: Obtain Recording Consent**

Description: Collects and stores patient consent before any audio recording begins.

Actors: Doctor, Patient

Precondition: Visit record exists (UC9).

Main Flow:
1. System requests patient consent for recording.
2. Patient grants or declines consent.
3. System logs the consent status with timestamp.

Postcondition: Consent status is recorded in the system.

Alternate Flows:
- If consent is declined, recording features remain disabled for this visit.

**UC11: Record Conversation**

Description: Enables the doctor to record, pause, and stop the conversation during a visit.

Actors: Doctor

Precondition: Patient consent for recording is granted (UC10).

Main Flow:
1. Doctor starts the recording.
2. System records and saves audio in real time.
3. Doctor can pause or stop the recording anytime.
4. Upon stop, audio is stored and linked to the visit record.

Postcondition: Audio file is saved and available for transcription.

Alternate Flows:
- If recording fails, the system displays an error and allows retry.

**UC12: Generate AI Draft Notes**

Description: Automatically generates draft notes (summary, diagnosis, action items) from recorded audio.

Actors: System

Precondition: Audio recording from UC11 is available.

Main Flow:
1. System performs speech-to-text transcription.
2. AI processes the transcript to generate draft notes.
3. Draft notes are displayed under the visit record for review.

Postcondition: Draft notes are generated and visible to the doctor.

Alternate Flows:
- If AI generation fails, system notifies the doctor and allows retry later.

**UC13: Review and Approve Notes**

Description: Allows the doctor to review, edit, and finalize the AI-generated notes.

Actors: Doctor

Precondition: AI draft notes exist (UC12).

Main Flow:
1. Doctor reviews the draft summary, diagnosis, and action items.
2. Doctor edits as needed.
3. Doctor marks the notes as final.
4. System locks and timestamps the approved version.

Postcondition: Finalized visit notes are stored and ready for sharing.

Alternate Flows:
- If doctor cancels before approval, notes remain in draft state.

**UC14: Share Final Note**

Description: Allows the doctor to share the finalized note with the patient or another doctor.

Actors: Doctor

Precondition: Notes are finalized (UC13).

Main Flow:
1. Doctor selects “Share Note.”
2. System displays sharing options (to patient or another doctor).
3. Doctor confirms recipients and permissions.
4. System sends notifications and logs the event.

Postcondition: Final note is shared per the selected permissions.

Alternate Flows:
- If sharing fails due to connectivity issues, the system retries or shows an error.

**UC15: Chat with Doctor**

Description: Allows the patient to communicate with their doctor through messages and attachments.

Actors: Patient, Doctor

Precondition: Patient has an active account and has at least one doctor connection.

Main Flow:
1. Patient opens chat with doctor.
2. Patient sends messages or attachments.
3. System delivers messages in real-time.
4. Doctor receives messages and can reply.

Postcondition: Messages are sent, received, and stored in the system.

Alternate Flows:
- If message delivery fails, system notifies the patient and allows retry.

**UC16: View and Track Action Items**

Description: Patient views and marks medication, tests, or referrals listed in approved visit notes.

Actors: Patient

Precondition: Patient has at least one approved visit note.

Main Flow:
1. Patient navigates to action items section in a note.
2. System displays action items.
3. Patient marks items as completed or pending.

Postcondition: Patient tracks their action items progress.

Alternate Flows:
- If no action items exist, system displays a message indicating none are assigned.

**UC17: View Scheduled Appointments**

Description: Patient views, manages, and synchronizes upcoming appointments.

Actors: Patient

Precondition: Patient has at least one scheduled appointment.

Main Flow:
1. Patient opens appointments page.
2. System displays all upcoming visits.
3. Patient may reschedule or cancel appointments if allowed.
4. System syncs changes with connected Google Calendar.

Postcondition: Patient sees updated appointments and calendar synchronization is maintained.

Alternate Flows:
- If rescheduling fails, system notifies patient.

**UC18: Receive Notifications**

Description: Patient receives reminders, new notes, and chat notifications.

Actors: Patient, System

Precondition: Patient has opted-in for notifications.

Main Flow:
1. System detects new messages, notes, or reminders.
2. System delivers notifications via email, push, or in-app alerts.
3. Patient views notifications.

Postcondition: Patient is informed about relevant updates.

Alternate Flows:
- If notifications are disabled, system suppresses delivery.

**UC19: Manage Privacy Controls**

Description: Patient manages sharing permissions and requests data export or deletion.

Actors: Patient

Precondition: Patient is logged in.

Main Flow:
1. Patient opens privacy settings.
2. Patient sets sharing permissions or requests account/data deletion.
3. System processes the request per GDPR or policy.

Postcondition: Patient’s privacy settings are updated, or data export/deletion is completed.

Alternate Flows:
- If the request fails, system notifies patient and suggests retry.

**UC20: Manage Profile & Medical History**

Description: Patient edits personal information and reviews medical history.

Actors: Patient

Precondition: Patient is logged in.

Main Flow:
1. Patient opens profile/medical history page.
2. Patient updates demographic or medical info.
3. System saves changes and maintains a chronological record of visits.

Postcondition: Patient’s profile and medical history are updated and visible.

Alternate Flows:
- If invalid data is entered, system prompts for correction.

![Untitled(1)](https://github.com/user-attachments/assets/ec2e4ffa-962e-4f08-9114-c6d73444fd47)

Use case diagram

## Sequence Diagram
![SequenceDiagram](https://github.com/user-attachments/assets/45ea0f47-f2f0-44ef-9724-4d2c8b676f7f)

## Class Diagram
Our class diagram models the medical workflow: users log in as doctors, patients, or admins. Doctors create sessions with patients. Each session produces a transcript using AI, and from that transcript the doctor generates structured medical notes. Notes may include attachments and can be shared securely. Appointments connect doctors and patients with Google Calendar. Audit logs ensure legal compliance. This domain model supports all core features of our system.

<img width="1750" height="900" alt="ClassDiagram" src="https://github.com/user-attachments/assets/a4eac43d-6c55-4368-a57f-8a55d7673466" />
