# SCOPE
## SOFTWARE ENGINEERING
## EXPERIMENT 1
### Analysis and Identification of Suitable Process Models

**Project Name:** Canteen Pre-order and Token System  
**Submitted by:** Vysyaraju Jigyash Kumar Raju  
**Registration Number:** 24BCE0840  
**Course Code:** BCSE301P  
**Faculty:** Prof. Anil Kumar K  
**Date:** 16 December 2026

## 1. Aim
To study the project and choose a suitable software process model with reasons.

## 2. Project Description
The Canteen Pre-order and Token System is a web-based application for a college canteen. Students can view the food menu, check which items are available, place orders before reaching the counter and make online payments. After a successful order, the system gives the student a token number and shows the order status. Canteen staff can manage food availability and update the progress of orders. The administrator manages basic system operations. The main aim is to reduce waiting time and manage orders properly, especially during peak hours.

## 3. Actors and Their Responsibilities

| Actor | Responsibility |
|---|---|
| Student | Views the food menu, checks item availability, places an order, makes payment, receives a token and checks the order status. |
| Canteen staff | Updates food availability, views incoming orders, prepares orders and changes the order status to ready or completed. |
| Administrator | Manages user access and basic system settings, and monitors the overall canteen ordering activity. |
| Payment gateway (external system) | Processes online payments and sends the payment result back to the system. |

## 4. Project Characteristics

Rating scale: 1 = very low, 2 = low, 3 = medium, 4 = high and 5 = very high.

| Factor | Rating | Reason |
|---|---:|---|
| Requirement clarity | 4 | The main steps are clear: view menu, place order, pay, get token and collect food. Some small rules may change after feedback. |
| Expected requirement change | 3 | Some details, such as cancellation rules, token handling and order status, may change after users try the system. |
| Technical risk | 3 | There may be issues with payment confirmation, duplicate orders and handling many orders at the same time. |
| Need for early delivery | 4 | An early working version will help check whether the ordering and token process is useful. |
| Availability of users for feedback | 4 | Students and canteen staff are available on campus, so feedback can be collected when they are free. |
| Need for formal documentation or compliance | 2 | The project needs proper academic documentation, but it is not a safety-critical or highly regulated system. |

## 5. Process Models Considered

| Process Model | Description |
|---|---|
| Waterfall | Work is completed step by step: requirements, design, development and testing. It is easier to plan, but changes later can be difficult. |
| V-Model | Each development stage has a matching testing stage. It gives importance to testing, but it is not very flexible when requirements change. |
| Incremental | The system is developed and delivered in smaller parts. Each part adds more features to the system. |
| Prototyping | A sample version is made first to understand the screens and workflow. Feedback is used to improve the design. |
| Spiral | The project is developed in repeated cycles, with risk checking in every cycle. It can be too much process for a small individual project. |
| Scrum | Work is divided into short cycles. Tasks are planned, progress is checked and feedback is used to improve the next version. |

## 6. Weighted Decision Matrix

The criteria are given weights based on how important they are for this project. The total weight is 100. Each model is given a score from 1 to 5. Weighted score = Σ (Weight × Score) ÷ 100.

| Criteria | Weight | Waterfall | V-Model | Incremental | Prototyping | Spiral | Scrum |
|---|---:|---:|---:|---:|---:|---:|---:|
| Changing requirements | 20 | 1 | 1 | 4 | 5 | 4 | 5 |
| Early working version | 15 | 1 | 1 | 4 | 3 | 2 | 5 |
| Feedback from users | 15 | 1 | 1 | 4 | 5 | 3 | 5 |
| Managing project risks | 15 | 2 | 3 | 3 | 3 | 5 | 4 |
| Suitable for one student | 20 | 5 | 4 | 5 | 4 | 2 | 3 |
| Documentation | 15 | 5 | 5 | 4 | 3 | 4 | 3 |
| **Final Score** | **100** | **2.55** | **2.50** | **4.05** | **3.90** | **3.30** | **4.15** |

## 7. Selected Model and Justification

The selected model is Scrum with a score of 4.15 out of 5. I selected this model because the requirements may change after getting feedback from students and canteen staff. It also allows me to complete the system in small parts instead of waiting until the whole project is finished. I can check each part, correct problems and then continue with the next part. Since this is an individual project, I will use the main Scrum practices in a simple way, without assuming that I have a full team.

## 8. How I Will Use the Selected Model

- **Iteration length:** One week for each iteration.
- **Planning:** At the start of each week, select the important tasks from the project backlog.
- **Progress tracking:** Use a simple GitHub Projects board with Backlog, To Do, In Progress, Review and Done.
- **Review:** At the end of the week, check the completed work and collect feedback from students or canteen staff when possible.
- **Improvement:** Write down problems faced during the iteration and decide what to improve in the next one.
- **Documents and tools:** Maintain the project backlog, requirements, diagrams, test cases and review notes. Use GitHub, Word/Markdown, Excel and draw.io or Modelio.

## 9. Risks of the Chosen Model and How I Will Handle Them

| Risk | How I will handle it |
|---|---|
| Requirements may keep changing | Keep the main features fixed and add only important changes to the backlog. |
| Not enough user feedback | Ask a few students and canteen staff for feedback at different stages. |
| Documentation may be missed | Update the report and diagrams while completing each part of the project. |
| Payment may fail or show the wrong status | Check payment responses properly and test successful, failed and cancelled payments. |
| Orders may get mixed up during busy hours | Use unique token numbers and test the order queue with multiple orders. |
| One person has to complete all the work | Plan small weekly tasks and finish the main features before adding optional features. |

## 10. Conclusion

After comparing the process models, I selected Scrum for the Canteen Pre-order and Token System. It suits this project because I can work in small parts, take feedback and make changes when needed. I will follow short weekly iterations and keep the project documents updated.

## 11. AI-use Declaration

I used an AI assistant to understand the experiment instructions, organise the report and check the wording and decision matrix. I reviewed the content and will make sure I understand the project details, ratings and selected process model so that I can explain them during the viva.
