# CAPTIV – Database Data Dictionary
## Version 1.0

**Database:** PostgreSQL  
**Project:** CAPTIV Domain & Database Design

---

## 1. Region

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| region_id | BIGINT | PRIMARY KEY | Unique region identifier |
| region_name | VARCHAR(100) | NOT NULL, UNIQUE | Name of the region |
| description | TEXT | NULL | Region description |

## 2. Country

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| country_id | BIGINT | PRIMARY KEY | Unique country identifier |
| country_name | VARCHAR(100) | NOT NULL | Country name |
| country_code | CHAR(2) | UNIQUE, NOT NULL | Country ISO code |
| region_id | BIGINT | FOREIGN KEY | Associated region |

## 3. Sector

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| sector_id | BIGINT | PRIMARY KEY | Unique sector identifier |
| sector_name | VARCHAR(100) | NOT NULL, UNIQUE | Business sector name |
| description | TEXT | NULL | Sector description |

## 4. Client

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| client_id | BIGINT | PRIMARY KEY | Unique client identifier |
| client_name | VARCHAR(150) | NOT NULL | Client organization name |
| email | VARCHAR(255) | UNIQUE | Client contact email |
| country_id | BIGINT | FOREIGN KEY | Registered country |
| sector_id | BIGINT | FOREIGN KEY | Business sector |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Record creation date |

## 5. Engine

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| engine_id | BIGINT | PRIMARY KEY | Unique engine identifier |
| engine_name | VARCHAR(100) | NOT NULL, UNIQUE | Engine name |
| description | TEXT | NULL | Engine description |
| status | VARCHAR(30) | NOT NULL | Engine operational status |

## 6. Engagement

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| engagement_id | BIGINT | PRIMARY KEY | Unique engagement identifier |
| client_id | BIGINT | FOREIGN KEY, NOT NULL | Associated client |
| engagement_name | VARCHAR(150) | NOT NULL | Engagement name |
| start_date | DATE | NOT NULL | Engagement start date |
| end_date | DATE | NULL | Engagement end date |
| status | VARCHAR(30) | NOT NULL | Engagement status |

## 7. Engagement_Engine

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| engagement_id | BIGINT | PRIMARY KEY, FOREIGN KEY | Associated engagement |
| engine_id | BIGINT | PRIMARY KEY, FOREIGN KEY | Associated engine |

**Note:** Composite primary key consists of engagement_id and engine_id.

## 8. Engineer

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| engineer_id | BIGINT | PRIMARY KEY | Unique engineer identifier |
| engineer_name | VARCHAR(150) | NOT NULL | Engineer name |
| email | VARCHAR(255) | UNIQUE, NOT NULL | Engineer email |
| designation | VARCHAR(100) | NULL | Engineer designation |
| status | VARCHAR(30) | NOT NULL | Engineer availability status |

## 9. Engineer_Assignment

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| assignment_id | BIGINT | PRIMARY KEY | Unique assignment identifier |
| engineer_id | BIGINT | FOREIGN KEY, NOT NULL | Assigned engineer |
| engagement_id | BIGINT | FOREIGN KEY, NOT NULL | Assigned engagement |
| assigned_date | DATE | NOT NULL | Assignment start date |
| released_date | DATE | NULL | Assignment end date |

## 10. Metric

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| metric_id | BIGINT | PRIMARY KEY | Unique metric identifier |
| engagement_id | BIGINT | FOREIGN KEY, NOT NULL | Associated engagement |
| metric_name | VARCHAR(100) | NOT NULL | Metric name |
| metric_value | NUMERIC(12,2) | NOT NULL | Recorded metric value |
| unit | VARCHAR(30) | NULL | Metric measurement unit |
| recorded_at | TIMESTAMP | NOT NULL | Metric recording timestamp |

## 11. Incident

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| incident_id | BIGINT | PRIMARY KEY | Unique incident identifier |
| engagement_id | BIGINT | FOREIGN KEY, NOT NULL | Associated engagement |
| incident_title | VARCHAR(200) | NOT NULL | Incident title |
| description | TEXT | NULL | Incident details |
| severity | VARCHAR(30) | NOT NULL | Incident severity |
| status | VARCHAR(30) | NOT NULL | Incident resolution status |
| reported_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Reported date and time |
| resolved_at | TIMESTAMP | NULL | Resolution date and time |

---

## Naming Conventions

1. Use lowercase letters for table names.
2. Use snake_case for table and column names.
3. Every table must have a primary key.
4. Use foreign keys to establish relationships.
5. Use BIGINT for identifiers.
6. Use VARCHAR for variable-length text.
7. Use DATE for dates and TIMESTAMP for date-time values.
8. Use NOT NULL for mandatory fields.

## Database Design Notes

- Region has multiple countries.
- Country can have multiple clients.
- Sector can have multiple clients.
- Client can have multiple engagements.
- Engagement and Engine have a many-to-many relationship.
- Engineer and Engagement have a many-to-many relationship.
- Engagement can have multiple metrics and incidents.

**Total Tables: 11**