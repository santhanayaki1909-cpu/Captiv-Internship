# CAPTIV – Requirements Analysis

## 1. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | The system shall maintain multiple geographical regions. |
| FR-02 | The system shall maintain countries under each region. |
| FR-03 | The system shall classify clients by business sector. |
| FR-04 | The system shall store client information. |
| FR-05 | The system shall maintain details of all business engines. |
| FR-06 | The system shall allow a client to have multiple engagements. |
| FR-07 | The system shall associate one or more engines with an engagement. |
| FR-08 | The system shall maintain engineer information. |
| FR-09 | The system shall assign engineers to engagements. |
| FR-10 | The system shall record engagement start and end dates. |
| FR-11 | The system shall track engagement status. |
| FR-12 | The system shall record performance metrics. |
| FR-13 | The system shall associate metrics with engagements. |
| FR-14 | The system shall record operational incidents. |
| FR-15 | The system shall track incident severity and status. |
| FR-16 | The system shall maintain incident resolution details. |
| FR-17 | The system shall retrieve client engagement history. |
| FR-18 | The system shall generate reports on engines, engagements and incidents. |

## 2. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | The database shall enforce data integrity. |
| NFR-02 | Access to sensitive information shall be controlled. |
| NFR-03 | Database queries shall execute efficiently. |
| NFR-04 | The database shall prevent duplicate primary identifiers. |
| NFR-05 | The system shall support future business expansion. |
| NFR-06 | Consistent database naming conventions shall be followed. |
| NFR-07 | The database shall support regular backups. |
| NFR-08 | Referential integrity shall be maintained through foreign keys. |

## 3. Database Entities

1. Region
2. Country
3. Sector
4. Client
5. Engine
6. Engagement
7. Engineer
8. Metric
9. Incident
10. Engagement_Engine
11. Engineer_Assignment

## 4. Database Design Approach

- Database: PostgreSQL
- Primary keys: Unique identifiers for each record.
- Foreign keys: Maintain relationships between tables.
- Junction tables: Handle many-to-many relationships.
- Naming convention: Use lowercase snake_case for table and column names.

## 5. Deliverables

- Functional and non-functional requirements.
- Entity identification.
- Entity relationship diagram (ERD v1).
- Database data dictionary.
