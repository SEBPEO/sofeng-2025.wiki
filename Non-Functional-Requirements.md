| **ID** | **Description** | **Priority** | **Acceptance Criteria** |
|--------|------------------|--------------|--------------------------|
| NF-01 | The system should provide an uptime of at least 99%. | Medium | Monitored server health. |
| NF-02 | Notifications should be delivered within 10 seconds. | Low | Verified during testing. |
| NF-03 | The platform should handle growth in the number of users without performance degradation. | Medium | Load tests with peak concurrent users show response times ≤ 2 seconds for core actions (login, view notes, chat). |
| NF-04 | All user data, visit notes, and recordings must be reliably stored and retrievable. | High | Data persists across server restarts and backup restorations. |
| NF-05 | The system must continue functioning even if one component fails (e.g. notification service) | Medium | Simulated failures of individual services do not crash the platform. |
| NF-06 | Notifications should be delivered within 10 seconds. | Low | Verified during testing. |
| NF-06 | Notifications should be delivered within 10 seconds. | Low | Verified during testing. |