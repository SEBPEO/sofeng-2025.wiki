# Meeting Log

_**Continuous Updates**_

This section should be regularly updated with the meeting log/weekly activity report based on the provided template.
The goal is to present a brief description of key meetings, **decisions made** , and assignments from weekly meetings.
# Meeting summaries
This document is made to be a log of meetegs that took place and agreements reached

## 16.10.2025.
Discussions from all previous meetings recapped and accepted.
The topics are:
- Team lead role is a role that has no meaning, since every decision is made democratically and points are also distributed democartically
- Tech stack used will be Nest JS with Prisma JS
- There are no roles, only tasks -> roles serve as a guide on what tasks to pick
- Everyone is responsible for all commits and can take on any task they want

Given that, here are the roles and what each person can (and will) primarily work on based on previous experience and expertiese:
| Name | frontend | backend | database | security | deployment | testing | documentation |
| ---- | -------- | ------- | -------- | -------- | --------- | ------- | ------------- |
|Kostiantyn| | x | | | | | x |
|Ernest| | | | x | x | x | x |
|Maksym| | | x | | | x | x |
|Mykola| x | x | | | x | | x |
|Oleksandra| x | x | | | | x | x |
|Luka| | | x | | | x | x |

Note that everybody writes docs, but some people might not do commits since it would be more efficient to consult someone else.

Login with Google and Github
- google for identification purposes
- github for development purposes
- no "other e-mail", since it can easily be faked and as such is not good unique identifier

Went through the project recommendation file.
Next meeting topic: security features(so far), deplyment status, discussion on the mandatory weekly task
Next meeting: 17.10.2025.

## 17.10.2025.
Discussion on the deployment process, things to look out for when deplying the project. README file updates. Page setup to check if deployment works.

Next meeting topic: Google OAuth
Next meeting on 18.10.2025.

## 18.10.2025
Got eveyone up to speed with the installation, so that the project can be locally run. Google OAuth works on localhost.

Next meeting topic: discussion on the topic of the first project grading
Next meeting on 20.10.2025.

## 20.10.2025
Discussion on presentation for the first project showcase for grading. Decided team leader should do it.

Next meeting: on demand.

## 21.10.2025.
Branch cleanups. Discussion on the commit/review process. Two suggestions made. No conclusion reached. Review od F and NF requirements. Some modifications made.

Next meeting topic: OAuth in deployment, not just localhost
Next meeting: 24.10.2025.

## 23.10.2025.
Initial deployment with works. 

Next meeting: on demand

## 24.10.2025.
Client side code extremely obfuscated by default. Decided it's at least inconsequential (or maybe even desirable).

Next meeting topic: database connection, first user
Next meeting: undecided

## 29.10.2025.
First user made.

Next meeting topic: further task assignment
Next meeting: 03.11.2025.

## 03.11.2025.
Client side code obfuscation decided to be desirable. Decided to spin up the "render" instance before any further project showcasing. Assigned tasks on adding github login feature and profile page.

Next meeting topic: progess on the tasks
Next emeting: 07.11.2025.

## 07.11.2025
Progress report.

Next meeting topic: finished features, testing results
Next meeting time: 10.11.2025.

## 10.11.2025.
Add a sequence diagram. Google account locked out due to changes in google policy, so 2FA required.

Next meeting topic: sequence diagram, google fix
Next meeting: 12.11.2025.

## 12.11.2025.
Google fixed. Sequence diagram progress.
```
Plan until Friday:
-Fix Non-functional requirements by adding these NF:
  Availability
  Scalability
  Durability
  Fault tolerance
  Security
-System Architecture:
  Ask prof about it. On the website it says: High-level design that aligns with requirements and supports modularity and scalability. Should it be like a graph?
-Class Diagram:
  The object-oriented design model, showing classes, relationships, and responsibilities.
  Ask about it. How to do that by the scope of our projects and our technologies?
-Meeting minutes:
  Add meetings to the docs on GitHub: some description and who were present. Use element to find this info
-Ask prof: should we use wiki or docs for recording meeting minutes? or it does not matter which can be used?
-Where do we submit the link of deployed website? Through email? Through teams?
```

Next meeting topic: finishing up
Next meeting: 14.11.2025.


## 13.11.2025.
Sequence diagram finished. Backend class diagram finished. Basic site testing is good.

Next meeting topic: as mentioned + results of more extensive testing.
Next meeting: 14.11.2025.

## 14.11.2025.
Class and use case diagrams finished. Patched login bug.

Next meeting topic: "my doctor" feature, UI update
Next meeting: Unspecief

## 18.12.2025.
"my doctor" feature, UI update discussion, browsing features, dev mode

Next meeting topic: recap
Next meeting: unspecified

## 5.1.2026.
recap, UI improvement, dev account

Next meeting topic: recorging functionanlity, login
Next meeting: 13.1.2026.

## 12.1.2026.
recording funcitonality done before schedule, madatory login added

Next meeting: onboarding, chat
Next meeting: 15.1.2026.

## 13.1.2026.
onboarding first version done, onboarding done, frontend improved and some bugs fixed

Next meeting topic: notifications
Next meeting: 15.1.2026.

## 14.1.2026.
notification functionality done, onboarding process for the doctors fixed, schedule error bugs fixed

Next meeting topic: ai notes
Next meeting: 16.1.2026.

## 15.1.2026.
AI notes done, several branches merged, discussion on tests

Next meetin topic: tests
Next meeting: 18.1.2026.

## 18.1.2026.
Integration tests done, made a clearer UX for appointment slot valiadation and formatting

Next meeting topic: testing, diagrams
Next meetingL 19.1.2026.

## 19.1.2026.
Added diagrams, made a better UML, merged test branch, added notes for consultations

Next meeting topic: docs review
Next meeting: 21.1.2026.

## 20.1.2026.
Added consultation notes sharing feature for doctors

Next meeting topic: documentation review
Next meeting: 21.1.2026.

# Activity Table
We have no track of who worked how much exactly. Everyone had a role to play based on their competencies, and worked when they had time, distributed through the day. We did not have a designated work period in the day when everyone worked for X amount of time.

# Change Overview Diagram
Change overview diagram for project files is in this section. At the end of the project, the *generated graphs from GitHub* is included in this chapter of the documentation.
These diagrams for our project were be downloaded from the GitHub page, under the "Repository" menu, by clicking on "Contributors."
<img width="958" height="451" alt="Screenshot from 2026-01-20 23-53-31" src="https://github.com/user-attachments/assets/4bfb6bf3-e059-428e-b5ec-46413e3ec1ff" />



# Key Challenges and Solutions
* Conclusion
  - This project was important because it shows what it is like to work in a team on a more serious project. Each team member read the source code of the application and learned something new about architectural design, including the use of AI tools. All of us have learned something about social interactions and have grown as people.
* Description of Challenges:
  - There were no delays in development of the project. In fact, the first few weeks were spent on increasing group cohesion, and after that many contributions were made ahead of schedule. Thus, overall, the largest issue was actually communication, but it was eventually fixed.
* Solutions:
  - After enough time talking and having a common goal, we figured out what the best way for us to communicate is. There is no universal or deep philosophical lesson here, it's just talking for long enough about how to achieve a common goal. 

---

**Document Version:** 1.0  
**Last Updated:** January 23, 2026  
**Authors:** SEBPEO Team (FER 2025/2026)