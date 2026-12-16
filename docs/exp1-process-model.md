# SCOPE
## SOFTWARE ENGINEERING
## EXPERIMENT 1
### Analysis and Identification of Suitable Process Models

| Item | Details |
|---|---|
| Project title | Canteen Pre-order and Token System |
| Submitted by | Vysyaraju Jigyash Kumar Raju |
| Registration number | 24BCE0840 |
| Course code | BCSE301P |
| Faculty | Prof. Anil Kumar K |
| Date | 16 December 2026 |

## 1. Aim
To analyse the characteristics of the selected project and choose a suitable software process model with proper reasons.

## 2. Tools Used
| Tool | Purpose | Version |
|---|---|---|
| Microsoft Word (desktop) | Preparing the experiment record | Installed desktop version; exact build not recorded |
| Microsoft Excel (desktop) | Decision matrix and calculations | Installed desktop version; exact build not recorded |
| GitHub | Storing project files and tracking changes | GitHub web interface; cloud service |
| ChatGPT | Understanding instructions and reviewing wording/calculations | GPT-6 |

## 3. Brief Theory
A software process model explains how a software project is planned, developed, tested and delivered. Different projects need different models. Waterfall follows fixed stages, while Agile methods allow work to be completed in smaller parts with regular feedback. The choice depends on requirement clarity, expected changes, technical risks, the need for early delivery and user feedback. A weighted decision matrix compares models using the same criteria and helps explain the final selection.

## 4. Project Description
The Canteen Pre-order and Token System is a web-based application for a college canteen. Students can view the food menu, check item availability and place orders before reaching the counter. They can make an online payment and receive a token number after the order is confirmed. Students can also check the order status. Canteen staff manage food availability, view incoming orders and update their progress. An administrator manages basic user access and system settings. The main aim is to reduce waiting time and keep the order queue organised, especially during peak hours.

## 5. Actors and Their Responsibilities
| Actor | Responsibility |
|---|---|
| Student | Views the menu, checks item availability, places an order, makes payment, receives a token and checks order status. |
| Canteen staff | Updates food availability, views incoming orders, prepares orders and updates their status. |
| Canteen administrator | Manages user access, menu settings and basic system operations. |
| Payment gateway (external system) | Processes online payments and sends the payment result to the system. |

## 6. Project Characteristics
Each factor is rated from 1 (low) to 5 (high).

| Factor | Rating | Reason |
|---|---:|---|
| Requirement clarity | 4 | The main flow is clear: view menu, place an order, pay, receive a token and collect food. |
| Expected requirement change | 3 | Some rules, such as cancellation, token handling and order status, may change after feedback. |
| Technical risk | 3 | Payment confirmation, duplicate orders and peak-hour queue handling need proper testing. |
| Need for early delivery | 4 | A working version of ordering and token generation should be available early for checking. |
| Availability of users for feedback | 4 | Students and canteen staff can be approached on campus for feedback. |
| Need for formal documentation or compliance | 2 | The project needs academic documentation, but it is not a highly regulated system. |

## 7. Process Models Considered
| Process model | Short description |
|---|---|
| Waterfall | Work is completed in fixed stages such as requirements, design, coding and testing. It is easier to plan but changes later can be difficult. |
| V-Model | Each development stage is linked to a matching testing stage. It gives more importance to testing and traceability. |
| Incremental | The system is delivered in smaller parts, with each increment adding more features. |
| Prototyping | A sample version is made to understand unclear requirements and collect feedback before final development. |
| Spiral | The project moves through repeated cycles, with risk analysis carried out in each cycle. |
| Scrum | Work is divided into short sprints. Tasks are planned, progress is checked and feedback is used to improve the next sprint. |

## 8. Weighted Decision Matrix
The total weight is 100. Each model is scored from 1 to 5. Weighted score = Σ (criterion weight × model score) ÷ 100.

| Criteria | Weight | Waterfall | V-Model | Incremental | Prototyping | Spiral | Scrum |
|---|---:|---:|---:|---:|---:|---:|---:|
| Changing requirements | 20 | 1 | 1 | 4 | 5 | 4 | 5 |
| Early working version | 15 | 1 | 1 | 4 | 3 | 2 | 5 |
| Feedback from users | 15 | 1 | 1 | 4 | 5 | 3 | 5 |
| Managing project risks | 15 | 2 | 3 | 3 | 3 | 5 | 4 |
| Suitable for one student | 20 | 5 | 4 | 5 | 4 | 2 | 3 |
| Documentation | 15 | 5 | 5 | 4 | 3 | 4 | 3 |
| **Final weighted score** | **100** | **2.55** | **2.50** | **4.05** | **3.90** | **3.30** | **4.15** |

