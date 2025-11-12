## Use Case Diagrams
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

Description: Allows the user to select a role on first login: Doctor or Patient.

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
