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

## Course Outcomes

Course Outcomes One, Four and Five: shared organizational records, database development and security mindset.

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

*Figure 11. Registered candidates and disabled registration controls.*

[Home](./) | [Software Design](artifact-one.html) | [Algorithms](artifact-two.html) | [Databases](artifact-three.html)