The highest score is Scrum (4.15 out of 5), followed by Incremental (4.05 out of 5).

## 9. Selected Model and Justification
I selected Scrum with a score of 4.15 out of 5. First, some requirements may change after students and canteen staff try the system. Second, the project can be developed in small parts, so I can test the menu, ordering, payment and token features one by one. Third, feedback can be collected during development and used in the next sprint. Since this is an individual student project, I will use the main Scrum practices in a simple way instead of assuming that I have a full development team.

## 10. How I Will Use the Selected Model
| Scrum activity | How I will follow it |
|---|---|
| Sprint length | One week for each sprint. |
| Sprint planning | At the beginning of the week, select a small set of tasks from the product backlog. |
| Daily progress check | Check what is completed, what is next and whether anything is blocking the work. This will be a personal progress check. |
| Sprint review | At the end of the week, demonstrate the completed part and collect feedback from students or canteen staff when possible. |
| Retrospective | Note what went well, what caused problems and what should be improved in the next sprint. |
| Artefacts | Maintain a product backlog, sprint task list, working software, test cases and updated project documents. |
| Tools | Use GitHub for version control and task tracking, Word/Markdown for documentation, Excel for the decision matrix and draw.io or Modelio for diagrams when required. |

## 11. Risks of the Chosen Model and How I Will Handle Them
| Risk | How I will handle it |
|---|---|
| Requirements may keep changing | Keep the main features fixed and add only necessary changes to the backlog. |
| Not enough user feedback | Ask a few students and canteen staff for feedback at different stages. |
| Documentation may be missed | Update the report and diagrams while completing each part. |
| Payment may fail or show the wrong status | Test successful, failed and cancelled payment responses. |
| Orders may get mixed up during busy hours | Use unique token numbers and test the order queue with multiple orders. |
| One person has to complete all the work | Plan small weekly tasks and complete the main features before optional features. |

## 12. Procedure Followed
1. Read the Experiment 1 instructions and selected the Canteen Pre-order and Token System from the given project list.
2. Identified the users and external system that interact with the application.
3. Described the project and rated it using the six factors given in the experiment instructions.
4. Shortlisted six process models: Waterfall, V-Model, Incremental, Prototyping, Spiral and Scrum.
5. Selected six decision criteria and assigned weights that add up to 100.
6. Scored each model from 1 to 5 and calculated the weighted score in the decision matrix.
7. Selected Scrum because it received the highest score and wrote how it will be used for this individual project.
8. Prepared the report, spreadsheet and initial product backlog, and stored the text files in the GitHub repository.

## 13. Outputs and Evidence
The following actual screenshots must be inserted after capturing them from Excel and GitHub:
- **Figure 1:** Project characteristics sheet showing the six factors, ratings and reasons.
- **Figure 2:** Weighted decision matrix showing criteria, weights, model scores and calculated final scores.
- **Figure 3:** GitHub Projects board showing the project backlog with at least 10 user stories.
- **Figure 4:** GitHub repository showing the Experiment 1 files and final tag.

## 14. Consistency Check
This is Experiment 1, so there are no earlier experiment diagrams to compare with. The project name, actors, features and selected process model are kept consistent across the report, decision matrix and initial backlog. The project is treated as an individual student project throughout.

## 15. Result
The project characteristics were analysed, six process models were compared using a weighted decision matrix, and Scrum was selected with the highest score of 4.15 out of 5. The model will be followed using one-week iterations, a simple backlog and regular progress reviews.

## 16. Repository Link and Experiment Tag
GitHub repository: https://github.com/jigyash18/Canteen-Preorder-Token-System

Required final tag: `exp1-final` (to be created after all Experiment 1 files and evidence are finalised).

## 17. AI-use Declaration
I used ChatGPT to understand the experiment instructions, organise the report, review the wording and check the decision-matrix calculations. I reviewed the content and will make sure I understand the project details, ratings and selected process model so that I can explain them during the viva.
