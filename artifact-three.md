---
layout: default
title: Databases
---
[Home](./) | [Software Design](artifact-one.html) | [Algorithms](artifact-two.html) | [Databases](artifact-three.html)

# Databases

## Grazioso Salvare Dashboard

**Technologies:** MongoDB, Python and Dash

The CS 340 dashboard was expanded to five collections: animals, rescue_candidates, assessments, status_history and users. Schema validation and indexes support data integrity. MongoDB authentication, external credential configuration, password hashing and backend role checks protect modification operations. Single-record updates and deletions reduce accidental bulk changes. Dashboard registration is disabled pending authentication and session integration; application-level read restrictions and stronger database permission separation remain future work.

## Project Files

- [Original code](artifacts/artifact-three/original.zip)
- [Enhanced code](artifacts/artifact-three/enhanced.zip)
- [Final narrative (Word)](narratives/artifact-three.docx)

## Course Outcomes Demonstrated

### Outcome 1 – Collaboration and Organizational Decision-Making

The expanded database provides a centralized structure for maintaining rescue candidate information, assessments, and status history. These records can support collaboration between rescue operations managers, animal trainers, and rescue coordinators. Preserving historical evaluations and identifying the users responsible for status changes supports accountability and more informed organizational decisions.

### Outcome 2 – Professional Communication

The dashboard communicates animal shelter information through interactive tables, rescue filters, charts, and geographic visualizations. The administrative utility provides clear instructions, validation messages, and feedback when managing application accounts. Database documentation, contextual code comments, and testing results communicate the purpose and functionality of the enhancements to future developers and stakeholders.

### Outcome 3 – Algorithmic Solutions and Design Trade-offs

Database indexes were selected to support efficient record retrieval and enforce uniqueness where appropriate. A compound unique index prevents duplicate candidate registrations for the same rescue specialization while allowing an animal to be considered for multiple specializations. Design decisions also considered the trade-offs between preserving historical records, maintaining data integrity, and introducing additional application complexity.

### Outcome 4 – Computing Practices, Techniques, and Tools

The enhancement demonstrates the application of MongoDB, Python, Dash, schema validation, indexing, and database development practices. Incremental development and testing were used to verify database validation, candidate registration, assessment recording, historical record retrieval, and compatibility with the existing dashboard. All 10,000 original animal records were preserved.

### Outcome 5 – Security Mindset

Security vulnerabilities were identified and addressed through multiple layers of protection, including:

- MongoDB authentication.
- Separate administrative and application database accounts.
- Database credentials stored outside the source code.
- Secure application password hashing.
- Password requirements and input validation.
- Backend role-based permission verification.
- Account activation and deactivation.
- Restrictions on bulk updates and deletions.
- Protection against deleting animals associated with rescue candidates.

Security testing verified successful and unsuccessful authentication attempts, unauthorized access restrictions, and authorized database modifications. Dashboard authentication and session management remain future enhancements. Candidate registration was disabled in the final dashboard to prevent unauthenticated modifications. Additional database-level permission separation and application-level read restrictions would further strengthen security. Recognizing these limitations demonstrates the importance of evaluating security risks throughout the software development life cycle.

## Enhancement Evidence

![Database collections and index verification](images/artifact-three/database-setup.png)

*Figure 1. Database collections and index verification.*

![Twelve successful validation tests during development](images/artifact-three/database-validation.png)

*Figure 2. Twelve successful validation tests during development.*

![Configuration backup and service restart](images/artifact-three/mongodb-configuration.png)

*Figure 3. Configuration backup and service restart.*

![Five successful MongoDB security tests](images/artifact-three/mongodb-security-tests.png)

*Figure 4. Five successful MongoDB security tests.*

![Administrative authentication and user management](images/artifact-three/admin-authentication.png)

*Figure 5. Administrative authentication and user management.*

![Successful application account creation](images/artifact-three/account-creation.png)

*Figure 6. Successful application account creation.*

![Password requirements enforced during account creation](images/artifact-three/password-validation.png)

*Figure 7. Password requirements enforced during account creation.*

![Account deactivation during testing](images/artifact-three/account-deactivation.png)

*Figure 8. Account deactivation during testing.*

![Animal records and rescue filters](images/artifact-three/dashboard-records.png)

*Figure 9. Animal records and rescue filters.*

![Breed distribution and geolocation map](images/artifact-three/dashboard-visualizations.png)

*Figure 10. Breed distribution and geolocation map.*

![Registered candidates and disabled registration controls](images/artifact-three/dashboard-candidates.png)

## AI Usage Disclosure

I used ChatGPT and Claude for brainstorming, troubleshooting, and exploring potential solutions. I was responsible for the final code, implementation, testing, and all design decisions.

*Figure 11. Registered candidates and disabled registration controls.*

[Home](./) | [Software Design](artifact-one.html) | [Algorithms](artifact-two.html) | [Databases](artifact-three.html)
