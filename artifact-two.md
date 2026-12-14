---
layout: default
title: Algorithms and Data Structures
---
[Home](./) | [Software Design](artifact-one.html) | [Algorithms](artifact-two.html) | [Databases](artifact-three.html)

# Algorithms and Data Structures

## Android Inventory Management

**Technologies:** Java and SQLite

The CS 360 application now records inventory changes, supports individual minimum stock thresholds, and prioritizes restocking using a priority queue. For n inventory items and k items requiring restocking, time complexity is O(n + k log k) and auxiliary space is O(k). A fixed-size array tracks priority counts. Password validation and logout were added; secure password storage and comprehensive access controls remain future improvements.

## Project Files

- [Original code](artifacts/artifact-two/original.zip)
- [Enhanced code](artifacts/artifact-two/enhanced.zip)
- [Final narrative (Word)](narratives/artifact-two.docx)

## Course Outcomes Demonstrated

### Outcome 1 – Collaboration and Organizational Decision-Making

The restocking prioritization system provides inventory personnel with organized information to support purchasing and inventory management decisions. Individual minimum stock requirements allow the application to accommodate different operational needs, while inventory transaction history provides additional accountability.

### Outcome 2 – Professional Communication

The restocking summary communicates inventory shortages through clearly defined priority classifications. Users can identify which items require immediate attention without manually reviewing every inventory record. Input validation messages also provide users with clear instructions when requirements are not met.

### Outcome 3 – Algorithmic Solutions and Design Trade-offs

A priority queue was selected after considering alternative approaches to inventory prioritization. The algorithm evaluates percentage shortages, priority classifications, available quantities, and item identifiers to establish consistent ordering. The algorithm has a time complexity of O(n + k log k) and an auxiliary space complexity of O(k), where n represents the total inventory and k represents the items requiring restocking. A fixed-size array tracks the number of items in each priority classification. Although sorting a list provides similar overall time complexity, a priority queue offers flexibility for future functionality that retrieves individual high-priority items.

### Outcome 4 – Computing Practices, Techniques, and Tools

The enhancement demonstrates the application of Java, Android Studio, SQLite, database migration, transaction management, and data structures to address a practical inventory management problem. Incremental testing verified priority classifications, quantity-based tie-breaking, inventory modifications, minimum stock requirements, and database persistence.

### Outcome 5 – Security Mindset

Stronger password requirements, input validation, logout functionality, and restrictions on application backups were introduced to reduce potential security risks. These improvements demonstrate consideration of security beyond the application's intended functionality. Secure password storage and more comprehensive access controls remain areas for future development.

## Enhancement Evidence

<img src="images/artifact-two/inventory-dashboard.png" alt="Enhanced inventory dashboard" width="300">

*Figure 1. Enhanced inventory dashboard.*

<img src="images/artifact-two/item-details.png" alt="Adjustable minimum stock threshold" width="300">

*Figure 2. Adjustable minimum stock threshold.*

<img src="images/artifact-two/restocking-summary.png" alt="Restocking summary and priority ordering" width="300">

*Figure 3. Restocking summary and priority ordering.*

<img src="images/artifact-two/restocking-tiebreaker.png" alt="Quantity-based tie-breaking test" width="300">

*Figure 4. Quantity-based tie-breaking test.*

<img src="images/artifact-two/password-validation.png" alt="New account password requirements" width="300">

*Figure 5. New account password requirements.*

[Home](./) | [Software Design](artifact-one.html) | [Algorithms](artifact-two.html) | [Databases](artifact-three.html)

## AI Usage Disclosure

I used ChatGPT and Claude for brainstorming, troubleshooting, and exploring potential solutions. I was responsible for the final code, implementation, testing, and all design decisions.
