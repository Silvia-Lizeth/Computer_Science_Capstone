---
layout: default
title: Software Design and Engineering
---
[Home](./) | [Software Design](artifact-one.html) | [Algorithms](artifact-two.html) | [Databases](artifact-three.html)

# Software Design and Engineering

## Dog Snack and Leash Station

**Technologies:** C++ and OpenGL

The original CS 330 scene was enhanced with modular object management, independent movement of seven objects, reset controls, and improved texture and material handling. Direct vector indexing supports O(1) selection; resetting objects takes O(n). Regression testing verified existing camera and rendering functionality. Rotation and scaling remain future enhancements.

## Project Files

- [Original code](artifacts/artifact-one/original.zip)
- [Enhanced code](artifacts/artifact-one/enhanced.zip)
- [Final narrative (Word)](narratives/artifact-one.docx)

## Course Outcomes Demonstrated

### Outcome 2 – Professional Communication

The addition of console instructions, descriptive object names, contextual code comments, and supporting documentation improves communication with both users and future developers. The application provides clear instructions for interacting with the scene without requiring users to review the source code.

### Outcome 3 – Algorithmic Solutions and Design Trade-offs

The enhanced object-oriented design separates individual object properties from rendering operations. Direct vector indexing allows object selection in O(1) time, while restoring all interactive objects requires O(n) time. Design decisions considered code reuse, efficiency, maintainability, and the complexity of implementing additional functionality.

### Outcome 4 – Computing Practices, Techniques, and Tools

The enhancement demonstrates the application of C++, OpenGL, object-oriented programming, modular design, and resource management. Incremental development and regression testing were used to verify that the new functionality did not negatively affect the original scene, textures, lighting, or camera controls.

The decision to defer rotation and scaling functionality reflects the importance of balancing project requirements, available resources, and software reliability.

## Enhancement Evidence

![Initial scene with original object positions](images/artifact-one/initial-scene.png)

*Figure 1. Initial scene with original object positions.*

![Console instructions and object selection](images/artifact-one/application-controls.png)

*Figure 2. Console instructions and object selection.*

![Independently repositioned objects](images/artifact-one/object-manipulation.png)

*Figure 3. Independently repositioned objects.*

[Home](./) | [Software Design](artifact-one.html) | [Algorithms](artifact-two.html) | [Databases](artifact-three.html)

## AI Usage Disclosure

I used ChatGPT and Visual Studio's built-in GitHub Copilot for brainstorming, troubleshooting, and exploring potential solutions. I was responsible for the final code, implementation, testing, and all design decisions.
