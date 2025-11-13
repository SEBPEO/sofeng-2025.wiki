**Architecture Overview:**

The **Medical AI Notetaker** platform is structured as a modular web application with clear separation between frontend, backend, database, and AI services. It ensures scalability, maintainability, and security while supporting sensitive medical data operations.

### Frontend
- Built with React, providing a responsive, interactive UI for doctors and patients.
- Handles login, onboarding, profile management, chat, visit notes, scheduling, and notifications.
- Communicates with the backend via RESTful APIs.

### Backend
- Implemented in NestJS for modular, scalable, and testable architecture.
- Manages business logic, authentication, authorization, AI orchestration, scheduling, and notifications.
- Provides secure APIs for doctor and patient interactions and enforces role-based access control.
- Integrates with Google OAuth for authentication and Google Calendar API for scheduling synchronization.

### Database
- PostgreSQL as the primary relational database.
- Managed with Prisma ORM for type-safe queries, schema migrations, and data integrity.
- Stores user profiles, visit notes, transcripts, action items, appointments, and audit logs.

### AI Layer
- Utilizes OpenAI API for speech-to-text transcription and automatic summarization of visit notes.
- Draft notes are generated for doctor review before final approval.

### External integrations
- Google OAuth for secure login.
- Google Calendar API for appointment scheduling and synchronization.
- Twilio or Firebase Cloud Messaging (FCM) for sending notifications via SMS, push, or email.

### Security
- Fully compliant with GDPR and HIPAA-like standards.
- Implements HTTPS for all communications, encryption at rest, audit logs, and explicit patient consent for recordings and note sharing.