# Student Guide to Software Development

**Welcome to the Introduction to Software Development!**  
  
This repository serves as a comprehensive guide to key topics in modern software development, including **Containerization**, **Virtualization**, and **Kernels**. We'll explore how each of these technologies functions and how they play a critical role in the software development process. Whether you're new to development or looking to expand your

## Guides  
- [Containerization Guide](https://github.com/cr432/is373guide/wiki/Containerization)  
  
- [Kernel Guide](https://github.com/cr432/is373guide/wiki/Kernel)  
  
- [Virtualization Guide](https://github.com/cr432/is373guide/wiki/Virtualization)

- [Docker & Kubernetes Guide](https://github.com/cr432/is373guide/wiki/Docker-vs-Kubernetes)

- [WSL2](https://github.com/cr432/is373guide/wiki/WSL2)

- [VirtualBox](https://github.com/cr432/is373guide/wiki/VirtualBox)

- [Twelve Factor App](https://github.com/cr432/is373guide/wiki/Twelve-Factor-App)

- [Monitoring & Logging](https://github.com/cr432/is373guide/wiki/Monitoring-&-Logging)

- [Version Control](https://github.com/cr432/is373guide/wiki/Version-Control-Systems-(Git))

- [CI/CD](https://github.com/cr432/is373guide/wiki/CI-CD)


1. Initiative
The initiative describes the high-level goal of the feature or project.

Initiative:
User Account Management
Goal: To allow users to create accounts, log in, and securely manage their profiles, which includes the ability to register, log in, reset passwords, and update profile information.

2. Epics
Each epic breaks down a large feature into smaller, related parts.

Epic 1: User Registration
Epic 2: User Login
Epic 3: Password Reset
Epic 4: Profile Management

3. User Stories and Acceptance Criteria
Epic 1: User Registration

Story 1.1: As a new user, I want to register an account so that I can access the platform.
Acceptance Criteria:

The registration form collects the user's email, username, and password.
The password must be at least 8 characters long and include a mix of letters and numbers.
The form must validate the input (e.g., valid email format, password strength).
The user is sent an email verification link after registration.
The system stores the user information securely in a database.
The user is notified of any errors during the registration process.
Tests: Verify form input validation, email verification is sent, and database entry creation.
Story 1.2: As a user, I want to confirm my email address to activate my account.
Acceptance Criteria:

Upon registration, an email with a confirmation link is sent.
Clicking the link redirects the user to a confirmation page.
The user account is marked as "active" upon successful confirmation.
Tests: Verify email content, link expiration time, and database update after confirmation.
Epic 2: User Login

Story 2.1: As a registered user, I want to log into my account so that I can access my personal dashboard.
Acceptance Criteria:

The login form accepts the user’s email or username and password.
The system checks that the password is correct for the given user.
If the credentials are incorrect, an error message is shown without revealing sensitive information.
Users cannot log in until they have verified their email.
Tests: Ensure correct credentials allow login, incorrect credentials return an error, and email verification status is checked.
Story 2.2: As a user, I want to log out of my account to keep my session secure.
Acceptance Criteria:

Clicking the logout button terminates the user session.
The user is redirected to the homepage or login page after logout.
Tests: Ensure session is properly destroyed, and the user is redirected.
Epic 3: Password Reset

Story 3.1: As a user who has forgotten my password, I want to request a password reset link.
Acceptance Criteria:

The user can request a password reset link via email.
A valid email is required to send the reset link.
An email is sent with a reset link that expires after a defined period (e.g., 1 hour).
Tests: Ensure correct email format and email dispatch with expiration time.
Story 3.2: As a user, I want to reset my password using the reset link sent to my email.
Acceptance Criteria:

The reset link directs the user to a password reset page.
The user can enter a new password, which must meet password strength requirements.
The password is successfully updated in the database.
Tests: Ensure password is updated correctly, and the reset link is invalidated after use.
Epic 4: Profile Management

Story 4.1: As a logged-in user, I want to update my personal details so that my profile information is accurate.
Acceptance Criteria:

The user can update their profile details (username, email, password).
Email change requires email confirmation.
The system validates input for the fields (valid email format, password requirements).
Tests: Ensure profile updates are reflected in the database and that email changes trigger confirmation.
4. Technical Considerations and Tests
Validation: All forms should have frontend and backend validation to ensure security and proper data handling.
Authentication: Passwords should be encrypted using a secure hashing algorithm (e.g., bcrypt).
Session Management: Session tokens should be securely stored, and proper session management (e.g., token expiration) should be implemented.
Error Handling: All errors, such as failed login attempts, should be logged for auditing and security purposes.
Unit & Integration Testing: Automated tests should verify all functionalities, including form submissions, validation checks, authentication processes, and edge cases like expired tokens or invalid credentials.