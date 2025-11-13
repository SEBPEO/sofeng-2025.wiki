| **ID** | **Description** | **Priority** | **Acceptance Criteria** |
|--------|------------------|--------------|--------------------------|
| NF-01 | The system should provide an uptime of at least 99%. | Medium | Monitored server health. |
| NF-02 | Notifications should be delivered within 10 seconds. | Low | Verified during testing. |
| NF-03 | The platform should handle growth in the number of users without performance degradation. | Medium | Load tests with peak concurrent users show response times ≤ 2 seconds for core actions (login, view notes, chat). |
| NF-04 | All user data, visit notes, and recordings must be reliably stored and retrievable. | High | Data persists across server restarts and backup restorations. |
| NF-05 | The system must continue functioning even if one component fails (e.g. notification service) | Medium | Simulated failures of individual services do not crash the platform. |
| NF-06 | The system must comply with GDPR and HIPAA standards. | High | All personal data is stored encrypted and user consent is required.. |
| NF-07 | All communication must use HTTPS encryption. | High | No HTTP endpoints are available and traffic inspection confirms encryption. |
| NF-08 | AI-generated notes and transcripts must not be altered unintentionally. | High | Changes to AI drafts are logged and only authorized users (doctor) can approve final notes. |
| NF-09 | The system should provide secure login via OAuth and maintain session security. | High | OAuth login works reliably and sessions expire after inactivity. |


Categories of non functional requirements:
- availability: NF-01,NF-02
- scalability: NF-03
- durability: NF-04
- fault tolerance: NF-05
- security: NF-06, NF-07, NF-08, NF-09