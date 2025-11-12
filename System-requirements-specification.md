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
