# Authentication Flow

This page provides a visual representation of how authentication works in our application, showing the interactions between components, hooks, API endpoints, and local storage.

## Complete Authentication Flow Diagram

The following diagram shows all key authentication processes, including session initialization, login, signup, and logout:
```mermaid
sequenceDiagram participant User participant Components participant useAuth Hook participant API participant LocalStorage
Note over Components: Application Load
Components->>useAuth Hook: setupSession()
useAuth Hook->>API: GET /session.php
API-->>useAuth Hook: Session data (if exists)

alt Session exists
    useAuth Hook->>LocalStorage: Store user data
    useAuth Hook-->>Components: User is authenticated
else No session
    useAuth Hook->>LocalStorage: Clear user data
    useAuth Hook-->>Components: User is not authenticated
end

Note over User,API: Login Process
User->>Components: Enter credentials
Components->>useAuth Hook: login(username, password)
useAuth Hook->>API: POST /session.php with credentials
API-->>useAuth Hook: Authentication result

alt Authentication successful
    useAuth Hook->>LocalStorage: Store user data
    useAuth Hook-->>Components: Return user data
    Components-->>User: Redirect to home page
else Authentication failed
    useAuth Hook-->>Components: Return error
    Components-->>User: Display error message
end

Note over User,API: Signup Process
User->>Components: Enter new account details
Components->>useAuth Hook: signup(username, password, confirmPassword)
useAuth Hook->>API: POST /user.php with user details
API-->>useAuth Hook: Registration result

alt Registration successful
    useAuth Hook->>LocalStorage: Store user data
    useAuth Hook-->>Components: Return user data
    Components-->>User: Redirect to app
else Registration failed
    useAuth Hook-->>Components: Return error
    Components-->>User: Display error message
end

Note over User,API: Logout Process
User->>Components: Request logout
Components->>useAuth Hook: logout()
useAuth Hook->>API: DELETE /session.php
API-->>useAuth Hook: Logout confirmation
useAuth Hook->>LocalStorage: Clear user data
useAuth Hook-->>Components: Confirm logout
Components-->>User: Redirect to login page
```
``` 
## Authentication State Transitions

The following state diagram shows how the application transitions between different authentication states:
```
mermaid stateDiagram-v2 [*] --> NotAuthenticated NotAuthenticated --> CheckingSession: App loads CheckingSession --> NotAuthenticated: No valid session CheckingSession --> Authenticated: Valid session exists
NotAuthenticated --> LoginAttempt: User submits login form
LoginAttempt --> Authenticated: Login successful
LoginAttempt --> NotAuthenticated: Login failed

NotAuthenticated --> SignupAttempt: User submits signup form
SignupAttempt --> Authenticated: Signup successful
SignupAttempt --> NotAuthenticated: Signup failed

Authenticated --> LoggingOut: User requests logout
LoggingOut --> NotAuthenticated: Logout complete
``` 

## Data Flow
```
mermaid graph LR A[User Input] --> B[React Component] B --> C[useAuth Hook] C --> D[API Request] D --> E[Server Processing] E --> F[API Response] F --> C C --> G[Local Storage] C --> H[Application State Update] H --> B B --> I[UI Update]
``` 

## Related Pages

- [Authentication Hooks](Authentication-Hooks): Implementation details of authentication hooks
- [Login Process](Login-Process): Step-by-step explanation of the login process
- [Signup Process](Signup-Process): Detailed signup flow
```
