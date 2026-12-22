# ER Diagram Workshop – Submission Template

## NAME : Vignesh S
## Reg No : 212224110061

## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

## Purpose
Gain hands-on experience in designing ER diagrams that represent database structure including entities, relationships, attributes, and constraints.

---

# Scenario A: City Fitness Club Management

**Business Context:**  
FlexiFit Gym wants a database to manage its members, trainers, and fitness programs.

**Requirements:**  
- Members register with name, membership type, and start date.  
- Each member can join multiple programs (Yoga, Zumba, Weight Training).  
- Trainers assigned to programs; a program may have multiple trainers.  
- Members may book personal training sessions with trainers.  
- Attendance recorded for each session.  
- Payments tracked for memberships and sessions.

### ER Diagram:
*Paste or attach your diagram here*  

<img width="1347" height="797" alt="image" src="https://github.com/user-attachments/assets/04d6e956-533c-4768-ac9f-bdf46c700994" />


### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|--------|--------------------|-------|
|        |                    |       |
|        |                    |       |
|        |                    |       |
|        |                    |       |
|        |                    |       |

<img width="1327" height="431" alt="image" src="https://github.com/user-attachments/assets/4f7dc5ff-336a-43a2-b220-2594be3bcf51" />


### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|--------------|------------|---------------|-------|
|              |            |               |       |
|              |            |               |       |
|              |            |               |       |

<img width="1176" height="421" alt="image" src="https://github.com/user-attachments/assets/41624f2c-d47a-4120-9b02-ef10007ba3ab" />


### Assumptions

Each session involves exactly one trainer and one member.
Programs are predefined (Yoga, Zumba, Weight Training, etc.).
Payments are only for membership or session bookings.

---

# Scenario B: City Library Event & Book Lending System

**Business Context:**  
The Central Library wants to manage book lending and cultural events.

**Requirements:**  
- Members borrow books, with loan and return dates tracked.  
- Each book has title, author, and category.  
- Library organizes events; members can register.  
- Each event has one or more speakers/authors.  
- Rooms are booked for events and study.  
- Overdue fines apply for late returns.

### ER Diagram:
*Paste or attach your diagram here* 

<img width="1053" height="817" alt="image" src="https://github.com/user-attachments/assets/f9463321-3143-4f7e-b464-14534c67f5d3" />


### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|--------|--------------------|-------|
|        |                    |       |
|        |                    |       |
|        |                    |       |
|        |                    |       |
|        |                    |       |

<img width="1021" height="362" alt="image" src="https://github.com/user-attachments/assets/c70777e1-4891-4098-baf4-edbb905f0c31" />


### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|--------------|------------|---------------|-------|
|              |            |               |       |
|              |            |               |       |
|              |            |               |       |

<img width="876" height="207" alt="image" src="https://github.com/user-attachments/assets/ff594cb1-914a-40e7-a3e5-4914c4a2c4c1" />


### Assumptions

Books can be borrowed multiple times by different Members.
Each Event happens in one Room at a specific time.
A Speaker can participate in multiple Events.

---

# Scenario C: Restaurant Table Reservation & Ordering

**Business Context:**  
A popular restaurant wants to manage reservations, orders, and billing.

**Requirements:**  
- Customers can reserve tables or walk in.  
- Each reservation includes date, time, and number of guests.  
- Customers place food orders linked to reservations.  
- Each order contains multiple dishes; dishes belong to categories (starter, main, dessert).  
- Bills generated per reservation, including food and service charges.  
- Waiters assigned to serve reservations.

### ER Diagram:
*Paste or attach your diagram here*  
<img width="983" height="608" alt="image" src="https://github.com/user-attachments/assets/49f85611-8a5b-497d-a0e8-d4122decef9c" />

### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|--------|--------------------|-------|
|        |                    |       |
|        |                    |       |
|        |                    |       |
|        |                    |       |
|        |                    |       |

<img width="1062" height="322" alt="image" src="https://github.com/user-attachments/assets/05678ec8-73c4-40d3-bbd8-ba36bf786c89" />


### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|--------------|------------|---------------|-------|
|              |            |               |       |
|              |            |               |       |
|              |            |               |       |

<img width="852" height="242" alt="image" src="https://github.com/user-attachments/assets/cb88743f-9265-430e-8a92-af352095c1c3" />


### Assumptions

One reservation uses one table and one waiter.
Bill is generated automatically after service.
Customer details stored for every reservation.

---

## Instructions for Students

1. Complete **all three scenarios** (A, B, C).  
2. Identify entities, relationships, and attributes for each.  
3. Draw ER diagrams using **draw.io / diagrams.net** or hand-drawn & scanned.  
4. Fill in all tables and assumptions for each scenario.  
5. Export the completed Markdown (with diagrams) as **a single PDF**
