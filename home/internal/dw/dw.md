---
layout: default1
---
# Data dictionary: `dw.duckdb`

Generated 2026-12-10 from the **MySQL source schema** (`information_schema`: column types, nullability, keys, indexes) combined with the data in its DuckDB copy `dw.duckdb` (created with `mysql_to_duckdb.py`). It contains **97 tables** in schema `main` and **1530 columns**. The data appears to be an anonymized MIT data warehouse sample (academic terms, subjects and catalog, facilities/space, HR and directory data, libraries, IAP, Moira lists, time dimensions). Large tables are capped at 10,000 rows in this extract.

## How to read this document

* **MySQL metadata**: all 97 tables are InnoDB base tables. The MySQL schema declares **no PRIMARY KEY, UNIQUE, FOREIGN KEY or NOT NULL constraints**, no defaults and no table/column comments. It does define **192 single-column, non-unique indexes** (`<TABLE>_<column>_idx`). They mark the columns used for lookups and joins and support the inferred keys below.
* **Data type**: the MySQL column type (`varchar(n)`, `int`, `float`), followed by the DuckDB type in the copy. Dates are stored as text (`varchar`, mostly in Oracle format `DD-MON-YY`); Y/N flags are `varchar`.
* **Not null**: every column is declared nullable in MySQL (`IS_NULLABLE = YES`) and in DuckDB. The column shows the *observed* state: `yes` = no NULLs in the data (candidate for NOT NULL); `no (n)` = n NULL values; `-` = empty table.
* **Key**: `IDX` = column has a MySQL index (`COLUMN_KEY = MUL`). PK/FK are not declared in MySQL; they are inferred from the data, the naming conventions and the indexes:
  * `PK`: primary key (or a member of a composite primary key); unique and never NULL in the data.
  * `PK*`: intended primary key by naming convention, but the extract contains duplicates or NULLs (see the table note).
  * `PK?`: the table is empty; the key is inferred from column names only.
  * `FK → TABLE.COLUMN`: foreign key, verified by value containment. The *Foreign keys* list of each table gives the share of distinct values found in the parent table. Below 100% usually means the parent extract is partial (row limit), not a modelling error.
  * `(UK)`: key-like column that is unique and not NULL but not chosen as primary key (alternate key).
* **Sample values**: up to 3 distinct non-empty values from the first 5 rows of the table.

## Table overview

| # | Table | Rows | Cols | Primary key | Description |
|---|---|---:|---:|---|---|
| 1 | [ACADEMIC_TERMS](#academic_terms) | 144 | 24 | ACADEMIC_TERMS_KEY | Academic term dimension (current set, 1995 onwards): one row per MIT term (Fall, IAP/January, Spring, Summer) with term dates, academic/aid/degree year and registration milestones. |
| 2 | [ACADEMIC_TERMS_ALL](#academic_terms_all) | 300 | 20 | ACADEMIC_TERMS_KEY | Complete academic term dimension including historical terms (back to the 1980s). |
| 3 | [ACADEMIC_TERM_PARAMETER](#academic_term_parameter) | 3 | 8 | TERM_PARAMETER | Small parameter table that names the current, previous and upcoming SIS term (3 rows). |
| 4 | [BUILDINGS](#buildings) | 211 | 9 | BUILDING_KEY | Simple building list (legacy) with name, street address and square footage per MIT building. |
| 5 | [CIP](#cip) | 3,059 | 9 | PROGRAM_CODE | Classification of Instructional Programs (CIP, US Department of Education) - one row per 6-digit program code, with 2-digit category and 4-digit series titles. |
| 6 | [CIP_WITH_VERSION](#cip_with_version) | 6,350 | 9 | CIP_WITH_VERSION_KEY | CIP codes per CIP edition (1990/2000/2010/2020). |
| 7 | [CIS_COURSE_CATALOG](#cis_course_catalog) | 10,000 | 58 | ACADEMIC_YEAR, SUBJECT_ID | Course Information System (CIS) catalog snapshot: one row per subject (class) and academic year with titles, units, grading, requirement attributes, description and term offerings (older catalog years). |
| 8 | [CIS_HASS_ATTRIBUTE](#cis_hass_attribute) | 17 | 11 | HASS_ATTRIBUTE, CIS_ATTRIBUTE_GROUP | Lookup of HASS (Humanities, Arts and Social Sciences) requirement attributes with form/bulletin labels and icon information. |
| 9 | [COURSE_CATALOG_SUBJECT_OFFERED](#course_catalog_subject_offered) | 10,000 | 69 | ACADEMIC_YEAR, SUBJECT_ID, TERM_CODE, SECTION_ID | Course catalog joined with subject offerings: one row per subject, academic year, term and section, including catalog attributes, instructors, meeting time and place. |
| 10 | [DRUPAL_COURSE_CATALOG](#drupal_course_catalog) | 10,000 | 72 | ACADEMIC_YEAR, SUBJECT_ID, SO_TERM_CODE *(near-unique)* | Course catalog feed for the Drupal web site: catalog data per subject and academic year plus aggregated (comma-separated) section, instructor and meeting information of the offering term (SO_* columns). |
| 11 | [DRUPAL_EMPLOYEE_DIRECTORY](#drupal_employee_directory) | 10,000 | 18 | MIT_ID | Employee directory feed for the Drupal web site: name, employee group/type, office, phone, HR org unit and e-mail per employee. |
| 12 | [EMPLOYEE_DIRECTORY](#employee_directory) | 10,000 | 24 | MIT_ID | Public employee directory: names (including preferred and uppercase search variants), office, phone, department, Kerberos name and e-mail per employee. |
| 13 | [ESTIMATED_SURCHARGES_ESTONLY](#estimated_surcharges_estonly) | 0 | 22 | COST_COLLECTOR_KEY, GL_ACCOUNT_KEY, TIME_MONTH_KEY, RECORD_TYPE *(inferred, empty)* | Financial fact table with estimated surcharge amounts, budgets and commitments per cost collector, G/L account and month. |
| 14 | [FAC_BUILDING](#fac_building) | 242 | 32 | FAC_BUILDING_KEY | Facilities building dimension (FAC_ variant of FCLT_BUILDING): building number and names, areas, site, sector, type, ownership, occupancy class, cost center, coordinates and dates. |
| 15 | [FAC_BUILDING_ADDRESS](#fac_building_address) | 785 | 15 | BUILDING_ADDRESS_KEY | Addresses of facilities buildings; one row per building and address purpose (street, mail, delivery, E911, parcel). |
| 16 | [FAC_FLOOR](#fac_floor) | 1,079 | 11 | FLOOR_KEY | Facilities floor dimension: one row per building floor with gross/assignable/non-assignable area. |
| 17 | [FAC_MAJOR_USE](#fac_major_use) | 14 | 5 | MAJOR_USE_KEY | Lookup of major space-use categories (offices, labs, classrooms, ...). |
| 18 | [FAC_ORGANIZATION](#fac_organization) | 169 | 19 | ORGANIZATION_KEY | Facilities organization dimension (space-owning organizations) with parent/major organization, level, HR department and DLC (D_CODE) mapping. |
| 19 | [FAC_ROOMS](#fac_rooms) | 10,000 | 25 | FAC_ROOM_KEY *(not unique in data)* | Facilities room inventory: one row per room with building, floor, use, organization and area. |
| 20 | [FCLT_BUILDING](#fclt_building) | 242 | 32 | FCLT_BUILDING_KEY | Current facilities building dimension: building number and names, areas, site, campus sector, type, ownership, use, occupancy class, cost center, coordinates, construction/occupancy dates and room count. |
| 21 | [FCLT_BUILDING_ADDRESS](#fclt_building_address) | 785 | 16 | FCLT_BUILDING_ADDRESS_KEY | Current addresses of facilities buildings; one row per building and address purpose. |
| 22 | [FCLT_BUILDING_ADDRESS_HIST](#fclt_building_address_hist) | 10,000 | 18 | FCLT_BUILDING_ADDRESS_HIST_KEY | Monthly history snapshots of building addresses (one row per address and fiscal period). |
| 23 | [FCLT_BUILDING_HIST](#fclt_building_hist) | 10,000 | 34 | FCLT_BUILDING_HIST_KEY | Monthly history snapshots of the building dimension (one row per building and fiscal period). |
| 24 | [FCLT_BUILDING_HIST_1](#fclt_building_hist_1) | 10,000 | 34 | FCLT_BUILDING_HIST_KEY | Copy/variant of FCLT_BUILDING_HIST with the same keys; differs only in date formatting (DATE_BUILT/DATE_OCCUPIED as DD-MON-YY). |
| 25 | [FCLT_FLOOR](#fclt_floor) | 1,079 | 11 | FCLT_FLOOR_KEY | Current facilities floor dimension: one row per building floor with areas, level and access level. |
| 26 | [FCLT_FLOOR_HIST](#fclt_floor_hist) | 10,000 | 13 | FCLT_FLOOR_HIST_KEY | Monthly history snapshots of the floor dimension. |
| 27 | [FCLT_MAJOR_USE](#fclt_major_use) | 14 | 5 | FCLT_MAJOR_USE_KEY | Lookup of major space-use categories (current FCLT version of FAC_MAJOR_USE). |
| 28 | [FCLT_MAJOR_USE_HIST](#fclt_major_use_hist) | 1,680 | 7 | FCLT_MAJOR_USE_HIST_KEY *(not unique in data)* | Monthly history snapshots of the major-use lookup. |
| 29 | [FCLT_ORGANIZATION](#fclt_organization) | 180 | 20 | FCLT_ORGANIZATION_KEY *(not unique in data)* | Current facilities organization dimension with parent and major organization, level, sort order, DLC and HR org unit mapping. |
| 30 | [FCLT_ORGANIZATION_HIST](#fclt_organization_hist) | 10,000 | 22 | FCLT_ORGANIZATION_HIST_KEY *(not unique in data)* | Monthly history snapshots of the facilities organization dimension. |
| 31 | [FCLT_ORG_DLC_KEY](#fclt_org_dlc_key) | 168 | 2 | FCLT_ORGANIZATION_KEY | Mapping of each facilities organization to its DLC (Department/Lab/Center) key. |
| 32 | [FCLT_ROOMS](#fclt_rooms) | 10,000 | 26 | FCLT_ROOM_KEY *(not unique in data)* | Current facilities room inventory: one row per room with building, floor, major use, use, organization, area and access level. |
| 33 | [FCLT_ROOMS_HIST](#fclt_rooms_hist) | 10,000 | 28 | FCLT_ROOM_HIST_KEY *(not unique in data)* | Monthly history snapshots of the room inventory (only fiscal period 201505 in this extract). |
| 34 | [FRC_FISCAL_PERIODS](#frc_fiscal_periods) | 10 | 3 | TIME_MONTH_KEY | Fiscal periods relevant for financial reporting/closing (includes closing periods 13-16 of a fiscal year). |
| 35 | [FUND_CENTER_HIERARCHY](#fund_center_hierarchy) | 0 | 24 | FUND_CENTER_KEY *(inferred, empty)* | Flattened fund-center hierarchy (up to 10 levels). |
| 36 | [HR_FACULTY_ROSTER](#hr_faculty_roster) | 681 | 16 | *none* | Faculty roster from HR: name, terminal degree, appointment type, job title and org unit of each faculty member. |
| 37 | [HR_ORG_UNIT](#hr_org_unit) | 641 | 37 | HR_ORG_UNIT_KEY | HR organizational unit dimension with flattened hierarchy (levels 1-7), department codes/names and DLC mapping. |
| 38 | [HR_ORG_UNIT_NEW](#hr_org_unit_new) | 691 | 30 | HR_ORG_UNIT_KEY | Newer version of the HR org unit dimension (691 units, superset of HR_ORG_UNIT) with hierarchy levels 1-5. |
| 39 | [IAP_SUBJECT_CATEGORY](#iap_subject_category) | 49 | 4 | IAP_SUBJECT_CATEGORY_KEY | Lookup of IAP (Independent Activities Period, January term) activity categories. |
| 40 | [IAP_SUBJECT_DETAIL](#iap_subject_detail) | 465 | 19 | IAP_SUBJECT_SESSION_KEY, IAP_SUBJECT_CATEGORY_KEY, IAP_SUBJECT_SPONSOR_KEY | IAP activities (term 2021JA): title, description, enrollment rules, fees and status; one row per activity, category and sponsor. |
| 41 | [IAP_SUBJECT_PERSON](#iap_subject_person) | 1,113 | 9 | *none* | People (leaders, contacts, sponsors) associated with an IAP activity. |
| 42 | [IAP_SUBJECT_SESSION](#iap_subject_session) | 1,199 | 10 | *none* | Individual sessions (date, time, location) of IAP activities. |
| 43 | [IAP_SUBJECT_SPONSOR](#iap_subject_sponsor) | 68 | 4 | IAP_SUBJECT_SPONSOR_KEY | Lookup of sponsoring units of IAP activities. |
| 44 | [IR_INSTITUTION](#ir_institution) | 10,000 | 13 | INSTITUTION_ID | Institutional Research list of external educational institutions (IPEDS/Carnegie style) with address and category. |
| 45 | [LIBRARY_COURSE_INSTRUCTOR](#library_course_instructor) | 10,000 | 9 | LIBRARY_COURSE_INSTRUCTOR_KEY *(not unique in data)* | Library course-reserve view of course/instructor combinations per term with department and library unit. |
| 46 | [LIBRARY_MATERIAL_STATUS](#library_material_status) | 6 | 4 | LIBRARY_MATERIAL_STATUS_KEY | Lookup of library reserve material status codes (required, recommended, reserve only, ...). |
| 47 | [LIBRARY_RESERVE_CATALOG](#library_reserve_catalog) | 10,000 | 12 | LIBRARY_RESERVE_CATALOG_KEY *(not unique in data)* | Bibliographic records (title, author, publisher, ISBN, call number) of items placed on course reserve. |
| 48 | [LIBRARY_RESERVE_MATRL_DETAIL](#library_reserve_matrl_detail) | 10,000 | 7 | LIBRARY_COURSE_INSTRUCTOR_KEY, LIBRARY_RESERVE_CATALOG_KEY | Fact/bridge table linking reserve catalog items to course instructors and library subject offerings, with material status. |
| 49 | [LIBRARY_SUBJECT_OFFERED](#library_subject_offered) | 10,000 | 20 | LIBRARY_SUBJECT_OFFERED_KEY | Subjects offered per term as used by the libraries: subject/master subject, department, school, responsible faculty and enrollment. |
| 50 | [MASTER_DEPT_DCODE_PARENT](#master_dept_dcode_parent) | 340 | 7 | DEPT_ID | Department (D_CODE) to parent department mapping of the master department hierarchy, with numeric ids. |
| 51 | [MASTER_DEPT_HIERARCHY](#master_dept_hierarchy) | 310 | 14 | DLC_KEY | Master department hierarchy: one row per DLC (Department/Lab/Center) with its hierarchy levels 1-5. |
| 52 | [MASTER_DEPT_HIERARCHY_LINKS](#master_dept_hierarchy_links) | 10,000 | 7 | DLC_KEY, LINKED_OBJECT_KEY | Links each DLC to objects in other systems (funds centers, profit centers, facilities orgs, HR org units, SIS units, ...). |
| 53 | [MIT_HOLIDAY_CLOSING_CALENDAR](#mit_holiday_closing_calendar) | 580 | 4 | HOLIDAY_CLOSING_DATE, HOLIDAY_CLOSING_TYPE | Calendar of MIT holidays and special closings. |
| 54 | [MIT_STUDENT_DIRECTORY](#mit_student_directory) | 10,000 | 12 | *none* | Public student directory: name, office, phone, e-mail, department and student year. |
| 55 | [MOIRA_LIST](#moira_list) | 10,000 | 9 | MOIRA_LIST_KEY *(not unique in data)* | Moira (MIT list/group management system) lists with flags for mailing list, group, NFS group, public and hidden. |
| 56 | [MOIRA_LIST_DETAIL](#moira_list_detail) | 10,000 | 8 | - *(near-unique)* | Membership of Moira lists: one row per list, owner and member. |
| 57 | [MOIRA_LIST_OWNER](#moira_list_owner) | 10,000 | 4 | MOIRA_LIST_OWNER_KEY *(not unique in data)* | Owners of Moira lists (owner can be a user, a Kerberos principal or another list). |
| 58 | [OPA_PERSON_CURRENT](#opa_person_current) | 0 | 31 | MIT_ID *(inferred, empty)* | Current persons subject to Outside Professional Activities (OPA) reporting: job, appointment, sabbatical and consulting data. |
| 59 | [PERSON_AUTH_AREA](#person_auth_area) | 10,000 | 6 | *none* | Flags per user name indicating which authorization areas (financial, HR full/limited, payroll) a user holds. |
| 60 | [PROFIT_CENTER_GROUP](#profit_center_group) | 0 | 24 | PROFIT_CENTER_KEY *(inferred, empty)* | Profit-center hierarchy (8 levels) with DLC mapping. |
| 61 | [ROLES_FIN_PA](#roles_fin_pa) | 1,395 | 2 | USERNAME, DLC_KEY | Financial "primary authorizer" roles: which user may act for which DLC. |
| 62 | [SE_PERSON](#se_person) | 10,000 | 12 | MIT_ID | Person dimension (SE = "subject evaluation"/system person feed): Kerberos name, full name, payroll rank, organization and employee type. |
| 63 | [SIS_ADMIN_DEPARTMENT](#sis_admin_department) | 179 | 7 | SIS_ADMIN_DEPARTMENT_CODE | Lookup of administrative departments in the Student Information System (SIS). |
| 64 | [SIS_COURSE_DESCRIPTION](#sis_course_description) | 695 | 22 | SIS_COURSE_DESCRIPTION_KEY | SIS "course" (degree program / major, e.g. |
| 65 | [SIS_DEPARTMENT](#sis_department) | 128 | 13 | DEPARTMENT_CODE *(not unique in data)* | SIS academic department dimension with school, budget code, commencement-book names and DLC mapping. |
| 66 | [SIS_LOOKUP](#sis_lookup) | 67 | 4 | LOOKUP_TYPE, CODE | Generic SIS code lookup (registration group/type/status, enrollment status, HGN, load level). |
| 67 | [SIS_SUBJECT_CODE](#sis_subject_code) | 221 | 8 | SUBJECT_CODE | Lookup of subject codes (the prefix of a subject id, e.g. |
| 68 | [SIS_TERM_ADDRESS_CATEGORY](#sis_term_address_category) | 112 | 8 | TERM_ADDRESS_CATEGORY_CODE | Lookup of student term-address categories (dormitories, fraternities, sororities, ILGs, off campus). |
| 69 | [SPACE_DETAIL](#space_detail) | 10,000 | 11 | *none* | Room-level space detail (legacy space system): building, floor, space unit, usage and square footage. |
| 70 | [SPACE_FLOOR](#space_floor) | 49 | 4 | FLOOR_KEY | Lookup of floor codes used by the legacy space tables. |
| 71 | [SPACE_SUPERVISOR_USAGE](#space_supervisor_usage) | 2,135 | 9 | MIT_ID | Space usage per supervisor (principal investigator): departments, number of supervisees, square footage and research volume ratios. |
| 72 | [SPACE_UNIT](#space_unit) | 150 | 6 | SPACE_UNIT_KEY | Space units (departments that are assigned space) with facilities organization and DLC mapping. |
| 73 | [SPACE_UNIT2](#space_unit2) | 139 | 5 | *none* | Alternative space-unit list with uppercase names and DLC mapping. |
| 74 | [SPACE_USAGE](#space_usage) | 88 | 3 | SPACE_USAGE_KEY | Lookup of space usage codes (room types) of the legacy space system. |
| 75 | [STUDENT_DEGREE_PROGRAM](#student_degree_program) | 1,202 | 19 | DEGREE_CODE, COURSE, FROM_TERM | Degree programs: degree code/type, department and course, validity terms and commencement-book texts. |
| 76 | [STUDENT_DEPARTMENT](#student_department) | 79 | 5 | DEPARTMENT_CODE | Student (academic) department lookup with school. |
| 77 | [STUDENT_ETHNIC_SUBGROUP](#student_ethnic_subgroup) | 46 | 6 | STUDENT_ETHNIC_SUBGROUP_KEY | Lookup of ethnic groups and subgroups used in student reporting. |
| 78 | [SUBJECT_ATTRIBUTE](#subject_attribute) | 104 | 7 | SUBJECT_ATTRIBUTE_CODE | Lookup of subject attributes such as General Institute Requirements (GIR, e.g. |
| 79 | [SUBJECT_ENROLLABLE](#subject_enrollable) | 10,000 | 11 | TERM_CODE, SUBJECT_ID | Subjects that students can enroll in per term (here cross-registration subjects, e.g. |
| 80 | [SUBJECT_GROUPING](#subject_grouping) | 10,000 | 7 | SUBJECT_GROUPING_KEY, DEPARTMENT_CODE | Subject groups (clusters of joint/meets-with subjects) per term and department. |
| 81 | [SUBJECT_IAP_SCHEDULE](#subject_iap_schedule) | 1,199 | 10 | *none* | Schedule of IAP sessions (place, time, date, remarks) for term 2021JA. |
| 82 | [SUBJECT_OFFERED](#subject_offered) | 10,000 | 47 | SUBJECT_KEY | Subject offering fact at section level: one row per subject, section and term with master subject, department, cluster, enrollment and flags. |
| 83 | [SUBJECT_OFFERED_SUMMARY](#subject_offered_summary) | 10,000 | 29 | SUBJECT_OFFERED_SUMMARY_KEY | Subject offering summary: one row per subject and term with units, cluster, faculty and enrollment numbers. |
| 84 | [SUBJECT_SELECTOR](#subject_selector) | 0 | 16 | SUBJECT_SUMMARY_KEY *(inferred, empty)* | Subject/cluster selector for reporting tools. |
| 85 | [SUBJECT_SUMMARY](#subject_summary) | 10,000 | 41 | SUBJECT_SUMMARY_KEY | Subject summary per term with units and detailed enrollment counts (first week, fifth week, credit vs. |
| 86 | [TIME_DAY](#time_day) | 10,000 | 15 | CALENDAR_DATE | Day-level time dimension: calendar date with fiscal period/year, calendar period, weekday, academic term and financial-aid year. |
| 87 | [TIME_MONTH](#time_month) | 640 | 23 | TIME_MONTH_KEY | Month-level time dimension keyed by fiscal period (MIT fiscal year starts in July; period 01 = July) with calendar month, quarter, academic term and flags. |
| 88 | [TIME_QUARTER](#time_quarter) | 144 | 20 | FY_QUARTER_CODE | Fiscal quarter dimension with calendar quarter, start/end dates and periods, and certification schedule dates (payroll effort certification). |
| 89 | [TIP_DETAIL](#tip_detail) | 10,000 | 8 | - *(near-unique)* | Textbook Information Program (TIP) fact: links subject offerings to required/recommended course materials (books) with material status. |
| 90 | [TIP_MATERIAL](#tip_material) | 10,000 | 12 | TIP_MATERIAL_KEY *(not unique in data)* | Textbook/course material dimension: ISBN, title, author, edition, publisher, year and prices. |
| 91 | [TIP_MATERIAL_STATUS](#tip_material_status) | 12 | 4 | TIP_MATERIAL_STATUS_KEY | Lookup of textbook material status codes (required, recommended, no materials, ...). |
| 92 | [TIP_SUBJECT_OFFERED](#tip_subject_offered) | 10,000 | 21 | TIP_SUBJECT_OFFERED_KEY | Subject offerings as used by the Textbook Information Program: subject, department, school, responsible faculty, enrollment and "no course material" flag. |
| 93 | [TOP_LEVEL_DOMAIN](#top_level_domain) | 249 | 4 | TOP_LEVEL_DOMAIN_KEY *(not unique in data)* | Lookup of Internet top-level domains (COM, EDU, country codes) with description. |
| 94 | [WAREHOUSE_USERS](#warehouse_users) | 10,000 | 15 | MIT_ID | Users of the data warehouse: MIT id, Kerberos name, name, e-mail, office, unit and type (employee/student). |
| 95 | [ZIP_CANADA](#zip_canada) | 10,000 | 6 | POSTAL_CODE, CITY_NAME | Canadian postal codes with city and province (extract: Newfoundland only). |
| 96 | [ZIP_USA](#zip_usa) | 10,000 | 8 | ZIP_CODE, CITY_NAME | US ZIP codes with city, county and state (extract: Puerto Rico and a few states). |
| 97 | [ZPM_ROOMS_LOAD](#zpm_rooms_load) | 10,000 | 7 | *none* | Room load file (ZPM): building/room, component, floor, space usage, space unit, HR org unit and access level. |

## Main relationships

```
ACADEMIC_TERMS_ALL.TERM_CODE  <- TERM_CODE of all subject/catalog/library/TIP tables, TIME_DAY, TIME_MONTH
TIME_MONTH.FISCAL_PERIOD      <- FISCAL_PERIOD of all *_HIST tables, TIME_DAY, FRC_FISCAL_PERIODS; TIME_MONTH.FY_QUARTER_CODE -> TIME_QUARTER
MASTER_DEPT_HIERARCHY.DLC_KEY <- DLC_KEY of HR_ORG_UNIT*, FCLT_ORGANIZATION*, SIS_DEPARTMENT, SPACE_UNIT*, ROLES_FIN_PA, MASTER_DEPT_HIERARCHY_LINKS
HR_ORG_UNIT_NEW.HR_ORG_UNIT_ID <- HR_ORG_UNIT_ID of directory, facilities organization and room tables
SIS_DEPARTMENT.DEPARTMENT_CODE <- DEPARTMENT_CODE / OFFER_DEPT_CODE / DEPARTMENT of academic tables
SIS_SUBJECT_CODE.SUBJECT_CODE  <- SUBJECT_CODE / COURSE_NUMBER / MASTER_COURSE_NUMBER
FCLT_BUILDING -> FCLT_FLOOR -> FCLT_ROOMS  (FCLT_* current, FCLT_*_HIST monthly snapshots)
FAC_BUILDING  -> FAC_FLOOR  -> FAC_ROOMS   (FAC_* legacy copy of the facilities model)
FCLT_ORG_DLC_KEY.FCLT_ORGANIZATION_KEY <- FCLT_ORGANIZATION*, FCLT_ROOMS*, SPACE_UNIT
IAP_SUBJECT_DETAIL -> IAP_SUBJECT_CATEGORY, IAP_SUBJECT_SPONSOR; IAP_SUBJECT_SESSION / IAP_SUBJECT_PERSON -> IAP_SUBJECT_DETAIL
LIBRARY_RESERVE_MATRL_DETAIL -> LIBRARY_COURSE_INSTRUCTOR, LIBRARY_RESERVE_CATALOG, LIBRARY_SUBJECT_OFFERED, LIBRARY_MATERIAL_STATUS
TIP_DETAIL -> TIP_SUBJECT_OFFERED, TIP_MATERIAL, TIP_MATERIAL_STATUS
MOIRA_LIST_DETAIL -> MOIRA_LIST, MOIRA_LIST_OWNER
```

## MySQL indexes vs. inferred keys

Row counts in MySQL (`TABLE_ROWS`, an InnoDB estimate) and DuckDB agree within 10%. The MySQL indexes were created for lookup/join columns:

* 45 tables have an index on (a column of) their inferred primary key; 41 do not: `ACADEMIC_TERM_PARAMETER`, `CIP_WITH_VERSION`, `DRUPAL_COURSE_CATALOG`, `DRUPAL_EMPLOYEE_DIRECTORY`, `ESTIMATED_SURCHARGES_ESTONLY`, `FAC_BUILDING_ADDRESS`, `FCLT_BUILDING_ADDRESS`, `FCLT_BUILDING_ADDRESS_HIST`, `FCLT_BUILDING_HIST`, `FCLT_BUILDING_HIST_1`, `FCLT_FLOOR_HIST`, `FCLT_MAJOR_USE_HIST`, `FCLT_ORGANIZATION_HIST`, `FCLT_ROOMS_HIST`, `FRC_FISCAL_PERIODS`, `FUND_CENTER_HIERARCHY`, `HR_ORG_UNIT`, `HR_ORG_UNIT_NEW`, `IR_INSTITUTION`, `MASTER_DEPT_DCODE_PARENT`, `MASTER_DEPT_HIERARCHY_LINKS`, `MIT_HOLIDAY_CLOSING_CALENDAR`, `OPA_PERSON_CURRENT`, `PROFIT_CENTER_GROUP`, `ROLES_FIN_PA`, `SIS_COURSE_DESCRIPTION`, `SIS_LOOKUP`, `SIS_TERM_ADDRESS_CATEGORY`, `SPACE_SUPERVISOR_USAGE`, `STUDENT_DEGREE_PROGRAM`, `STUDENT_ETHNIC_SUBGROUP`, `SUBJECT_ATTRIBUTE`, `SUBJECT_ENROLLABLE`, `SUBJECT_GROUPING`, `SUBJECT_OFFERED`, `SUBJECT_SELECTOR`, `TIME_MONTH`, `TOP_LEVEL_DOMAIN`, `WAREHOUSE_USERS`, `ZIP_CANADA`, `ZIP_USA`.
* 85 of 181 inferred foreign-key columns are indexed.
* Indexed columns without a target table in this database: `SUBJECT_ID` / `MASTER_SUBJECT_ID` (no subject master table; subjects are identified by SUBJECT_ID + TERM_CODE), `HGN_CODE`, `SCHOOL_CODE`, `COST_CENTER_CODE` / `COST_COLLECTOR_KEY`, `MEET_PLACE`, `OFFICE_LOCATION`, name and title columns. These are search/join columns, not keys.

## Tables

### ACADEMIC_TERMS

Academic term dimension (current set, 1995 onwards): one row per MIT term (Fall, IAP/January, Spring, Summer) with term dates, academic/aid/degree year and registration milestones.

**Rows:** 144 &nbsp; **Columns:** 24 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `ACADEMIC_TERMS_academic_terms_key_idx` (ACADEMIC_TERMS_KEY), `ACADEMIC_TERMS_term_code_idx` (TERM_CODE), `ACADEMIC_TERMS_term_start_date_idx` (TERM_START_DATE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `ACADEMIC_TERMS_KEY`  
**Note:** ACADEMIC_TERMS_KEY and TERM_CODE hold identical values; both are unique. All 144 terms are also contained in ACADEMIC_TERMS_ALL.  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 144/144 values (100%) found (subset of the full term list)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `ACADEMIC_TERMS_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Surrogate key of the term (same value as TERM_CODE, e.g. 1995JA). | `1995JA`, `1995SU`, `1996FA` |
| 2 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, (UK), FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). | `1995JA`, `1995SU`, `1996FA` |
| 3 | `TERM_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Readable term name (e.g. "Fall Term 2024-2025"). | `January Term 1994-1995`, `Summer Term 1995`, `Fall Term 1995-1996` |
| 4 | `TERM_SELECTOR` | varchar(127) / VARCHAR | NULL / yes | (UK) | Term code and description combined, used in report prompts. | `1995JA-January Term 1994-1995`, `1995SU-Summer Term 1995`, `1996FA-Fall Term 1995-1996` |
| 5 | `TERM_START_DATE` | varchar(255) / VARCHAR | NULL / yes | IDX | First day of the term. | `09-JAN-95`, `12-JUN-95`, `05-SEP-95` |
| 6 | `TERM_END_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Last day of the term. | `03-FEB-95`, `22-AUG-95`, `22-DEC-95` |
| 7 | `ACADEMIC_YEAR` | varchar(127) / VARCHAR | NULL / yes |  | Academic year (year in which the academic year ends, e.g. 2025 = 2024-2025). | `1995`, `1996` |
| 8 | `ACADEMIC_YEAR_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Readable academic year (e.g. "Academic Year 1994-1995"). | `Academic Year 1994-1995`, `Academic Year 1995-1996` |
| 9 | `IS_CURRENT_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: term is the current term. | `N` |
| 10 | `IS_REGULAR_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: regular term (Fall/Spring) vs. IAP/Summer. | `N`, `Y` |
| 11 | `TERM_STATUS_INDICATOR` | varchar(127) / VARCHAR | NULL / no (21) |  | Term status code (C=current, P=previous, F=future). | `P` |
| 12 | `TERM_STATUS` | varchar(127) / VARCHAR | NULL / yes |  | Term status text (Previous, Current, Future, ...). | `Previous` |
| 13 | `FINANCIAL_AID_YEAR` | varchar(127) / VARCHAR | NULL / no (17) |  | Financial aid year associated with the period. | `1996` |
| 14 | `DEGREE_YEAR` | varchar(127) / VARCHAR | NULL / no (17) |  | Degree (commencement) year associated with the term. | `1996` |
| 15 | `LAST_DAY_OF_FINAL_EXAM` | varchar(255) / VARCHAR | NULL / yes |  | Last day of final exams. | `03-FEB-95`, `22-AUG-95`, `22-DEC-95` |
| 16 | `PRE_REGISTRATION_START_DAY` | varchar(255) / VARCHAR | NULL / no (6) |  | First day of pre-registration. | `01-MAY-95`, `05-MAY-96` |
| 17 | `REGISTRATION_DAY` | varchar(255) / VARCHAR | NULL / yes |  | Registration day of the term. | `09-JAN-95`, `12-JUN-95`, `05-SEP-95` |
| 18 | `FIRST_DAY_OF_CLASSES` | varchar(255) / VARCHAR | NULL / no (21) |  | First day of classes. | `09-JAN-95`, `12-JUN-95`, `06-SEP-95` |
| 19 | `LAST_DAY_OF_CLASSES` | varchar(255) / VARCHAR | NULL / no (21) |  | Last day of classes. | `03-FEB-95`, `22-AUG-95`, `13-DEC-95` |
| 20 | `ADD_DATE` | varchar(255) / VARCHAR | NULL / no (72) |  | Last day to add subjects. | `06-OCT-95`, `08-MAR-96` |
| 21 | `DROP_DATE` | varchar(255) / VARCHAR | NULL / no (72) |  | Last day to drop subjects. | `17-NOV-95`, `26-APR-96` |
| 22 | `GRADUATE_AWARD_START_DATE` | varchar(255) / VARCHAR | NULL / no (51) |  | Start date of graduate awards (appointments) for the term. | `01-JUN-95`, `01-SEP-95`, `16-JAN-96` |
| 23 | `GRADUATE_AWARD_END_DATE` | varchar(255) / VARCHAR | NULL / no (51) |  | End date of graduate awards for the term. | `31-AUG-95`, `15-JAN-96`, `31-MAY-96` |
| 24 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### ACADEMIC_TERMS_ALL

Complete academic term dimension including historical terms (back to the 1980s). Superset of ACADEMIC_TERMS; the most complete reference target for every TERM_CODE column in the warehouse.

**Rows:** 300 &nbsp; **Columns:** 20 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `ACADEMIC_TERMS_ALL_academic_terms_key_idx` (ACADEMIC_TERMS_KEY), `ACADEMIC_TERMS_ALL_term_code_idx` (TERM_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `ACADEMIC_TERMS_KEY`  
**Note:** ACADEMIC_TERMS_KEY = TERM_CODE.  

**Referenced by:** [`ACADEMIC_TERMS`](#academic_terms).`TERM_CODE`, [`ACADEMIC_TERM_PARAMETER`](#academic_term_parameter).`TERM_CODE`, [`CIS_COURSE_CATALOG`](#cis_course_catalog).`EFFECTIVE_TERM_CODE`, [`COURSE_CATALOG_SUBJECT_OFFERED`](#course_catalog_subject_offered).`EFFECTIVE_TERM_CODE`, [`COURSE_CATALOG_SUBJECT_OFFERED`](#course_catalog_subject_offered).`TERM_CODE`, [`DRUPAL_COURSE_CATALOG`](#drupal_course_catalog).`EFFECTIVE_TERM_CODE`, [`DRUPAL_COURSE_CATALOG`](#drupal_course_catalog).`SO_TERM_CODE`, [`IAP_SUBJECT_DETAIL`](#iap_subject_detail).`TERM_CODE`, [`LIBRARY_RESERVE_MATRL_DETAIL`](#library_reserve_matrl_detail).`TERM_CODE`, [`LIBRARY_SUBJECT_OFFERED`](#library_subject_offered).`TERM_CODE`, [`SUBJECT_ENROLLABLE`](#subject_enrollable).`TERM_CODE`, [`SUBJECT_GROUPING`](#subject_grouping).`TERM_CODE`, [`SUBJECT_IAP_SCHEDULE`](#subject_iap_schedule).`TERM_CODE`, [`SUBJECT_OFFERED`](#subject_offered).`TERM_CODE`, [`SUBJECT_OFFERED_SUMMARY`](#subject_offered_summary).`TERM_CODE`, [`SUBJECT_SELECTOR`](#subject_selector).`TERM_CODE`, [`SUBJECT_SUMMARY`](#subject_summary).`TERM_CODE`, [`TIME_DAY`](#time_day).`ACADEMIC_TERM_CODE`, [`TIME_MONTH`](#time_month).`ACADEMIC_TERM`, [`TIP_DETAIL`](#tip_detail).`TERM_CODE`, [`TIP_SUBJECT_OFFERED`](#tip_subject_offered).`TERM_CODE`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `ACADEMIC_TERMS_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Surrogate key of the term (same value as TERM_CODE, e.g. 1995JA). | `1982SP`, `1983SP`, `1960SP` |
| 2 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, (UK) | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). | `1982SP`, `1983SP`, `1960SP` |
| 3 | `TERM_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Readable term name (e.g. "Fall Term 2024-2025"). | `Spring Term 1981-1982`, `Spring Term 1982-1983`, `Spring Term 1959-1960` |
| 4 | `TERM_SELECTOR` | varchar(127) / VARCHAR | NULL / yes | (UK) | Term code and description combined, used in report prompts. | `1982SP-Spring Term 1981-1982`, `1983SP-Spring Term 1982-1983`, `1960SP-Spring Term 1959-1960` |
| 5 | `TERM_START_DATE` | varchar(255) / VARCHAR | NULL / yes |  | First day of the term. | `01-FEB-82`, `31-JAN-83`, `08-FEB-60` |
| 6 | `TERM_END_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Last day of the term. | `20-MAY-82`, `18-MAY-83`, `03-JUN-60` |
| 7 | `ACADEMIC_YEAR` | varchar(127) / VARCHAR | NULL / yes |  | Academic year (year in which the academic year ends, e.g. 2025 = 2024-2025). | `1982`, `1983`, `1960` |
| 8 | `ACADEMIC_YEAR_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Readable academic year (e.g. "Academic Year 1994-1995"). | `Academic Year 1981-1982`, `Academic Year 1982-1983`, `Academic Year 1959-1960` |
| 9 | `IS_CURRENT_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: term is the current term. | `N` |
| 10 | `TERM_STATUS_INDICATOR` | varchar(127) / VARCHAR | NULL / no (21) |  | Term status code (C=current, P=previous, F=future). | `P` |
| 11 | `FINANCIAL_AID_YEAR` | varchar(127) / VARCHAR | NULL / no (41) |  | Financial aid year associated with the period. | `1982`, `1983`, `1960` |
| 12 | `DEGREE_YEAR` | varchar(127) / VARCHAR | NULL / no (41) |  | Degree (commencement) year associated with the term. | `1982`, `1983`, `1960` |
| 13 | `LAST_DAY_OF_FINAL_EXAM` | varchar(255) / VARCHAR | NULL / yes |  | Last day of final exams. | `20-MAY-82`, `18-MAY-83`, `03-JUN-60` |
| 14 | `PRE_REGISTRATION_START_DAY` | varchar(255) / VARCHAR | NULL / no (118) |  | First day of pre-registration. | `01-MAY-85` |
| 15 | `REGISTRATION_DAY` | varchar(255) / VARCHAR | NULL / yes |  | Registration day of the term. | `01-FEB-82`, `31-JAN-83`, `08-FEB-60` |
| 16 | `FIRST_DAY_OF_CLASSES` | varchar(255) / VARCHAR | NULL / no (48) |  | First day of classes. | `02-FEB-82`, `01-FEB-83`, `09-FEB-60` |
| 17 | `LAST_DAY_OF_CLASSES` | varchar(255) / VARCHAR | NULL / no (48) |  | Last day of classes. | `20-MAY-82`, `18-MAY-83`, `03-JUN-60` |
| 18 | `GRADUATE_AWARD_START_DATE` | varchar(255) / VARCHAR | NULL / no (156) |  | Start date of graduate awards (appointments) for the term. | `16-JAN-82`, `16-JAN-83`, `01-JUN-85` |
| 19 | `GRADUATE_AWARD_END_DATE` | varchar(255) / VARCHAR | NULL / no (156) |  | End date of graduate awards for the term. | `31-MAY-82`, `31-MAY-83`, `31-AUG-85` |
| 20 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### ACADEMIC_TERM_PARAMETER

Small parameter table that names the current, previous and upcoming SIS term (3 rows). Used to resolve "current term" in reports.

**Rows:** 3 &nbsp; **Columns:** 8 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `ACADEMIC_TERM_PARAMETER_term_code_idx` (TERM_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `TERM_PARAMETER`  
**Note:** Every column is unique in the 3 rows; TERM_PARAMETER is the natural key.  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 3/3 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `TERM_PARAMETER` | varchar(127) / VARCHAR | NULL / yes | PK | Name of the term parameter (SIS_CURRENT_TERM, SIS_PREVIOUS_TERM, SIS_UPCOMING_TERM). | `SIS_CURRENT_TERM`, `SIS_PREVIOUS_TERM`, `SIS_UPCOMING_TERM` |
| 2 | `TERM_INDICATOR` | varchar(127) / VARCHAR | NULL / yes |  | Term indicator: C=current, P=previous, U=upcoming. | `C`, `P`, `F` |
| 3 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). | `2025FA`, `2024SU`, `2025JA` |
| 4 | `TERM_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Readable term name (e.g. "Fall Term 2024-2025"). | `Fall Term 2024-2025`, `Summer Term 2024`, `January Term 2024-2025` |
| 5 | `TERM_START_DATE` | varchar(255) / VARCHAR | NULL / yes |  | First day of the term. | `03-SEP-24`, `10-JUN-24`, `06-JAN-25` |
| 6 | `TERM_END_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Last day of the term. | `20-DEC-24`, `20-AUG-24`, `31-JAN-25` |
| 7 | `TERM_LAST_DAY_BEFORE_NEXT_TERM` | varchar(255) / VARCHAR | NULL / yes |  | Last day before the following term starts. | `05-JAN-25`, `02-SEP-24`, `31-JAN-25` |
| 8 | `IS_CURRENT_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: the parameter points to the current term. | `Y`, `N` |

### BUILDINGS

Simple building list (legacy) with name, street address and square footage per MIT building.

**Rows:** 211 &nbsp; **Columns:** 9 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `BUILDINGS_building_key_idx` (BUILDING_KEY), `BUILDINGS_building_number_idx` (BUILDING_NUMBER)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `BUILDING_KEY`  
**Note:** BUILDING_KEY = BUILDING_NUMBER. All buildings also exist in FAC_BUILDING.  

**Foreign keys:**

* `BUILDING_KEY` → [`FAC_BUILDING`](#fac_building).`FAC_BUILDING_KEY`: 211/211 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK, FK → FAC_BUILDING.FAC_BUILDING_KEY | Building key (= building number, e.g. 14, NW32, E94). | `NW32`, `NW35`, `NW36` |
| 2 | `BUILDING_NUMBER` | varchar(127) / VARCHAR | NULL / yes | IDX, (UK) | MIT building number (e.g. 14, NW32, E94). | `NW32`, `NW35`, `NW36` |
| 3 | `BUILDING_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Building name. | `BUILDING NW32`, `Ashdown House`, `BUILDING NW36` |
| 4 | `BUILDING_STREET_ADDRESS` | varchar(127) / VARCHAR | NULL / yes |  | Street address of the building. | `230 ALBANY STREET`, `235  ALBANY ST`, `250 ALBANY STREET` |
| 5 | `BUILDING_MAILING_ADDRESS` | varchar(127) / VARCHAR | NULL / no (211) |  | Mailing address of the building. *Always NULL in this extract.* |  |
| 6 | `BLDG_GROSS_SQUARE_FOOTAGE` | int / INTEGER | NULL / yes |  | Gross area of the building (sq ft). | `30053`, `252747`, `2045` |
| 7 | `BLDG_ASSIGNABLE_SQUARE_FOOTAGE` | int / INTEGER | NULL / yes |  | Assignable area of the building (sq ft). | `18919`, `158677`, `1605` |
| 8 | `BUILDING_COUNTER` | int / INTEGER | NULL / yes |  | Constant 1; used for counting buildings. *(constant in this extract)* | `1` |
| 9 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### CIP

Classification of Instructional Programs (CIP, US Department of Education) - one row per 6-digit program code, with 2-digit category and 4-digit series titles.

**Rows:** 3,059 &nbsp; **Columns:** 9 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `CIP_program_code_idx` (PROGRAM_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `PROGRAM_CODE`  

**Referenced by:** [`CIP_WITH_VERSION`](#cip_with_version).`PROGRAM_CODE`, [`SIS_COURSE_DESCRIPTION`](#sis_course_description).`CIP_PROGRAM_CODE`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `PROGRAM_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | 6-digit CIP program code. | `010000`, `010100`, `010101` |
| 2 | `PROGRAM_TITLE` | varchar(127) / VARCHAR | NULL / no (1) |  | CIP program title. | `Agriculture, General`, `Agricultural Business and Ma…`, `Agricultural Business and Ma…` |
| 3 | `CATEGORY_CODE` | varchar(127) / VARCHAR | NULL / yes |  | 2-digit CIP category (family) code. | `1` |
| 4 | `CATEGORY_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | CIP category title. | `AGRICULTURAL/ANIMAL/PLANT/VE…`, `AGRICULTURAL BUSINESS AND PR…` |
| 5 | `FOUR_DIGIT_CODE` | varchar(127) / VARCHAR | NULL / yes |  | 4-digit CIP series code. | `0100`, `0101` |
| 6 | `FOUR_DIGIT_TITLE` | varchar(127) / VARCHAR | NULL / no (2) |  | 4-digit CIP series title. | `Agriculture, General`, `Agricultural Business and Ma…` |
| 7 | `NOTE` | varchar(127) / VARCHAR | NULL / no (628) |  | Free-text note (e.g. CIP change notes). | `(2020) No substantive changes` |
| 8 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). | `17-MAY-23`, `11-JUN-14` |
| 9 | `VERSION` | varchar(127) / VARCHAR | NULL / yes |  | CIP edition/version year (1990, 2000, 2010, 2020). | `2020`, `1990` |

### CIP_WITH_VERSION

CIP codes per CIP edition (1990/2000/2010/2020). A program code may appear in several versions.

**Rows:** 6,350 &nbsp; **Columns:** 9 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `CIP_WITH_VERSION_KEY`  
**Note:** The key is PROGRAM_CODE concatenated with VERSION (e.g. 131310 + 2000).  

**Foreign keys:**

* `PROGRAM_CODE` → [`CIP`](#cip).`PROGRAM_CODE`: 2416/2759 values (88%) found (88% match - older CIP versions contain retired codes)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `CIP_WITH_VERSION_KEY` | varchar(127) / VARCHAR | NULL / yes | PK | Key PROGRAM_CODE + VERSION. | `1313102000`, `1313112000`, `1313122000` |
| 2 | `VERSION` | varchar(127) / VARCHAR | NULL / yes |  | CIP edition/version year (1990, 2000, 2010, 2020). | `2000` |
| 3 | `PROGRAM_CODE` | varchar(127) / VARCHAR | NULL / yes | FK → CIP.PROGRAM_CODE | 6-digit CIP program code. | `131310`, `131311`, `131312` |
| 4 | `PROGRAM_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | CIP program title. | `Sales and Marketing Operatio…`, `Mathematics Teacher Education`, `Music Teacher Education` |
| 5 | `CATEGORY_CODE` | varchar(127) / VARCHAR | NULL / yes |  | 2-digit CIP category (family) code. | `13` |
| 6 | `CATEGORY_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | CIP category title. | `EDUCATION` |
| 7 | `FOUR_DIGIT_CODE` | varchar(127) / VARCHAR | NULL / yes |  | 4-digit CIP series code. | `1313` |
| 8 | `FOUR_DIGIT_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | 4-digit CIP series title. | `Teacher Education and Profes…` |
| 9 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). | `27-MAR-03` |

### CIS_COURSE_CATALOG

Course Information System (CIS) catalog snapshot: one row per subject (class) and academic year with titles, units, grading, requirement attributes, description and term offerings (older catalog years).

**Rows:** 10,000 &nbsp; **Columns:** 58 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `CIS_COURSE_CATALOG_department_code_idx` (DEPARTMENT_CODE), `CIS_COURSE_CATALOG_hgn_code_idx` (HGN_CODE), `CIS_COURSE_CATALOG_master_subject_id_idx` (MASTER_SUBJECT_ID), `CIS_COURSE_CATALOG_subject_code_idx` (SUBJECT_CODE), `CIS_COURSE_CATALOG_subject_id_idx` (SUBJECT_ID)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `ACADEMIC_YEAR, SUBJECT_ID`  
**Note:** No single-column key; (ACADEMIC_YEAR, SUBJECT_ID) is unique. Many columns are entirely NULL in this extract.  

**Foreign keys:**

* `EFFECTIVE_TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 25/25 values (100%) found
* `DEPARTMENT_CODE` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 45/47 values (96%) found
* `SUBJECT_CODE` → [`SIS_SUBJECT_CODE`](#sis_subject_code).`SUBJECT_CODE`: 41/41 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `IS_OFFERED_FALL_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: offered in the fall term. | `Y` |
| 2 | `IS_OFFERED_IAP` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: offered during IAP (January). | `Y` |
| 3 | `IS_OFFERED_SPRING_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: offered in the spring term. | `Y` |
| 4 | `IS_OFFERED_SUMMER_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: offered in the summer term. | `N` |
| 5 | `FALL_INSTRUCTORS` | varchar(127) / VARCHAR | NULL / no (2,644) |  | Instructors in the fall term. |  |
| 6 | `SPRING_INSTRUCTORS` | varchar(127) / VARCHAR | NULL / no (2,644) |  | Instructors in the spring term. |  |
| 7 | `STATUS_CHANGE` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Catalog status change note (new, renumbered, ...). *Always NULL in this extract.* |  |
| 8 | `LAST_ACTIVITY_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date of the last change of the record in the source system. | `02-SEP-01` |
| 9 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |
| 10 | `MASTER_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / no (10,000) | IDX | Master subject id (the leading subject of a joint/meets-with cluster). *Always NULL in this extract.* |  |
| 11 | `HASS_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (10,000) |  | HASS requirement attribute code (e.g. HE, HA, HS). *Always NULL in this extract.* |  |
| 12 | `HASS_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Description of the HASS attribute. *Always NULL in this extract.* |  |
| 13 | `TERM_DURATION` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Duration of the subject within the term (e.g. full term, first half). *Always NULL in this extract.* |  |
| 14 | `GLOBAL_REGIONS` | varchar(127) / VARCHAR | NULL / no (10,000) |  | World regions covered by the subject. *Always NULL in this extract.* |  |
| 15 | `GLOBAL_COUNTRIES` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Countries covered by the subject. *Always NULL in this extract.* |  |
| 16 | `ON_LINE_PAGE_NUMBER` | varchar(127) / VARCHAR | NULL / no (10,000) |  | URL of the online catalog page. *Always NULL in this extract.* |  |
| 17 | `ACADEMIC_YEAR` | varchar(127) / VARCHAR | NULL / yes | PK | Academic year (year in which the academic year ends, e.g. 2025 = 2024-2025). | `2003` |
| 18 | `SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Subject (class) number, e.g. 6.003 (subject code "." subject number). | `6.097`, `6.098`, `6.090` |
| 19 | `SUBJECT_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SIS_SUBJECT_CODE.SUBJECT_CODE | Subject code = prefix of the subject id (course number, e.g. 6, 18, 21W). | `6` |
| 20 | `SUBJECT_NUMBER` | varchar(127) / VARCHAR | NULL / yes |  | Number part of the subject id (after the dot). | `097`, `098`, `090` |
| 21 | `SOURCE_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes |  | Subject id in the source catalog. | `6.097`, `6.098`, `6.090` |
| 22 | `PRINT_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes |  | Subject id as printed in the bulletin (may include J/joint suffixes). | `6.097`, `6.098`, `6.090` |
| 23 | `IS_PRINTED_IN_BULLETIN` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: subject is printed in the MIT bulletin. | `N` |
| 24 | `DEPARTMENT_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Academic department code (e.g. 6, 18, IDS). | `6` |
| 25 | `DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / no (21) |  | Department name. | `Electrical Eng & Computer Sci` |
| 26 | `EFFECTIVE_TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | FK → ACADEMIC_TERMS_ALL.TERM_CODE | Term from which the catalog entry is effective. | `1991FA` |
| 27 | `SUBJECT_SHORT_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | Short (abbreviated) subject title. | `Spec Subj: EE & CS` |
| 28 | `SUBJECT_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | Subject title. | `Spec Subj: EE & CS` |
| 29 | `IS_VARIABLE_UNITS` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: subject has variable units (credits). | `Y` |
| 30 | `LECTURE_UNITS` | int / INTEGER | NULL / yes |  | Units (credit hours/week) for lectures. | `0` |
| 31 | `LAB_UNITS` | int / INTEGER | NULL / yes |  | Units for lab work. *(constant in this extract)* | `0` |
| 32 | `PREPARATION_UNITS` | int / INTEGER | NULL / yes |  | Units for preparation/homework. | `0` |
| 33 | `TOTAL_UNITS` | int / INTEGER | NULL / yes |  | Total units (lecture + lab + preparation). | `0` |
| 34 | `DESIGN_UNITS` | int / INTEGER | NULL / yes |  | Units of engineering design content. | `0` |
| 35 | `GRADE_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Grading type code (L=letter, P=pass/D/fail, ...). | `L`, `P` |
| 36 | `GRADE_TYPE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Description of the grading type. | `Letter graded`, `P/D/F` |
| 37 | `GRADE_RULE` | varchar(127) / VARCHAR | NULL / yes |  | Repeat rule code (R=repeatable, N=not repeatable, T/J=continuing). | `R` |
| 38 | `GRADE_RULE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Description of the repeat rule. | `Can be repeated for credit` |
| 39 | `HGN_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX | Graduate level code (U=undergraduate, G=graduate, H=high graduate, N=not for graduate credit). | `U` |
| 40 | `HGN_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Description of the HGN code. | `Undergraduate` |
| 41 | `HGN_EXCEPT` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Exception to the HGN rule. *Always NULL in this extract.* |  |
| 42 | `GIR_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (10,000) |  | General Institute Requirement satisfied by the subject (e.g. CAL1, PHY1, REST). *Always NULL in this extract.* |  |
| 43 | `GIR_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Description of the GIR attribute. *Always NULL in this extract.* |  |
| 44 | `COMM_REQ_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (9,906) |  | Communication requirement attribute (CI-H, CI-M, ...). *(constant in this extract)* |  |
| 45 | `COMM_REQ_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (9,906) |  | Description of the communication requirement attribute. *(constant in this extract)* |  |
| 46 | `TUITION_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (9,507) |  | Tuition attribute (special tuition rules). |  |
| 47 | `TUITION_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (9,507) |  | Description of the tuition attribute. |  |
| 48 | `WRITE_REQ_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (9,991) |  | Writing requirement attribute. *(constant in this extract)* |  |
| 49 | `WRITE_REQ_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (9,991) |  | Description of the writing requirement attribute. *(constant in this extract)* |  |
| 50 | `SUPERVISOR_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (9,147) |  | Supervision attribute (e.g. thesis/research subjects). |  |
| 51 | `SUPERVISOR_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (9,147) |  | Description of the supervisor attribute. |  |
| 52 | `PREREQUISITES` | varchar(127) / VARCHAR | NULL / no (5,027) |  | Prerequisites (free text / subject list). |  |
| 53 | `SUBJECT_DESCRIPTION` | varchar(127) / VARCHAR | NULL / no (3,045) |  | Catalog description of the subject. |  |
| 54 | `JOINT_SUBJECTS` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Subjects jointly offered with this one. *Always NULL in this extract.* |  |
| 55 | `SCHOOL_WIDE_ELECTIVES` | varchar(127) / VARCHAR | NULL / no (10,000) |  | School-wide elective subjects list. *Always NULL in this extract.* |  |
| 56 | `MEETS_WITH_SUBJECTS` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Subjects that meet together with this one. *Always NULL in this extract.* |  |
| 57 | `EQUIVALENT_SUBJECTS` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Equivalent subjects (credit cannot be received for both). *Always NULL in this extract.* |  |
| 58 | `IS_OFFERED_THIS_YEAR` | varchar(127) / VARCHAR | NULL / no (726) |  | Y/N flag: offered in the academic year. | `Y` |

### CIS_HASS_ATTRIBUTE

Lookup of HASS (Humanities, Arts and Social Sciences) requirement attributes with form/bulletin labels and icon information.

**Rows:** 17 &nbsp; **Columns:** 11 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `CIS_HASS_ATTRIBUTE_hass_attribute_idx` (HASS_ATTRIBUTE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `HASS_ATTRIBUTE, CIS_ATTRIBUTE_GROUP`  
**Note:** HASS_ATTRIBUTE alone is not unique (16 values / 17 rows).  

**Referenced by:** [`COURSE_CATALOG_SUBJECT_OFFERED`](#course_catalog_subject_offered).`HASS_ATTRIBUTE`, [`DRUPAL_COURSE_CATALOG`](#drupal_course_catalog).`HASS_ATTRIBUTE`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `HASS_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | HASS attribute code (e.g. HE, HA, HS2). | `HE`, `HS2`, `HD1` |
| 2 | `DESCRIPTION_ON_FORM` | varchar(127) / VARCHAR | NULL / yes |  | Attribute label used on forms. | `HASS Elective`, `1/2 HASS Social Sciences`, `HASS-D, Category 1` |
| 3 | `DESCRIPTION_IN_BULLETIN` | varchar(127) / VARCHAR | NULL / yes |  | Attribute label used in the bulletin. | `HASS-E`, `HASS-S/2`, `HASS-D 1` |
| 4 | `CIS_ATTRIBUTE_GROUP` | varchar(127) / VARCHAR | NULL / yes | PK | CIS attribute group (H = HASS). | `H`, `G` |
| 5 | `CIS_ATTRIBUTE_GROUP_NOTE` | varchar(127) / VARCHAR | NULL / yes |  | Note on the attribute group and its validity. | `HASS_ATTRIBUTE, for students…`, `GIR_ATTRIBUTE, for students …` |
| 6 | `ICON_GIF_NAME` | varchar(127) / VARCHAR | NULL / no (3) |  | File name of the icon shown in the catalog. | `hassT.gif`, `hass1.gif`, `hass2.gif` |
| 7 | `ICON_HEIGHT` | varchar(127) / VARCHAR | NULL / no (3) |  | Icon height in pixels. *(constant in this extract)* | `16` |
| 8 | `ICON_WIDTH` | varchar(127) / VARCHAR | NULL / no (3) |  | Icon width in pixels. | `16` |
| 9 | `LAST_ACTIVITY_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date of the last change of the record in the source system. | `05-MAR-10`, `22-FEB-12` |
| 10 | `LAST_UPDATE_USER` | varchar(127) / VARCHAR | NULL / yes |  | User who last updated the record. *(constant in this extract)* | `PETECHOI` |
| 11 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### COURSE_CATALOG_SUBJECT_OFFERED

Course catalog joined with subject offerings: one row per subject, academic year, term and section, including catalog attributes, instructors, meeting time and place.

**Rows:** 10,000 &nbsp; **Columns:** 69 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `COURSE_CATALOG_SUBJECT_OFFERED_department_code_idx` (DEPARTMENT_CODE), `COURSE_CATALOG_SUBJECT_OFFERED_effective_term_code_idx` (EFFECTIVE_TERM_CODE), `COURSE_CATALOG_SUBJECT_OFFERED_hass_attribute_idx` (HASS_ATTRIBUTE), `COURSE_CATALOG_SUBJECT_OFFERED_hgn_code_idx` (HGN_CODE), `COURSE_CATALOG_SUBJECT_OFFERED_master_subject_id_idx` (MASTER_SUBJECT_ID), `COURSE_CATALOG_SUBJECT_OFFERED_meet_place_idx` (MEET_PLACE), `COURSE_CATALOG_SUBJECT_OFFERED_responsible_faculty_mit_id_idx` (RESPONSIBLE_FACULTY_MIT_ID), `COURSE_CATALOG_SUBJECT_OFFERED_section_id_idx` (SECTION_ID), `COURSE_CATALOG_SUBJECT_OFFERED_subject_code_idx` (SUBJECT_CODE), `COURSE_CATALOG_SUBJECT_OFFERED_subject_id_idx` (SUBJECT_ID), `COURSE_CATALOG_SUBJECT_OFFERED_term_code_idx` (TERM_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `ACADEMIC_YEAR, SUBJECT_ID, TERM_CODE, SECTION_ID`  
**Note:** Combination is unique, but TERM_CODE/SECTION_ID are NULL for 1,079 catalog-only rows, so it is only a candidate key.  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 95/95 values (100%) found
* `EFFECTIVE_TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 50/50 values (100%) found
* `DEPARTMENT_CODE` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 55/60 values (92%) found
* `SUBJECT_CODE` → [`SIS_SUBJECT_CODE`](#sis_subject_code).`SUBJECT_CODE`: 51/55 values (93%) found
* `GIR_ATTRIBUTE` → [`SUBJECT_ATTRIBUTE`](#subject_attribute).`SUBJECT_ATTRIBUTE_CODE`: 17/17 values (100%) found
* `HASS_ATTRIBUTE` → [`CIS_HASS_ATTRIBUTE`](#cis_hass_attribute).`HASS_ATTRIBUTE`: 5/5 values (100%) found (logical reference (target not unique))
* `RESPONSIBLE_FACULTY_MIT_ID` → [`EMPLOYEE_DIRECTORY`](#employee_directory).`MIT_ID`: 1370/2418 values (57%) found (person reference; only ~50% match because the directory extract is partial)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `ACADEMIC_YEAR` | varchar(127) / VARCHAR | NULL / yes | PK | Academic year (year in which the academic year ends, e.g. 2025 = 2024-2025). | `2016`, `2013`, `2008` |
| 2 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / no (1,079) | IDX, PK, FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). | `2016FA`, `2013SP`, `2008FA` |
| 3 | `SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Subject (class) number, e.g. 6.003 (subject code "." subject number). | `6.003`, `6.981`, `5.07` |
| 4 | `SUBJECT_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SIS_SUBJECT_CODE.SUBJECT_CODE | Subject code = prefix of the subject id (course number, e.g. 6, 18, 21W). | `6`, `5`, `EC` |
| 5 | `SUBJECT_NUMBER` | varchar(127) / VARCHAR | NULL / yes |  | Number part of the subject id (after the dot). | `003`, `981`, `07` |
| 6 | `SOURCE_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes |  | Subject id in the source catalog. | `6.003`, `6.981`, `5.07` |
| 7 | `PRINT_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes |  | Subject id as printed in the bulletin (may include J/joint suffixes). | `6.003`, `6.981`, `5.07` |
| 8 | `IS_PRINTED_IN_BULLETIN` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: subject is printed in the MIT bulletin. | `Y` |
| 9 | `DEPARTMENT_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Academic department code (e.g. 6, 18, IDS). | `6`, `5`, `EC` |
| 10 | `DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / no (22) |  | Department name. | `Electrical Eng & Computer Sci`, `Chemistry`, `Edgerton Center` |
| 11 | `EFFECTIVE_TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → ACADEMIC_TERMS_ALL.TERM_CODE | Term from which the catalog entry is effective. | `2016FA`, `2013FA`, `2008FA` |
| 12 | `SUBJECT_SHORT_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | Short (abbreviated) subject title. | `Signals and Systems`, `Teaching Elec Engr & Comp Sci`, `Biological Chemistry` |
| 13 | `SUBJECT_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | Subject title. | `Signals and Systems`, `Teaching Electrical Engineer…`, `Biological Chemistry I` |
| 14 | `IS_VARIABLE_UNITS` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: subject has variable units (credits). | `N`, `Y` |
| 15 | `LECTURE_UNITS` | int / INTEGER | NULL / yes |  | Units (credit hours/week) for lectures. | `5`, `0`, `4` |
| 16 | `LAB_UNITS` | int / INTEGER | NULL / yes |  | Units for lab work. | `0` |
| 17 | `PREPARATION_UNITS` | int / INTEGER | NULL / yes |  | Units for preparation/homework. | `7`, `0`, `8` |
| 18 | `TOTAL_UNITS` | int / INTEGER | NULL / yes |  | Total units (lecture + lab + preparation). | `12`, `0`, `6` |
| 19 | `DESIGN_UNITS` | int / INTEGER | NULL / yes |  | Units of engineering design content. | `4`, `0` |
| 20 | `GRADE_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Grading type code (L=letter, P=pass/D/fail, ...). | `L`, `P` |
| 21 | `GRADE_TYPE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Description of the grading type. | `Letter graded`, `P/D/F` |
| 22 | `GRADE_RULE` | varchar(127) / VARCHAR | NULL / yes |  | Repeat rule code (R=repeatable, N=not repeatable, T/J=continuing). | `N`, `R` |
| 23 | `GRADE_RULE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Description of the repeat rule. | `Not repeatable for credit`, `Can be repeated for credit` |
| 24 | `HGN_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX | Graduate level code (U=undergraduate, G=graduate, H=high graduate, N=not for graduate credit). | `U`, `G`, `H` |
| 25 | `HGN_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Description of the HGN code. | `Undergraduate`, `Graduate`, `High Graduate` |
| 26 | `HGN_EXCEPT` | varchar(127) / VARCHAR | NULL / no (9,975) |  | Exception to the HGN rule. |  |
| 27 | `GIR_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (8,298) | FK → SUBJECT_ATTRIBUTE.SUBJECT_ATTRIBUTE_CODE | General Institute Requirement satisfied by the subject (e.g. CAL1, PHY1, REST). | `REST` |
| 28 | `GIR_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (8,298) |  | Description of the GIR attribute. | `Rest Elec in Sci & Tech` |
| 29 | `COMM_REQ_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (9,147) |  | Communication requirement attribute (CI-H, CI-M, ...). |  |
| 30 | `COMM_REQ_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (9,147) |  | Description of the communication requirement attribute. |  |
| 31 | `TUITION_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (9,614) |  | Tuition attribute (special tuition rules). |  |
| 32 | `TUITION_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (9,614) |  | Description of the tuition attribute. |  |
| 33 | `WRITE_REQ_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (9,993) |  | Writing requirement attribute. |  |
| 34 | `WRITE_REQ_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (9,993) |  | Description of the writing requirement attribute. |  |
| 35 | `SUPERVISOR_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (9,393) |  | Supervision attribute (e.g. thesis/research subjects). |  |
| 36 | `SUPERVISOR_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (9,393) |  | Description of the supervisor attribute. |  |
| 37 | `PREREQUISITES` | varchar(127) / VARCHAR | NULL / no (3,125) |  | Prerequisites (free text / subject list). | `GIR:PHY2, 18.03`, `5.12`, `1.260, 15.760, or 15.761` |
| 38 | `SUBJECT_DESCRIPTION` | varchar(127) / VARCHAR | NULL / no (476) |  | Catalog description of the subject. | `Presents the fundamentals of…`, `For Teaching Assistants in E…`, `Chemical and physical proper…` |
| 39 | `JOINT_SUBJECTS` | varchar(127) / VARCHAR | NULL / no (8,169) |  | Subjects jointly offered with this one. | `1.274J, ESD.268J` |
| 40 | `SCHOOL_WIDE_ELECTIVES` | varchar(127) / VARCHAR | NULL / no (9,843) |  | School-wide elective subjects list. |  |
| 41 | `MEETS_WITH_SUBJECTS` | varchar(127) / VARCHAR | NULL / no (8,304) |  | Subjects that meet together with this one. |  |
| 42 | `EQUIVALENT_SUBJECTS` | varchar(127) / VARCHAR | NULL / no (9,179) |  | Equivalent subjects (credit cannot be received for both). | `7.05` |
| 43 | `IS_OFFERED_THIS_YEAR` | varchar(127) / VARCHAR | NULL / no (131) |  | Y/N flag: offered in the academic year. | `Y`, `N` |
| 44 | `IS_OFFERED_FALL_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: offered in the fall term. | `Y`, `N` |
| 45 | `IS_OFFERED_IAP` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: offered during IAP (January). | `N`, `Y` |
| 46 | `IS_OFFERED_SPRING_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: offered in the spring term. | `Y`, `N` |
| 47 | `IS_OFFERED_SUMMER_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: offered in the summer term. | `N` |
| 48 | `FALL_INSTRUCTORS` | varchar(127) / VARCHAR | NULL / no (471) |  | Instructors in the fall term. | `E. M. Harper, M. F. Hebert, …`, `H. W. Thompson, S. Richardson`, `M. K. Newman, F. L. Doherty` |
| 49 | `SPRING_INSTRUCTORS` | varchar(127) / VARCHAR | NULL / no (471) |  | Instructors in the spring term. | `E. M. Harper, M. F. Hebert, …`, `H. W. Thompson, S. Richardson`, `M. K. Newman, F. L. Doherty` |
| 50 | `STATUS_CHANGE` | varchar(127) / VARCHAR | NULL / no (9,150) |  | Catalog status change note (new, renumbered, ...). |  |
| 51 | `LAST_ACTIVITY_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date of the last change of the record in the source system. | `12-MAR-15`, `28-DEC-11`, `14-MAR-08` |
| 52 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |
| 53 | `MASTER_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / no (2,849) | IDX | Master subject id (the leading subject of a joint/meets-with cluster). | `6.003`, `6.981`, `EC.S11` |
| 54 | `HASS_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (8,972) | IDX, FK → CIS_HASS_ATTRIBUTE.HASS_ATTRIBUTE | HASS requirement attribute code (e.g. HE, HA, HS). |  |
| 55 | `HASS_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (8,972) |  | Description of the HASS attribute. |  |
| 56 | `TERM_DURATION` | varchar(127) / VARCHAR | NULL / no (2,849) |  | Duration of the subject within the term (e.g. full term, first half). | `Full Term Subject` |
| 57 | `GLOBAL_REGIONS` | varchar(127) / VARCHAR | NULL / no (9,767) |  | World regions covered by the subject. |  |
| 58 | `GLOBAL_COUNTRIES` | varchar(127) / VARCHAR | NULL / no (9,890) |  | Countries covered by the subject. |  |
| 59 | `ON_LINE_PAGE_NUMBER` | varchar(127) / VARCHAR | NULL / no (2,885) |  | URL of the online catalog page. | `http://student.mit.edu/catal…`, `http://student.mit.edu/catal…`, `http://student.mit.edu/catal…` |
| 60 | `SECTION_ID` | varchar(127) / VARCHAR | NULL / no (1,079) | IDX, PK | Section id (L01 lecture, R01 recitation, B01 lab, 000 master...). | `R02`, `000`, `R08` |
| 61 | `IS_MASTER_SECTION` | varchar(127) / VARCHAR | NULL / no (1,079) |  | Y/N flag: master section. | `N`, `Y` |
| 62 | `IS_LECTURE_SECTION` | varchar(127) / VARCHAR | NULL / no (1,079) |  | Y/N flag: lecture section. | `N`, `Y` |
| 63 | `IS_LAB_SECTION` | varchar(127) / VARCHAR | NULL / no (1,079) |  | Y/N flag: lab section. | `N` |
| 64 | `IS_RECITATION_SECTION` | varchar(127) / VARCHAR | NULL / no (1,079) |  | Y/N flag: recitation section. | `Y`, `N` |
| 65 | `IS_DESIGN_SECTION` | varchar(127) / VARCHAR | NULL / no (1,079) |  | Y/N flag: design section. | `N` |
| 66 | `RESPONSIBLE_FACULTY_NAME` | varchar(127) / VARCHAR | NULL / no (1,741) |  | Name of the responsible faculty member ("Last, First"). | `Garcia, Elsa`, `Wilkinson, Eugene`, `Mooney, Willie` |
| 67 | `RESPONSIBLE_FACULTY_MIT_ID` | varchar(127) / VARCHAR | NULL / no (1,741) | IDX, FK → EMPLOYEE_DIRECTORY.MIT_ID | MIT id of the responsible faculty member. | `973693077`, `948514636`, `957437482` |
| 68 | `MEET_TIME` | varchar(127) / VARCHAR | NULL / no (5,369) |  | Meeting days/time (e.g. MWF11, TR1-2.30). | `WF11`, `R12`, `MW8.30-10 (BEGINS MARCH 31)` |
| 69 | `MEET_PLACE` | varchar(127) / VARCHAR | NULL / no (5,526) | IDX | Meeting room (building-room) or location text. | `26-247D`, `26-379G`, `E51-350` |

### DRUPAL_COURSE_CATALOG

Course catalog feed for the Drupal web site: catalog data per subject and academic year plus aggregated (comma-separated) section, instructor and meeting information of the offering term (SO_* columns).

**Rows:** 10,000 &nbsp; **Columns:** 72 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `ACADEMIC_YEAR, SUBJECT_ID, SO_TERM_CODE` *(candidate key; not fully unique in the data)*  
**Note:** No unique key: (ACADEMIC_YEAR, SUBJECT_ID, SO_TERM_CODE) has 3 duplicates in 10,000 rows.  

**Foreign keys:**

* `EFFECTIVE_TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 43/43 values (100%) found
* `SO_TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 95/95 values (100%) found
* `DEPARTMENT_CODE` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 9/9 values (100%) found
* `SUBJECT_CODE` → [`SIS_SUBJECT_CODE`](#sis_subject_code).`SUBJECT_CODE`: 9/9 values (100%) found
* `GIR_ATTRIBUTE` → [`SUBJECT_ATTRIBUTE`](#subject_attribute).`SUBJECT_ATTRIBUTE_CODE`: 8/8 values (100%) found
* `HASS_ATTRIBUTE` → [`CIS_HASS_ATTRIBUTE`](#cis_hass_attribute).`HASS_ATTRIBUTE`: 3/3 values (100%) found (logical reference (target not unique))
* `RESPONSIBLE_FACULTY_MIT_ID` → [`EMPLOYEE_DIRECTORY`](#employee_directory).`MIT_ID`: 124/1551 values (8%) found (person reference; only ~50% match because the directory extract is partial)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `ACADEMIC_YEAR` | varchar(127) / VARCHAR | NULL / yes | PK* | Academic year (year in which the academic year ends, e.g. 2025 = 2024-2025). | `2003`, `2004`, `2005` |
| 2 | `SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | PK* | Subject (class) number, e.g. 6.003 (subject code "." subject number). | `1.00` |
| 3 | `SUBJECT_CODE` | varchar(127) / VARCHAR | NULL / yes | FK → SIS_SUBJECT_CODE.SUBJECT_CODE | Subject code = prefix of the subject id (course number, e.g. 6, 18, 21W). | `1` |
| 4 | `SUBJECT_NUMBER` | varchar(127) / VARCHAR | NULL / yes |  | Number part of the subject id (after the dot). | `00` |
| 5 | `SOURCE_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes |  | Subject id in the source catalog. | `1.00` |
| 6 | `PRINT_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes |  | Subject id as printed in the bulletin (may include J/joint suffixes). | `1.00` |
| 7 | `IS_PRINTED_IN_BULLETIN` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: subject is printed in the MIT bulletin. | `Y` |
| 8 | `DEPARTMENT_CODE` | varchar(127) / VARCHAR | NULL / yes | FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Academic department code (e.g. 6, 18, IDS). | `1` |
| 9 | `DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Department name. | `Civil and Environmental Eng` |
| 10 | `EFFECTIVE_TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | FK → ACADEMIC_TERMS_ALL.TERM_CODE | Term from which the catalog entry is effective. | `2003FA`, `2004FA`, `2005FA` |
| 11 | `SUBJECT_SHORT_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | Short (abbreviated) subject title. | `Computers & Engin Prob Solving` |
| 12 | `SUBJECT_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | Subject title. | `Introduction to Computers an…` |
| 13 | `IS_VARIABLE_UNITS` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: subject has variable units (credits). | `N` |
| 14 | `LECTURE_UNITS` | int / INTEGER | NULL / yes |  | Units (credit hours/week) for lectures. | `5` |
| 15 | `LAB_UNITS` | int / INTEGER | NULL / yes |  | Units for lab work. | `1` |
| 16 | `PREPARATION_UNITS` | int / INTEGER | NULL / yes |  | Units for preparation/homework. | `6` |
| 17 | `TOTAL_UNITS` | int / INTEGER | NULL / yes |  | Total units (lecture + lab + preparation). | `12` |
| 18 | `DESIGN_UNITS` | int / INTEGER | NULL / yes |  | Units of engineering design content. | `3`, `0` |
| 19 | `GRADE_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Grading type code (L=letter, P=pass/D/fail, ...). | `L` |
| 20 | `GRADE_TYPE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Description of the grading type. | `Letter graded` |
| 21 | `GRADE_RULE` | varchar(127) / VARCHAR | NULL / yes |  | Repeat rule code (R=repeatable, N=not repeatable, T/J=continuing). | `N` |
| 22 | `GRADE_RULE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Description of the repeat rule. | `Not repeatable for credit` |
| 23 | `HGN_CODE` | varchar(127) / VARCHAR | NULL / yes |  | Graduate level code (U=undergraduate, G=graduate, H=high graduate, N=not for graduate credit). | `U` |
| 24 | `HGN_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Description of the HGN code. | `Undergraduate` |
| 25 | `HGN_EXCEPT` | varchar(127) / VARCHAR | NULL / no (9,999) |  | Exception to the HGN rule. *(constant in this extract)* |  |
| 26 | `GIR_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (8,801) | FK → SUBJECT_ATTRIBUTE.SUBJECT_ATTRIBUTE_CODE | General Institute Requirement satisfied by the subject (e.g. CAL1, PHY1, REST). | `REST` |
| 27 | `GIR_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (8,801) |  | Description of the GIR attribute. | `Rest Elec in Sci & Tech` |
| 28 | `COMM_REQ_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (9,479) |  | Communication requirement attribute (CI-H, CI-M, ...). |  |
| 29 | `COMM_REQ_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (9,479) |  | Description of the communication requirement attribute. |  |
| 30 | `TUITION_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (9,219) |  | Tuition attribute (special tuition rules). |  |
| 31 | `TUITION_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (9,219) |  | Description of the tuition attribute. |  |
| 32 | `WRITE_REQ_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Writing requirement attribute. *Always NULL in this extract.* |  |
| 33 | `WRITE_REQ_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Description of the writing requirement attribute. *Always NULL in this extract.* |  |
| 34 | `SUPERVISOR_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (9,089) |  | Supervision attribute (e.g. thesis/research subjects). |  |
| 35 | `SUPERVISOR_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (9,089) |  | Description of the supervisor attribute. |  |
| 36 | `PREREQUISITES` | varchar(127) / VARCHAR | NULL / no (2,163) |  | Prerequisites (free text / subject list). | `18.01` |
| 37 | `SUBJECT_DESCRIPTION` | varchar(127) / VARCHAR | NULL / no (588) |  | Catalog description of the subject. | `Fundamental software develop…` |
| 38 | `JOINT_SUBJECTS` | varchar(127) / VARCHAR | NULL / no (7,638) |  | Subjects jointly offered with this one. |  |
| 39 | `SCHOOL_WIDE_ELECTIVES` | varchar(127) / VARCHAR | NULL / no (9,879) |  | School-wide elective subjects list. |  |
| 40 | `MEETS_WITH_SUBJECTS` | varchar(127) / VARCHAR | NULL / no (8,184) |  | Subjects that meet together with this one. | `1.001` |
| 41 | `EQUIVALENT_SUBJECTS` | varchar(127) / VARCHAR | NULL / no (9,644) |  | Equivalent subjects (credit cannot be received for both). |  |
| 42 | `IS_OFFERED_THIS_YEAR` | varchar(127) / VARCHAR | NULL / no (160) |  | Y/N flag: offered in the academic year. | `Y` |
| 43 | `IS_OFFERED_FALL_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: offered in the fall term. | `Y` |
| 44 | `IS_OFFERED_IAP` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: offered during IAP (January). | `N` |
| 45 | `IS_OFFERED_SPRING_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: offered in the spring term. | `Y` |
| 46 | `IS_OFFERED_SUMMER_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: offered in the summer term. | `N` |
| 47 | `FALL_INSTRUCTORS` | varchar(127) / VARCHAR | NULL / no (499) |  | Instructors in the fall term. | `E. H. Solis, S. L. Carter` |
| 48 | `SPRING_INSTRUCTORS` | varchar(127) / VARCHAR | NULL / no (499) |  | Instructors in the spring term. | `I. S. Bowman, A. H. Olsen`, `I. S. Bowman, Staff` |
| 49 | `STATUS_CHANGE` | varchar(127) / VARCHAR | NULL / no (9,471) |  | Catalog status change note (new, renumbered, ...). |  |
| 50 | `LAST_ACTIVITY_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date of the last change of the record in the source system. | `05-APR-02`, `19-DEC-02`, `26-MAR-04` |
| 51 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |
| 52 | `MASTER_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / no (3,628) |  | Master subject id (the leading subject of a joint/meets-with cluster). |  |
| 53 | `HASS_ATTRIBUTE` | varchar(127) / VARCHAR | NULL / no (9,902) | FK → CIS_HASS_ATTRIBUTE.HASS_ATTRIBUTE | HASS requirement attribute code (e.g. HE, HA, HS). |  |
| 54 | `HASS_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / no (9,902) |  | Description of the HASS attribute. |  |
| 55 | `TERM_DURATION` | varchar(127) / VARCHAR | NULL / no (3,628) |  | Duration of the subject within the term (e.g. full term, first half). |  |
| 56 | `GLOBAL_REGIONS` | varchar(127) / VARCHAR | NULL / no (9,999) |  | World regions covered by the subject. *(constant in this extract)* |  |
| 57 | `GLOBAL_COUNTRIES` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Countries covered by the subject. *Always NULL in this extract.* |  |
| 58 | `ON_LINE_PAGE_NUMBER` | varchar(127) / VARCHAR | NULL / no (3,633) |  | URL of the online catalog page. |  |
| 59 | `SO_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes |  | Subject id of the subject offering. | `1.00` |
| 60 | `SO_TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | PK*, FK → ACADEMIC_TERMS_ALL.TERM_CODE | Term code of the subject offering. | `2003FA`, `2003SP`, `2004FA` |
| 61 | `SO_TERM_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Term description of the subject offering. | `Fall Term 2002-2003`, `Spring Term 2002-2003`, `Fall Term 2003-2004` |
| 62 | `SO_CLUSTER_TYPE` | varchar(127) / VARCHAR | NULL / no (6,267) |  | Cluster type of the subject offering (J/M/S). | `M` |
| 63 | `SECTION_ID` | varchar(127) / VARCHAR | NULL / yes |  | Comma-separated list of section ids of the offering. | `R01,L01,000`, `R01,L02,000,L01`, `L01,R01,000` |
| 64 | `IS_MASTER_SECTION` | varchar(127) / VARCHAR | NULL / yes |  | Comma-separated Y/N flags (one per section): master section. | `N,Y,N`, `N,N,Y,N`, `N,N,Y` |
| 65 | `IS_LECTURE_SECTION` | varchar(127) / VARCHAR | NULL / yes |  | Comma-separated Y/N flags (one per section): lecture section. | `N,Y,N`, `N,Y,N,Y`, `Y,N,N` |
| 66 | `IS_LAB_SECTION` | varchar(127) / VARCHAR | NULL / yes |  | Comma-separated Y/N flags (one per section): lab section. | `N,N,N`, `N,N,N,N`, `N,N,N,N,N,N,N,N,N,N,N,N,N,N,…` |
| 67 | `IS_RECITATION_SECTION` | varchar(127) / VARCHAR | NULL / yes |  | Comma-separated Y/N flags (one per section): recitation section. | `Y,N,N`, `Y,N,N,N`, `N,N,Y` |
| 68 | `IS_DESIGN_SECTION` | varchar(127) / VARCHAR | NULL / yes |  | Comma-separated Y/N flags (one per section): design section. | `N,N,N`, `N,N,N,N`, `N,N,N,N,N,N,N,N,N,N,N,N,N,N,…` |
| 69 | `RESPONSIBLE_FACULTY_NAME` | varchar(127) / VARCHAR | NULL / no (813) |  | Comma-separated responsible faculty names (per section). | `Lewis, Gianluca,Lewis, Gianl…`, `Mejia, Zaara,Mejia, Zaara,Me…`, `Mejia, Zaara,Mejia, Zaara,Me…` |
| 70 | `RESPONSIBLE_FACULTY_MIT_ID` | varchar(127) / VARCHAR | NULL / no (813) | FK → EMPLOYEE_DIRECTORY.MIT_ID | Comma-separated MIT ids of responsible faculty (per section). | `966563203,966563203,966563203`, `983243659,983243659,98324365…`, `983243659,983243659,983243659` |
| 71 | `MEET_TIME` | varchar(127) / VARCHAR | NULL / no (2,952) |  | Comma-separated meeting times (per section). | `*TO BE ARRANGED,TRF11-12.30`, `*TO BE ARRANGED,MWF9.30-11,M…`, `TRF11-12.30,*TO BE ARRANGED` |
| 72 | `MEET_PLACE` | varchar(127) / VARCHAR | NULL / no (3,056) |  | Comma-separated meeting places (per section). | `3-250`, `3-250,3-250`, `10-240` |

### DRUPAL_EMPLOYEE_DIRECTORY

Employee directory feed for the Drupal web site: name, employee group/type, office, phone, HR org unit and e-mail per employee.

**Rows:** 10,000 &nbsp; **Columns:** 18 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `MIT_ID`  

**Foreign keys:**

* `HR_ORG_UNIT_ID` → [`HR_ORG_UNIT_NEW`](#hr_org_unit_new).`HR_ORG_UNIT_ID`: 324/324 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `MIT_ID` | varchar(127) / VARCHAR | NULL / yes | PK | MIT person identifier (9 digits). | `982195488`, `947325554`, `970599656` |
| 2 | `LAST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Last name. | `Estes`, `Brooks`, `Ford` |
| 3 | `FIRST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | First name. | `Mathew`, `Inaya`, `Alec` |
| 4 | `MIDDLE_NAME` | varchar(127) / VARCHAR | NULL / no (5,220) |  | Middle name / initial. | `G` |
| 5 | `FULL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Full name ("Last, First M."). | `Estes, Mathew`, `Brooks, Inaya`, `Ford, Alec G.` |
| 6 | `EMPLOYEE_GROUP` | varchar(127) / VARCHAR | NULL / yes |  | Employee group (Exempt, Non-Exempt, ...). | `Exempt`, `Non-Exempt` |
| 7 | `EMPLOYEE_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Employee type (Faculty, Support Staff, Student, ...). | `Other Academic Group`, `Support Staff`, `Admin Staff` |
| 8 | `HAS_ADDL_APPOINTMENT` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: person has an additional appointment. | `N` |
| 9 | `HAS_DUAL_APPOINTMENT` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: person has a dual appointment. | `N` |
| 10 | `OFFICE_LOCATION` | varchar(127) / VARCHAR | NULL / no (1,050) |  | Office room (building-room). | `7-390`, `W20-505E`, `LL-V-156E` |
| 11 | `OFFICE_PHONE` | varchar(127) / VARCHAR | NULL / no (1,832) |  | Office phone number. | `2411554935`, `8886771390`, `4999687750` |
| 12 | `HR_ORG_UNIT_ID` | varchar(127) / VARCHAR | NULL / yes | FK → HR_ORG_UNIT_NEW.HR_ORG_UNIT_ID | HR organizational unit id (8 digits). | `10000270`, `10000324`, `10005260` |
| 13 | `HR_ORG_UNIT_TITLE` | varchar(127) / VARCHAR | NULL / no (15) |  | Name of the HR org unit. | `Architecture`, `Mechanical Engineering`, `Violence Prevention and Resp…` |
| 14 | `DIRECTORY_TITLE` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Title shown in the directory. *Always NULL in this extract.* |  |
| 15 | `PRIMARY_TITLE` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Primary job title. *Always NULL in this extract.* |  |
| 16 | `EMAIL_ADDRESS` | varchar(127) / VARCHAR | NULL / no (275) |  | E-mail address. | `mathewe@worker.com`, `inayab@worker.com`, `alecf@worker.com` |
| 17 | `PERSONAL_URL` | varchar(127) / VARCHAR | NULL / no (9,995) |  | Personal web page URL. |  |
| 18 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### EMPLOYEE_DIRECTORY

Public employee directory: names (including preferred and uppercase search variants), office, phone, department, Kerberos name and e-mail per employee.

**Rows:** 10,000 &nbsp; **Columns:** 24 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `EMPLOYEE_DIRECTORY_krb_name_idx` (KRB_NAME), `EMPLOYEE_DIRECTORY_mit_id_idx` (MIT_ID), `EMPLOYEE_DIRECTORY_office_location_idx` (OFFICE_LOCATION)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `MIT_ID`  

**Foreign keys:**

* `DEPARTMENT_NUMBER` → [`HR_ORG_UNIT`](#hr_org_unit).`HR_DEPARTMENT_CODE_OLD`: 312/312 values (100%) found (logical reference (old HR department number))

**Referenced by:** [`COURSE_CATALOG_SUBJECT_OFFERED`](#course_catalog_subject_offered).`RESPONSIBLE_FACULTY_MIT_ID`, [`DRUPAL_COURSE_CATALOG`](#drupal_course_catalog).`RESPONSIBLE_FACULTY_MIT_ID`, [`LIBRARY_SUBJECT_OFFERED`](#library_subject_offered).`RESPONSIBLE_FACULTY_MIT_ID`, [`MOIRA_LIST_DETAIL`](#moira_list_detail).`MOIRA_LIST_MEMBER_MIT_ID`, [`SPACE_SUPERVISOR_USAGE`](#space_supervisor_usage).`MIT_ID`, [`SUBJECT_OFFERED`](#subject_offered).`RESPONSIBLE_FACULTY_MIT_ID`, [`SUBJECT_OFFERED_SUMMARY`](#subject_offered_summary).`RESPONSIBLE_FACULTY_MIT_ID`, [`TIP_SUBJECT_OFFERED`](#tip_subject_offered).`RESPONSIBLE_FACULTY_MIT_ID`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `MIT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | MIT person identifier (9 digits). | `910047618`, `947785595`, `986590375` |
| 2 | `LAST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Last name. | `Austin`, `Hopkins`, `Bell` |
| 3 | `FIRST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | First name. | `Sasha`, `Jamal`, `Mahir` |
| 4 | `MIDDLE_NAME` | varchar(127) / VARCHAR | NULL / no (3,596) |  | Middle name / initial. | `C` |
| 5 | `FULL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Full name ("Last, First M."). | `Austin, Sasha`, `Hopkins, Jamal C.`, `Bell, Mahir` |
| 6 | `DIRECTORY_FULL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Full name as shown in the directory. | `Austin, Sasha`, `Hopkins, Jamal C.`, `Bell, Mahir` |
| 7 | `OFFICE_LOCATION` | varchar(127) / VARCHAR | NULL / no (233) | IDX | Office room (building-room). | `76-582`, `W98-299A`, `LL-D-382` |
| 8 | `OFFICE_PHONE` | varchar(127) / VARCHAR | NULL / no (540) |  | Office phone number. | `1593468096`, `8028104479`, `285881157` |
| 9 | `DIRECTORY_TITLE` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Title shown in the directory. *Always NULL in this extract.* |  |
| 10 | `PRIMARY_TITLE` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Primary job title. *Always NULL in this extract.* |  |
| 11 | `DEPARTMENT_NUMBER` | varchar(127) / VARCHAR | NULL / no (1) | FK → HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD | HR department number (old HR department code). | `402000`, `871060`, `310000` |
| 12 | `DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Department name. | `David H Koch Institute for I…`, `Alumni Association Alumni Re…`, `Lincoln Laboratory` |
| 13 | `KRB_NAME` | varchar(127) / VARCHAR | NULL / yes | IDX | Kerberos user name (MIT login). | `sashaa`, `jh3`, `mahirb` |
| 14 | `KRB_NAME_UPPERCASE` | varchar(127) / VARCHAR | NULL / yes |  | Kerberos user name in uppercase. | `SASHAA`, `JH3`, `MAHIRB` |
| 15 | `EMAIL_ADDRESS` | varchar(127) / VARCHAR | NULL / no (97) |  | E-mail address. | `sashaa@worker.com`, `jh3@worker.com`, `mahirb@gmail.business.com` |
| 16 | `PERSONAL_URL` | varchar(127) / VARCHAR | NULL / no (8,628) |  | Personal web page URL. |  |
| 17 | `NAME_KNOWN_BY` | varchar(127) / VARCHAR | NULL / yes |  | Name the person is known by (nickname). | `Sasha`, `Jamal`, `Mahir` |
| 18 | `EMAIL_ADDRESS_UPPERCASE` | varchar(127) / VARCHAR | NULL / no (97) |  | E-mail address in uppercase. | `SASHAA@WORKER.COM`, `JH3@WORKER.COM`, `MAHIRB@GMAIL.BUSINESS.COM` |
| 19 | `FULL_NAME_UPPERCASE` | varchar(127) / VARCHAR | NULL / yes |  | Full name in uppercase (for searching). | `AUSTIN, SASHA`, `HOPKINS, JAMAL C.`, `BELL, MAHIR` |
| 20 | `PREFERRED_FIRST_NAME_UPPER` | varchar(127) / VARCHAR | NULL / yes |  | Preferred first name in uppercase. | `SASHA`, `JAMAL`, `MAHIR` |
| 21 | `PREFERRED_LAST_NAME_UPPER` | varchar(127) / VARCHAR | NULL / yes |  | Preferred last name in uppercase. | `AUSTIN`, `HOPKINS`, `BELL` |
| 22 | `PREFERRED_FIRST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Preferred first name. | `Sasha`, `Jamal`, `Mahir` |
| 23 | `PREFERRED_MIDDLE_NAME` | varchar(127) / VARCHAR | NULL / no (6,869) |  | Preferred middle name. |  |
| 24 | `PREFERRED_LAST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Preferred last name. | `Austin`, `Hopkins`, `Bell` |

### ESTIMATED_SURCHARGES_ESTONLY

Financial fact table with estimated surcharge amounts, budgets and commitments per cost collector, G/L account and month. EMPTY in this database.

**Rows:** 0 &nbsp; **Columns:** 22 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `COST_COLLECTOR_KEY, GL_ACCOUNT_KEY, TIME_MONTH_KEY, RECORD_TYPE` *(inferred from naming; table is empty)*  
**Note:** Table has 0 rows - key inferred from column names only.  

**Foreign keys:**

* `TIME_MONTH_KEY` → [`TIME_MONTH`](#time_month).`TIME_MONTH_KEY`: no values found (by name (table empty))

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `COST_COLLECTOR_KEY` | varchar(127) / VARCHAR | NULL / - | PK? | Cost collector (cost center / WBS) key. |  |
| 2 | `COST_COLLECTOR_FP_KEY` | varchar(127) / VARCHAR | NULL / - |  | Cost collector + fiscal period key. |  |
| 3 | `COST_COLLECTOR_FY_KEY` | varchar(127) / VARCHAR | NULL / - |  | Cost collector + fiscal year key. |  |
| 4 | `GL_ACCOUNT_KEY` | varchar(127) / VARCHAR | NULL / - | PK? | General ledger account key. |  |
| 5 | `TIME_MONTH_KEY` | varchar(127) / VARCHAR | NULL / - | PK?, FK → TIME_MONTH.TIME_MONTH_KEY | Key of the month in TIME_MONTH (= fiscal period YYYYPP). |  |
| 6 | `AMOUNT` | int / INTEGER | NULL / - |  | Amount for the period. |  |
| 7 | `CUMULATIVE_AMOUNT` | int / INTEGER | NULL / - |  | Cumulative amount. |  |
| 8 | `FYTD_AMOUNT` | int / INTEGER | NULL / - |  | Fiscal-year-to-date amount. |  |
| 9 | `INSTITUTE_BUDGET` | int / INTEGER | NULL / - |  | Institute budget for the period. |  |
| 10 | `TOTAL_INSTITUTE_BUDGET` | int / INTEGER | NULL / - |  | Total institute budget. |  |
| 11 | `FYTD_INSTITUTE_BUDGET` | int / INTEGER | NULL / - |  | Fiscal-year-to-date institute budget. |  |
| 12 | `DEPARTMENT_BUDGET` | int / INTEGER | NULL / - |  | Department budget for the period. |  |
| 13 | `TOTAL_DEPARTMENT_BUDGET` | int / INTEGER | NULL / - |  | Total department budget. |  |
| 14 | `FYTD_DEPARTMENT_BUDGET` | int / INTEGER | NULL / - |  | Fiscal-year-to-date department budget. |  |
| 15 | `ANNUAL_FORECAST_BUDGET` | int / INTEGER | NULL / - |  | Annual forecast budget. |  |
| 16 | `COMMITMENT_AMOUNT` | int / INTEGER | NULL / - |  | Open commitments. |  |
| 17 | `NON_BL_ORDER_COMMITMENT_AMOUNT` | int / INTEGER | NULL / - |  | Commitments excluding blanket orders. |  |
| 18 | `COMMITMENT_AMOUNT_FY` | int / INTEGER | NULL / - |  | Commitments for the fiscal year. |  |
| 19 | `NON_BL_ORDER_COMMIT_AMOUNT_FY` | int / INTEGER | NULL / - |  | Commitments excl. blanket orders for the fiscal year. |  |
| 20 | `RECORD_TYPE` | varchar(31) / VARCHAR | NULL / - | PK? | Type of the financial record (e.g. actual, budget, commitment). |  |
| 21 | `RECORD_COUNTER` | int / INTEGER | NULL / - |  | Constant 1; used for counting rows in reports. |  |
| 22 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / - |  | Date the row was loaded into the data warehouse (DD-MON-YY). |  |

### FAC_BUILDING

Facilities building dimension (FAC_ variant of FCLT_BUILDING): building number and names, areas, site, sector, type, ownership, occupancy class, cost center, coordinates and dates.

**Rows:** 242 &nbsp; **Columns:** 32 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `FAC_BUILDING_fac_building_key_idx` (FAC_BUILDING_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FAC_BUILDING_KEY`  
**Note:** FAC_BUILDING_KEY = BUILDING_NUMBER. Same content as FCLT_BUILDING.  

**Referenced by:** [`BUILDINGS`](#buildings).`BUILDING_KEY`, [`FAC_BUILDING_ADDRESS`](#fac_building_address).`BUILDING_KEY`, [`FAC_FLOOR`](#fac_floor).`BUILDING_KEY`, [`FAC_ROOMS`](#fac_rooms).`BUILDING_KEY`, [`SPACE_DETAIL`](#space_detail).`BUILDING_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `DATE_ACQUIRED` | varchar(127) / VARCHAR | NULL / no (212) |  | Acquisition date. |  |
| 2 | `DATE_OCCUPIED` | varchar(127) / VARCHAR | NULL / no (62) |  | Date of first occupancy. | `12/31/1916`, `12/31/1968`, `12/31/1917` |
| 3 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |
| 4 | `NUM_OF_ROOMS` | int / INTEGER | NULL / yes |  | Number of rooms in the building. | `383`, `250`, `106` |
| 5 | `FAC_BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Building key (= building number). | `2`, `39`, `41` |
| 6 | `BUILDING_NUMBER` | varchar(127) / VARCHAR | NULL / yes | (UK) | MIT building number (e.g. 14, NW32, E94). | `2`, `39`, `41` |
| 7 | `PARENT_BUILDING_NUMBER` | varchar(127) / VARCHAR | NULL / no (211) |  | Number of the parent building (for wings/sub-buildings). |  |
| 8 | `PARENT_BUILDING_NAME` | varchar(127) / VARCHAR | NULL / no (211) |  | Name of the parent building. |  |
| 9 | `PARENT_BUILDING_NAME_LONG` | varchar(127) / VARCHAR | NULL / no (211) |  | Long name of the parent building. |  |
| 10 | `BUILDING_NAME_LONG` | varchar(127) / VARCHAR | NULL / yes |  | Long building name. | `THE SIMONS BUILDING`, `Stanley Gordon Brown Building`, `Building 41` |
| 11 | `EXT_GROSS_AREA` | float / FLOAT | NULL / yes |  | External gross area (sq ft). | `133168.0`, `76639.9`, `26148.2` |
| 12 | `ASSIGNABLE_AREA` | float / FLOAT | NULL / yes |  | Assignable area (sq ft). | `73695.2`, `39391.1`, `20058.6` |
| 13 | `NON_ASSIGNABLE_AREA` | float / FLOAT | NULL / yes |  | Non-assignable area (sq ft): circulation, mechanical, ... | `43048.0`, `30704.7`, `4407.76` |
| 14 | `SITE` | varchar(127) / VARCHAR | NULL / yes |  | Site (MIT main campus, Lincoln Lab, off-site, ...). | `MIT` |
| 15 | `CAMPUS_SECTOR` | varchar(127) / VARCHAR | NULL / yes |  | Campus sector (MAIN GROUP, WEST, NORTHWEST, ...). | `MAIN GROUP` |
| 16 | `ACCESS_LEVEL_CODE` | int / INTEGER | NULL / yes |  | Access level code of the building. | `2`, `0` |
| 17 | `ACCESS_LEVEL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Access level name. | `2`, `0` |
| 18 | `BUILDING_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Building type (ACADEMIC, RESIDENTIAL, ...). | `ACADEMIC`, `SERVICE` |
| 19 | `OWNERSHIP_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Ownership (OWNED, LEASED). | `OWNED` |
| 20 | `BUILDING_USE` | varchar(127) / VARCHAR | NULL / yes |  | Building use code. | `AER`, `OTH` |
| 21 | `OCCUPANCY_CLASS` | varchar(127) / VARCHAR | NULL / yes |  | Building code occupancy classification. | `UGBA3`, `UGB`, `(NULL)` |
| 22 | `BUILDING_HEIGHT` | varchar(127) / VARCHAR | NULL / no (60) |  | Building height (ft). | `82.6`, `91.1`, `61.2` |
| 23 | `COST_CENTER_CODE` | varchar(127) / VARCHAR | NULL / no (111) |  | Cost center of the building. | `1810200`, `1813900`, `1814100` |
| 24 | `COST_COLLECTOR_KEY` | varchar(127) / VARCHAR | NULL / no (111) |  | Cost collector (cost center / WBS) key. | `1810200`, `1813900`, `1814100` |
| 25 | `LATITUDE_WGS` | float / FLOAT | NULL / no (104) |  | Latitude (WGS84). | `42.3588`, `42.3609`, `42.3608` |
| 26 | `LONGITUDE_WGS` | float / FLOAT | NULL / no (104) |  | Longitude (WGS84). | `-71.0902`, `-71.0927`, `-71.0942` |
| 27 | `EASTING_X_SPCS` | float / FLOAT | NULL / no (104) |  | Easting (State Plane Coordinate System). | `766931.0`, `766239.0`, `765853.0` |
| 28 | `NORTHING_Y_SPCS` | float / FLOAT | NULL / no (104) |  | Northing (State Plane Coordinate System). | `2.95605e+06`, `2.95679e+06`, `2.95675e+06` |
| 29 | `BUILDING_SORT` | varchar(127) / VARCHAR | NULL / yes | (UK) | Building number padded for sorting. | `02`, `39`, `41` |
| 30 | `BUILDING_NAMED_FOR` | varchar(127) / VARCHAR | NULL / no (41) |  | Person(s) the building is named for. | `James H. and Marilyn Simons`, `GORDON STANLEY BROWN`, `-` |
| 31 | `BUILDING_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Building name. | `THE SIMONS BUILDING`, `BROWN BUILDING`, `BUILDING 41` |
| 32 | `DATE_BUILT` | varchar(127) / VARCHAR | NULL / no (92) |  | Construction date. | `07/01/1913`, `08/01/1966`, `12/31/1915` |

### FAC_BUILDING_ADDRESS

Addresses of facilities buildings; one row per building and address purpose (street, mail, delivery, E911, parcel).

**Rows:** 785 &nbsp; **Columns:** 15 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `FAC_BUILDING_ADDRESS_building_key_idx` (BUILDING_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `BUILDING_ADDRESS_KEY`  
**Note:** Key = BUILDING_KEY + "-" + ADDRESS_PURPOSE.  

**Foreign keys:**

* `BUILDING_KEY` → [`FAC_BUILDING`](#fac_building).`FAC_BUILDING_KEY`: 242/242 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |
| 2 | `BUILDING_ADDRESS_KEY` | varchar(127) / VARCHAR | NULL / yes | PK | Key building + "-" + address purpose. | `66-STREET`, `68-E911_1`, `68-MAIL` |
| 3 | `BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → FAC_BUILDING.FAC_BUILDING_KEY | Building key (= building number, e.g. 14, NW32, E94). | `66`, `68` |
| 4 | `ADDRESS_PURPOSE` | varchar(127) / VARCHAR | NULL / yes |  | Purpose of the address (STREET, MAIL, DELIVERY, E911_n, PARCLn). | `STREET`, `E911_1`, `MAIL` |
| 5 | `ADDRESS_CITY_ID` | varchar(127) / VARCHAR | NULL / no (336) |  | Id of the city in the address system. | `25344`, `25345`, `708` |
| 6 | `IS_E911_ADDRESS` | varchar(127) / VARCHAR | NULL / no (785) |  | Y/N flag: E911 emergency address. *Always NULL in this extract.* |  |
| 7 | `STREET_NUMBER` | varchar(127) / VARCHAR | NULL / yes |  | House number. | `25`, `31`, `77` |
| 8 | `STREET_NUMBER_SUFFIX` | varchar(127) / VARCHAR | NULL / no (759) |  | House number suffix. *(constant in this extract)* |  |
| 9 | `PRE_DIRECTIONAL` | varchar(127) / VARCHAR | NULL / no (785) |  | Street pre-directional (N, S, ...). *Always NULL in this extract.* |  |
| 10 | `STREET_NAME` | varchar(127) / VARCHAR | NULL / no (124) |  | Street name. | `AMES`, `MASSACHUSETTS` |
| 11 | `STREET_SUFFIX` | varchar(127) / VARCHAR | NULL / no (130) |  | Street suffix (ST, AVE, ...). | `ST`, `AVE` |
| 12 | `POST_DIRECTIONAL` | varchar(127) / VARCHAR | NULL / no (754) |  | Street post-directional. |  |
| 13 | `CITY` | varchar(127) / VARCHAR | NULL / no (83) |  | City. | `CAMBRIDGE` |
| 14 | `STATE` | varchar(127) / VARCHAR | NULL / no (83) |  | State. | `MA` |
| 15 | `POSTAL_CODE` | varchar(127) / VARCHAR | NULL / yes |  | Postal / ZIP code (leading zero lost, e.g. 2142 = 02142). | `2142`, `2139` |

### FAC_FLOOR

Facilities floor dimension: one row per building floor with gross/assignable/non-assignable area.

**Rows:** 1,079 &nbsp; **Columns:** 11 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `FAC_FLOOR_building_key_idx` (BUILDING_KEY), `FAC_FLOOR_floor_key_idx` (FLOOR_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FLOOR_KEY`  
**Note:** Key = BUILDING_KEY + "-" + FLOOR.  

**Foreign keys:**

* `BUILDING_KEY` → [`FAC_BUILDING`](#fac_building).`FAC_BUILDING_KEY`: 239/239 values (100%) found

**Referenced by:** [`FAC_ROOMS`](#fac_rooms).`FLOOR_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |
| 2 | `BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → FAC_BUILDING.FAC_BUILDING_KEY | Building key (= building number, e.g. 14, NW32, E94). | `14`, `14E` |
| 3 | `FLOOR` | varchar(127) / VARCHAR | NULL / yes |  | Floor code (0, 1, ..., B = basement, R = roof, D4 ...). | `4`, `5`, `1` |
| 4 | `FLOOR_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Floor key (building + "-" + floor). | `14-4`, `14-5`, `14E-1` |
| 5 | `EXT_GROSS_AREA` | float / FLOAT | NULL / yes |  | External gross area (sq ft). | `15472.5`, `1045.28`, `6443.95` |
| 6 | `ASSIGNABLE_AREA` | float / FLOAT | NULL / yes |  | Assignable area (sq ft). | `5264.78`, `309.76`, `6910.44` |
| 7 | `NON_ASSIGNABLE_AREA` | float / FLOAT | NULL / yes |  | Non-assignable area (sq ft): circulation, mechanical, ... | `8451.17`, `534.72`, `711.61` |
| 8 | `FLOOR_SORT_SEQUENCE` | varchar(127) / VARCHAR | NULL / yes |  | Sort sequence of the floor. | `4`, `5`, `1` |
| 9 | `LEVEL_ID` | varchar(127) / VARCHAR | NULL / no (119) |  | Floor level id. | `4`, `5`, `1` |
| 10 | `BUILDING_WINGS_ID` | varchar(127) / VARCHAR | NULL / no (1,064) |  | Wing of the building. |  |
| 11 | `ACCESS_LEVEL` | varchar(127) / VARCHAR | NULL / yes |  | Access level (0-3). | `2` |

### FAC_MAJOR_USE

Lookup of major space-use categories (offices, labs, classrooms, ...).

**Rows:** 14 &nbsp; **Columns:** 5 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `FAC_MAJOR_USE_major_use_key_idx` (MAJOR_USE_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `MAJOR_USE_KEY`  

**Referenced by:** [`FAC_ROOMS`](#fac_rooms).`MAJOR_USE_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `MAJOR_USE_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Major space use key. | `101`, `102`, `103` |
| 2 | `MAJOR_USE` | varchar(127) / VARCHAR | NULL / yes |  | Major use short name (OFFICES, LABS, ...). | `BLDG SRV`, `CIRCULAT`, `CLASSRMS` |
| 3 | `DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Description of the major use. | `BLDG SERVICE AREA`, `CIRCULATION AREA`, `CLASSROOMS` |
| 4 | `ASSIGNABLE` | varchar(127) / VARCHAR | NULL / yes |  | 1/0 flag: area counts as assignable. | `0`, `1` |
| 5 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### FAC_ORGANIZATION

Facilities organization dimension (space-owning organizations) with parent/major organization, level, HR department and DLC (D_CODE) mapping.

**Rows:** 169 &nbsp; **Columns:** 19 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `FAC_ORGANIZATION_organization_key_idx` (ORGANIZATION_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `ORGANIZATION_KEY`  
**Note:** ORGANIZATION_KEY = ORGANIZATION_ID. Self-referencing hierarchy via ORG_PARENT_KEY and MAJOR_ORG_KEY.  

**Foreign keys:**

* `HR_ORG_UNIT_ID` → [`HR_ORG_UNIT_NEW`](#hr_org_unit_new).`HR_ORG_UNIT_ID`: 147/147 values (100%) found
* `D_CODE` → [`MASTER_DEPT_HIERARCHY`](#master_dept_hierarchy).`DLC_KEY`: 133/133 values (100%) found
* `ORG_PARENT_KEY` → [`FAC_ORGANIZATION`](#fac_organization).`ORGANIZATION_KEY`: 32/32 values (100%) found (self reference)
* `MAJOR_ORG_KEY` → [`FAC_ORGANIZATION`](#fac_organization).`ORGANIZATION_KEY`: 12/12 values (100%) found (self reference)

**Referenced by:** [`FAC_ROOMS`](#fac_rooms).`ORGANIZATION_KEY`, [`FCLT_ORGANIZATION`](#fclt_organization).`ORGANIZATION_ID`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `ORGANIZATION_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Facilities organization key. | `189`, `194`, `206` |
| 2 | `ORGANIZATION_ID` | varchar(127) / VARCHAR | NULL / yes | (UK) | Facilities organization id. | `189`, `194`, `206` |
| 3 | `ORGANIZATION` | varchar(127) / VARCHAR | NULL / yes |  | Organization short code (e.g. LIBRAR). | `LIBRAR`, `LM&P`, `MUSEUM` |
| 4 | `ORGANIZATION_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Organization name. | `LIBRARIES`, `LAB FOR MFG&PROD`, `MIT MUSEUM` |
| 5 | `ORG_PARENT_KEY` | varchar(127) / VARCHAR | NULL / no (2) | FK → FAC_ORGANIZATION.ORGANIZATION_KEY | Key of the parent organization. | `148`, `199`, `108` |
| 6 | `ORG_PARENT` | varchar(127) / VARCHAR | NULL / no (2) |  | Short name of the parent organization. | `DIRLIB`, `MECH`, `APRART` |
| 7 | `MAJOR_ORG_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → FAC_ORGANIZATION.ORGANIZATION_KEY | Key of the major (top) organization. | `230`, `210` |
| 8 | `MAJOR_ORG` | varchar(127) / VARCHAR | NULL / yes |  | Short name of the major organization. | `PROVST`, `OFPRES` |
| 9 | `ORGANIZATION_LEVEL` | varchar(127) / VARCHAR | NULL / yes |  | Level in the organization hierarchy. | `5`, `6`, `4` |
| 10 | `ORGANIZATION_NUMBER` | varchar(127) / VARCHAR | NULL / no (9) |  | Organization number (old HR department number). | `271000`, `69700`, `401811` |
| 11 | `ORGANIZATION_SORT` | varchar(127) / VARCHAR | NULL / no (1) |  | Sort key of the organization. | `101060018`, `101060122`, `101060012` |
| 12 | `ASSIGNABLE` | varchar(127) / VARCHAR | NULL / yes |  | 1/0 flag: area counts as assignable. | `1` |
| 13 | `COURSE` | varchar(127) / VARCHAR | NULL / no (137) |  | Academic course number of the organization (if academic). |  |
| 14 | `DESCRIPTION` | varchar(127) / VARCHAR | NULL / no (103) |  | Description of the organization. | `MIT.Nano` |
| 15 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |
| 16 | `D_CODE` | varchar(127) / VARCHAR | NULL / no (13) | FK → MASTER_DEPT_HIERARCHY.DLC_KEY | DLC code (D_...) of the department. | `D_LIBRARIES`, `D_MECHE`, `D_MUSEUM` |
| 17 | `HR_DEPARTMENT_CODE_OLD` | varchar(127) / VARCHAR | NULL / no (12) |  | Old (legacy) HR department number. | `271000`, `69700`, `401811` |
| 18 | `HR_ORG_UNIT_ID` | varchar(127) / VARCHAR | NULL / no (12) | FK → HR_ORG_UNIT_NEW.HR_ORG_UNIT_ID | HR organizational unit id (8 digits). | `10000579`, `10000352`, `10000604` |
| 19 | `HR_DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / no (12) |  | HR department name. | `Libraries`, `Lab for Manufacturing & Prod…`, `Museum` |

### FAC_ROOMS

Facilities room inventory: one row per room with building, floor, use, organization and area.

**Rows:** 10,000 &nbsp; **Columns:** 25 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `FAC_ROOMS_building_key_idx` (BUILDING_KEY), `FAC_ROOMS_fac_room_key_idx` (FAC_ROOM_KEY), `FAC_ROOMS_floor_key_idx` (FLOOR_KEY), `FAC_ROOMS_major_use_key_idx` (MAJOR_USE_KEY), `FAC_ROOMS_organization_key_idx` (ORGANIZATION_KEY), `FAC_ROOMS_room_idx` (ROOM)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FAC_ROOM_KEY` *(intended; not unique/not null in the data)*  
**Note:** Intended key FAC_ROOM_KEY (= building-room); 9,878 distinct values in 10,000 rows, so duplicates exist in the extract.  

**Foreign keys:**

* `BUILDING_KEY` → [`FAC_BUILDING`](#fac_building).`FAC_BUILDING_KEY`: 188/188 values (100%) found
* `FLOOR_KEY` → [`FAC_FLOOR`](#fac_floor).`FLOOR_KEY`: 827/827 values (100%) found
* `MAJOR_USE_KEY` → [`FAC_MAJOR_USE`](#fac_major_use).`MAJOR_USE_KEY`: 7/7 values (100%) found
* `ORGANIZATION_KEY` → [`FAC_ORGANIZATION`](#fac_organization).`ORGANIZATION_KEY`: 9/9 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |
| 2 | `FAC_ROOM_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK* | Room key (building-room). | `1-175`, `1-195F`, `1-140` |
| 3 | `BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → FAC_BUILDING.FAC_BUILDING_KEY | Building key (= building number, e.g. 14, NW32, E94). | `1` |
| 4 | `FLOOR` | varchar(127) / VARCHAR | NULL / yes |  | Floor code (0, 1, ..., B = basement, R = roof, D4 ...). | `1` |
| 5 | `FLOOR_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → FAC_FLOOR.FLOOR_KEY | Floor key (building + "-" + floor). | `1-1` |
| 6 | `ROOM` | varchar(127) / VARCHAR | NULL / yes | IDX | Room number within the building. | `175`, `195F`, `140` |
| 7 | `SPACE_ID` | varchar(127) / VARCHAR | NULL / yes |  | Space id building-floor-room. | `1-1-175`, `1-1-195F`, `1-1-140` |
| 8 | `MAJOR_USE_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → FAC_MAJOR_USE.MAJOR_USE_KEY | Major space use key. | `107`, `101` |
| 9 | `MAJOR_USE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Major use description. | `MECHANIC`, `BLDG SRV` |
| 10 | `USE_KEY` | varchar(127) / VARCHAR | NULL / yes |  | Detailed space use key. | `153`, `155`, `156` |
| 11 | `USE_DESC` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Detailed space use description. *Always NULL in this extract.* |  |
| 12 | `MINOR_USE_KEY` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Minor space use key. *Always NULL in this extract.* |  |
| 13 | `MINOR_USE_DESC` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Minor space use description. *Always NULL in this extract.* |  |
| 14 | `ORGANIZATION_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → FAC_ORGANIZATION.ORGANIZATION_KEY | Facilities organization key. | `149` |
| 15 | `ORGANIZATION_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Short name of the organization the room is assigned to. | `DOF` |
| 16 | `MINOR_ORGANIZATION_KEY` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Key of the minor organization. *Always NULL in this extract.* |  |
| 17 | `MINOR_ORGANIZATION` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Name of the minor organization. *Always NULL in this extract.* |  |
| 18 | `AREA` | float / FLOAT | NULL / yes |  | Room area (sq ft). | `7.11`, `10.0`, `45.42` |
| 19 | `ROOM_FULL_NAME` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Room name. *Always NULL in this extract.* |  |
| 20 | `DEPT_CODE` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Department code. *Always NULL in this extract.* |  |
| 21 | `ACCESS_LEVEL` | varchar(127) / VARCHAR | NULL / yes |  | Access level (0-3). | `0`, `1` |
| 22 | `LATITUDE_WGS` | float / FLOAT | NULL / no (10,000) |  | Latitude (WGS84). *Always NULL in this extract.* |  |
| 23 | `LONGITUDE_WGS` | float / FLOAT | NULL / no (10,000) |  | Longitude (WGS84). *Always NULL in this extract.* |  |
| 24 | `NORTHING_SPCS` | float / FLOAT | NULL / no (10,000) |  | Northing (State Plane Coordinate System). *Always NULL in this extract.* |  |
| 25 | `EASTING_SPCS` | float / FLOAT | NULL / no (10,000) |  | Easting (State Plane Coordinate System). *Always NULL in this extract.* |  |

### FCLT_BUILDING

Current facilities building dimension: building number and names, areas, site, campus sector, type, ownership, use, occupancy class, cost center, coordinates, construction/occupancy dates and room count.

**Rows:** 242 &nbsp; **Columns:** 32 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `FCLT_BUILDING_access_level_code_idx` (ACCESS_LEVEL_CODE), `FCLT_BUILDING_cost_center_code_idx` (COST_CENTER_CODE), `FCLT_BUILDING_cost_collector_key_idx` (COST_COLLECTOR_KEY), `FCLT_BUILDING_fclt_building_key_idx` (FCLT_BUILDING_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FCLT_BUILDING_KEY`  
**Note:** FCLT_BUILDING_KEY = BUILDING_NUMBER.  

**Referenced by:** [`FCLT_BUILDING_ADDRESS`](#fclt_building_address).`FCLT_BUILDING_KEY`, [`FCLT_BUILDING_ADDRESS_HIST`](#fclt_building_address_hist).`FCLT_BUILDING_KEY`, [`FCLT_BUILDING_HIST`](#fclt_building_hist).`FCLT_BUILDING_KEY`, [`FCLT_BUILDING_HIST_1`](#fclt_building_hist_1).`FCLT_BUILDING_KEY`, [`FCLT_FLOOR`](#fclt_floor).`FCLT_BUILDING_KEY`, [`FCLT_FLOOR_HIST`](#fclt_floor_hist).`FCLT_BUILDING_KEY`, [`FCLT_ROOMS`](#fclt_rooms).`FCLT_BUILDING_KEY`, [`FCLT_ROOMS_HIST`](#fclt_rooms_hist).`FCLT_BUILDING_KEY`, [`SPACE_DETAIL`](#space_detail).`BUILDING_COMPONENT`, [`ZPM_ROOMS_LOAD`](#zpm_rooms_load).`BUILDING_COMPONENT`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FCLT_BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Building key (= building number). | `2`, `39`, `41` |
| 2 | `BUILDING_NUMBER` | varchar(127) / VARCHAR | NULL / yes | (UK) | MIT building number (e.g. 14, NW32, E94). | `2`, `39`, `41` |
| 3 | `PARENT_BUILDING_NUMBER` | varchar(127) / VARCHAR | NULL / no (211) |  | Number of the parent building (for wings/sub-buildings). |  |
| 4 | `PARENT_BUILDING_NAME` | varchar(127) / VARCHAR | NULL / no (211) |  | Name of the parent building. |  |
| 5 | `PARENT_BUILDING_NAME_LONG` | varchar(127) / VARCHAR | NULL / no (211) |  | Long name of the parent building. |  |
| 6 | `BUILDING_NAME_LONG` | varchar(127) / VARCHAR | NULL / yes |  | Long building name. | `THE SIMONS BUILDING`, `Stanley Gordon Brown Building`, `Building 41` |
| 7 | `EXT_GROSS_AREA` | float / FLOAT | NULL / yes |  | External gross area (sq ft). | `133168.0`, `76639.9`, `26148.2` |
| 8 | `ASSIGNABLE_AREA` | float / FLOAT | NULL / yes |  | Assignable area (sq ft). | `73695.2`, `39391.1`, `20058.6` |
| 9 | `NON_ASSIGNABLE_AREA` | float / FLOAT | NULL / yes |  | Non-assignable area (sq ft): circulation, mechanical, ... | `43048.0`, `30704.7`, `4407.76` |
| 10 | `SITE` | varchar(127) / VARCHAR | NULL / yes |  | Site (MIT main campus, Lincoln Lab, off-site, ...). | `MIT` |
| 11 | `CAMPUS_SECTOR` | varchar(127) / VARCHAR | NULL / yes |  | Campus sector (MAIN GROUP, WEST, NORTHWEST, ...). | `MAIN GROUP` |
| 12 | `ACCESS_LEVEL_CODE` | int / INTEGER | NULL / yes | IDX | Access level code of the building. | `2`, `0` |
| 13 | `ACCESS_LEVEL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Access level name. | `2`, `0` |
| 14 | `BUILDING_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Building type (ACADEMIC, RESIDENTIAL, ...). | `ACADEMIC`, `SERVICE` |
| 15 | `OWNERSHIP_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Ownership (OWNED, LEASED). | `OWNED` |
| 16 | `BUILDING_USE` | varchar(127) / VARCHAR | NULL / yes |  | Building use code. | `AER`, `OTH` |
| 17 | `OCCUPANCY_CLASS` | varchar(127) / VARCHAR | NULL / yes |  | Building code occupancy classification. | `UGBA3`, `UGB`, `(NULL)` |
| 18 | `BUILDING_HEIGHT` | varchar(127) / VARCHAR | NULL / no (60) |  | Building height (ft). | `82.6`, `91.1`, `61.2` |
| 19 | `COST_CENTER_CODE` | varchar(127) / VARCHAR | NULL / no (111) | IDX | Cost center of the building. | `1810200`, `1813900`, `1814100` |
| 20 | `COST_COLLECTOR_KEY` | varchar(127) / VARCHAR | NULL / no (111) | IDX | Cost collector (cost center / WBS) key. | `1810200`, `1813900`, `1814100` |
| 21 | `LATITUDE_WGS` | float / FLOAT | NULL / no (104) |  | Latitude (WGS84). | `42.3588`, `42.3609`, `42.3608` |
| 22 | `LONGITUDE_WGS` | float / FLOAT | NULL / no (104) |  | Longitude (WGS84). | `-71.0902`, `-71.0927`, `-71.0942` |
| 23 | `EASTING_X_SPCS` | float / FLOAT | NULL / no (104) |  | Easting (State Plane Coordinate System). | `766931.0`, `766239.0`, `765853.0` |
| 24 | `NORTHING_Y_SPCS` | float / FLOAT | NULL / no (104) |  | Northing (State Plane Coordinate System). | `2.95605e+06`, `2.95679e+06`, `2.95675e+06` |
| 25 | `BUILDING_SORT` | varchar(127) / VARCHAR | NULL / yes | (UK) | Building number padded for sorting. | `02`, `39`, `41` |
| 26 | `BUILDING_NAMED_FOR` | varchar(127) / VARCHAR | NULL / no (41) |  | Person(s) the building is named for. | `James H. and Marilyn Simons`, `GORDON STANLEY BROWN`, `-` |
| 27 | `BUILDING_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Building name. | `THE SIMONS BUILDING`, `BROWN BUILDING`, `BUILDING 41` |
| 28 | `DATE_BUILT` | varchar(127) / VARCHAR | NULL / no (92) |  | Construction date. | `07/01/1913`, `08/01/1966`, `12/31/1915` |
| 29 | `DATE_ACQUIRED` | varchar(127) / VARCHAR | NULL / no (212) |  | Acquisition date. |  |
| 30 | `DATE_OCCUPIED` | varchar(127) / VARCHAR | NULL / no (62) |  | Date of first occupancy. | `12/31/1916`, `12/31/1968`, `12/31/1917` |
| 31 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |
| 32 | `NUM_OF_ROOMS` | int / INTEGER | NULL / yes |  | Number of rooms in the building. | `383`, `250`, `106` |

### FCLT_BUILDING_ADDRESS

Current addresses of facilities buildings; one row per building and address purpose.

**Rows:** 785 &nbsp; **Columns:** 16 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `FCLT_BUILDING_ADDRESS_fclt_building_key_idx` (FCLT_BUILDING_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FCLT_BUILDING_ADDRESS_KEY`  
**Note:** Key = FCLT_BUILDING_KEY + "-" + ADDRESS_PURPOSE.  

**Foreign keys:**

* `FCLT_BUILDING_KEY` → [`FCLT_BUILDING`](#fclt_building).`FCLT_BUILDING_KEY`: 242/242 values (100%) found

**Referenced by:** [`FCLT_BUILDING_ADDRESS_HIST`](#fclt_building_address_hist).`FCLT_BUILDING_ADDRESS_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `POSTAL_CODE` | varchar(127) / VARCHAR | NULL / yes |  | Postal / ZIP code (leading zero lost, e.g. 2142 = 02142). | `2142`, `2139` |
| 2 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |
| 3 | `FCLT_BUILDING_ADDRESS_KEY` | varchar(127) / VARCHAR | NULL / yes | PK | Key building + "-" + address purpose. | `66-STREET`, `68-E911_1`, `68-MAIL` |
| 4 | `FCLT_BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → FCLT_BUILDING.FCLT_BUILDING_KEY | Building key (= building number). | `66`, `68` |
| 5 | `BUILDING_NUMBER` | varchar(127) / VARCHAR | NULL / yes |  | MIT building number (e.g. 14, NW32, E94). | `66`, `68` |
| 6 | `ADDRESS_PURPOSE` | varchar(127) / VARCHAR | NULL / yes |  | Purpose of the address (STREET, MAIL, DELIVERY, E911_n, PARCLn). | `STREET`, `E911_1`, `MAIL` |
| 7 | `ADDRESS_CITY_ID` | varchar(127) / VARCHAR | NULL / no (336) |  | Id of the city in the address system. | `25344`, `25345`, `708` |
| 8 | `IS_E911_ADDRESS` | varchar(127) / VARCHAR | NULL / no (785) |  | Y/N flag: E911 emergency address. *Always NULL in this extract.* |  |
| 9 | `STREET_NUMBER` | varchar(127) / VARCHAR | NULL / yes |  | House number. | `25`, `31`, `77` |
| 10 | `STREET_NUMBER_SUFFIX` | varchar(127) / VARCHAR | NULL / no (759) |  | House number suffix. *(constant in this extract)* |  |
| 11 | `PRE_DIRECTIONAL` | varchar(127) / VARCHAR | NULL / no (785) |  | Street pre-directional (N, S, ...). *Always NULL in this extract.* |  |
| 12 | `STREET_NAME` | varchar(127) / VARCHAR | NULL / no (124) |  | Street name. | `AMES`, `MASSACHUSETTS` |
| 13 | `STREET_SUFFIX` | varchar(127) / VARCHAR | NULL / no (130) |  | Street suffix (ST, AVE, ...). | `ST`, `AVE` |
| 14 | `POST_DIRECTIONAL` | varchar(127) / VARCHAR | NULL / no (754) |  | Street post-directional. |  |
| 15 | `CITY` | varchar(127) / VARCHAR | NULL / no (83) |  | City. | `CAMBRIDGE` |
| 16 | `STATE` | varchar(127) / VARCHAR | NULL / no (83) |  | State. | `MA` |

### FCLT_BUILDING_ADDRESS_HIST

Monthly history snapshots of building addresses (one row per address and fiscal period).

**Rows:** 10,000 &nbsp; **Columns:** 18 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FCLT_BUILDING_ADDRESS_HIST_KEY`  
**Note:** Key = FCLT_BUILDING_ADDRESS_KEY + "-" + FISCAL_PERIOD.  

**Foreign keys:**

* `FCLT_BUILDING_KEY` → [`FCLT_BUILDING`](#fclt_building).`FCLT_BUILDING_KEY`: 204/233 values (88%) found (history: ~88% match, demolished/renamed buildings are missing in the current table)
* `FCLT_BUILDING_ADDRESS_KEY` → [`FCLT_BUILDING_ADDRESS`](#fclt_building_address).`FCLT_BUILDING_ADDRESS_KEY`: 687/785 values (88%) found (history: 88% match)
* `FISCAL_PERIOD` → [`TIME_MONTH`](#time_month).`FISCAL_PERIOD`: 16/16 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FCLT_BUILDING_ADDRESS_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_BUILDING_ADDRESS.FCLT_BUILDING_ADDRESS_KEY | Key building + "-" + address purpose. | `26-STREET`, `31-E911_1`, `31-MAIL` |
| 2 | `FCLT_BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_BUILDING.FCLT_BUILDING_KEY | Building key (= building number). | `26`, `31` |
| 3 | `FISCAL_PERIOD` | varchar(127) / VARCHAR | NULL / yes | FK → TIME_MONTH.FISCAL_PERIOD | Fiscal period YYYYPP (MIT fiscal year starts in July; PP=01 is July, 13-16 are closing periods). | `201505` |
| 4 | `FCLT_BUILDING_ADDRESS_HIST_KEY` | varchar(127) / VARCHAR | NULL / yes | PK | Key address key + "-" + fiscal period. | `26-STREET-201505`, `31-E911_1-201505`, `31-MAIL-201505` |
| 5 | `BUILDING_NUMBER` | varchar(127) / VARCHAR | NULL / yes |  | MIT building number (e.g. 14, NW32, E94). | `26`, `31` |
| 6 | `ADDRESS_PURPOSE` | varchar(127) / VARCHAR | NULL / yes |  | Purpose of the address (STREET, MAIL, DELIVERY, E911_n, PARCLn). | `STREET`, `E911_1`, `MAIL` |
| 7 | `ADDRESS_CITY_ID` | varchar(127) / VARCHAR | NULL / no (4,265) |  | Id of the city in the address system. | `711`, `31913`, `708` |
| 8 | `IS_E911_ADDRESS` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Y/N flag: E911 emergency address. *Always NULL in this extract.* |  |
| 9 | `STREET_NUMBER` | varchar(127) / VARCHAR | NULL / yes |  | House number. | `60`, `70`, `77` |
| 10 | `STREET_NUMBER_SUFFIX` | varchar(127) / VARCHAR | NULL / no (9,699) |  | House number suffix. *(constant in this extract)* | `R` |
| 11 | `PRE_DIRECTIONAL` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Street pre-directional (N, S, ...). *Always NULL in this extract.* |  |
| 12 | `STREET_NAME` | varchar(127) / VARCHAR | NULL / no (1,724) |  | Street name. | `VASSAR`, `MASSACHUSETTS` |
| 13 | `STREET_SUFFIX` | varchar(127) / VARCHAR | NULL / no (1,871) |  | Street suffix (ST, AVE, ...). | `ST`, `AVE` |
| 14 | `POST_DIRECTIONAL` | varchar(127) / VARCHAR | NULL / no (9,623) |  | Street post-directional. | `(Rear)` |
| 15 | `CITY` | varchar(127) / VARCHAR | NULL / no (1,158) |  | City. | `CAMBRIDGE` |
| 16 | `STATE` | varchar(127) / VARCHAR | NULL / no (1,158) |  | State. | `MA` |
| 17 | `POSTAL_CODE` | varchar(127) / VARCHAR | NULL / yes |  | Postal / ZIP code (leading zero lost, e.g. 2142 = 02142). | `2139`, `2142` |
| 18 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). | `01-DEC-14` |

### FCLT_BUILDING_HIST

Monthly history snapshots of the building dimension (one row per building and fiscal period).

**Rows:** 10,000 &nbsp; **Columns:** 34 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `FCLT_BUILDING_HIST_access_level_code_idx` (ACCESS_LEVEL_CODE), `FCLT_BUILDING_HIST_cost_center_code_idx` (COST_CENTER_CODE), `FCLT_BUILDING_HIST_cost_collector_key_idx` (COST_COLLECTOR_KEY), `FCLT_BUILDING_HIST_fclt_building_key_idx` (FCLT_BUILDING_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FCLT_BUILDING_HIST_KEY`  
**Note:** Key = FCLT_BUILDING_KEY + "-" + FISCAL_PERIOD.  

**Foreign keys:**

* `FCLT_BUILDING_KEY` → [`FCLT_BUILDING`](#fclt_building).`FCLT_BUILDING_KEY`: 223/255 values (87%) found (history: ~88% match, demolished/renamed buildings are missing in the current table)
* `FISCAL_PERIOD` → [`TIME_MONTH`](#time_month).`FISCAL_PERIOD`: 48/48 values (100%) found

**Referenced by:** [`FCLT_BUILDING_HIST_1`](#fclt_building_hist_1).`FCLT_BUILDING_HIST_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FCLT_BUILDING_HIST_KEY` | varchar(127) / VARCHAR | NULL / yes | PK | Key building + "-" + fiscal period. | `14S-201505`, `46-201505`, `E14-201505` |
| 2 | `FISCAL_PERIOD` | varchar(127) / VARCHAR | NULL / yes | FK → TIME_MONTH.FISCAL_PERIOD | Fiscal period YYYYPP (MIT fiscal year starts in July; PP=01 is July, 13-16 are closing periods). | `201505` |
| 3 | `FCLT_BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → FCLT_BUILDING.FCLT_BUILDING_KEY | Building key (= building number). | `14S`, `46`, `E14` |
| 4 | `BUILDING_NUMBER` | varchar(127) / VARCHAR | NULL / yes |  | MIT building number (e.g. 14, NW32, E94). | `14S`, `46`, `E14` |
| 5 | `PARENT_BUILDING_NUMBER` | varchar(127) / VARCHAR | NULL / no (8,434) |  | Number of the parent building (for wings/sub-buildings). | `14` |
| 6 | `PARENT_BUILDING_NAME` | varchar(127) / VARCHAR | NULL / no (8,434) |  | Name of the parent building. | `HAYDEN MEMORIAL LIBRARY` |
| 7 | `PARENT_BUILDING_NAME_LONG` | varchar(127) / VARCHAR | NULL / no (8,434) |  | Long name of the parent building. | `Charles Hayden Memorial Libr…` |
| 8 | `BUILDING_NAME_LONG` | varchar(127) / VARCHAR | NULL / yes |  | Long building name. | `Charles Hayden Memorial Libr…`, `Brain & Cognitive Sciences C…`, `Building E14` |
| 9 | `EXT_GROSS_AREA` | float / FLOAT | NULL / yes |  | External gross area (sq ft). | `48622.2`, `418663.0`, `173875.0` |
| 10 | `ASSIGNABLE_AREA` | float / FLOAT | NULL / yes |  | Assignable area (sq ft). | `34500.5`, `218519.0`, `73792.6` |
| 11 | `NON_ASSIGNABLE_AREA` | float / FLOAT | NULL / yes |  | Non-assignable area (sq ft): circulation, mechanical, ... | `10286.5`, `152699.0`, `83752.7` |
| 12 | `SITE` | varchar(127) / VARCHAR | NULL / yes |  | Site (MIT main campus, Lincoln Lab, off-site, ...). | `MIT` |
| 13 | `CAMPUS_SECTOR` | varchar(127) / VARCHAR | NULL / no (559) |  | Campus sector (MAIN GROUP, WEST, NORTHWEST, ...). | `MAIN GROUP`, `EAST` |
| 14 | `ACCESS_LEVEL_CODE` | int / INTEGER | NULL / yes | IDX | Access level code of the building. | `2` |
| 15 | `ACCESS_LEVEL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Access level name. | `2` |
| 16 | `BUILDING_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Building type (ACADEMIC, RESIDENTIAL, ...). | `ACADEMIC` |
| 17 | `OWNERSHIP_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Ownership (OWNED, LEASED). | `OWNED` |
| 18 | `BUILDING_USE` | varchar(127) / VARCHAR | NULL / yes |  | Building use code. | `AER` |
| 19 | `OCCUPANCY_CLASS` | varchar(127) / VARCHAR | NULL / yes |  | Building code occupancy classification. | `(NULL)`, `UGBA3`, `UGBI2` |
| 20 | `BUILDING_HEIGHT` | varchar(127) / VARCHAR | NULL / no (3,227) |  | Building height (ft). | `136.4`, `82.8`, `88.3` |
| 21 | `COST_CENTER_CODE` | varchar(127) / VARCHAR | NULL / no (3,949) | IDX | Cost center of the building. | `1814600`, `1821400`, `1821700` |
| 22 | `COST_COLLECTOR_KEY` | varchar(127) / VARCHAR | NULL / no (3,949) | IDX | Cost collector (cost center / WBS) key. | `1814600`, `1821400`, `1821700` |
| 23 | `LATITUDE_WGS` | float / FLOAT | NULL / no (3,497) |  | Latitude (WGS84). | `42.3623`, `42.3605`, `42.3615` |
| 24 | `LONGITUDE_WGS` | float / FLOAT | NULL / no (3,497) |  | Longitude (WGS84). | `-71.0916`, `-71.0873`, `-71.0879` |
| 25 | `EASTING_X_SPCS` | float / FLOAT | NULL / no (3,497) |  | Easting (State Plane Coordinate System). | `766530.0`, `767698.0`, `767547.0` |
| 26 | `NORTHING_Y_SPCS` | float / FLOAT | NULL / no (3,497) |  | Northing (State Plane Coordinate System). | `2.95733e+06`, `2.95665e+06`, `2.95702e+06` |
| 27 | `BUILDING_SORT` | varchar(127) / VARCHAR | NULL / yes |  | Building number padded for sorting. | `14S`, `46`, `E14` |
| 28 | `BUILDING_NAMED_FOR` | varchar(127) / VARCHAR | NULL / no (1,332) |  | Person(s) the building is named for. | `SEELY G. MUDD`, `HORACE SAYFORD FORD JR.` |
| 29 | `BUILDING_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Building name. | `HAYDEN MEMORIAL LIBRARY (S)`, `BCSC`, `BUILDING E14` |
| 30 | `DATE_BUILT` | varchar(127) / VARCHAR | NULL / no (4,073) |  | Construction date. | `04/25/2003`, `12/31/1932`, `12/31/1920` |
| 31 | `DATE_ACQUIRED` | varchar(127) / VARCHAR | NULL / no (8,692) |  | Acquisition date. | `05/01/1961` |
| 32 | `DATE_OCCUPIED` | varchar(127) / VARCHAR | NULL / no (4,271) |  | Date of first occupancy. | `09/01/2005`, `03/06/1975`, `10/01/1964` |
| 33 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). | `01-DEC-14` |
| 34 | `NUM_OF_ROOMS` | int / INTEGER | NULL / yes |  | Number of rooms in the building. | `118`, `1403`, `341` |

### FCLT_BUILDING_HIST_1

Copy/variant of FCLT_BUILDING_HIST with the same keys; differs only in date formatting (DATE_BUILT/DATE_OCCUPIED as DD-MON-YY).

**Rows:** 10,000 &nbsp; **Columns:** 34 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FCLT_BUILDING_HIST_KEY`  
**Note:** 1:1 with FCLT_BUILDING_HIST on FCLT_BUILDING_HIST_KEY.  

**Foreign keys:**

* `FCLT_BUILDING_KEY` → [`FCLT_BUILDING`](#fclt_building).`FCLT_BUILDING_KEY`: 223/255 values (87%) found (history: ~88% match, demolished/renamed buildings are missing in the current table)
* `FCLT_BUILDING_HIST_KEY` → [`FCLT_BUILDING_HIST`](#fclt_building_hist).`FCLT_BUILDING_HIST_KEY`: 10000/10000 values (100%) found (1:1 copy)
* `FISCAL_PERIOD` → [`TIME_MONTH`](#time_month).`FISCAL_PERIOD`: 48/48 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FCLT_BUILDING_HIST_KEY` | varchar(127) / VARCHAR | NULL / yes | PK, FK → FCLT_BUILDING_HIST.FCLT_BUILDING_HIST_KEY | Key building + "-" + fiscal period. | `14S-201505`, `46-201505`, `E14-201505` |
| 2 | `FISCAL_PERIOD` | varchar(127) / VARCHAR | NULL / yes | FK → TIME_MONTH.FISCAL_PERIOD | Fiscal period YYYYPP (MIT fiscal year starts in July; PP=01 is July, 13-16 are closing periods). | `201505` |
| 3 | `FCLT_BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_BUILDING.FCLT_BUILDING_KEY | Building key (= building number). | `14S`, `46`, `E14` |
| 4 | `BUILDING_NUMBER` | varchar(127) / VARCHAR | NULL / yes |  | MIT building number (e.g. 14, NW32, E94). | `14S`, `46`, `E14` |
| 5 | `PARENT_BUILDING_NUMBER` | varchar(127) / VARCHAR | NULL / no (8,434) |  | Number of the parent building (for wings/sub-buildings). | `14` |
| 6 | `PARENT_BUILDING_NAME` | varchar(127) / VARCHAR | NULL / no (8,434) |  | Name of the parent building. | `HAYDEN MEMORIAL LIBRARY` |
| 7 | `PARENT_BUILDING_NAME_LONG` | varchar(127) / VARCHAR | NULL / no (8,434) |  | Long name of the parent building. | `Charles Hayden Memorial Libr…` |
| 8 | `BUILDING_NAME_LONG` | varchar(127) / VARCHAR | NULL / yes |  | Long building name. | `Charles Hayden Memorial Libr…`, `Brain & Cognitive Sciences C…`, `Building E14` |
| 9 | `EXT_GROSS_AREA` | float / FLOAT | NULL / yes |  | External gross area (sq ft). | `48622.2`, `418663.0`, `173875.0` |
| 10 | `ASSIGNABLE_AREA` | float / FLOAT | NULL / yes |  | Assignable area (sq ft). | `34500.5`, `218519.0`, `73792.6` |
| 11 | `NON_ASSIGNABLE_AREA` | float / FLOAT | NULL / yes |  | Non-assignable area (sq ft): circulation, mechanical, ... | `10286.5`, `152699.0`, `83752.7` |
| 12 | `SITE` | varchar(127) / VARCHAR | NULL / yes |  | Site (MIT main campus, Lincoln Lab, off-site, ...). | `MIT` |
| 13 | `CAMPUS_SECTOR` | varchar(127) / VARCHAR | NULL / no (559) |  | Campus sector (MAIN GROUP, WEST, NORTHWEST, ...). | `MAIN GROUP`, `EAST` |
| 14 | `ACCESS_LEVEL_CODE` | int / INTEGER | NULL / yes |  | Access level code of the building. | `2` |
| 15 | `ACCESS_LEVEL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Access level name. | `2` |
| 16 | `BUILDING_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Building type (ACADEMIC, RESIDENTIAL, ...). | `ACADEMIC` |
| 17 | `OWNERSHIP_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Ownership (OWNED, LEASED). | `OWNED` |
| 18 | `BUILDING_USE` | varchar(127) / VARCHAR | NULL / yes |  | Building use code. | `AER` |
| 19 | `OCCUPANCY_CLASS` | varchar(127) / VARCHAR | NULL / yes |  | Building code occupancy classification. | `(NULL)`, `UGBA3`, `UGBI2` |
| 20 | `BUILDING_HEIGHT` | varchar(127) / VARCHAR | NULL / no (3,227) |  | Building height (ft). | `136.4`, `82.8`, `88.3` |
| 21 | `COST_CENTER_CODE` | varchar(127) / VARCHAR | NULL / no (3,949) |  | Cost center of the building. | `1814600`, `1821400`, `1821700` |
| 22 | `COST_COLLECTOR_KEY` | varchar(127) / VARCHAR | NULL / no (3,949) |  | Cost collector (cost center / WBS) key. | `1814600`, `1821400`, `1821700` |
| 23 | `LATITUDE_WGS` | float / FLOAT | NULL / no (3,497) |  | Latitude (WGS84). | `42.3623`, `42.3605`, `42.3615` |
| 24 | `LONGITUDE_WGS` | float / FLOAT | NULL / no (3,497) |  | Longitude (WGS84). | `-71.0916`, `-71.0873`, `-71.0879` |
| 25 | `EASTING_X_SPCS` | float / FLOAT | NULL / no (3,497) |  | Easting (State Plane Coordinate System). | `766530.0`, `767698.0`, `767547.0` |
| 26 | `NORTHING_Y_SPCS` | float / FLOAT | NULL / no (3,497) |  | Northing (State Plane Coordinate System). | `2.95733e+06`, `2.95665e+06`, `2.95702e+06` |
| 27 | `BUILDING_SORT` | varchar(127) / VARCHAR | NULL / yes |  | Building number padded for sorting. | `14S`, `46`, `E14` |
| 28 | `BUILDING_NAMED_FOR` | varchar(127) / VARCHAR | NULL / no (1,332) |  | Person(s) the building is named for. | `SEELY G. MUDD`, `HORACE SAYFORD FORD JR.` |
| 29 | `BUILDING_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Building name. | `HAYDEN MEMORIAL LIBRARY (S)`, `BCSC`, `BUILDING E14` |
| 30 | `DATE_BUILT` | varchar(255) / VARCHAR | NULL / no (4,073) |  | Construction date. | `25-APR-03`, `31-DEC-32`, `31-DEC-20` |
| 31 | `DATE_ACQUIRED` | varchar(255) / VARCHAR | NULL / no (8,692) |  | Acquisition date. | `01-MAY-61` |
| 32 | `DATE_OCCUPIED` | varchar(255) / VARCHAR | NULL / no (4,271) |  | Date of first occupancy. | `01-SEP-05`, `06-MAR-75`, `01-OCT-64` |
| 33 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). | `01-DEC-14` |
| 34 | `NUM_OF_ROOMS` | int / INTEGER | NULL / yes |  | Number of rooms in the building. | `118`, `1403`, `341` |

### FCLT_FLOOR

Current facilities floor dimension: one row per building floor with areas, level and access level.

**Rows:** 1,079 &nbsp; **Columns:** 11 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `FCLT_FLOOR_fclt_building_key_idx` (FCLT_BUILDING_KEY), `FCLT_FLOOR_fclt_floor_key_idx` (FCLT_FLOOR_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FCLT_FLOOR_KEY`  
**Note:** Key = FCLT_BUILDING_KEY + "-" + FLOOR.  

**Foreign keys:**

* `FCLT_BUILDING_KEY` → [`FCLT_BUILDING`](#fclt_building).`FCLT_BUILDING_KEY`: 239/239 values (100%) found

**Referenced by:** [`FCLT_FLOOR_HIST`](#fclt_floor_hist).`FCLT_FLOOR_KEY`, [`FCLT_ROOMS`](#fclt_rooms).`FCLT_FLOOR_KEY`, [`FCLT_ROOMS_HIST`](#fclt_rooms_hist).`FCLT_FLOOR_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FCLT_FLOOR_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Floor key (building + "-" + floor). | `14-4`, `14-5`, `14E-1` |
| 2 | `FCLT_BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → FCLT_BUILDING.FCLT_BUILDING_KEY | Building key (= building number). | `14`, `14E` |
| 3 | `FLOOR` | varchar(127) / VARCHAR | NULL / yes |  | Floor code (0, 1, ..., B = basement, R = roof, D4 ...). | `4`, `5`, `1` |
| 4 | `EXT_GROSS_AREA` | float / FLOAT | NULL / yes |  | External gross area (sq ft). | `15472.5`, `1045.28`, `6443.95` |
| 5 | `ASSIGNABLE_AREA` | float / FLOAT | NULL / yes |  | Assignable area (sq ft). | `5264.78`, `309.76`, `6910.44` |
| 6 | `NON_ASSIGNABLE_AREA` | float / FLOAT | NULL / yes |  | Non-assignable area (sq ft): circulation, mechanical, ... | `8451.17`, `534.72`, `711.61` |
| 7 | `FLOOR_SORT_SEQUENCE` | varchar(127) / VARCHAR | NULL / yes |  | Sort sequence of the floor. | `4`, `5`, `1` |
| 8 | `LEVEL_ID` | varchar(127) / VARCHAR | NULL / no (119) |  | Floor level id. | `4`, `5`, `1` |
| 9 | `BUILDING_WINGS_ID` | varchar(127) / VARCHAR | NULL / no (1,064) |  | Wing of the building. |  |
| 10 | `ACCESS_LEVEL` | varchar(127) / VARCHAR | NULL / yes |  | Access level (0-3). | `2` |
| 11 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### FCLT_FLOOR_HIST

Monthly history snapshots of the floor dimension.

**Rows:** 10,000 &nbsp; **Columns:** 13 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FCLT_FLOOR_HIST_KEY`  
**Note:** Key = FCLT_FLOOR_KEY + "-" + FISCAL_PERIOD.  

**Foreign keys:**

* `FCLT_BUILDING_KEY` → [`FCLT_BUILDING`](#fclt_building).`FCLT_BUILDING_KEY`: 201/230 values (87%) found (history: ~88% match, demolished/renamed buildings are missing in the current table)
* `FCLT_FLOOR_KEY` → [`FCLT_FLOOR`](#fclt_floor).`FCLT_FLOOR_KEY`: 938/1054 values (89%) found (history: 89% match)
* `FISCAL_PERIOD` → [`TIME_MONTH`](#time_month).`FISCAL_PERIOD`: 10/10 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FCLT_FLOOR_HIST_KEY` | varchar(127) / VARCHAR | NULL / yes | PK | Key floor key + "-" + fiscal period. | `32-3-201505`, `32-D4-201505`, `32-G4-201505` |
| 2 | `FISCAL_PERIOD` | varchar(127) / VARCHAR | NULL / yes | FK → TIME_MONTH.FISCAL_PERIOD | Fiscal period YYYYPP (MIT fiscal year starts in July; PP=01 is July, 13-16 are closing periods). | `201505` |
| 3 | `FCLT_FLOOR_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_FLOOR.FCLT_FLOOR_KEY | Floor key (building + "-" + floor). | `32-3`, `32-D4`, `32-G4` |
| 4 | `FCLT_BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_BUILDING.FCLT_BUILDING_KEY | Building key (= building number). | `32` |
| 5 | `FLOOR` | varchar(127) / VARCHAR | NULL / yes |  | Floor code (0, 1, ..., B = basement, R = roof, D4 ...). | `3`, `D4`, `G4` |
| 6 | `EXT_GROSS_AREA` | float / FLOAT | NULL / yes |  | External gross area (sq ft). | `47976.9`, `20760.3`, `27874.5` |
| 7 | `ASSIGNABLE_AREA` | float / FLOAT | NULL / yes |  | Assignable area (sq ft). | `31348.5`, `13051.0`, `18966.7` |
| 8 | `NON_ASSIGNABLE_AREA` | float / FLOAT | NULL / yes |  | Non-assignable area (sq ft): circulation, mechanical, ... | `10027.5`, `4840.94`, `5379.98` |
| 9 | `FLOOR_SORT_SEQUENCE` | varchar(127) / VARCHAR | NULL / yes |  | Sort sequence of the floor. | `3`, `4`, `5` |
| 10 | `LEVEL_ID` | varchar(127) / VARCHAR | NULL / no (86) |  | Floor level id. | `3`, `4`, `5` |
| 11 | `BUILDING_WINGS_ID` | varchar(127) / VARCHAR | NULL / no (9,865) |  | Wing of the building. |  |
| 12 | `ACCESS_LEVEL` | varchar(127) / VARCHAR | NULL / yes |  | Access level (0-3). | `2` |
| 13 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). | `01-DEC-14` |

### FCLT_MAJOR_USE

Lookup of major space-use categories (current FCLT version of FAC_MAJOR_USE).

**Rows:** 14 &nbsp; **Columns:** 5 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `FCLT_MAJOR_USE_fclt_major_use_key_idx` (FCLT_MAJOR_USE_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FCLT_MAJOR_USE_KEY`  

**Referenced by:** [`FCLT_MAJOR_USE_HIST`](#fclt_major_use_hist).`FCLT_MAJOR_USE_KEY`, [`FCLT_ROOMS`](#fclt_rooms).`FCLT_MAJOR_USE_KEY`, [`FCLT_ROOMS_HIST`](#fclt_rooms_hist).`FCLT_MAJOR_USE_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FCLT_MAJOR_USE_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Major space use key. | `101`, `102`, `103` |
| 2 | `MAJOR_USE` | varchar(127) / VARCHAR | NULL / yes |  | Major use short name (OFFICES, LABS, ...). | `BLDG SRV`, `CIRCULAT`, `CLASSRMS` |
| 3 | `DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Description of the major use. | `BLDG SERVICE AREA`, `CIRCULATION AREA`, `CLASSROOMS` |
| 4 | `ASSIGNABLE` | varchar(127) / VARCHAR | NULL / yes |  | 1/0 flag: area counts as assignable. | `0`, `1` |
| 5 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### FCLT_MAJOR_USE_HIST

Monthly history snapshots of the major-use lookup.

**Rows:** 1,680 &nbsp; **Columns:** 7 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FCLT_MAJOR_USE_HIST_KEY` *(intended; not unique/not null in the data)*  
**Note:** Intended key FCLT_MAJOR_USE_HIST_KEY (= key + fiscal period) has 14 duplicates.  

**Foreign keys:**

* `FCLT_MAJOR_USE_KEY` → [`FCLT_MAJOR_USE`](#fclt_major_use).`FCLT_MAJOR_USE_KEY`: 14/14 values (100%) found
* `FISCAL_PERIOD` → [`TIME_MONTH`](#time_month).`FISCAL_PERIOD`: 119/119 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FCLT_MAJOR_USE_HIST_KEY` | varchar(127) / VARCHAR | NULL / yes | PK* | Key major use + "-" + fiscal period. | `101-201505`, `102-201505`, `103-201505` |
| 2 | `FISCAL_PERIOD` | varchar(127) / VARCHAR | NULL / yes | FK → TIME_MONTH.FISCAL_PERIOD | Fiscal period YYYYPP (MIT fiscal year starts in July; PP=01 is July, 13-16 are closing periods). | `201505` |
| 3 | `FCLT_MAJOR_USE_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_MAJOR_USE.FCLT_MAJOR_USE_KEY | Major space use key. | `101`, `102`, `103` |
| 4 | `MAJOR_USE` | varchar(127) / VARCHAR | NULL / yes |  | Major use short name (OFFICES, LABS, ...). | `BLDG SRV`, `CIRCULAT`, `CLASSRMS` |
| 5 | `DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Description of the major use. | `BLDG SERVICE AREA`, `CIRCULATION AREA`, `CLASSROOMS` |
| 6 | `ASSIGNABLE` | varchar(127) / VARCHAR | NULL / yes |  | 1/0 flag: area counts as assignable. | `0`, `1` |
| 7 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). | `01-DEC-14` |

### FCLT_ORGANIZATION

Current facilities organization dimension with parent and major organization, level, sort order, DLC and HR org unit mapping.

**Rows:** 180 &nbsp; **Columns:** 20 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `FCLT_ORGANIZATION_dlc_key_idx` (DLC_KEY), `FCLT_ORGANIZATION_fclt_organization_key_idx` (FCLT_ORGANIZATION_KEY), `FCLT_ORGANIZATION_hr_department_code_old_idx` (HR_DEPARTMENT_CODE_OLD), `FCLT_ORGANIZATION_hr_org_unit_id_idx` (HR_ORG_UNIT_ID)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FCLT_ORGANIZATION_KEY` *(intended; not unique/not null in the data)*  
**Note:** FCLT_ORGANIZATION_KEY is not unique (168 values / 180 rows): some organizations are mapped to several HR org units (e.g. key 150 "DP OF FACIL ADM"). The deduplicated key list is FCLT_ORG_DLC_KEY.  

**Foreign keys:**

* `HR_ORG_UNIT_ID` → [`HR_ORG_UNIT_NEW`](#hr_org_unit_new).`HR_ORG_UNIT_ID`: 159/159 values (100%) found
* `DLC_KEY` → [`MASTER_DEPT_HIERARCHY`](#master_dept_hierarchy).`DLC_KEY`: 136/136 values (100%) found
* `FCLT_ORG_PARENT_KEY` → [`FCLT_ORG_DLC_KEY`](#fclt_org_dlc_key).`FCLT_ORGANIZATION_KEY`: 32/32 values (100%) found (self reference to the organization list)
* `FCLT_MAJOR_ORG_KEY` → [`FCLT_ORG_DLC_KEY`](#fclt_org_dlc_key).`FCLT_ORGANIZATION_KEY`: 12/12 values (100%) found (self reference to the organization list)
* `FCLT_ORGANIZATION_KEY` → [`FCLT_ORG_DLC_KEY`](#fclt_org_dlc_key).`FCLT_ORGANIZATION_KEY`: 168/168 values (100%) found (1:n)
* `ORGANIZATION_ID` → [`FAC_ORGANIZATION`](#fac_organization).`ORGANIZATION_ID`: 168/168 values (100%) found (same id space as FAC_ORGANIZATION)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FCLT_ORGANIZATION_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK*, FK → FCLT_ORG_DLC_KEY.FCLT_ORGANIZATION_KEY | Facilities organization key. | `101`, `102`, `103` |
| 2 | `ORGANIZATION_ID` | varchar(127) / VARCHAR | NULL / yes | FK → FAC_ORGANIZATION.ORGANIZATION_ID | Facilities organization id. | `101`, `102`, `103` |
| 3 | `ORGANIZATION` | varchar(127) / VARCHAR | NULL / yes |  | Organization short code (e.g. A/VSVC). | `A/VSVC`, `ACT`, `ADMISS` |
| 4 | `ORGANIZATION_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Organization name. | `AUDIO-VISUAL SVC`, `ART CULT & TECH`, `ADMISSIONS` |
| 5 | `FCLT_ORG_PARENT_KEY` | varchar(127) / VARCHAR | NULL / no (2) | FK → FCLT_ORG_DLC_KEY.FCLT_ORGANIZATION_KEY | Key of the parent organization. | `160`, `247`, `152` |
| 6 | `ORG_PARENT` | varchar(127) / VARCHAR | NULL / no (2) |  | Short name of the parent organization. | `ENTSVC`, `SAP`, `OVC` |
| 7 | `FCLT_MAJOR_ORG_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_ORG_DLC_KEY.FCLT_ORGANIZATION_KEY | Key of the major (top) organization. | `129`, `230`, `105` |
| 8 | `MAJOR_ORG` | varchar(127) / VARCHAR | NULL / yes |  | Short name of the major organization. | `CHNCLR`, `PROVST`, `ALL` |
| 9 | `ORGANIZATION_LEVEL` | varchar(127) / VARCHAR | NULL / yes |  | Level in the organization hierarchy. | `6`, `5`, `1` |
| 10 | `ORGANIZATION_NUMBER` | varchar(127) / VARCHAR | NULL / no (9) |  | Organization number (old HR department number). | `874100`, `38000`, `446100` |
| 11 | `ORGANIZATION_SORT` | varchar(127) / VARCHAR | NULL / no (1) |  | Sort key of the organization. | `101030309`, `101060034`, `101030402` |
| 12 | `ASSIGNABLE` | varchar(127) / VARCHAR | NULL / yes |  | 1/0 flag: area counts as assignable. | `1`, `0` |
| 13 | `COURSE` | varchar(127) / VARCHAR | NULL / no (148) |  | Academic course number of the organization (if academic). | `16` |
| 14 | `DESCRIPTION` | varchar(127) / VARCHAR | NULL / no (114) |  | Description of the organization. | `Department of Aeronautics an…` |
| 15 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |
| 16 | `DLC_KEY` | varchar(127) / VARCHAR | NULL / no (8) | IDX, FK → MASTER_DEPT_HIERARCHY.DLC_KEY | DLC (Department/Lab/Center) key of the master department hierarchy (e.g. D_IDSS). | `D_AVS`, `D_ACT`, `D_ADM` |
| 17 | `DLC_NAME` | varchar(127) / VARCHAR | NULL / no (8) |  | DLC name. | `Audiovisual Services`, `Program in Art Culture & Tec…`, `Admissions` |
| 18 | `HR_DEPARTMENT_CODE_OLD` | varchar(127) / VARCHAR | NULL / no (12) | IDX | Old (legacy) HR department number. | `874100`, `38000`, `446100` |
| 19 | `HR_ORG_UNIT_ID` | varchar(127) / VARCHAR | NULL / no (12) | IDX, FK → HR_ORG_UNIT_NEW.HR_ORG_UNIT_ID | HR organizational unit id (8 digits). | `10000917`, `10000276`, `10000755` |
| 20 | `HR_DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / no (12) |  | HR department name. | `Audio Visual Services`, `Program in Art, Culture and …`, `Admissions Office` |

### FCLT_ORGANIZATION_HIST

Monthly history snapshots of the facilities organization dimension.

**Rows:** 10,000 &nbsp; **Columns:** 22 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FCLT_ORGANIZATION_HIST_KEY` *(intended; not unique/not null in the data)*  
**Note:** Intended key (organization + fiscal period) is not unique (9,620 / 10,000), same cause as in FCLT_ORGANIZATION.  

**Foreign keys:**

* `HR_ORG_UNIT_ID` → [`HR_ORG_UNIT_NEW`](#hr_org_unit_new).`HR_ORG_UNIT_ID`: 160/160 values (100%) found
* `DLC_KEY` → [`MASTER_DEPT_HIERARCHY`](#master_dept_hierarchy).`DLC_KEY`: 139/142 values (98%) found
* `FCLT_ORGANIZATION_KEY` → [`FCLT_ORG_DLC_KEY`](#fclt_org_dlc_key).`FCLT_ORGANIZATION_KEY`: 157/169 values (93%) found (history: 93% match)
* `FCLT_ORG_PARENT_KEY` → [`FCLT_ORG_DLC_KEY`](#fclt_org_dlc_key).`FCLT_ORGANIZATION_KEY`: 40/40 values (100%) found
* `FISCAL_PERIOD` → [`TIME_MONTH`](#time_month).`FISCAL_PERIOD`: 64/64 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FCLT_ORGANIZATION_HIST_KEY` | varchar(127) / VARCHAR | NULL / yes | PK* | Key organization + "-" + fiscal period. | `101-201505`, `102-201505`, `103-201505` |
| 2 | `FISCAL_PERIOD` | varchar(127) / VARCHAR | NULL / yes | FK → TIME_MONTH.FISCAL_PERIOD | Fiscal period YYYYPP (MIT fiscal year starts in July; PP=01 is July, 13-16 are closing periods). | `201505` |
| 3 | `FCLT_ORGANIZATION_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_ORG_DLC_KEY.FCLT_ORGANIZATION_KEY | Facilities organization key. | `101`, `102`, `103` |
| 4 | `ORGANIZATION_ID` | varchar(127) / VARCHAR | NULL / yes |  | Facilities organization id. | `101`, `102`, `103` |
| 5 | `ORGANIZATION` | varchar(127) / VARCHAR | NULL / yes |  | Organization short code. | `A/VSVC`, `ACT`, `ADMISS` |
| 6 | `ORGANIZATION_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Organization name. | `AUDIO-VISUAL SVC`, `ART CULT & TECH`, `ADMISSIONS` |
| 7 | `FCLT_ORG_PARENT_KEY` | varchar(127) / VARCHAR | NULL / no (68) | FK → FCLT_ORG_DLC_KEY.FCLT_ORGANIZATION_KEY | Key of the parent organization. | `160`, `247`, `152` |
| 8 | `ORG_PARENT` | varchar(127) / VARCHAR | NULL / no (93) |  | Short name of the parent organization. | `ENTSVC`, `SAP`, `DUE` |
| 9 | `FCLT_MAJOR_ORG_KEY` | varchar(127) / VARCHAR | NULL / yes |  | Key of the major (top) organization. | `129`, `230`, `105` |
| 10 | `MAJOR_ORG` | varchar(127) / VARCHAR | NULL / no (194) |  | Short name of the major organization. | `CHNCLR`, `PROVST`, `ALL` |
| 11 | `ORGANIZATION_LEVEL` | varchar(127) / VARCHAR | NULL / yes |  | Level in the organization hierarchy. | `6`, `5`, `1` |
| 12 | `ORGANIZATION_NUMBER` | varchar(127) / VARCHAR | NULL / no (507) |  | Organization number (old HR department number). | `874100`, `38000`, `446100` |
| 13 | `ORGANIZATION_SORT` | varchar(127) / VARCHAR | NULL / no (33) |  | Sort key of the organization. | `101030309`, `101060034`, `101030402` |
| 14 | `ASSIGNABLE` | varchar(127) / VARCHAR | NULL / yes |  | 1/0 flag: area counts as assignable. | `1`, `0` |
| 15 | `COURSE` | varchar(127) / VARCHAR | NULL / no (8,094) |  | Academic course number of the organization (if academic). | `16` |
| 16 | `DESCRIPTION` | varchar(127) / VARCHAR | NULL / no (9,767) |  | Description of the organization. |  |
| 17 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). | `01-DEC-14` |
| 18 | `DLC_KEY` | varchar(127) / VARCHAR | NULL / no (152) | FK → MASTER_DEPT_HIERARCHY.DLC_KEY | DLC (Department/Lab/Center) key of the master department hierarchy (e.g. D_IDSS). | `D_AVS`, `D_ACT`, `D_ADM` |
| 19 | `DLC_NAME` | varchar(127) / VARCHAR | NULL / no (152) |  | DLC name. | `Audiovisual Services`, `Program in Art Culture & Tec…`, `Admissions` |
| 20 | `HR_DEPARTMENT_CODE_OLD` | varchar(127) / VARCHAR | NULL / no (764) |  | Old (legacy) HR department number. | `874100`, `38000`, `446100` |
| 21 | `HR_ORG_UNIT_ID` | varchar(127) / VARCHAR | NULL / no (764) | FK → HR_ORG_UNIT_NEW.HR_ORG_UNIT_ID | HR organizational unit id (8 digits). | `10000917`, `10000276`, `10000755` |
| 22 | `HR_DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / no (764) |  | HR department name. | `Audio Visual Services`, `Program in Art, Culture and …`, `Admissions Office` |

### FCLT_ORG_DLC_KEY

Mapping of each facilities organization to its DLC (Department/Lab/Center) key.

**Rows:** 168 &nbsp; **Columns:** 2 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `FCLT_ORG_DLC_KEY_dlc_key_idx` (DLC_KEY), `FCLT_ORG_DLC_KEY_fclt_organization_key_idx` (FCLT_ORGANIZATION_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FCLT_ORGANIZATION_KEY`  

**Foreign keys:**

* `DLC_KEY` → [`MASTER_DEPT_HIERARCHY`](#master_dept_hierarchy).`DLC_KEY`: 136/136 values (100%) found

**Referenced by:** [`FCLT_ORGANIZATION`](#fclt_organization).`FCLT_MAJOR_ORG_KEY`, [`FCLT_ORGANIZATION`](#fclt_organization).`FCLT_ORGANIZATION_KEY`, [`FCLT_ORGANIZATION`](#fclt_organization).`FCLT_ORG_PARENT_KEY`, [`FCLT_ORGANIZATION_HIST`](#fclt_organization_hist).`FCLT_ORGANIZATION_KEY`, [`FCLT_ORGANIZATION_HIST`](#fclt_organization_hist).`FCLT_ORG_PARENT_KEY`, [`FCLT_ROOMS`](#fclt_rooms).`FCLT_ORGANIZATION_KEY`, [`FCLT_ROOMS_HIST`](#fclt_rooms_hist).`FCLT_ORGANIZATION_KEY`, [`SPACE_UNIT`](#space_unit).`FCLT_ORGANIZATION_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FCLT_ORGANIZATION_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Facilities organization key. | `101`, `102`, `103` |
| 2 | `DLC_KEY` | varchar(127) / VARCHAR | NULL / no (8) | IDX, FK → MASTER_DEPT_HIERARCHY.DLC_KEY | DLC (Department/Lab/Center) key of the master department hierarchy (e.g. D_IDSS). | `D_AVS`, `D_ACT`, `D_ADM` |

### FCLT_ROOMS

Current facilities room inventory: one row per room with building, floor, major use, use, organization, area and access level.

**Rows:** 10,000 &nbsp; **Columns:** 26 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `FCLT_ROOMS_building_room_idx` (BUILDING_ROOM), `FCLT_ROOMS_fclt_building_key_idx` (FCLT_BUILDING_KEY), `FCLT_ROOMS_fclt_floor_key_idx` (FCLT_FLOOR_KEY), `FCLT_ROOMS_fclt_major_use_key_idx` (FCLT_MAJOR_USE_KEY), `FCLT_ROOMS_fclt_organization_key_idx` (FCLT_ORGANIZATION_KEY), `FCLT_ROOMS_fclt_room_key_idx` (FCLT_ROOM_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FCLT_ROOM_KEY` *(intended; not unique/not null in the data)*  
**Note:** Intended key FCLT_ROOM_KEY (= BUILDING_ROOM) has 9,872 distinct values in 10,000 rows.  

**Foreign keys:**

* `FCLT_BUILDING_KEY` → [`FCLT_BUILDING`](#fclt_building).`FCLT_BUILDING_KEY`: 202/202 values (100%) found
* `FCLT_FLOOR_KEY` → [`FCLT_FLOOR`](#fclt_floor).`FCLT_FLOOR_KEY`: 925/925 values (100%) found
* `FCLT_MAJOR_USE_KEY` → [`FCLT_MAJOR_USE`](#fclt_major_use).`FCLT_MAJOR_USE_KEY`: 13/13 values (100%) found
* `FCLT_ORGANIZATION_KEY` → [`FCLT_ORG_DLC_KEY`](#fclt_org_dlc_key).`FCLT_ORGANIZATION_KEY`: 126/126 values (100%) found (i.e. FCLT_ORGANIZATION (whose key is not unique))

**Referenced by:** [`FCLT_ROOMS_HIST`](#fclt_rooms_hist).`FCLT_ROOM_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FCLT_ROOM_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK* | Room key (building-room). | `E94-1573D`, `39-293`, `9-137` |
| 2 | `BUILDING_ROOM` | varchar(127) / VARCHAR | NULL / yes | IDX | Building and room ("14-0551"). | `E94-1573D`, `39-293`, `9-137` |
| 3 | `FCLT_BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → FCLT_BUILDING.FCLT_BUILDING_KEY | Building key (= building number). | `E94`, `39`, `9` |
| 4 | `FLOOR` | varchar(127) / VARCHAR | NULL / yes |  | Floor code (0, 1, ..., B = basement, R = roof, D4 ...). | `15`, `2`, `1` |
| 5 | `FCLT_FLOOR_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → FCLT_FLOOR.FCLT_FLOOR_KEY | Floor key (building + "-" + floor). | `E94-15`, `39-2`, `9-1` |
| 6 | `ROOM` | varchar(127) / VARCHAR | NULL / yes |  | Room number within the building. | `1573D`, `293`, `137` |
| 7 | `SPACE_ID` | varchar(127) / VARCHAR | NULL / yes |  | Space id building-floor-room. | `E94-15-1573D`, `39-2-293`, `9-1-137` |
| 8 | `FCLT_MAJOR_USE_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → FCLT_MAJOR_USE.FCLT_MAJOR_USE_KEY | Major space use key. | `108`, `106`, `107` |
| 9 | `MAJOR_USE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Major use description. | `OFFICES`, `LABS`, `MECHANIC` |
| 10 | `FCLT_USE_KEY` | varchar(127) / VARCHAR | NULL / yes |  | Detailed space use key. | `158`, `145`, `154` |
| 11 | `USE_DESC` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Detailed space use description. *Always NULL in this extract.* |  |
| 12 | `FCLT_MINOR_USE_KEY` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Minor space use key. *Always NULL in this extract.* |  |
| 13 | `MINOR_USE_DESC` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Minor space use description. *Always NULL in this extract.* |  |
| 14 | `FCLT_ORGANIZATION_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → FCLT_ORG_DLC_KEY.FCLT_ORGANIZATION_KEY | Facilities organization key. | `245`, `205`, `149` |
| 15 | `ORGANIZATION_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Short name of the organization the room is assigned to. | `S MGMT`, `MTL`, `DOF` |
| 16 | `FCLT_MINOR_ORGANIZATION_KEY` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Key of the minor organization. *Always NULL in this extract.* |  |
| 17 | `MINOR_ORGANIZATION` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Name of the minor organization. *Always NULL in this extract.* |  |
| 18 | `AREA` | float / FLOAT | NULL / yes |  | Room area (sq ft). | `61.77`, `186.69`, `359.03` |
| 19 | `ROOM_FULL_NAME` | varchar(127) / VARCHAR | NULL / no (9,983) |  | Room name. |  |
| 20 | `DEPT_CODE` | varchar(127) / VARCHAR | NULL / no (9,965) |  | Department code. |  |
| 21 | `ACCESS_LEVEL` | varchar(127) / VARCHAR | NULL / yes |  | Access level (0-3). | `2`, `0`, `1` |
| 22 | `LATITUDE_WGS` | float / FLOAT | NULL / no (10,000) |  | Latitude (WGS84). *Always NULL in this extract.* |  |
| 23 | `LONGITUDE_WGS` | float / FLOAT | NULL / no (10,000) |  | Longitude (WGS84). *Always NULL in this extract.* |  |
| 24 | `NORTHING_SPCS` | float / FLOAT | NULL / no (10,000) |  | Northing (State Plane Coordinate System). *Always NULL in this extract.* |  |
| 25 | `EASTING_SPCS` | float / FLOAT | NULL / no (10,000) |  | Easting (State Plane Coordinate System). *Always NULL in this extract.* |  |
| 26 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### FCLT_ROOMS_HIST

Monthly history snapshots of the room inventory (only fiscal period 201505 in this extract).

**Rows:** 10,000 &nbsp; **Columns:** 28 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FCLT_ROOM_HIST_KEY` *(intended; not unique/not null in the data)*  
**Note:** Intended key FCLT_ROOM_HIST_KEY has 9,327 distinct values in 10,000 rows.  

**Foreign keys:**

* `FCLT_BUILDING_KEY` → [`FCLT_BUILDING`](#fclt_building).`FCLT_BUILDING_KEY`: 33/35 values (94%) found (history: ~88% match, demolished/renamed buildings are missing in the current table)
* `FCLT_FLOOR_KEY` → [`FCLT_FLOOR`](#fclt_floor).`FCLT_FLOOR_KEY`: 197/202 values (98%) found (history: 98% match)
* `FCLT_ROOM_KEY` → [`FCLT_ROOMS`](#fclt_rooms).`FCLT_ROOM_KEY`: 1962/9327 values (21%) found (history; low match (21%) because both tables are 10,000-row extracts)
* `FCLT_MAJOR_USE_KEY` → [`FCLT_MAJOR_USE`](#fclt_major_use).`FCLT_MAJOR_USE_KEY`: 11/11 values (100%) found
* `FCLT_ORGANIZATION_KEY` → [`FCLT_ORG_DLC_KEY`](#fclt_org_dlc_key).`FCLT_ORGANIZATION_KEY`: 70/72 values (97%) found (97% match)
* `FISCAL_PERIOD` → [`TIME_MONTH`](#time_month).`FISCAL_PERIOD`: 1/1 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FCLT_ROOM_HIST_KEY` | varchar(127) / VARCHAR | NULL / yes | PK* | Key room + "-" + fiscal period. | `1-108-201505`, `1-120A-201505`, `1-127H-201505` |
| 2 | `FISCAL_PERIOD` | varchar(127) / VARCHAR | NULL / yes | FK → TIME_MONTH.FISCAL_PERIOD | Fiscal period YYYYPP (MIT fiscal year starts in July; PP=01 is July, 13-16 are closing periods). *(constant in this extract)* | `201505` |
| 3 | `FCLT_ROOM_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_ROOMS.FCLT_ROOM_KEY | Room key (building-room). | `1-108`, `1-120A`, `1-127H` |
| 4 | `BUILDING_ROOM` | varchar(127) / VARCHAR | NULL / yes |  | Building and room ("14-0551"). | `1-108`, `1-120A`, `1-127H` |
| 5 | `FCLT_BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_BUILDING.FCLT_BUILDING_KEY | Building key (= building number). | `1` |
| 6 | `FLOOR` | varchar(127) / VARCHAR | NULL / yes |  | Floor code (0, 1, ..., B = basement, R = roof, D4 ...). | `1` |
| 7 | `FCLT_FLOOR_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_FLOOR.FCLT_FLOOR_KEY | Floor key (building + "-" + floor). | `1-1` |
| 8 | `ROOM` | varchar(127) / VARCHAR | NULL / yes |  | Room number within the building. | `108`, `120A`, `127H` |
| 9 | `SPACE_ID` | varchar(127) / VARCHAR | NULL / yes |  | Space id building-floor-room. | `1-1-108`, `1-1-120A`, `1-1-127H` |
| 10 | `FCLT_MAJOR_USE_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_MAJOR_USE.FCLT_MAJOR_USE_KEY | Major space use key. | `108` |
| 11 | `MAJOR_USE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Major use description. | `OFFICES` |
| 12 | `FCLT_USE_KEY` | varchar(127) / VARCHAR | NULL / yes |  | Detailed space use key. | `162`, `158`, `159` |
| 13 | `USE_DESC` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Detailed space use description. *Always NULL in this extract.* |  |
| 14 | `FCLT_MINOR_USE_KEY` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Minor space use key. *Always NULL in this extract.* |  |
| 15 | `MINOR_USE_DESC` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Minor space use description. *Always NULL in this extract.* |  |
| 16 | `FCLT_ORGANIZATION_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_ORG_DLC_KEY.FCLT_ORGANIZATION_KEY | Facilities organization key. | `199` |
| 17 | `ORGANIZATION_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Short name of the organization the room is assigned to. | `MECH` |
| 18 | `FCLT_MINOR_ORGANIZATION_KEY` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Key of the minor organization. *Always NULL in this extract.* |  |
| 19 | `MINOR_ORGANIZATION` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Name of the minor organization. *Always NULL in this extract.* |  |
| 20 | `AREA` | float / FLOAT | NULL / yes |  | Room area (sq ft). | `151.86`, `170.04`, `326.18` |
| 21 | `ROOM_FULL_NAME` | varchar(127) / VARCHAR | NULL / no (9,969) |  | Room name. |  |
| 22 | `DEPT_CODE` | varchar(127) / VARCHAR | NULL / no (9,821) |  | Department code. |  |
| 23 | `ACCESS_LEVEL` | varchar(127) / VARCHAR | NULL / yes |  | Access level (0-3). | `2` |
| 24 | `LATITUDE_WGS` | float / FLOAT | NULL / no (10,000) |  | Latitude (WGS84). *Always NULL in this extract.* |  |
| 25 | `LONGITUDE_WGS` | float / FLOAT | NULL / no (10,000) |  | Longitude (WGS84). *Always NULL in this extract.* |  |
| 26 | `NORTHING_SPCS` | float / FLOAT | NULL / no (10,000) |  | Northing (State Plane Coordinate System). *Always NULL in this extract.* |  |
| 27 | `EASTING_SPCS` | float / FLOAT | NULL / no (10,000) |  | Easting (State Plane Coordinate System). *Always NULL in this extract.* |  |
| 28 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `01-DEC-14` |

### FRC_FISCAL_PERIODS

Fiscal periods relevant for financial reporting/closing (includes closing periods 13-16 of a fiscal year).

**Rows:** 10 &nbsp; **Columns:** 3 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `TIME_MONTH_KEY`  
**Note:** TIME_MONTH_KEY = FISCAL_PERIOD.  

**Foreign keys:**

* `FISCAL_PERIOD` → [`TIME_MONTH`](#time_month).`FISCAL_PERIOD`: 10/10 values (100%) found
* `TIME_MONTH_KEY` → [`TIME_MONTH`](#time_month).`TIME_MONTH_KEY`: 10/10 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `TIME_MONTH_KEY` | varchar(127) / VARCHAR | NULL / yes | PK, FK → TIME_MONTH.TIME_MONTH_KEY | Key of the month in TIME_MONTH (= fiscal period YYYYPP). | `202412`, `202413`, `202414` |
| 2 | `CALENDAR_PERIOD_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Calendar month / closing period description. | `June 2024`, `June 2024, fiscal period 13`, `June 2024, fiscal period 14` |
| 3 | `FISCAL_PERIOD` | varchar(127) / VARCHAR | NULL / yes | FK → TIME_MONTH.FISCAL_PERIOD | Fiscal period YYYYPP (MIT fiscal year starts in July; PP=01 is July, 13-16 are closing periods). | `202412`, `202413`, `202414` |

### FUND_CENTER_HIERARCHY

Flattened fund-center hierarchy (up to 10 levels). EMPTY in this database.

**Rows:** 0 &nbsp; **Columns:** 24 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FUND_CENTER_KEY` *(inferred from naming; table is empty)*  

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FUND_CENTER_KEY` | varchar(127) / VARCHAR | NULL / - | PK? | Fund center key. |  |
| 2 | `FUND_CENTER_ID` | varchar(127) / VARCHAR | NULL / - |  | Fund center id. |  |
| 3 | `FUND_CENTER_NAME` | varchar(127) / VARCHAR | NULL / - |  | Fund center name. |  |
| 4 | `FUND_CENTER_ID_LEVEL1` | varchar(127) / VARCHAR | NULL / - |  | Fund center id at hierarchy level 1. |  |
| 5 | `FUND_CENTER_NAME_LEVEL1` | varchar(127) / VARCHAR | NULL / - |  | Fund center name at hierarchy level 1. |  |
| 6 | `FUND_CENTER_ID_LEVEL2` | varchar(127) / VARCHAR | NULL / - |  | Fund center id at hierarchy level 2. |  |
| 7 | `FUND_CENTER_NAME_LEVEL2` | varchar(127) / VARCHAR | NULL / - |  | Fund center name at hierarchy level 2. |  |
| 8 | `FUND_CENTER_ID_LEVEL3` | varchar(127) / VARCHAR | NULL / - |  | Fund center id at hierarchy level 3. |  |
| 9 | `FUND_CENTER_NAME_LEVEL3` | varchar(127) / VARCHAR | NULL / - |  | Fund center name at hierarchy level 3. |  |
| 10 | `FUND_CENTER_ID_LEVEL4` | varchar(127) / VARCHAR | NULL / - |  | Fund center id at hierarchy level 4. |  |
| 11 | `FUND_CENTER_NAME_LEVEL4` | varchar(127) / VARCHAR | NULL / - |  | Fund center name at hierarchy level 4. |  |
| 12 | `FUND_CENTER_ID_LEVEL5` | varchar(127) / VARCHAR | NULL / - |  | Fund center id at hierarchy level 5. |  |
| 13 | `FUND_CENTER_NAME_LEVEL5` | varchar(127) / VARCHAR | NULL / - |  | Fund center name at hierarchy level 5. |  |
| 14 | `FUND_CENTER_ID_LEVEL6` | varchar(127) / VARCHAR | NULL / - |  | Fund center id at hierarchy level 6. |  |
| 15 | `FUND_CENTER_NAME_LEVEL6` | varchar(127) / VARCHAR | NULL / - |  | Fund center name at hierarchy level 6. |  |
| 16 | `FUND_CENTER_ID_LEVEL7` | varchar(127) / VARCHAR | NULL / - |  | Fund center id at hierarchy level 7. |  |
| 17 | `FUND_CENTER_NAME_LEVEL7` | varchar(127) / VARCHAR | NULL / - |  | Fund center name at hierarchy level 7. |  |
| 18 | `FUND_CENTER_ID_LEVEL8` | varchar(127) / VARCHAR | NULL / - |  | Fund center id at hierarchy level 8. |  |
| 19 | `FUND_CENTER_NAME_LEVEL8` | varchar(127) / VARCHAR | NULL / - |  | Fund center name at hierarchy level 8. |  |
| 20 | `FUND_CENTER_ID_LEVEL9` | varchar(127) / VARCHAR | NULL / - |  | Fund center id at hierarchy level 9. |  |
| 21 | `FUND_CENTER_NAME_LEVEL9` | varchar(127) / VARCHAR | NULL / - |  | Fund center name at hierarchy level 9. |  |
| 22 | `FUND_CENTER_ID_LEVEL10` | varchar(127) / VARCHAR | NULL / - |  | Fund center id at hierarchy level 10. |  |
| 23 | `FUND_CENTER_NAME_LEVEL10` | varchar(127) / VARCHAR | NULL / - |  | Fund center name at hierarchy level 10. |  |
| 24 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / - |  | Date the row was loaded into the data warehouse (DD-MON-YY). |  |

### HR_FACULTY_ROSTER

Faculty roster from HR: name, terminal degree, appointment type, job title and org unit of each faculty member.

**Rows:** 681 &nbsp; **Columns:** 16 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `HR_FACULTY_ROSTER_hr_org_unit_title_idx` (HR_ORG_UNIT_TITLE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key:** none identified.  
**Note:** No reliable key: MIT_ID repeats (653 distinct / 681 rows) for people with several appointments.  

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `MIT_ID` | varchar(127) / VARCHAR | NULL / yes |  | MIT person identifier (9 digits). | `999319439`, `927924992`, `903738061` |
| 2 | `LAST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Last name. | `Frederick`, `Hooper`, `Frost` |
| 3 | `FIRST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | First name. | `Floyd`, `Kade`, `Matthew` |
| 4 | `MIDDLE_NAME` | varchar(127) / VARCHAR | NULL / no (321) |  | Middle name / initial. | `W` |
| 5 | `TERMINAL_DEGREE` | varchar(127) / VARCHAR | NULL / no (42) |  | Highest (terminal) degree of the faculty member. | `Doctoral Degree` |
| 6 | `APPOINTMENT_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Appointment type (Primary Appointment, ...). | `Primary Appointment` |
| 7 | `JOB_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | Job title (e.g. Professor). | `Associate Professor`, `Professor`, `Assistant Professor` |
| 8 | `HR_ORG_UNIT_TITLE` | varchar(127) / VARCHAR | NULL / yes | IDX | Name of the faculty member's HR org unit (department). | `Comparative Media Studies/Wr…`, `Biology`, `Electrical Engineering-Compu…` |
| 9 | `POSITION_TITLE` | varchar(127) / VARCHAR | NULL / no (681) |  | Position title. *Always NULL in this extract.* |  |
| 10 | `ADMIN_ORG_UNIT_TITLE` | varchar(127) / VARCHAR | NULL / no (681) |  | Org unit of an administrative appointment. *Always NULL in this extract.* |  |
| 11 | `ADMIN_POSITION_TITLE` | varchar(127) / VARCHAR | NULL / no (681) |  | Position title of an administrative appointment. *Always NULL in this extract.* |  |
| 12 | `ADMIN_JOB_TITLE` | varchar(127) / VARCHAR | NULL / no (681) |  | Job title of an administrative appointment. *Always NULL in this extract.* |  |
| 13 | `DIRECTORY_ORG_UNIT_TITLE` | varchar(127) / VARCHAR | NULL / no (614) |  | Org unit shown in the directory. |  |
| 14 | `ENDOWED_CHAIR` | varchar(127) / VARCHAR | NULL / no (681) |  | Name of the endowed chair held. *Always NULL in this extract.* |  |
| 15 | `EMERITUS_STATUS` | varchar(31) / VARCHAR | NULL / no (679) |  | Emeritus status. *(constant in this extract)* |  |
| 16 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### HR_ORG_UNIT

HR organizational unit dimension with flattened hierarchy (levels 1-7), department codes/names and DLC mapping.

**Rows:** 641 &nbsp; **Columns:** 37 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `HR_ORG_UNIT_dlc_key_idx` (DLC_KEY), `HR_ORG_UNIT_hr_department_code_old_idx` (HR_DEPARTMENT_CODE_OLD), `HR_ORG_UNIT_hr_org_unit_id_idx` (HR_ORG_UNIT_ID), `HR_ORG_UNIT_hr_org_unit_title_idx` (HR_ORG_UNIT_TITLE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `HR_ORG_UNIT_KEY`  
**Note:** HR_ORG_UNIT_KEY = "O" + HR_ORG_UNIT_ID; both unique. HR_ORG_LEVELn_ID columns reference HR_ORG_UNIT_ID of the same table.  

**Foreign keys:**

* `HR_ORG_UNIT_ID` → [`HR_ORG_UNIT_NEW`](#hr_org_unit_new).`HR_ORG_UNIT_ID`: 641/641 values (100%) found (HR_ORG_UNIT is a subset of HR_ORG_UNIT_NEW)
* `HR_DEPARTMENT_ID` → [`HR_ORG_UNIT`](#hr_org_unit).`HR_ORG_UNIT_ID`: 492/492 values (100%) found (self reference)
* `HR_ORG_LEVEL1_ID` → [`HR_ORG_UNIT`](#hr_org_unit).`HR_ORG_UNIT_ID`: 1/1 values (100%) found (self reference (hierarchy level))
* `HR_ORG_LEVEL2_ID` → [`HR_ORG_UNIT`](#hr_org_unit).`HR_ORG_UNIT_ID`: 4/4 values (100%) found (self reference (hierarchy level))
* `HR_ORG_LEVEL3_ID` → [`HR_ORG_UNIT`](#hr_org_unit).`HR_ORG_UNIT_ID`: 52/52 values (100%) found (self reference (hierarchy level))
* `HR_ORG_LEVEL4_ID` → [`HR_ORG_UNIT`](#hr_org_unit).`HR_ORG_UNIT_ID`: 248/248 values (100%) found (self reference (hierarchy level))
* `HR_ORG_LEVEL5_ID` → [`HR_ORG_UNIT`](#hr_org_unit).`HR_ORG_UNIT_ID`: 221/221 values (100%) found (self reference (hierarchy level))
* `HR_ORG_LEVEL6_ID` → [`HR_ORG_UNIT`](#hr_org_unit).`HR_ORG_UNIT_ID`: 63/63 values (100%) found (self reference (hierarchy level))
* `HR_ORG_LEVEL7_ID` → [`HR_ORG_UNIT`](#hr_org_unit).`HR_ORG_UNIT_ID`: 38/38 values (100%) found (self reference (hierarchy level))
* `DLC_KEY` → [`MASTER_DEPT_HIERARCHY`](#master_dept_hierarchy).`DLC_KEY`: 231/231 values (100%) found

**Referenced by:** [`EMPLOYEE_DIRECTORY`](#employee_directory).`DEPARTMENT_NUMBER`, [`WAREHOUSE_USERS`](#warehouse_users).`UNIT_ID`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `HR_ORG_UNIT_KEY` | varchar(127) / VARCHAR | NULL / yes | PK | Surrogate key of the HR org unit ("O" + HR_ORG_UNIT_ID). | `O10000333`, `O10005059`, `O10004909` |
| 2 | `HR_ORG_UNIT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX, (UK), FK → HR_ORG_UNIT_NEW.HR_ORG_UNIT_ID | HR organizational unit id (8 digits). | `10000333`, `10005059`, `10004909` |
| 3 | `HR_ORG_UNIT_TITLE` | varchar(127) / VARCHAR | NULL / no (1) | IDX | Name of the HR org unit. | `Institute for Data, Systems,…`, `VPF - Treasury and Planning`, `MIT Environmental Solutions …` |
| 4 | `HR_ORG_UNIT_LEVEL` | varchar(127) / VARCHAR | NULL / no (14) |  | Level/type of the org unit (ALL MIT, TOP LEVEL, DEPARTMENTS, SUB DEPARTMENT, ...). | `DEPARTMENTS` |
| 5 | `HR_DEPARTMENT_ID` | varchar(127) / VARCHAR | NULL / no (130) | FK → HR_ORG_UNIT.HR_ORG_UNIT_ID | HR org unit id of the department the unit belongs to. | `10000333`, `10005059`, `10004909` |
| 6 | `HR_DEPARTMENT_CODE` | varchar(127) / VARCHAR | NULL / no (130) |  | HR department code (e.g. HR-068100). | `HR-068100`, `HR-404511`, `HR-402400` |
| 7 | `HR_DEPARTMENT_CODE_OLD` | varchar(127) / VARCHAR | NULL / no (130) | IDX | Old (legacy) HR department number. | `68100`, `404511`, `402400` |
| 8 | `HR_DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / no (130) |  | HR department name. | `Institute for Data, Systems,…`, `VPF - Treasury and Planning`, `MIT Environmental Solutions …` |
| 9 | `HR_DEPARTMENT_NAME_LONG` | varchar(127) / VARCHAR | NULL / no (130) |  | Long HR department name. | `Institute for Data, Systems,…`, `VPF - Treasury and Planning`, `MIT Environmental Solutions …` |
| 10 | `HR_DEPARTMENT_NAME_ALPHA` | varchar(127) / VARCHAR | NULL / no (149) |  | HR department name for alphabetical sorting. | `Institute for Data, Systems,…`, `VPF - Treasury and Planning`, `MIT Environmental Solutions …` |
| 11 | `ORG_HIER_SCHOOL_AREA_NAME` | varchar(127) / VARCHAR | NULL / no (24) |  | School / area the unit belongs to. | `Schwarzman College of Comput…`, `VP for Finance Area`, `VP Research` |
| 12 | `ORG_HIER_TOP_LEVEL_NAME` | varchar(127) / VARCHAR | NULL / no (21) |  | Top-level area (Provost Area, Executive VP, ...). | `Provost Area`, `Executive Vice President Area` |
| 13 | `ORG_HIER_ROOT_NAME` | varchar(127) / VARCHAR | NULL / no (1) |  | Root of the hierarchy (MIT-All). *(constant in this extract)* | `MIT-All` |
| 14 | `HR_ORG_LEVEL1_ID` | varchar(127) / VARCHAR | NULL / no (14) | FK → HR_ORG_UNIT.HR_ORG_UNIT_ID | Org unit id of hierarchy level 1. *(constant in this extract)* | `10000000` |
| 15 | `HR_ORG_LEVEL1_SORT` | varchar(127) / VARCHAR | NULL / no (14) |  | Sort order of hierarchy level 1. *(constant in this extract)* | `1` |
| 16 | `HR_ORG_LEVEL1_NAME` | varchar(127) / VARCHAR | NULL / no (1) |  | Org unit name of hierarchy level 1. *(constant in this extract)* | `MIT-All` |
| 17 | `HR_ORG_LEVEL2_ID` | varchar(127) / VARCHAR | NULL / no (15) | FK → HR_ORG_UNIT.HR_ORG_UNIT_ID | Org unit id of hierarchy level 2. | `10000001`, `10000002` |
| 18 | `HR_ORG_LEVEL2_SORT` | varchar(127) / VARCHAR | NULL / no (15) |  | Sort order of hierarchy level 2. | `2`, `3` |
| 19 | `HR_ORG_LEVEL2_NAME` | varchar(127) / VARCHAR | NULL / no (15) |  | Org unit name of hierarchy level 2. | `Provost Area`, `Executive Vice President Area` |
| 20 | `HR_ORG_LEVEL3_ID` | varchar(127) / VARCHAR | NULL / no (19) | FK → HR_ORG_UNIT.HR_ORG_UNIT_ID | Org unit id of hierarchy level 3. | `10005758`, `10003333`, `10000032` |
| 21 | `HR_ORG_LEVEL3_SORT` | varchar(127) / VARCHAR | NULL / no (19) |  | Sort order of hierarchy level 3. | `513`, `326`, `18` |
| 22 | `HR_ORG_LEVEL3_NAME` | varchar(127) / VARCHAR | NULL / no (19) |  | Org unit name of hierarchy level 3. | `Schwarzman College of Comput…`, `VP for Finance Area`, `VP Research` |
| 23 | `HR_ORG_LEVEL4_ID` | varchar(127) / VARCHAR | NULL / no (71) | FK → HR_ORG_UNIT.HR_ORG_UNIT_ID | Org unit id of hierarchy level 4. | `10000333`, `10005058`, `10004909` |
| 24 | `HR_ORG_LEVEL4_SORT` | varchar(127) / VARCHAR | NULL / no (71) |  | Sort order of hierarchy level 4. | `59`, `425`, `414` |
| 25 | `HR_ORG_LEVEL4_NAME` | varchar(127) / VARCHAR | NULL / no (71) |  | Org unit name of hierarchy level 4. | `Institute for Data, Systems,…`, `Office of the Treasurer Area`, `MIT Environmental Solutions …` |
| 26 | `HR_ORG_LEVEL5_ID` | varchar(127) / VARCHAR | NULL / no (319) | FK → HR_ORG_UNIT.HR_ORG_UNIT_ID | Org unit id of hierarchy level 5. | `10005059` |
| 27 | `HR_ORG_LEVEL5_SORT` | varchar(127) / VARCHAR | NULL / no (319) |  | Sort order of hierarchy level 5. | `426` |
| 28 | `HR_ORG_LEVEL5_NAME` | varchar(127) / VARCHAR | NULL / no (319) |  | Org unit name of hierarchy level 5. | `VPF - Treasury and Planning` |
| 29 | `HR_ORG_LEVEL6_ID` | varchar(127) / VARCHAR | NULL / no (540) | FK → HR_ORG_UNIT.HR_ORG_UNIT_ID | Org unit id of hierarchy level 6. |  |
| 30 | `HR_ORG_LEVEL6_SORT` | varchar(127) / VARCHAR | NULL / no (540) |  | Sort order of hierarchy level 6. |  |
| 31 | `HR_ORG_LEVEL6_NAME` | varchar(127) / VARCHAR | NULL / no (540) |  | Org unit name of hierarchy level 6. |  |
| 32 | `HR_ORG_LEVEL7_ID` | varchar(127) / VARCHAR | NULL / no (603) | FK → HR_ORG_UNIT.HR_ORG_UNIT_ID | Org unit id of hierarchy level 7. |  |
| 33 | `HR_ORG_LEVEL7_SORT` | varchar(127) / VARCHAR | NULL / no (603) |  | Sort order of hierarchy level 7. |  |
| 34 | `HR_ORG_LEVEL7_NAME` | varchar(127) / VARCHAR | NULL / no (603) |  | Org unit name of hierarchy level 7. |  |
| 35 | `DLC_KEY` | varchar(127) / VARCHAR | NULL / no (133) | IDX, FK → MASTER_DEPT_HIERARCHY.DLC_KEY | DLC (Department/Lab/Center) key of the master department hierarchy (e.g. D_IDSS). | `D_IDSS`, `D_OTP`, `D_MITESI` |
| 36 | `DLC_NAME` | varchar(127) / VARCHAR | NULL / no (133) |  | DLC name. | `Institute for Data, Systems,…`, `Office of Treasury and Plann…`, `MIT Environmental Solutions …` |
| 37 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). | `03-DEC-24` |

### HR_ORG_UNIT_NEW

Newer version of the HR org unit dimension (691 units, superset of HR_ORG_UNIT) with hierarchy levels 1-5.

**Rows:** 691 &nbsp; **Columns:** 30 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `HR_ORG_UNIT_KEY`  
**Note:** HR_ORG_UNIT_KEY = "O" + HR_ORG_UNIT_ID.  

**Foreign keys:**

* `HR_ORG_LEVEL1_ID` → [`HR_ORG_UNIT_NEW`](#hr_org_unit_new).`HR_ORG_UNIT_ID`: 1/1 values (100%) found (self reference (hierarchy level))
* `HR_ORG_LEVEL2_ID` → [`HR_ORG_UNIT_NEW`](#hr_org_unit_new).`HR_ORG_UNIT_ID`: 4/4 values (100%) found (self reference (hierarchy level))
* `HR_ORG_LEVEL3_ID` → [`HR_ORG_UNIT_NEW`](#hr_org_unit_new).`HR_ORG_UNIT_ID`: 52/52 values (100%) found (self reference (hierarchy level))
* `HR_ORG_LEVEL4_ID` → [`HR_ORG_UNIT_NEW`](#hr_org_unit_new).`HR_ORG_UNIT_ID`: 248/248 values (100%) found (self reference (hierarchy level))
* `HR_ORG_LEVEL5_ID` → [`HR_ORG_UNIT_NEW`](#hr_org_unit_new).`HR_ORG_UNIT_ID`: 221/221 values (100%) found (self reference (hierarchy level))
* `DLC_KEY` → [`MASTER_DEPT_HIERARCHY`](#master_dept_hierarchy).`DLC_KEY`: 231/231 values (100%) found

**Referenced by:** [`DRUPAL_EMPLOYEE_DIRECTORY`](#drupal_employee_directory).`HR_ORG_UNIT_ID`, [`FAC_ORGANIZATION`](#fac_organization).`HR_ORG_UNIT_ID`, [`FCLT_ORGANIZATION`](#fclt_organization).`HR_ORG_UNIT_ID`, [`FCLT_ORGANIZATION_HIST`](#fclt_organization_hist).`HR_ORG_UNIT_ID`, [`HR_ORG_UNIT`](#hr_org_unit).`HR_ORG_UNIT_ID`, [`OPA_PERSON_CURRENT`](#opa_person_current).`HR_ORG_UNIT_ID`, [`ZPM_ROOMS_LOAD`](#zpm_rooms_load).`HR_ORG_UNIT_ID`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `HR_ORG_UNIT_KEY` | varchar(127) / VARCHAR | NULL / yes | PK | Surrogate key of the HR org unit ("O" + HR_ORG_UNIT_ID). | `O10004158`, `O10004208`, `O10004235` |
| 2 | `HR_ORG_UNIT_ID` | varchar(127) / VARCHAR | NULL / yes | (UK) | HR organizational unit id (8 digits). | `10004158`, `10004208`, `10004235` |
| 3 | `HR_ORG_UNIT_TITLE` | varchar(127) / VARCHAR | NULL / no (1) |  | Name of the HR org unit. | `Student Outreach and Support`, `Masdar`, `Development Planning & Initi…` |
| 4 | `HR_ORG_UNIT_LEVEL` | varchar(127) / VARCHAR | NULL / no (14) |  | Level/type of the org unit (ALL MIT, TOP LEVEL, DEPARTMENTS, SUB DEPARTMENT, ...). | `DEPARTMENTS` |
| 5 | `HR_DEPARTMENT_CODE` | varchar(127) / VARCHAR | NULL / no (130) |  | HR department code (e.g. HR-068100). | `10004158`, `10004208`, `10004235` |
| 6 | `HR_DEPARTMENT_ABBR` | varchar(127) / VARCHAR | NULL / no (130) |  | HR department abbreviation (e.g. HR-443001). | `HR-443001`, `HR-401801`, `HR-410091` |
| 7 | `HR_DEPARTMENT_CODE_OLD` | varchar(127) / VARCHAR | NULL / no (130) |  | Old (legacy) HR department number. | `443001`, `401801`, `410091` |
| 8 | `HR_DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / no (130) |  | HR department name. | `Student Outreach and Support`, `Masdar`, `Development Planning & Initi…` |
| 9 | `HR_DEPARTMENT_NAME_LONG` | varchar(127) / VARCHAR | NULL / no (130) |  | Long HR department name. | `Student Outreach and Support`, `Masdar`, `Development Planning & Initi…` |
| 10 | `HR_DEPARTMENT_NAME_ALPHA` | varchar(127) / VARCHAR | NULL / no (149) |  | HR department name for alphabetical sorting. | `Student Outreach and Support`, `Masdar`, `Development Planning & Initi…` |
| 11 | `ORG_HIER_SCHOOL_AREA_NAME` | varchar(127) / VARCHAR | NULL / no (24) |  | School / area the unit belongs to. | `Dean for Student Life Area`, `Office of Provost Area`, `VP for Resource Development` |
| 12 | `ORG_HIER_TOP_LEVEL_NAME` | varchar(127) / VARCHAR | NULL / no (21) |  | Top-level area (Provost Area, Executive VP, ...). | `Provost Area`, `Executive Vice President Area` |
| 13 | `ORG_HIER_ROOT_NAME` | varchar(127) / VARCHAR | NULL / no (1) |  | Root of the hierarchy (MIT-All). *(constant in this extract)* | `MIT-All` |
| 14 | `HR_ORG_LEVEL1_ID` | varchar(127) / VARCHAR | NULL / no (64) | FK → HR_ORG_UNIT_NEW.HR_ORG_UNIT_ID | Org unit id of hierarchy level 1. *(constant in this extract)* | `10000000` |
| 15 | `HR_ORG_LEVEL1_SORT` | varchar(127) / VARCHAR | NULL / no (64) |  | Sort order of hierarchy level 1. *(constant in this extract)* | `1` |
| 16 | `HR_ORG_LEVEL1_NAME` | varchar(127) / VARCHAR | NULL / no (1) |  | Org unit name of hierarchy level 1. *(constant in this extract)* | `MIT-All` |
| 17 | `HR_ORG_LEVEL2_ID` | varchar(127) / VARCHAR | NULL / no (65) | FK → HR_ORG_UNIT_NEW.HR_ORG_UNIT_ID | Org unit id of hierarchy level 2. | `10000001`, `10000002` |
| 18 | `HR_ORG_LEVEL2_SORT` | varchar(127) / VARCHAR | NULL / no (65) |  | Sort order of hierarchy level 2. | `2`, `3` |
| 19 | `HR_ORG_LEVEL2_NAME` | varchar(127) / VARCHAR | NULL / no (65) |  | Org unit name of hierarchy level 2. | `Provost Area`, `Executive Vice President Area` |
| 20 | `HR_ORG_LEVEL3_ID` | varchar(127) / VARCHAR | NULL / no (69) | FK → HR_ORG_UNIT_NEW.HR_ORG_UNIT_ID | Org unit id of hierarchy level 3. | `10000012`, `10000025`, `10000035` |
| 21 | `HR_ORG_LEVEL3_SORT` | varchar(127) / VARCHAR | NULL / no (69) |  | Sort order of hierarchy level 3. | `7`, `15`, `20` |
| 22 | `HR_ORG_LEVEL3_NAME` | varchar(127) / VARCHAR | NULL / no (69) |  | Org unit name of hierarchy level 3. | `Dean for Student Life Area`, `Office of Provost Area`, `VP for Resource Development` |
| 23 | `HR_ORG_LEVEL4_ID` | varchar(127) / VARCHAR | NULL / no (121) | FK → HR_ORG_UNIT_NEW.HR_ORG_UNIT_ID | Org unit id of hierarchy level 4. | `10002858`, `10000218`, `10000187` |
| 24 | `HR_ORG_LEVEL4_SORT` | varchar(127) / VARCHAR | NULL / no (121) |  | Sort order of hierarchy level 4. | `298`, `29`, `27` |
| 25 | `HR_ORG_LEVEL4_NAME` | varchar(127) / VARCHAR | NULL / no (121) |  | Org unit name of hierarchy level 4. | `Diversity and Community Invo…`, `Provost Office`, `Office VP Resource Development` |
| 26 | `HR_ORG_LEVEL5_ID` | varchar(127) / VARCHAR | NULL / no (369) | FK → HR_ORG_UNIT_NEW.HR_ORG_UNIT_ID | Org unit id of hierarchy level 5. | `10004158`, `10004208`, `10004235` |
| 27 | `HR_ORG_LEVEL5_SORT` | varchar(127) / VARCHAR | NULL / no (369) |  | Sort order of hierarchy level 5. | `365`, `368`, `372` |
| 28 | `HR_ORG_LEVEL5_NAME` | varchar(127) / VARCHAR | NULL / no (369) |  | Org unit name of hierarchy level 5. | `Student Outreach and Support`, `Masdar`, `Development Planning & Initi…` |
| 29 | `DLC_KEY` | varchar(127) / VARCHAR | NULL / no (200) | FK → MASTER_DEPT_HIERARCHY.DLC_KEY | DLC (Department/Lab/Center) key of the master department hierarchy (e.g. D_IDSS). | `D_DSL:HQ`, `D_MASDAR`, `D_RESDEV` |
| 30 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). | `03-DEC-24` |

### IAP_SUBJECT_CATEGORY

Lookup of IAP (Independent Activities Period, January term) activity categories.

**Rows:** 49 &nbsp; **Columns:** 4 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `IAP_SUBJECT_CATEGORY_iap_subject_category_key_idx` (IAP_SUBJECT_CATEGORY_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `IAP_SUBJECT_CATEGORY_KEY`  

**Referenced by:** [`IAP_SUBJECT_DETAIL`](#iap_subject_detail).`IAP_SUBJECT_CATEGORY_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `IAP_SUBJECT_CATEGORY_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Key (GUID) of the IAP category. | `B9953FF477EA12EFE0440003BAB0…`, `B9953FF477DA12EFE0440003BAB0…`, `B9953FF477C012EFE0440003BAB0…` |
| 2 | `IAP_CATEGORY_NAME` | varchar(127) / VARCHAR | NULL / no (1) |  | Category name. | `Global Opportunities`, `Management and Entrepreneurs…`, `Computers: Web Design and De…` |
| 3 | `IAP_CATEGORY_DESC` | varchar(127) / VARCHAR | NULL / no (12) |  | Category description. | `Featuring explorations on en…`, `Including accesibility issue…`, `Including writing techniques…` |
| 4 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### IAP_SUBJECT_DETAIL

IAP activities (term 2021JA): title, description, enrollment rules, fees and status; one row per activity, category and sponsor.

**Rows:** 465 &nbsp; **Columns:** 19 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `IAP_SUBJECT_DETAIL_iap_subject_category_key_idx` (IAP_SUBJECT_CATEGORY_KEY), `IAP_SUBJECT_DETAIL_iap_subject_person_key_idx` (IAP_SUBJECT_PERSON_KEY), `IAP_SUBJECT_DETAIL_iap_subject_session_key_idx` (IAP_SUBJECT_SESSION_KEY), `IAP_SUBJECT_DETAIL_iap_subject_sponsor_key_idx` (IAP_SUBJECT_SPONSOR_KEY), `IAP_SUBJECT_DETAIL_term_code_idx` (TERM_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `IAP_SUBJECT_SESSION_KEY, IAP_SUBJECT_CATEGORY_KEY, IAP_SUBJECT_SPONSOR_KEY`  
**Note:** IAP_SUBJECT_SESSION_KEY and IAP_SUBJECT_PERSON_KEY carry the same activity id.  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 1/1 values (100%) found
* `IAP_SUBJECT_CATEGORY_KEY` → [`IAP_SUBJECT_CATEGORY`](#iap_subject_category).`IAP_SUBJECT_CATEGORY_KEY`: 46/46 values (100%) found
* `IAP_SUBJECT_SPONSOR_KEY` → [`IAP_SUBJECT_SPONSOR`](#iap_subject_sponsor).`IAP_SUBJECT_SPONSOR_KEY`: 68/68 values (100%) found

**Referenced by:** [`IAP_SUBJECT_PERSON`](#iap_subject_person).`IAP_SUBJECT_PERSON_KEY`, [`IAP_SUBJECT_SESSION`](#iap_subject_session).`IAP_SUBJECT_SESSION_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `IAP_SUBJECT_CATEGORY_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK, FK → IAP_SUBJECT_CATEGORY.IAP_SUBJECT_CATEGORY_KEY | Key (GUID) of the IAP category. | `9289af8f50a3a6fb0150a483f24c…`, `B9953FF477BC12EFE0440003BAB0…`, `B9953FF477E512EFE0440003BAB0…` |
| 2 | `IAP_SUBJECT_SPONSOR_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK, FK → IAP_SUBJECT_SPONSOR.IAP_SUBJECT_SPONSOR_KEY | Key (GUID) of the IAP sponsor. | `B979A5B907E6644BE0440003BAB0…`, `B979A5B90923644BE0440003BAB0…`, `B979A5B907E4644BE0440003BAB0…` |
| 3 | `IAP_SUBJECT_SESSION_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Activity id (GUID) used to link sessions. | `9289afec70152d3f0175324c2314…`, `9289afec754ffaf20175769fd493…` |
| 4 | `IAP_SUBJECT_PERSON_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX | Activity id (GUID) used to link persons. | `9289afec70152d3f0175324c2314…`, `9289afec754ffaf20175769fd493…` |
| 5 | `ACTIVITY_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | Title of the IAP activity. | `Mathematics of Big Data & Ma…`, `Private Pilot Ground School …` |
| 6 | `ACTIVITY_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Description of the activity (HTML). | `<p>Big Data describes a new …`, `<p>Would you like to fly a p…` |
| 7 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). *(constant in this extract)* | `2021JA` |
| 8 | `ENROLLMENT_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Enrollment type (advance sign-up, drop-in, ...). | `Advance sign-up required` |
| 9 | `MAX_ENROLLMENT` | int / INTEGER | NULL / no (324) |  | Maximum number of participants. | `30` |
| 10 | `ATTENDANCE` | varchar(127) / VARCHAR | NULL / yes |  | Attendance requirement. | `Participants must attend all…` |
| 11 | `PREREQUISITES` | varchar(127) / VARCHAR | NULL / no (328) |  | Prerequisites (free text / subject list). | `Matrix Mathematics`, `Register for 16.687 (U-level…` |
| 12 | `FEE` | int / INTEGER | NULL / no (435) |  | Participation fee. |  |
| 13 | `FEE_REASON` | varchar(127) / VARCHAR | NULL / no (435) |  | Reason for the fee. |  |
| 14 | `PREREG_DEADLINE` | varchar(255) / VARCHAR | NULL / no (230) |  | Pre-registration deadline. |  |
| 15 | `CREATE_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the record was created. | `16-OCT-20`, `29-OCT-20` |
| 16 | `LAST_ACTIVITY_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date of the last change of the record in the source system. | `26-OCT-20`, `02-NOV-20` |
| 17 | `IS_MULTIPLE_SESSION` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: activity has multiple sessions. | `Y` |
| 18 | `IS_CANCELLED` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: activity cancelled. | `N` |
| 19 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### IAP_SUBJECT_PERSON

People (leaders, contacts, sponsors) associated with an IAP activity.

**Rows:** 1,113 &nbsp; **Columns:** 9 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `IAP_SUBJECT_PERSON_iap_subject_person_key_idx` (IAP_SUBJECT_PERSON_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key:** none identified.  
**Note:** IAP_SUBJECT_PERSON_KEY is the activity id and repeats per person; (IAP_SUBJECT_PERSON_KEY, PERSON_NAME) is unique but PERSON_NAME is nullable.  

**Foreign keys:**

* `IAP_SUBJECT_PERSON_KEY` → [`IAP_SUBJECT_DETAIL`](#iap_subject_detail).`IAP_SUBJECT_PERSON_KEY`: 142/390 values (36%) found (activity id (1:n); only 142 of 390 present)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `IAP_SUBJECT_PERSON_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → IAP_SUBJECT_DETAIL.IAP_SUBJECT_PERSON_KEY | Activity id (GUID) used to link persons. | `9289afed754ffd470175d682a2c6…`, `9289afed754ffd4701761f17368a…`, `9289afed754ffd470176215b862a…` |
| 2 | `PERSON_ROLE` | varchar(127) / VARCHAR | NULL / no (25) |  | Role of the person (Activity leader, Contact, Sponsor). | `Activity leader`, `Session leader` |
| 3 | `PERSON_MIT_AFFILIATION` | varchar(127) / VARCHAR | NULL / no (414) |  | MIT affiliation (Staff, Faculty, Student, ...). | `Staff`, `Senior Lecturer`, `Other MIT` |
| 4 | `PERSON_NAME` | varchar(127) / VARCHAR | NULL / no (25) |  | Name of the person. | `Willie Hewitt`, `Junaid Ochoa`, `Rufus Armstrong` |
| 5 | `PERSON_LOCATION` | varchar(127) / VARCHAR | NULL / no (964) |  | Office location of the person. |  |
| 6 | `PERSON_EMAIL` | varchar(127) / VARCHAR | NULL / no (727) |  | E-mail of the person. |  |
| 7 | `PERSON_ORGANIZATION` | varchar(127) / VARCHAR | NULL / no (1,113) |  | Organization of the person. *Always NULL in this extract.* |  |
| 8 | `PERSON_TITLE` | varchar(127) / VARCHAR | NULL / no (1,113) |  | Title of the person. *Always NULL in this extract.* |  |
| 9 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### IAP_SUBJECT_SESSION

Individual sessions (date, time, location) of IAP activities.

**Rows:** 1,199 &nbsp; **Columns:** 10 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `IAP_SUBJECT_SESSION_iap_subject_session_key_idx` (IAP_SUBJECT_SESSION_KEY), `IAP_SUBJECT_SESSION_session_location_idx` (SESSION_LOCATION)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key:** none identified.  
**Note:** No key: IAP_SUBJECT_SESSION_KEY is the activity id (repeats per session) and the table contains 42 fully duplicated rows.  

**Foreign keys:**

* `IAP_SUBJECT_SESSION_KEY` → [`IAP_SUBJECT_DETAIL`](#iap_subject_detail).`IAP_SUBJECT_SESSION_KEY`: 142/421 values (34%) found (activity id (1:n); only 142 of 421 activities present in the detail table)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `IAP_SUBJECT_SESSION_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → IAP_SUBJECT_DETAIL.IAP_SUBJECT_SESSION_KEY | Activity id (GUID) used to link sessions. | `9289afed754ffd47017648cdb4d4…`, `9289afed754ffd470175e73d10e6…`, `9289afed754ffd4701763e859b99…` |
| 2 | `SESSION_SEQUENCE` | int / INTEGER | NULL / no (1,199) |  | Sequence number of the session. *Always NULL in this extract.* |  |
| 3 | `SESSION_TITLE` | varchar(127) / VARCHAR | NULL / no (534) |  | Session title. |  |
| 4 | `SESSION_DESCRIPTION` | varchar(127) / VARCHAR | NULL / no (606) |  | Session description. |  |
| 5 | `SESSION_LOCATION` | varchar(127) / VARCHAR | NULL / no (116) | IDX | Session location. | `Virtual`, `On Zoom`, `Zoom land` |
| 6 | `SESSION_DATE` | varchar(255) / VARCHAR | NULL / no (69) |  | Session date. | `14-JAN-21`, `15-JAN-21`, `20-JAN-21` |
| 7 | `SESSION_START_TIME` | varchar(127) / VARCHAR | NULL / no (62) |  | Session start time. | `1100AM`, `1030AM`, `0500PM` |
| 8 | `SESSION_END_TIME` | varchar(127) / VARCHAR | NULL / no (62) |  | Session end time. | `1200PM`, `1130AM`, `0600PM` |
| 9 | `HAS_SESSION_INFO` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: session details available. | `Y`, `N` |
| 10 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### IAP_SUBJECT_SPONSOR

Lookup of sponsoring units of IAP activities.

**Rows:** 68 &nbsp; **Columns:** 4 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `IAP_SUBJECT_SPONSOR_iap_subject_sponsor_key_idx` (IAP_SUBJECT_SPONSOR_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `IAP_SUBJECT_SPONSOR_KEY`  

**Referenced by:** [`IAP_SUBJECT_DETAIL`](#iap_subject_detail).`IAP_SUBJECT_SPONSOR_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `IAP_SUBJECT_SPONSOR_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Key (GUID) of the IAP sponsor. | `B979A5B908DC644BE0440003BAB0…`, `B979A5B907E3644BE0440003BAB0…`, `9289af8f4909030401491a7599e3…` |
| 2 | `SPONSOR_NAME` | varchar(127) / VARCHAR | NULL / no (1) |  | Name of the sponsor. | `Office of Religious, Spiritu…`, `Sloan School of Management`, `Global Studies and Languages` |
| 3 | `SPONSOR_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Type of sponsor (Academic Department, Lab, Student Group, ...). | `Administrative Department`, `Academic Department` |
| 4 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### IR_INSTITUTION

Institutional Research list of external educational institutions (IPEDS/Carnegie style) with address and category.

**Rows:** 10,000 &nbsp; **Columns:** 13 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `INSTITUTION_ID`  

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `INSTITUTION_ID` | varchar(127) / VARCHAR | NULL / yes | PK | Institution id (IPEDS unit id). | `235583`, `407708`, `184746` |
| 2 | `INSTITUTION_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Institution name. | `Highlights Beauty Schools`, `Hohokus School of Trade and …`, `Genesee Community College` |
| 3 | `ALTERNATE_INSTITUTION_NAME` | varchar(127) / VARCHAR | NULL / no (8,473) |  | Alternate name. | `Gene Juarez Academy of Beauty`, `Gene Juarez Academy of Beaut…`, `General Technical Institute-…` |
| 4 | `STREET_ADDRESS` | varchar(127) / VARCHAR | NULL / no (1,196) |  | Street address. | `24255 Van Ry Boulevard, Suit…`, `2222 So. 314 St`, `634 Market Street` |
| 5 | `CITY` | varchar(127) / VARCHAR | NULL / no (128) |  | City. | `Mountlake Terrace`, `FEDERAL WAY`, `Paterson` |
| 6 | `ZIP` | varchar(127) / VARCHAR | NULL / no (5,524) |  | ZIP code. | `98043`, `98003`, `7513` |
| 7 | `STATE` | varchar(127) / VARCHAR | NULL / no (5,532) |  | State abbreviation. | `WA`, `NJ`, `NY` |
| 8 | `COUNTRY_CODE` | varchar(127) / VARCHAR | NULL / no (1) |  | ISO country code. | `US` |
| 9 | `COUNTRY` | varchar(127) / VARCHAR | NULL / yes |  | Country name. | `UNITED STATES` |
| 10 | `INSTITUTION_CATEGORY_VALUE` | int / INTEGER | NULL / yes |  | Carnegie classification value. | `-3`, `2` |
| 11 | `INSTITUTION_CATEGORY_LABEL` | varchar(127) / VARCHAR | NULL / yes |  | Carnegie classification label. | `Not applicable, not in Carne…`, `Associate's--Public Rural-se…` |
| 12 | `INSTITUTION_SORT_ORDER` | varchar(127) / VARCHAR | NULL / no (5) |  | Sort order. | `900`, `30` |
| 13 | `RECORD_CREATED_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the record was created. | `17-JUL-14` |

### LIBRARY_COURSE_INSTRUCTOR

Library course-reserve view of course/instructor combinations per term with department and library unit.

**Rows:** 10,000 &nbsp; **Columns:** 9 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `LIBRARY_COURSE_INSTRUCTOR_instructor_name_idx` (INSTRUCTOR_NAME), `LIBRARY_COURSE_INSTRUCTOR_library_course_instructor_key_idx` (LIBRARY_COURSE_INSTRUCTOR_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `LIBRARY_COURSE_INSTRUCTOR_KEY` *(intended; not unique/not null in the data)*  
**Note:** Key = SUBJECT-INSTRUCTOR+TERM:SUBJECT; 1 duplicate value in 10,000 rows.  

**Referenced by:** [`LIBRARY_RESERVE_MATRL_DETAIL`](#library_reserve_matrl_detail).`LIBRARY_COURSE_INSTRUCTOR_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `LIBRARY_COURSE_INSTRUCTOR_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK* | Key SUBJECT-INSTRUCTOR+TERM:SUBJECT. | `21W.794-RICHARDSON2010JA:21W…`, `6.087-HURST2010JA:6.087`, `ESD.34-COMBS2010JA:ESD.34` |
| 2 | `COURSE_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Course (subject) name. | `Graduate Technical Writing W…`, `Practical Programming in C`, `System Architecture` |
| 3 | `INSTRUCTOR_NAME` | varchar(127) / VARCHAR | NULL / yes | IDX | Instructor name. | `Richardson, Safwan`, `Hurst, Darcie`, `Combs, Karina` |
| 4 | `DEPARTMENT` | varchar(127) / VARCHAR | NULL / yes |  | Department ("code - name"). | `21W - Writing & Humanistic S…`, `06 - Electrical Eng & Comput…`, `Engineering Systems Division` |
| 5 | `DATE_FROM` | varchar(255) / VARCHAR | NULL / yes |  | Start date of validity. | `04-JAN-10`, `07-SEP-10` |
| 6 | `DATE_TO` | varchar(255) / VARCHAR | NULL / yes |  | End date of validity. | `31-JAN-10`, `29-JAN-10`, `02-JAN-11` |
| 7 | `UNIT_CODE` | varchar(127) / VARCHAR | NULL / no (1,637) |  | Library unit code. | `Hayden`, `ENG`, `DEW` |
| 8 | `UNIT` | varchar(127) / VARCHAR | NULL / no (1,647) |  | Library unit (branch) name. | `Hayden`, `Barker`, `Dewey` |
| 9 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). | `01-FEB-10`, `18-NOV-10` |

### LIBRARY_MATERIAL_STATUS

Lookup of library reserve material status codes (required, recommended, reserve only, ...).

**Rows:** 6 &nbsp; **Columns:** 4 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `LIBRARY_MATERIAL_STATUS_library_material_status_key_idx` (LIBRARY_MATERIAL_STATUS_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `LIBRARY_MATERIAL_STATUS_KEY`  

**Referenced by:** [`LIBRARY_RESERVE_MATRL_DETAIL`](#library_reserve_matrl_detail).`LIBRARY_MATERIAL_STATUS_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `LIBRARY_MATERIAL_STATUS_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Material status key. | `U`, `R`, `N` |
| 2 | `LIBRARY_MATERIAL_STATUS_CODE` | varchar(127) / VARCHAR | NULL / yes | (UK) | Material status code. | `U`, `R`, `N` |
| 3 | `LIBRARY_MATERIAL_STATUS` | varchar(127) / VARCHAR | NULL / no (1) |  | Material status description. | `Unknown`, `Non-Required Course Material`, `Reserve only` |
| 4 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `23-DEC-21` |

### LIBRARY_RESERVE_CATALOG

Bibliographic records (title, author, publisher, ISBN, call number) of items placed on course reserve.

**Rows:** 10,000 &nbsp; **Columns:** 12 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `LIBRARY_RESERVE_CATALOG_library_reserve_catalog_key_idx` (LIBRARY_RESERVE_CATALOG_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `LIBRARY_RESERVE_CATALOG_KEY` *(intended; not unique/not null in the data)*  
**Note:** Key equals CATALOG_SYSTEM_NUMBER; it is unique after removing 371 fully duplicated rows.  

**Referenced by:** [`LIBRARY_RESERVE_MATRL_DETAIL`](#library_reserve_matrl_detail).`LIBRARY_RESERVE_CATALOG_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `LIBRARY_RESERVE_CATALOG_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK* | Reserve catalog record key (= catalog system number). | `74053`, `3847`, `26379` |
| 2 | `CATALOG_TITLE` | varchar(127) / VARCHAR | NULL / no (2,542) |  | Title of the item. | `This course is cross-listed …`, `ON GOLD MOUNTAIN : THE ONE-H…` |
| 3 | `CATALOG_AUTHOR_NAME` | varchar(127) / VARCHAR | NULL / no (5,293) |  | Author. | `SEE, LISA` |
| 4 | `CATALOG_YEAR` | varchar(127) / VARCHAR | NULL / yes |  | Publication year (0 = unknown). | `2000`, `0` |
| 5 | `CATALOG_PUBLISHER` | varchar(127) / VARCHAR | NULL / no (4,974) |  | Publisher. | `NEW YORK VINTAGE 1996` |
| 6 | `CATALOG_CALL_NUMBER` | varchar(127) / VARCHAR | NULL / no (4,554) |  | Library call number. |  |
| 7 | `CATALOG_ISBN` | varchar(127) / VARCHAR | NULL / no (5,231) |  | ISBN. | `9780795304941` |
| 8 | `CATALOG_SYSTEM_NUMBER` | varchar(127) / VARCHAR | NULL / yes |  | Library system record number. | `74053`, `3847`, `26379` |
| 9 | `CATALOG_RECORD_CREATE_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Creation date of the catalog record. | `19-APR-12`, `28-SEP-01`, `19-JAN-05` |
| 10 | `CATALOG_RECORD_UPDATE_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Last update of the catalog record. | `02-FEB-13`, `19-SEP-02`, `05-JAN-06` |
| 11 | `RECORD_COUNTER` | int / INTEGER | NULL / yes |  | Constant 1; used for counting rows in reports. *(constant in this extract)* | `1` |
| 12 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). | `03-FEB-13`, `13-MAR-08`, `29-MAY-14` |

### LIBRARY_RESERVE_MATRL_DETAIL

Fact/bridge table linking reserve catalog items to course instructors and library subject offerings, with material status.

**Rows:** 10,000 &nbsp; **Columns:** 7 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `LIBRARY_RESERVE_MATRL_DETAIL_library_course_instructor_key_idx` (LIBRARY_COURSE_INSTRUCTOR_KEY), `LIBRARY_RESERVE_MATRL_DETAIL_library_material_status_key_idx` (LIBRARY_MATERIAL_STATUS_KEY), `LIBRARY_RESERVE_MATRL_DETAIL_library_reserve_catalog_key_idx` (LIBRARY_RESERVE_CATALOG_KEY), `LIBRARY_RESERVE_MATRL_DETAIL_library_subject_offered_key_idx` (LIBRARY_SUBJECT_OFFERED_KEY), `LIBRARY_RESERVE_MATRL_DETAIL_subject_id_idx` (SUBJECT_ID), `LIBRARY_RESERVE_MATRL_DETAIL_term_code_idx` (TERM_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `LIBRARY_COURSE_INSTRUCTOR_KEY, LIBRARY_RESERVE_CATALOG_KEY`  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 8/8 values (100%) found
* `LIBRARY_COURSE_INSTRUCTOR_KEY` → [`LIBRARY_COURSE_INSTRUCTOR`](#library_course_instructor).`LIBRARY_COURSE_INSTRUCTOR_KEY`: 1613/1614 values (100%) found
* `LIBRARY_RESERVE_CATALOG_KEY` → [`LIBRARY_RESERVE_CATALOG`](#library_reserve_catalog).`LIBRARY_RESERVE_CATALOG_KEY`: 636/8268 values (8%) found (by name; extract has low overlap)
* `LIBRARY_SUBJECT_OFFERED_KEY` → [`LIBRARY_SUBJECT_OFFERED`](#library_subject_offered).`LIBRARY_SUBJECT_OFFERED_KEY`: 760/1550 values (49%) found (49% match (partial extract))
* `LIBRARY_MATERIAL_STATUS_KEY` → [`LIBRARY_MATERIAL_STATUS`](#library_material_status).`LIBRARY_MATERIAL_STATUS_KEY`: 5/5 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `LIBRARY_COURSE_INSTRUCTOR_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK, FK → LIBRARY_COURSE_INSTRUCTOR.LIBRARY_COURSE_INSTRUCTOR_KEY | Key SUBJECT-INSTRUCTOR+TERM:SUBJECT. | `4.602-VANCE2010SP:4.602` |
| 2 | `LIBRARY_RESERVE_CATALOG_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK, FK → LIBRARY_RESERVE_CATALOG.LIBRARY_RESERVE_CATALOG_KEY | Reserve catalog record key (= catalog system number). | `57409`, `57408`, `57407` |
| 3 | `LIBRARY_SUBJECT_OFFERED_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → LIBRARY_SUBJECT_OFFERED.LIBRARY_SUBJECT_OFFERED_KEY | Key SUBJECT_ID + TERM_CODE. | `4.6022010SP` |
| 4 | `LIBRARY_MATERIAL_STATUS_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → LIBRARY_MATERIAL_STATUS.LIBRARY_MATERIAL_STATUS_KEY | Material status key. | `U` |
| 5 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). | `2010SP` |
| 6 | `SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX | Subject (class) number, e.g. 6.003 (subject code "." subject number). | `4.602` |
| 7 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). | `07-MAY-10` |

### LIBRARY_SUBJECT_OFFERED

Subjects offered per term as used by the libraries: subject/master subject, department, school, responsible faculty and enrollment.

**Rows:** 10,000 &nbsp; **Columns:** 20 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `LIBRARY_SUBJECT_OFFERED_course_number_idx` (COURSE_NUMBER), `LIBRARY_SUBJECT_OFFERED_library_subject_offered_key_idx` (LIBRARY_SUBJECT_OFFERED_KEY), `LIBRARY_SUBJECT_OFFERED_master_subject_id_idx` (MASTER_SUBJECT_ID), `LIBRARY_SUBJECT_OFFERED_master_subject_id_sort_idx` (MASTER_SUBJECT_ID_SORT), `LIBRARY_SUBJECT_OFFERED_offer_dept_code_idx` (OFFER_DEPT_CODE), `LIBRARY_SUBJECT_OFFERED_responsible_faculty_mit_id_idx` (RESPONSIBLE_FACULTY_MIT_ID), `LIBRARY_SUBJECT_OFFERED_subject_id_idx` (SUBJECT_ID), `LIBRARY_SUBJECT_OFFERED_subject_id_sort_idx` (SUBJECT_ID_SORT), `LIBRARY_SUBJECT_OFFERED_term_code_idx` (TERM_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `LIBRARY_SUBJECT_OFFERED_KEY`  
**Note:** Key = SUBJECT_ID + TERM_CODE.  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 52/52 values (100%) found
* `OFFER_DEPT_CODE` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 16/16 values (100%) found
* `COURSE_NUMBER` → [`SIS_SUBJECT_CODE`](#sis_subject_code).`SUBJECT_CODE`: 16/16 values (100%) found
* `MASTER_COURSE_NUMBER` → [`SIS_SUBJECT_CODE`](#sis_subject_code).`SUBJECT_CODE`: 37/37 values (100%) found
* `RESPONSIBLE_FACULTY_MIT_ID` → [`EMPLOYEE_DIRECTORY`](#employee_directory).`MIT_ID`: 760/1464 values (52%) found (person reference; only ~50% match because the directory extract is partial)

**Referenced by:** [`LIBRARY_RESERVE_MATRL_DETAIL`](#library_reserve_matrl_detail).`LIBRARY_SUBJECT_OFFERED_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `LIBRARY_SUBJECT_OFFERED_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Key SUBJECT_ID + TERM_CODE. | `1.002009FA`, `1.002010FA`, `1.002010SP` |
| 2 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). | `2009FA`, `2010FA`, `2010SP` |
| 3 | `MASTER_COURSE_NUMBER` | varchar(127) / VARCHAR | NULL / yes | FK → SIS_SUBJECT_CODE.SUBJECT_CODE | Course number (subject code) of the master subject. | `1` |
| 4 | `MASTER_COURSE_NUMBER_SORT` | varchar(127) / VARCHAR | NULL / yes |  | Master course number padded for sorting. | `1` |
| 5 | `MASTER_COURSE_NUMBER_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Name of the master course (department). | `Civil and Environmental Eng` |
| 6 | `MASTER_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX | Master subject id (the leading subject of a joint/meets-with cluster). | `1.00` |
| 7 | `MASTER_SUBJECT_ID_SORT` | varchar(127) / VARCHAR | NULL / yes | IDX | MASTER_SUBJECT_ID padded for sorting. | `1.00` |
| 8 | `COURSE_NUMBER` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SIS_SUBJECT_CODE.SUBJECT_CODE | Course number (= subject code, e.g. 6, 18, HAA). | `1` |
| 9 | `COURSE_NUMBER_SORT` | varchar(127) / VARCHAR | NULL / yes |  | Course number padded for sorting. | `1` |
| 10 | `COURSE_NUMBER_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Name of the course (department). | `Civil and Environmental Eng` |
| 11 | `SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX | Subject (class) number, e.g. 6.003 (subject code "." subject number). | `1.00` |
| 12 | `SUBJECT_ID_SORT` | varchar(127) / VARCHAR | NULL / yes | IDX | SUBJECT_ID padded for correct sorting. | `1.00` |
| 13 | `SUBJECT_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | Subject title. | `Intro Comp & Engr Prob Solving` |
| 14 | `OFFER_DEPT_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Code of the department offering the subject. | `1` |
| 15 | `OFFER_DEPT_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Name of the offering department. | `Civil and Environmental Eng` |
| 16 | `OFFER_SCHOOL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Name of the offering school. | `Engineering` |
| 17 | `RESPONSIBLE_FACULTY_NAME` | varchar(127) / VARCHAR | NULL / no (105) |  | Name of the responsible faculty member ("Last, First"). | `Frank, Antonia`, `Mejia, Zaara` |
| 18 | `RESPONSIBLE_FACULTY_MIT_ID` | varchar(127) / VARCHAR | NULL / no (105) | IDX, FK → EMPLOYEE_DIRECTORY.MIT_ID | MIT id of the responsible faculty member. | `932601932`, `983243659` |
| 19 | `NUM_ENROLLED_STUDENTS` | int / INTEGER | NULL / yes |  | Number of enrolled students. | `122`, `99`, `111` |
| 20 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### MASTER_DEPT_DCODE_PARENT

Department (D_CODE) to parent department mapping of the master department hierarchy, with numeric ids.

**Rows:** 340 &nbsp; **Columns:** 7 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `DEPT_ID`  
**Note:** D_CODE is unique too (alternate key). PARENT_ID references DEPT_ID of the same table.  

**Foreign keys:**

* `D_CODE` → [`MASTER_DEPT_HIERARCHY`](#master_dept_hierarchy).`DLC_KEY`: 310/340 values (91%) found (91% match)
* `PARENT_ID` → [`MASTER_DEPT_DCODE_PARENT`](#master_dept_dcode_parent).`DEPT_ID`: 30/31 values (97%) found (self reference (30 of 31 parents found))

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `DEPT_ID` | int / INTEGER | NULL / yes | PK | Numeric department id. | `11396`, `11397`, `11398` |
| 2 | `D_CODE` | varchar(127) / VARCHAR | NULL / yes | (UK), FK → MASTER_DEPT_HIERARCHY.DLC_KEY | DLC code (D_...) of the department. | `D_RLE`, `D_BIOLOGY`, `D_PRES_AREA` |
| 3 | `D_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Department name. | `Research Lab Of Electronics`, `Biology`, `President's area` |
| 4 | `PARENT_ID` | int / INTEGER | NULL / yes | FK → MASTER_DEPT_DCODE_PARENT.DEPT_ID | Numeric id of the parent department. | `11493`, `12263`, `10000` |
| 5 | `PARENT_D_CODE` | varchar(127) / VARCHAR | NULL / yes |  | D_CODE of the parent department. | `D_VPRES`, `D_SCHOOL_SCI`, `D_ALL` |
| 6 | `PARENT_D_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Name of the parent department. | `VP Research`, `School of Science`, `All Departments` |
| 7 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### MASTER_DEPT_HIERARCHY

Master department hierarchy: one row per DLC (Department/Lab/Center) with its hierarchy levels 1-5. Central conformed department dimension.

**Rows:** 310 &nbsp; **Columns:** 14 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `MASTER_DEPT_HIERARCHY_dlc_key_idx` (DLC_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `DLC_KEY`  
**Note:** DLC_KEY = DLC_CODE. Referenced by DLC_KEY columns of many tables.  

**Referenced by:** [`FAC_ORGANIZATION`](#fac_organization).`D_CODE`, [`FCLT_ORGANIZATION`](#fclt_organization).`DLC_KEY`, [`FCLT_ORGANIZATION_HIST`](#fclt_organization_hist).`DLC_KEY`, [`FCLT_ORG_DLC_KEY`](#fclt_org_dlc_key).`DLC_KEY`, [`HR_ORG_UNIT`](#hr_org_unit).`DLC_KEY`, [`HR_ORG_UNIT_NEW`](#hr_org_unit_new).`DLC_KEY`, [`MASTER_DEPT_DCODE_PARENT`](#master_dept_dcode_parent).`D_CODE`, [`MASTER_DEPT_HIERARCHY_LINKS`](#master_dept_hierarchy_links).`DLC_CODE`, [`MASTER_DEPT_HIERARCHY_LINKS`](#master_dept_hierarchy_links).`DLC_KEY`, [`PROFIT_CENTER_GROUP`](#profit_center_group).`DLC_KEY`, [`ROLES_FIN_PA`](#roles_fin_pa).`DLC_KEY`, [`SIS_DEPARTMENT`](#sis_department).`DLC_KEY`, [`SPACE_UNIT`](#space_unit).`DLC_KEY`, [`SPACE_UNIT2`](#space_unit2).`DLC_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `HIERARCHY_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Hierarchy type (Standard Hierarchy). *(constant in this extract)* | `Standard Hierarchy` |
| 2 | `DLC_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | DLC (Department/Lab/Center) key of the master department hierarchy (e.g. D_IDSS). | `D_DOF_CORE`, `D_DOF_RESERVE`, `D_DOF_RESIDENCE` |
| 3 | `DLC_CODE` | varchar(127) / VARCHAR | NULL / yes | (UK) | DLC code (same as DLC_KEY). | `D_DOF_CORE`, `D_DOF_RESERVE`, `D_DOF_RESIDENCE` |
| 4 | `DLC_NAME` | varchar(127) / VARCHAR | NULL / yes |  | DLC name. | `Facilities Building Core (ha…`, `Facilities Provost Reserved`, `Facilities Residences` |
| 5 | `MASTER_DEPT_HIER_LEVEL_1_CODE` | varchar(127) / VARCHAR | NULL / yes |  | Hierarchy level 1 DLC code (D_ALL). *(constant in this extract)* | `D_ALL` |
| 6 | `MASTER_DEPT_HIER_LEVEL_1_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Hierarchy level 1 name. *(constant in this extract)* | `All Departments` |
| 7 | `MASTER_DEPT_HIER_LEVEL_2_CODE` | varchar(127) / VARCHAR | NULL / yes |  | Hierarchy level 2 DLC code (area). | `D_EXECVP_AREA` |
| 8 | `MASTER_DEPT_HIER_LEVEL_2_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Hierarchy level 2 name. | `Executive Vice President's A…` |
| 9 | `MASTER_DEPT_HIER_LEVEL_3_CODE` | varchar(127) / VARCHAR | NULL / no (56) |  | Hierarchy level 3 DLC code (school/sub-area). | `D_FINANCE_AREA` |
| 10 | `MASTER_DEPT_HIER_LEVEL_3_NAME` | varchar(127) / VARCHAR | NULL / no (56) |  | Hierarchy level 3 name. | `VP Finance Area` |
| 11 | `MASTER_DEPT_HIER_LEVEL_4_CODE` | varchar(127) / VARCHAR | NULL / no (301) |  | Hierarchy level 4 DLC code. |  |
| 12 | `MASTER_DEPT_HIER_LEVEL_4_NAME` | varchar(127) / VARCHAR | NULL / no (301) |  | Hierarchy level 4 name. |  |
| 13 | `MASTER_DEPT_HIER_LEVEL_5_CODE` | varchar(127) / VARCHAR | NULL / no (310) |  | Hierarchy level 5 DLC code. *Always NULL in this extract.* |  |
| 14 | `MASTER_DEPT_HIER_LEVEL_5_NAME` | varchar(127) / VARCHAR | NULL / no (310) |  | Hierarchy level 5 name. *Always NULL in this extract.* |  |

### MASTER_DEPT_HIERARCHY_LINKS

Links each DLC to objects in other systems (funds centers, profit centers, facilities orgs, HR org units, SIS units, ...).

**Rows:** 10,000 &nbsp; **Columns:** 7 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `DLC_KEY, LINKED_OBJECT_KEY`  

**Foreign keys:**

* `DLC_KEY` → [`MASTER_DEPT_HIERARCHY`](#master_dept_hierarchy).`DLC_KEY`: 127/127 values (100%) found
* `DLC_CODE` → [`MASTER_DEPT_HIERARCHY`](#master_dept_hierarchy).`DLC_CODE`: 127/127 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `HIERARCHY_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Hierarchy type (Standard Hierarchy). *(constant in this extract)* | `Standard Hierarchy` |
| 2 | `LINK_TYPE_CODE` | varchar(127) / VARCHAR | NULL / yes |  | Type code of the linked object (FC funds center, PMIT profit center, FORG facilities org, ORGU/ORG2 HR org unit, SIS, BAG). | `FC` |
| 3 | `LINK_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Description of the link type. | `Standard Funds Center` |
| 4 | `DLC_KEY` | varchar(127) / VARCHAR | NULL / yes | PK, FK → MASTER_DEPT_HIERARCHY.DLC_KEY | DLC (Department/Lab/Center) key of the master department hierarchy (e.g. D_IDSS). | `D_MPC`, `D_IDSS` |
| 5 | `DLC_CODE` | varchar(127) / VARCHAR | NULL / yes | FK → MASTER_DEPT_HIERARCHY.DLC_CODE | DLC code (same as DLC_KEY). | `D_MPC`, `D_IDSS` |
| 6 | `LINKED_OBJECT_KEY` | varchar(127) / VARCHAR | NULL / yes | PK | Key of the linked object in the other system. | `FC_MPC`, `FC100071`, `FC208887` |
| 7 | `LINKED_OBJECT_CODE` | varchar(127) / VARCHAR | NULL / yes |  | Code of the linked object. | `FC_MPC`, `FC100071`, `FC208887` |

### MIT_HOLIDAY_CLOSING_CALENDAR

Calendar of MIT holidays and special closings.

**Rows:** 580 &nbsp; **Columns:** 4 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `HOLIDAY_CLOSING_DATE, HOLIDAY_CLOSING_TYPE`  
**Note:** A date can be both a standard holiday and a special closing, therefore the date alone is not unique.  

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `HOLIDAY_CLOSING_DATE` | varchar(255) / VARCHAR | NULL / yes | PK | Date of the holiday / closing. | `28-NOV-03`, `25-DEC-03`, `01-JAN-04` |
| 2 | `HOLIDAY_CLOSING_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Name of the holiday / closing. | `MIT Day After Thanksgiving`, `MIT Christmas Day`, `MIT New Year's Day` |
| 3 | `HOLIDAY_CLOSING_TYPE` | varchar(127) / VARCHAR | NULL / yes | PK | Standard Holiday or Special Holiday/Closing. | `Standard Holiday` |
| 4 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### MIT_STUDENT_DIRECTORY

Public student directory: name, office, phone, e-mail, department and student year.

**Rows:** 10,000 &nbsp; **Columns:** 12 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `MIT_STUDENT_DIRECTORY_department_idx` (DEPARTMENT), `MIT_STUDENT_DIRECTORY_full_name_idx` (FULL_NAME), `MIT_STUDENT_DIRECTORY_office_location_idx` (OFFICE_LOCATION)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key:** none identified.  
**Note:** No identifier column; contains 49 fully duplicated rows.  

**Foreign keys:**

* `DEPARTMENT` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 49/49 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FIRST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | First name. | `Pauline`, `Luis`, `Tariq` |
| 2 | `MIDDLE_NAME` | varchar(127) / VARCHAR | NULL / no (5,759) |  | Middle name / initial. | `B`, `M`, `Lee` |
| 3 | `LAST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Last name. | `Brandt`, `Buckley`, `Lee` |
| 4 | `FULL_NAME` | varchar(127) / VARCHAR | NULL / yes | IDX | Full name ("Last, First M."). | `Brandt, Pauline B.`, `Buckley, Luis M.`, `Lee, Tariq Lee.` |
| 5 | `OFFICE_LOCATION` | varchar(127) / VARCHAR | NULL / no (9,636) | IDX | Office room (building-room). | `3-317H` |
| 6 | `OFFICE_PHONE` | varchar(127) / VARCHAR | NULL / no (9,948) |  | Office phone number. |  |
| 7 | `EMAIL_ADDRESS` | varchar(127) / VARCHAR | NULL / no (57) |  | E-mail address. | `paulineb@worker.com`, `luisb@worker.com`, `tariql@worker.com` |
| 8 | `DEPARTMENT` | varchar(127) / VARCHAR | NULL / no (8) | IDX, FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Department code of the student's major. | `3`, `2`, `6` |
| 9 | `DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / no (8) |  | Department name. | `Materials Science and Eng`, `Mechanical Engineering`, `Electrical Eng & Computer Sci` |
| 10 | `STUDENT_YEAR` | varchar(127) / VARCHAR | NULL / no (12) |  | Student year (1-4 = undergraduate year, G = graduate). | `G` |
| 11 | `FULL_NAME_UPPERCASE` | varchar(127) / VARCHAR | NULL / yes |  | Full name in uppercase (for searching). | `BRANDT, PAULINE B.`, `BUCKLEY, LUIS M.`, `LEE, TARIQ LEE.` |
| 12 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### MOIRA_LIST

Moira (MIT list/group management system) lists with flags for mailing list, group, NFS group, public and hidden.

**Rows:** 10,000 &nbsp; **Columns:** 9 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `MOIRA_LIST_moira_list_key_idx` (MOIRA_LIST_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `MOIRA_LIST_KEY` *(intended; not unique/not null in the data)*  
**Note:** Intended key MOIRA_LIST_KEY (= list name) has 8,815 distinct values in 10,000 rows (duplicates and conflicting rows).  

**Referenced by:** [`MOIRA_LIST_DETAIL`](#moira_list_detail).`MOIRA_LIST_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `MOIRA_LIST_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK* | Moira list key (= list name). | `cat-duo-users`, `quince-mountain`, `quest-fortune-iguana` |
| 2 | `MOIRA_LIST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Moira list name. | `cat-duo-users`, `quince-mountain`, `quest-fortune-iguana` |
| 3 | `MOIRA_LIST_DESCRIPTION` | varchar(127) / VARCHAR | NULL / no (10,000) |  | List description. *Always NULL in this extract.* |  |
| 4 | `IS_ACTIVE` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: record is active. *(constant in this extract)* | `Y` |
| 5 | `IS_MOIRA_MAILING_LIST` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: list is a mailing list. | `Y` |
| 6 | `IS_MOIRA_GROUP` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: list is a group. | `N` |
| 7 | `IS_NFS_GROUP` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: list is an NFS group. | `N` |
| 8 | `IS_PUBLIC` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: list is public. | `N` |
| 9 | `IS_HIDDEN` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: list is hidden. *(constant in this extract)* | `N` |

### MOIRA_LIST_DETAIL

Membership of Moira lists: one row per list, owner and member.

**Rows:** 10,000 &nbsp; **Columns:** 8 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `MOIRA_LIST_DETAIL_moira_list_key_idx` (MOIRA_LIST_KEY), `MOIRA_LIST_DETAIL_moira_list_member_idx` (MOIRA_LIST_MEMBER), `MOIRA_LIST_DETAIL_moira_list_member_mit_id_idx` (MOIRA_LIST_MEMBER_MIT_ID), `MOIRA_LIST_DETAIL_moira_list_owner_key_idx` (MOIRA_LIST_OWNER_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `` *(candidate key; not fully unique in the data)*  
**Note:** (MOIRA_LIST_KEY, MOIRA_LIST_OWNER_KEY, MOIRA_LIST_MEMBER) has 9 duplicates in 10,000 rows.  

**Foreign keys:**

* `MOIRA_LIST_MEMBER_MIT_ID` → [`EMPLOYEE_DIRECTORY`](#employee_directory).`MIT_ID`: 1004/3978 values (25%) found (person reference; partial match)
* `MOIRA_LIST_KEY` → [`MOIRA_LIST`](#moira_list).`MOIRA_LIST_KEY`: 1498/6395 values (23%) found (by name; 23% match (partial extract))
* `MOIRA_LIST_OWNER_KEY` → [`MOIRA_LIST_OWNER`](#moira_list_owner).`MOIRA_LIST_OWNER_KEY`: 1589/3966 values (40%) found (by name; 40% match (partial extract))
* `MOIRA_LIST_MEMBER` → [`WAREHOUSE_USERS`](#warehouse_users).`KRB_NAME`: 2735/6469 values (42%) found (logical (Kerberos user name), partial match)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `MOIRA_LIST_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → MOIRA_LIST.MOIRA_LIST_KEY | Moira list key (= list name). | `peach-river`, `banana-dog-nectar`, `ocean-vulture` |
| 2 | `MOIRA_LIST_OWNER_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → MOIRA_LIST_OWNER.MOIRA_LIST_OWNER_KEY | Owner key (OWNER_TYPE + OWNER). | `LISTquokka-lemon`, `LISTyak-goose`, `USERrabbit-honeydew` |
| 3 | `MOIRA_LIST_MEMBER` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → WAREHOUSE_USERS.KRB_NAME | Member (Kerberos name, list or string). | `axels2`, `ronnieg`, `lc` |
| 4 | `MOIRA_LIST_MEMBER_FULL_NAME` | varchar(127) / VARCHAR | NULL / no (5,093) |  | Full name of the member. | `Sloan, Axel`, `Griffith, Ronnie`, `Frost, Georgina` |
| 5 | `MOIRA_LIST_MEMBER_MIT_ID` | varchar(127) / VARCHAR | NULL / no (5,093) | IDX, FK → EMPLOYEE_DIRECTORY.MIT_ID | MIT id of the member. | `984301411`, `969631698`, `974858347` |
| 6 | `LAST_UPDATE_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date of the last update of the record. | `17-OCT-23`, `12-AUG-21`, `18-SEP-21` |
| 7 | `COUNTER` | int / INTEGER | NULL / yes |  | Constant 1; used for counting rows in reports. *(constant in this extract)* | `1` |
| 8 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### MOIRA_LIST_OWNER

Owners of Moira lists (owner can be a user, a Kerberos principal or another list).

**Rows:** 10,000 &nbsp; **Columns:** 4 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `MOIRA_LIST_OWNER_moira_list_owner_key_idx` (MOIRA_LIST_OWNER_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `MOIRA_LIST_OWNER_KEY` *(intended; not unique/not null in the data)*  
**Note:** Key = OWNER_TYPE + OWNER; unique after removing 958 fully duplicated rows.  

**Referenced by:** [`MOIRA_LIST_DETAIL`](#moira_list_detail).`MOIRA_LIST_OWNER_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `MOIRA_LIST_OWNER_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK* | Owner key (OWNER_TYPE + OWNER). | `LIST56.928-tangerine-snake`, `LIST69.377-keeper-xenon`, `LIST75.187-vivid-fortune` |
| 2 | `OWNER` | varchar(127) / VARCHAR | NULL / yes |  | Owner name (user, Kerberos principal or list). | `56.928-tangerine-snake`, `69.377-keeper-xenon`, `75.187-vivid-fortune` |
| 3 | `OWNER_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Owner type (USER, KERBEROS, LIST). | `LIST` |
| 4 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### OPA_PERSON_CURRENT

Current persons subject to Outside Professional Activities (OPA) reporting: job, appointment, sabbatical and consulting data. EMPTY in this database.

**Rows:** 0 &nbsp; **Columns:** 31 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `MIT_ID` *(inferred from naming; table is empty)*  

**Foreign keys:**

* `HR_ORG_UNIT_ID` → [`HR_ORG_UNIT_NEW`](#hr_org_unit_new).`HR_ORG_UNIT_ID`: no values found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `MIT_ID` | varchar(127) / VARCHAR | NULL / - | PK? | MIT person identifier (9 digits). |  |
| 2 | `FULL_NAME` | varchar(127) / VARCHAR | NULL / - |  | Full name ("Last, First M."). |  |
| 3 | `FORM_OF_ADDRESS_SHORT` | varchar(127) / VARCHAR | NULL / - |  | Form of address (Mr., Ms., Dr., Prof.). |  |
| 4 | `FIRST_NAME` | varchar(127) / VARCHAR | NULL / - |  | First name. |  |
| 5 | `MIDDLE_NAME` | varchar(127) / VARCHAR | NULL / - |  | Middle name / initial. |  |
| 6 | `LAST_NAME` | varchar(127) / VARCHAR | NULL / - |  | Last name. |  |
| 7 | `KRB_NAME_UPPERCASE` | varchar(127) / VARCHAR | NULL / - |  | Kerberos user name in uppercase. |  |
| 8 | `EMAIL_ADDRESS` | varchar(127) / VARCHAR | NULL / - |  | E-mail address. |  |
| 9 | `JOB_ID` | varchar(127) / VARCHAR | NULL / - |  | HR job id. |  |
| 10 | `JOB_TITLE` | varchar(127) / VARCHAR | NULL / - |  | Job title (e.g. Professor). |  |
| 11 | `ADMIN_EMPLOYEE_TYPE` | varchar(127) / VARCHAR | NULL / - |  | Administrative employee type. |  |
| 12 | `HR_DEPARTMENT_CODE_OLD` | varchar(127) / VARCHAR | NULL / - |  | Old (legacy) HR department number. |  |
| 13 | `HR_DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / - |  | HR department name. |  |
| 14 | `HR_ORG_UNIT_ID` | varchar(127) / VARCHAR | NULL / - | FK → HR_ORG_UNIT_NEW.HR_ORG_UNIT_ID | HR organizational unit id (8 digits). |  |
| 15 | `ADMIN_ORG_UNIT_TITLE` | varchar(127) / VARCHAR | NULL / - |  | Org unit of an administrative appointment. |  |
| 16 | `ADMIN_POSITION_TITLE` | varchar(127) / VARCHAR | NULL / - |  | Position title of an administrative appointment. |  |
| 17 | `PAYROLL_RANK` | varchar(127) / VARCHAR | NULL / - |  | Payroll rank (Faculty Tenured, Grad Std RA, Support Staff, ...). |  |
| 18 | `IS_FACULTY` | varchar(127) / VARCHAR | NULL / - |  | Y/N flag: person is faculty. |  |
| 19 | `EMPLOYMENT_PERCENT` | int / INTEGER | NULL / - |  | Employment percentage. |  |
| 20 | `IS_CONSULT_PRIV` | varchar(31) / VARCHAR | NULL / - |  | Y/N flag: has consulting privilege. |  |
| 21 | `IS_PAID_APPT` | varchar(127) / VARCHAR | NULL / - |  | Y/N flag: paid appointment. |  |
| 22 | `IS_SUMMER_SESSION_APPT` | varchar(127) / VARCHAR | NULL / - |  | Y/N flag: summer session appointment. |  |
| 23 | `SUMMER_SESSION_MONTHS` | int / INTEGER | NULL / - |  | Number of summer session months. |  |
| 24 | `IS_SABBATICAL` | varchar(127) / VARCHAR | NULL / - |  | Y/N flag: on sabbatical. |  |
| 25 | `SABBATICAL_BEGIN_DATE` | varchar(255) / VARCHAR | NULL / - |  | Sabbatical start date. |  |
| 26 | `SABBATICAL_END_DATE` | varchar(255) / VARCHAR | NULL / - |  | Sabbatical end date. |  |
| 27 | `IS_OPA_REQUIRED` | varchar(31) / VARCHAR | NULL / - |  | Y/N flag: OPA report required. |  |
| 28 | `IS_6MO_APPT` | varchar(127) / VARCHAR | NULL / - |  | Y/N flag: six-month appointment. |  |
| 29 | `PERSONNEL_SUBAREA` | varchar(127) / VARCHAR | NULL / - |  | HR personnel subarea. |  |
| 30 | `PERSONNEL_SUBAREA_CODE` | varchar(127) / VARCHAR | NULL / - |  | HR personnel subarea code. |  |
| 31 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / - |  | Date the row was loaded into the data warehouse (DD-MON-YY). |  |

### PERSON_AUTH_AREA

Flags per user name indicating which authorization areas (financial, HR full/limited, payroll) a user holds.

**Rows:** 10,000 &nbsp; **Columns:** 6 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key:** none identified.  
**Note:** USER_NAME repeats (5,330 distinct / 10,000 rows); many fully duplicated rows.  

**Foreign keys:**

* `USER_NAME` → [`WAREHOUSE_USERS`](#warehouse_users).`KRB_NAME_UPPERCASE`: 3022/5330 values (57%) found (logical (Kerberos user name), 57% match)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `USER_NAME` | varchar(127) / VARCHAR | NULL / no (2) | FK → WAREHOUSE_USERS.KRB_NAME_UPPERCASE | User name (Kerberos name in uppercase). | `RIHANNAC`, `JT`, `ANASTASIAT` |
| 2 | `HAS_FINANCIAL_AUTH` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: user has financial authorizations. | `N` |
| 3 | `HAS_HR_FULL_AUTH` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: user has full HR authorizations. | `N` |
| 4 | `HAS_HR_LIMITED_AUTH` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: user has limited HR authorizations. | `N` |
| 5 | `HAS_PAYROLL_AUTH` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: user has payroll authorizations. | `N` |
| 6 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### PROFIT_CENTER_GROUP

Profit-center hierarchy (8 levels) with DLC mapping. EMPTY in this database.

**Rows:** 0 &nbsp; **Columns:** 24 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `PROFIT_CENTER_KEY` *(inferred from naming; table is empty)*  

**Foreign keys:**

* `DLC_KEY` → [`MASTER_DEPT_HIERARCHY`](#master_dept_hierarchy).`DLC_KEY`: no values found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `PROFIT_CENTER_KEY` | varchar(127) / VARCHAR | NULL / - | PK? | Profit center key. |  |
| 2 | `PROFIT_CENTER_ID` | varchar(127) / VARCHAR | NULL / - |  | Profit center id. |  |
| 3 | `PROFIT_CENTER_NAME` | varchar(127) / VARCHAR | NULL / - |  | Profit center name. |  |
| 4 | `PC_LEVEL1_SORT` | int / INTEGER | NULL / - |  | Profit-center category sort order at level 1. |  |
| 5 | `PC_LEVEL1_CATEGORY` | varchar(127) / VARCHAR | NULL / - |  | Profit-center category name at level 1. |  |
| 6 | `PC_LEVEL2_SORT` | int / INTEGER | NULL / - |  | Profit-center category sort order at level 2. |  |
| 7 | `PC_LEVEL2_CATEGORY` | varchar(127) / VARCHAR | NULL / - |  | Profit-center category name at level 2. |  |
| 8 | `PC_LEVEL3_SORT` | int / INTEGER | NULL / - |  | Profit-center category sort order at level 3. |  |
| 9 | `PC_LEVEL3_CATEGORY` | varchar(127) / VARCHAR | NULL / - |  | Profit-center category name at level 3. |  |
| 10 | `PC_LEVEL4_SORT` | int / INTEGER | NULL / - |  | Profit-center category sort order at level 4. |  |
| 11 | `PC_LEVEL4_CATEGORY` | varchar(127) / VARCHAR | NULL / - |  | Profit-center category name at level 4. |  |
| 12 | `PC_LEVEL5_SORT` | int / INTEGER | NULL / - |  | Profit-center category sort order at level 5. |  |
| 13 | `PC_LEVEL5_CATEGORY` | varchar(127) / VARCHAR | NULL / - |  | Profit-center category name at level 5. |  |
| 14 | `PC_LEVEL6_SORT` | int / INTEGER | NULL / - |  | Profit-center category sort order at level 6. |  |
| 15 | `PC_LEVEL6_CATEGORY` | varchar(127) / VARCHAR | NULL / - |  | Profit-center category name at level 6. |  |
| 16 | `PC_LEVEL7_SORT` | int / INTEGER | NULL / - |  | Profit-center category sort order at level 7. |  |
| 17 | `PC_LEVEL7_CATEGORY` | varchar(127) / VARCHAR | NULL / - |  | Profit-center category name at level 7. |  |
| 18 | `PC_LEVEL8_SORT` | int / INTEGER | NULL / - |  | Profit-center category sort order at level 8. |  |
| 19 | `PC_LEVEL8_CATEGORY` | varchar(127) / VARCHAR | NULL / - |  | Profit-center category name at level 8. |  |
| 20 | `DLC_KEY` | varchar(127) / VARCHAR | NULL / - | FK → MASTER_DEPT_HIERARCHY.DLC_KEY | DLC (Department/Lab/Center) key of the master department hierarchy (e.g. D_IDSS). |  |
| 21 | `DLC_NAME` | varchar(127) / VARCHAR | NULL / - |  | DLC name. |  |
| 22 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / - |  | Date the row was loaded into the data warehouse (DD-MON-YY). |  |
| 23 | `PROFIT_CENTER_GROUP_CODE` | varchar(127) / VARCHAR | NULL / - |  | Profit center group code. |  |
| 24 | `PROFIT_CENTER_GROUP_NAME` | varchar(127) / VARCHAR | NULL / - |  | Profit center group name. |  |

### ROLES_FIN_PA

Financial "primary authorizer" roles: which user may act for which DLC.

**Rows:** 1,395 &nbsp; **Columns:** 2 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `USERNAME, DLC_KEY`  

**Foreign keys:**

* `DLC_KEY` → [`MASTER_DEPT_HIERARCHY`](#master_dept_hierarchy).`DLC_KEY`: 272/292 values (93%) found (93% match)
* `USERNAME` → [`WAREHOUSE_USERS`](#warehouse_users).`KRB_NAME`: 234/338 values (69%) found (logical (Kerberos user name), 69% match)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `USERNAME` | varchar(127) / VARCHAR | NULL / yes | PK, FK → WAREHOUSE_USERS.KRB_NAME | User name (Kerberos name). | `tb3`, `bushrav` |
| 2 | `DLC_KEY` | varchar(127) / VARCHAR | NULL / yes | PK, FK → MASTER_DEPT_HIERARCHY.DLC_KEY | DLC (Department/Lab/Center) key of the master department hierarchy (e.g. D_IDSS). | `D_BATES`, `D_LNS`, `D_ANTHRO` |

### SE_PERSON

Person dimension (SE = "subject evaluation"/system person feed): Kerberos name, full name, payroll rank, organization and employee type.

**Rows:** 10,000 &nbsp; **Columns:** 12 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `SE_PERSON_full_name_idx` (FULL_NAME), `SE_PERSON_mit_id_idx` (MIT_ID)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `MIT_ID`  

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `MIT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | MIT person identifier (9 digits). | `973880462`, `978618470`, `916510075` |
| 2 | `KRB_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Kerberos user name (MIT login). | `hattiem`, `eliseh5`, `tv5` |
| 3 | `FULL_NAME` | varchar(127) / VARCHAR | NULL / yes | IDX | Full name ("Last, First M."). | `Morse, Hattie`, `Holland, Elise Curry.`, `Vance, Troy Y.` |
| 4 | `PAYROLL_RANK` | varchar(127) / VARCHAR | NULL / yes |  | Payroll rank (Faculty Tenured, Grad Std RA, Support Staff, ...). | `Grad Std RA` |
| 5 | `POSITION_TITLE` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Position title. *Always NULL in this extract.* |  |
| 6 | `IS_ACTIVE` | varchar(31) / VARCHAR | NULL / yes |  | Y/N flag: record is active. *(constant in this extract)* | `Y` |
| 7 | `OFFICE_LOCATION` | varchar(127) / VARCHAR | NULL / no (3,730) |  | Office room (building-room). |  |
| 8 | `ORGANIZATION` | varchar(127) / VARCHAR | NULL / yes |  | Organization (department) name of the person. | `Chemistry`, `Operations Research Center`, `Mechanical Engineering` |
| 9 | `FIRST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | First name. | `Hattie`, `Elise`, `Troy` |
| 10 | `LAST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Last name. | `Morse`, `Holland`, `Vance` |
| 11 | `MIDDLE_NAME` | varchar(127) / VARCHAR | NULL / no (5,270) |  | Middle name / initial. | `Curry`, `Y` |
| 12 | `EMPLOYEE_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Employee type (Faculty, Support Staff, Student, ...). | `Student` |

### SIS_ADMIN_DEPARTMENT

Lookup of administrative departments in the Student Information System (SIS).

**Rows:** 179 &nbsp; **Columns:** 7 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `SIS_ADMIN_DEPARTMENT_sis_admin_department_code_idx` (SIS_ADMIN_DEPARTMENT_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `SIS_ADMIN_DEPARTMENT_CODE`  

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |
| 2 | `SIS_ADMIN_DEPARTMENT_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Code of the SIS administrative department. | `ADM`, `BUR`, `CP` |
| 3 | `SIS_ADMIN_DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Name of the SIS administrative department. | `Admissions Office`, `Student Financial Services`, `Campus Police` |
| 4 | `DEPARTMENT_PHONE_AREA_CODE` | varchar(127) / VARCHAR | NULL / no (179) |  | Phone area code of the department. *Always NULL in this extract.* |  |
| 5 | `DEPARTMENT_PHONE_NUMBER` | varchar(127) / VARCHAR | NULL / no (102) |  | Phone number of the department. | `2683470`, `6547381`, `3240096` |
| 6 | `CLEARING_COST_COLLECTOR` | varchar(127) / VARCHAR | NULL / no (116) |  | Cost collector used for clearing charges. | `1133500`, `1646800` |
| 7 | `LAST_ACTIVITY_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date of the last change of the record in the source system. | `12-AUG-96`, `15-OCT-98` |

### SIS_COURSE_DESCRIPTION

SIS "course" (degree program / major, e.g. Course 10 = Chemical Engineering) definitions per level (U/G) with validity terms, CIP code and degree information.

**Rows:** 695 &nbsp; **Columns:** 22 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `SIS_COURSE_DESCRIPTION_cip_program_code_idx` (CIP_PROGRAM_CODE), `SIS_COURSE_DESCRIPTION_course_idx` (COURSE), `SIS_COURSE_DESCRIPTION_department_idx` (DEPARTMENT)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `SIS_COURSE_DESCRIPTION_KEY`  
**Note:** Key = COURSE + "::" + COURSE_LEVEL.  

**Foreign keys:**

* `CIP_PROGRAM_CODE` → [`CIP`](#cip).`PROGRAM_CODE`: 56/64 values (88%) found (88% match)
* `DEPARTMENT` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 72/72 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `SIS_COURSE_DESCRIPTION_KEY` | varchar(127) / VARCHAR | NULL / yes | PK | Key COURSE::COURSE_LEVEL. | `10::G`, `10::U`, `10:A:G` |
| 2 | `COURSE` | varchar(127) / VARCHAR | NULL / yes | IDX | SIS course (major/program) code, e.g. "10", "6-2", "12 CSD". | `10`, `10 A`, `10 AD` |
| 3 | `COURSE_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Name of the course (program). | `Chemical Engineering`, `Chemical Eng Practice-SM`, `Chemical Eng Practice-Doctoral` |
| 4 | `COURSE_DESCRIPTION_LONG` | varchar(127) / VARCHAR | NULL / no (5) |  | Long name of the course (program). | `Chemical Engineering`, `Chemical Engineering (Course…`, `Chemical-Biological Engineer…` |
| 5 | `DEPARTMENT` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Department code owning the course. | `10` |
| 6 | `DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Department name. | `Chemical Engineering` |
| 7 | `DEPT_NAME_IN_COMMENCEMENT_BK` | varchar(127) / VARCHAR | NULL / no (118) |  | Department name as printed in the commencement book. | `Department of Chemical Engin…` |
| 8 | `SCHOOL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | School name. | `Engineering` |
| 9 | `SCHOOL_NAME_IN_COMMENCEMENT_BK` | varchar(127) / VARCHAR | NULL / no (75) |  | School name as printed in the commencement book. | `School of Engineering` |
| 10 | `FROM_TERM` | varchar(127) / VARCHAR | NULL / yes |  | First term of validity (000000 = beginning of time). | `000000`, `2000FA`, `2004SP` |
| 11 | `FROM_TERM_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Readable first term of validity. | `Beginning of Time`, `Fall Term 1999-2000`, `Spring Term 2003-2004` |
| 12 | `THRU_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Last term of validity (999999 = end of time). | `999999` |
| 13 | `THRU_TERM_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Readable last term of validity. | `End of Time` |
| 14 | `COURSE_OPTION` | varchar(127) / VARCHAR | NULL / no (93) |  | Program option / track. | `A`, `AD`, `B` |
| 15 | `COURSE_LEVEL` | varchar(127) / VARCHAR | NULL / yes |  | Course level (U=undergraduate, G=graduate). | `G`, `U` |
| 16 | `CIP_PROGRAM_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → CIP.PROGRAM_CODE | CIP code of the program. | `140701`, `140702` |
| 17 | `IS_DEGREE_GRANTING` | varchar(31) / VARCHAR | NULL / yes |  | Y/N flag: unit/program grants degrees. | `N`, `Y` |
| 18 | `DEFAULT_ULTIMATE_DEGREE` | varchar(127) / VARCHAR | NULL / no (11) |  | Default ultimate degree of the program (SB, PHD, NDG = non-degree). | `NDG`, `SB`, `SM` |
| 19 | `GRADAUTE_LEVEL` | varchar(127) / VARCHAR | NULL / no (410) |  | Graduate level (misspelled duplicate of GRADUATE_LEVEL). | `Masters`, `Doctoral` |
| 20 | `GRADUATE_LEVEL` | varchar(127) / VARCHAR | NULL / no (410) |  | Graduate level indicator. | `Masters`, `Doctoral` |
| 21 | `LAST_ACTIVITY_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date of the last change of the record in the source system. | `23-JUL-15`, `13-SEP-19`, `25-APR-05` |
| 22 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### SIS_DEPARTMENT

SIS academic department dimension with school, budget code, commencement-book names and DLC mapping.

**Rows:** 128 &nbsp; **Columns:** 13 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `SIS_DEPARTMENT_department_code_idx` (DEPARTMENT_CODE), `SIS_DEPARTMENT_school_code_idx` (SCHOOL_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `DEPARTMENT_CODE` *(intended; not unique/not null in the data)*  
**Note:** DEPARTMENT_CODE is unique but NULL for one "Not Available" row; DEPARTMENT_FULL_NAME is a fully unique alternate key.  

**Foreign keys:**

* `DLC_KEY` → [`MASTER_DEPT_HIERARCHY`](#master_dept_hierarchy).`DLC_KEY`: 71/71 values (100%) found

**Referenced by:** [`CIS_COURSE_CATALOG`](#cis_course_catalog).`DEPARTMENT_CODE`, [`COURSE_CATALOG_SUBJECT_OFFERED`](#course_catalog_subject_offered).`DEPARTMENT_CODE`, [`DRUPAL_COURSE_CATALOG`](#drupal_course_catalog).`DEPARTMENT_CODE`, [`LIBRARY_SUBJECT_OFFERED`](#library_subject_offered).`OFFER_DEPT_CODE`, [`MIT_STUDENT_DIRECTORY`](#mit_student_directory).`DEPARTMENT`, [`SIS_COURSE_DESCRIPTION`](#sis_course_description).`DEPARTMENT`, [`SIS_SUBJECT_CODE`](#sis_subject_code).`DEPARTMENT_CODE`, [`STUDENT_DEGREE_PROGRAM`](#student_degree_program).`DEPARTMENT`, [`STUDENT_DEPARTMENT`](#student_department).`DEPARTMENT_CODE`, [`SUBJECT_ENROLLABLE`](#subject_enrollable).`OFFER_DEPT_CODE`, [`SUBJECT_GROUPING`](#subject_grouping).`DEPARTMENT_CODE`, [`SUBJECT_OFFERED`](#subject_offered).`OFFER_DEPT_CODE`, [`SUBJECT_OFFERED_SUMMARY`](#subject_offered_summary).`OFFER_DEPT_CODE`, [`SUBJECT_SELECTOR`](#subject_selector).`DEPARTMENT_CODE`, [`SUBJECT_SUMMARY`](#subject_summary).`DEPARTMENT_CODE`, [`TIP_SUBJECT_OFFERED`](#tip_subject_offered).`OFFER_DEPT_CODE`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `DEPARTMENT_CODE` | varchar(127) / VARCHAR | NULL / no (1) | IDX, PK* | Academic department code (e.g. 6, 18, IDS). | `IDS`, `ESD`, `PXL` |
| 2 | `DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Department name. | `Inst for Data, Syst, & Soc`, `Engineering Systems Division`, `Interphase/Seminar XL` |
| 3 | `DEPARTMENT_FULL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Department code and name combined. | `IDS-Inst for Data, Syst, & Soc`, `ESD-Engineering Systems Divi…`, `PXL-Interphase/Seminar XL` |
| 4 | `SCHOOL_CODE` | varchar(127) / VARCHAR | NULL / no (1) | IDX | School code (E=Engineering, S=Science, H=HASS, M=Management, A=Architecture, W=Computing, ...). | `W`, `E`, `X` |
| 5 | `SCHOOL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | School name. | `Schwarzman Coll of Comp`, `Engineering`, `MIT, non-academic` |
| 6 | `DEPT_BUDGET_CODE` | varchar(127) / VARCHAR | NULL / no (39) |  | Budget (cost) code of the department. | `68100` |
| 7 | `IS_DEGREE_GRANTING` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: unit/program grants degrees. | `Y`, `N` |
| 8 | `DEPT_NAME_IN_COMMENCEMENT_BK` | varchar(127) / VARCHAR | NULL / no (72) |  | Department name as printed in the commencement book. | `Institute for Data, Systems,…`, `Engineering Systems Division` |
| 9 | `SCHOOL_NAME_IN_COMMENCEMENT_BK` | varchar(127) / VARCHAR | NULL / no (59) |  | School name as printed in the commencement book. | `Schwarzman College of Comput…`, `School of Engineering` |
| 10 | `DEPARTMENT_NAME_HISTORY` | varchar(127) / VARCHAR | NULL / no (115) |  | Note on historic name/school changes. | `Was in Sch of Eng until 12/3…` |
| 11 | `DEPARTMENT_LAST_ACTIVITY_DATE` | varchar(255) / VARCHAR | NULL / no (1) |  | Date of the last change of the department record. | `07-OCT-20`, `18-NOV-99`, `27-MAR-12` |
| 12 | `DLC_KEY` | varchar(127) / VARCHAR | NULL / no (6) | FK → MASTER_DEPT_HIERARCHY.DLC_KEY | DLC (Department/Lab/Center) key of the master department hierarchy (e.g. D_IDSS). | `D_IDSS`, `D_STU_SPECIAL` |
| 13 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### SIS_LOOKUP

Generic SIS code lookup (registration group/type/status, enrollment status, HGN, load level).

**Rows:** 67 &nbsp; **Columns:** 4 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `LOOKUP_TYPE, CODE`  
**Note:** CODE is NULL in 2 rows.  

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `LOOKUP_TYPE` | varchar(127) / VARCHAR | NULL / yes | PK | Lookup domain (Registration Group/Type/Status, Enrollment Status, HGN, Load Level). | `Load Level` |
| 2 | `CODE` | varchar(127) / VARCHAR | NULL / no (2) | PK | Lookup code. | `3Q`, `ET`, `FS` |
| 3 | `DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Description of the code. | `3/4 Time`, `Early Thesis`, `Full Time Senior` |
| 4 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### SIS_SUBJECT_CODE

Lookup of subject codes (the prefix of a subject id, e.g. "6" in 6.003) with owning department and school.

**Rows:** 221 &nbsp; **Columns:** 8 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `SIS_SUBJECT_CODE_course_number_idx` (COURSE_NUMBER), `SIS_SUBJECT_CODE_department_code_idx` (DEPARTMENT_CODE), `SIS_SUBJECT_CODE_school_code_idx` (SCHOOL_CODE), `SIS_SUBJECT_CODE_subject_code_idx` (SUBJECT_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `SUBJECT_CODE`  
**Note:** SUBJECT_CODE = COURSE_NUMBER.  

**Foreign keys:**

* `DEPARTMENT_CODE` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 60/61 values (98%) found

**Referenced by:** [`CIS_COURSE_CATALOG`](#cis_course_catalog).`SUBJECT_CODE`, [`COURSE_CATALOG_SUBJECT_OFFERED`](#course_catalog_subject_offered).`SUBJECT_CODE`, [`DRUPAL_COURSE_CATALOG`](#drupal_course_catalog).`SUBJECT_CODE`, [`LIBRARY_SUBJECT_OFFERED`](#library_subject_offered).`COURSE_NUMBER`, [`LIBRARY_SUBJECT_OFFERED`](#library_subject_offered).`MASTER_COURSE_NUMBER`, [`SUBJECT_OFFERED`](#subject_offered).`COURSE_NUMBER`, [`SUBJECT_OFFERED`](#subject_offered).`MASTER_COURSE_NUMBER`, [`SUBJECT_OFFERED_SUMMARY`](#subject_offered_summary).`COURSE_NUMBER`, [`TIP_SUBJECT_OFFERED`](#tip_subject_offered).`COURSE_NUMBER`, [`TIP_SUBJECT_OFFERED`](#tip_subject_offered).`MASTER_COURSE_NUMBER`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `COURSE_NUMBER` | varchar(127) / VARCHAR | NULL / yes | IDX, (UK) | Course number (identical to SUBJECT_CODE). | `WCM`, `CC`, `MCL` |
| 2 | `SUBJECT_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Subject code = prefix of the subject id (course number, e.g. 6, 18, 21W). | `WCM`, `CC`, `MCL` |
| 3 | `SUBJECT_CODE_DESC` | varchar(127) / VARCHAR | NULL / no (4) |  | Description of the subject code. | `Wellesley, Cinema & Media Stud`, `Concourse`, `Liberal Arts` |
| 4 | `DEPARTMENT_CODE` | varchar(127) / VARCHAR | NULL / no (31) | IDX, FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Academic department code (e.g. 6, 18, IDS). | `NIW`, `CON`, `NIA` |
| 5 | `DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / no (37) |  | Department name. | `Wellesley Cross-Enrollment Pro`, `Concourse`, `Non-Institute-MFA/MCA` |
| 6 | `SCHOOL_CODE` | varchar(127) / VARCHAR | NULL / no (37) | IDX | School code (E=Engineering, S=Science, H=HASS, M=Management, A=Architecture, W=Computing, ...). | `Z`, `Y`, `A` |
| 7 | `SCHOOL_NAME` | varchar(127) / VARCHAR | NULL / no (37) |  | School name. | `Non-MIT`, `MIT, academic`, `Architecture and Planning` |
| 8 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### SIS_TERM_ADDRESS_CATEGORY

Lookup of student term-address categories (dormitories, fraternities, sororities, ILGs, off campus).

**Rows:** 112 &nbsp; **Columns:** 8 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `TERM_ADDRESS_CATEGORY_CODE`  

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `TERM_ADDRESS_CATEGORY_CODE` | varchar(127) / VARCHAR | NULL / yes | PK | Code of the term-address category (living group). | `ADP`, `BEX`, `BTP` |
| 2 | `TERM_ADDRESS_CATEGORY` | varchar(127) / VARCHAR | NULL / yes |  | Name of the living group. | `Alpha Delta Phi`, `Bexley Hall`, `Beta Theta Pi` |
| 3 | `LIVING_GROUP_TYPE` | varchar(127) / VARCHAR | NULL / no (9) |  | Living group type (D=dormitory, F=fraternity, S=sorority, I=ILG, O=off campus). | `F`, `D` |
| 4 | `LIVING_GROUP_TYPE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Description of the living group type. | `Fraternity`, `Dormitory` |
| 5 | `VALID_FROM_DATE` | varchar(255) / VARCHAR | NULL / no (1) |  | Start date of validity. | `14-FEB-17`, `14-FEB-94`, `16-FEB-94` |
| 6 | `VALID_THRU_DATE` | varchar(255) / VARCHAR | NULL / no (95) |  | End date of validity (NULL = still valid). |  |
| 7 | `LAST_ACTIVITY_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date of the last change of the record in the source system. | `14-FEB-17`, `16-FEB-94`, `22-FEB-94` |
| 8 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### SPACE_DETAIL

Room-level space detail (legacy space system): building, floor, space unit, usage and square footage.

**Rows:** 10,000 &nbsp; **Columns:** 11 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `SPACE_DETAIL_building_key_idx` (BUILDING_KEY), `SPACE_DETAIL_floor_key_idx` (FLOOR_KEY), `SPACE_DETAIL_space_unit_key_idx` (SPACE_UNIT_KEY), `SPACE_DETAIL_space_usage_key_idx` (SPACE_USAGE_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key:** none identified.  
**Note:** Intended key BUILDING_ROOM has 9,332 distinct values in 10,000 rows.  

**Foreign keys:**

* `BUILDING_KEY` → [`FAC_BUILDING`](#fac_building).`FAC_BUILDING_KEY`: 29/29 values (100%) found
* `BUILDING_COMPONENT` → [`FCLT_BUILDING`](#fclt_building).`FCLT_BUILDING_KEY`: 34/34 values (100%) found (building component = building number)
* `FLOOR_KEY` → [`SPACE_FLOOR`](#space_floor).`FLOOR_KEY`: 27/27 values (100%) found
* `SPACE_UNIT_KEY` → [`SPACE_UNIT`](#space_unit).`SPACE_UNIT_KEY`: 66/66 values (100%) found
* `SPACE_USAGE_KEY` → [`SPACE_USAGE`](#space_usage).`SPACE_USAGE_KEY`: 61/61 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `BUILDING_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → FAC_BUILDING.FAC_BUILDING_KEY | Building key (= building number). | `1` |
| 2 | `FLOOR_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SPACE_FLOOR.FLOOR_KEY | Floor code (references SPACE_FLOOR). | `0` |
| 3 | `SPACE_UNIT_KEY` | varchar(127) / VARCHAR | NULL / no (3) | IDX, FK → SPACE_UNIT.SPACE_UNIT_KEY | Space unit key (department number). | `63000` |
| 4 | `SPACE_USAGE_KEY` | int / INTEGER | NULL / yes | IDX, FK → SPACE_USAGE.SPACE_USAGE_KEY | Space usage key. | `35`, `36` |
| 5 | `BUILDING_ROOM` | varchar(127) / VARCHAR | NULL / yes |  | Building and room ("14-0551"). | `1-080`, `1-082F`, `1-025F` |
| 6 | `BUILDING_ROOM_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Building and room name. | `1-080`, `1-082F`, `1-025F` |
| 7 | `ROOM_NUMBER` | varchar(127) / VARCHAR | NULL / yes |  | Room number. | `80`, `82F`, `25F` |
| 8 | `ROOM_SQUARE_FOOTAGE` | int / INTEGER | NULL / yes |  | Room area (sq ft). | `1033`, `147`, `271` |
| 9 | `ROOM_COUNTER` | int / INTEGER | NULL / yes |  | Constant 1; used for counting rooms. *(constant in this extract)* | `1` |
| 10 | `BUILDING_COMPONENT` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_BUILDING.FCLT_BUILDING_KEY | Building component (= building number). | `1` |
| 11 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### SPACE_FLOOR

Lookup of floor codes used by the legacy space tables.

**Rows:** 49 &nbsp; **Columns:** 4 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `SPACE_FLOOR_floor_key_idx` (FLOOR_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FLOOR_KEY`  

**Referenced by:** [`SPACE_DETAIL`](#space_detail).`FLOOR_KEY`, [`ZPM_ROOMS_LOAD`](#zpm_rooms_load).`FLOOR`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FLOOR_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Floor key (= floor code). | `0`, `00`, `000` |
| 2 | `FLOOR` | varchar(127) / VARCHAR | NULL / yes |  | Floor code. | `0`, `00`, `000` |
| 3 | `FLOOR_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Floor name. | `0 Floor`, `00 Floor`, `000 Floor` |
| 4 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### SPACE_SUPERVISOR_USAGE

Space usage per supervisor (principal investigator): departments, number of supervisees, square footage and research volume ratios.

**Rows:** 2,135 &nbsp; **Columns:** 9 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `SPACE_SUPERVISOR_USAGE_dept_names_idx` (DEPT_NAMES)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `MIT_ID`  

**Foreign keys:**

* `MIT_ID` → [`EMPLOYEE_DIRECTORY`](#employee_directory).`MIT_ID`: 1578/2135 values (74%) found (74% match)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `MIT_ID` | varchar(127) / VARCHAR | NULL / yes | PK, FK → EMPLOYEE_DIRECTORY.MIT_ID | MIT person identifier (9 digits). | `932464132`, `989998641`, `904031741` |
| 2 | `DEPT_COUNT` | int / INTEGER | NULL / yes |  | Number of departments of the supervisor. | `1` |
| 3 | `DEPT_NAMES` | varchar(127) / VARCHAR | NULL / yes | IDX | DLC codes of the supervisor's departments. | `D_RESDEV`, `D_LFEE`, `D_CMS` |
| 4 | `NUM_OF_SUPERVISEES` | int / INTEGER | NULL / yes |  | Number of supervised persons. | `1` |
| 5 | `SQFT` | float / FLOAT | NULL / yes |  | Assigned area (sq ft). | `0.0`, `103.0`, `162.0` |
| 6 | `RESEARCH_VOLUME` | float / FLOAT | NULL / yes |  | Research expenditure volume. | `0.0` |
| 7 | `SQFT_PER_SUPERVISEE` | float / FLOAT | NULL / yes |  | Area per supervisee. | `0.0`, `103.0`, `162.0` |
| 8 | `SQFT_PER_RES_VOL` | float / FLOAT | NULL / yes |  | Area per research volume. | `0.0` |
| 9 | `RES_VOL_PER_SQFT` | float / FLOAT | NULL / yes |  | Research volume per sq ft. | `0.0` |

### SPACE_UNIT

Space units (departments that are assigned space) with facilities organization and DLC mapping.

**Rows:** 150 &nbsp; **Columns:** 6 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `SPACE_UNIT_dlc_key_idx` (DLC_KEY), `SPACE_UNIT_fclt_organization_key_idx` (FCLT_ORGANIZATION_KEY), `SPACE_UNIT_space_unit_code_idx` (SPACE_UNIT_CODE), `SPACE_UNIT_space_unit_key_idx` (SPACE_UNIT_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `SPACE_UNIT_KEY`  
**Note:** SPACE_UNIT_KEY = SPACE_UNIT_CODE; FCLT_ORGANIZATION_KEY is unique too.  

**Foreign keys:**

* `DLC_KEY` → [`MASTER_DEPT_HIERARCHY`](#master_dept_hierarchy).`DLC_KEY`: 132/132 values (100%) found
* `FCLT_ORGANIZATION_KEY` → [`FCLT_ORG_DLC_KEY`](#fclt_org_dlc_key).`FCLT_ORGANIZATION_KEY`: 150/150 values (100%) found

**Referenced by:** [`SPACE_DETAIL`](#space_detail).`SPACE_UNIT_KEY`, [`SPACE_UNIT2`](#space_unit2).`SPACE_UNIT_KEY`, [`ZPM_ROOMS_LOAD`](#zpm_rooms_load).`SPACE_UNIT_CODE`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FCLT_ORGANIZATION_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, (UK), FK → FCLT_ORG_DLC_KEY.FCLT_ORGANIZATION_KEY | Facilities organization key. | `260`, `145`, `219` |
| 2 | `SPACE_UNIT_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Space unit key (department number). | `69900`, `402100`, `158000` |
| 3 | `SPACE_UNIT_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, (UK) | Space unit code (department number). | `69900`, `402100`, `158000` |
| 4 | `SPACE_UNIT` | varchar(127) / VARCHAR | NULL / no (4) |  | Space unit name. | `Technology & Policy Program`, `Division Of Comparative Medi…`, `Physics` |
| 5 | `DLC_KEY` | varchar(127) / VARCHAR | NULL / no (4) | IDX, FK → MASTER_DEPT_HIERARCHY.DLC_KEY | DLC (Department/Lab/Center) key of the master department hierarchy (e.g. D_IDSS). | `D_TPP`, `D_COMPMED`, `D_PHYSICS` |
| 6 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### SPACE_UNIT2

Alternative space-unit list with uppercase names and DLC mapping.

**Rows:** 139 &nbsp; **Columns:** 5 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key:** none identified.  
**Note:** SPACE_UNIT_KEY repeats (122 distinct / 139 rows).  

**Foreign keys:**

* `DLC_KEY` → [`MASTER_DEPT_HIERARCHY`](#master_dept_hierarchy).`DLC_KEY`: 110/110 values (100%) found
* `SPACE_UNIT_KEY` → [`SPACE_UNIT`](#space_unit).`SPACE_UNIT_KEY`: 122/122 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `SPACE_UNIT_KEY` | varchar(127) / VARCHAR | NULL / yes | FK → SPACE_UNIT.SPACE_UNIT_KEY | Space unit key (department number). | `68100`, `413000`, `69400` |
| 2 | `SPACE_UNIT_CODE` | varchar(127) / VARCHAR | NULL / yes |  | Space unit code (department number). | `68100`, `413000`, `69400` |
| 3 | `SPACE_UNIT` | varchar(127) / VARCHAR | NULL / yes |  | Space unit name (uppercase). | `INST FOR DATA SYS & SOCIETY`, `OFFICE OF CORPORATE RELATIONS`, `SOCIOTECH SYS RSCH CTR` |
| 4 | `DLC_KEY` | varchar(127) / VARCHAR | NULL / no (7) | FK → MASTER_DEPT_HIERARCHY.DLC_KEY | DLC (Department/Lab/Center) key of the master department hierarchy (e.g. D_IDSS). | `D_IDSS`, `D_ILP`, `D_SSRC` |
| 5 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### SPACE_USAGE

Lookup of space usage codes (room types) of the legacy space system.

**Rows:** 88 &nbsp; **Columns:** 3 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `SPACE_USAGE_space_usage_key_idx` (SPACE_USAGE_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `SPACE_USAGE_KEY`  

**Referenced by:** [`SPACE_DETAIL`](#space_detail).`SPACE_USAGE_KEY`, [`ZPM_ROOMS_LOAD`](#zpm_rooms_load).`SPACE_USAGE`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `SPACE_USAGE_KEY` | int / INTEGER | NULL / yes | IDX, PK | Space usage key. | `88`, `1`, `2` |
| 2 | `SPACE_USAGE` | varchar(127) / VARCHAR | NULL / no (1) |  | Space usage (room type) name. | `ARC ROOM`, `TST ROOM`, `RSRC RM` |
| 3 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### STUDENT_DEGREE_PROGRAM

Degree programs: degree code/type, department and course, validity terms and commencement-book texts.

**Rows:** 1,202 &nbsp; **Columns:** 19 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `DEGREE_CODE, COURSE, FROM_TERM`  

**Foreign keys:**

* `DEPARTMENT` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 54/54 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `DEGREE_CODE` | varchar(127) / VARCHAR | NULL / yes | PK | Degree code (e.g. PHD, SB, SM). | `PHD` |
| 2 | `DEGREE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Degree description. | `Doctor of Philosophy` |
| 3 | `DEGREE_DESC_SHORT` | varchar(127) / VARCHAR | NULL / yes |  | Short degree description. | `Doctor of Philosophy` |
| 4 | `DEGREE_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Degree type (PHD, SB, SM, MBA, ...). | `PHD` |
| 5 | `DEGREE_TYPE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Description of the degree type. | `Doctor of Philosophy` |
| 6 | `DEGREE_WEIGHT` | int / INTEGER | NULL / yes |  | Weight/rank of the degree for ordering. | `8` |
| 7 | `FROM_TERM` | varchar(127) / VARCHAR | NULL / yes | PK | First term of validity (000000 = beginning of time). | `000000` |
| 8 | `THRU_TERM` | varchar(127) / VARCHAR | NULL / yes |  | Last term of validity (999999 = end of time). | `999999` |
| 9 | `DEPARTMENT` | varchar(127) / VARCHAR | NULL / yes | FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Department code owning the program. | `12`, `18`, `24` |
| 10 | `DEPT_NAME_IN_COMMENCEMENT_BK` | varchar(127) / VARCHAR | NULL / no (16) |  | Department name as printed in the commencement book. | `Department of Earth, Atmosph…`, `Department of Mathematics`, `Department of Linguistics an…` |
| 11 | `SCHOOL_NAME_IN_COMMENCEMENT_BK` | varchar(127) / VARCHAR | NULL / no (4) |  | School name as printed in the commencement book. | `School of Science`, `School of Humanities, Arts, …`, `School of Engineering` |
| 12 | `COURSE` | varchar(127) / VARCHAR | NULL / yes | PK | SIS course (major/program) code, e.g. "10", "6-2", "12 CSD". | `12 CSD`, `18 CSD`, `24 BD` |
| 13 | `COURSE_LEVEL` | varchar(127) / VARCHAR | NULL / yes |  | Course level (U=undergraduate, G=graduate). | `G` |
| 14 | `IS_DOUBLE_MAJOR` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: double-major program. | `N` |
| 15 | `COMMENCEMENT_BK_COURSE_ROMAN` | varchar(127) / VARCHAR | NULL / yes |  | Course number in Roman numerals for the commencement book. | `Course X11`, `Course XVIII`, `Course XXIV` |
| 16 | `COMMENCEMENT_BK_SEE_ALSO` | varchar(127) / VARCHAR | NULL / yes |  | Cross-reference text for the commencement book. | `Ph.D., Course XII`, `Ph.D., Course XVIII`, `Ph.D., Course XXIV` |
| 17 | `DEGREE_LAST_ACTIVITY_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Last change of the degree record. | `24-SEP-93` |
| 18 | `COURSE_LAST_ACTIVITY_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Last change of the course record. | `09-FEB-23`, `05-OCT-16`, `05-DEC-02` |
| 19 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### STUDENT_DEPARTMENT

Student (academic) department lookup with school.

**Rows:** 79 &nbsp; **Columns:** 5 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `STUDENT_DEPARTMENT_department_code_idx` (DEPARTMENT_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `DEPARTMENT_CODE`  

**Foreign keys:**

* `DEPARTMENT_CODE` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 79/79 values (100%) found (1:1 subset)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `DEPARTMENT_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, PK, FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Academic department code (e.g. 6, 18, IDS). | `CTS`, `FOR`, `EN` |
| 2 | `DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Department name. | `Ctr for Transportation Studies`, `Foreign Study Program`, `Center for Adv Eng Studies` |
| 3 | `DEPARTMENT_FULL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Department code and name combined. | `CTS-Ctr for Transportation S…`, `FOR-Foreign Study Program`, `EN-Center for Adv Eng Studies` |
| 4 | `SCHOOL_CODE` | varchar(127) / VARCHAR | NULL / yes |  | School code (E=Engineering, S=Science, H=HASS, M=Management, A=Architecture, W=Computing, ...). | `E`, `Y`, `H` |
| 5 | `SCHOOL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | School name. | `Engineering`, `MIT, academic`, `Hum, Arts & Social Sciences` |

### STUDENT_ETHNIC_SUBGROUP

Lookup of ethnic groups and subgroups used in student reporting.

**Rows:** 46 &nbsp; **Columns:** 6 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `STUDENT_ETHNIC_SUBGROUP_KEY`  
**Note:** Key = ETHNIC_CODE + ":" + ETHNIC_SUBGROUP_CODE.  

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `STUDENT_ETHNIC_SUBGROUP_KEY` | varchar(127) / VARCHAR | NULL / yes | PK | Key ETHNIC_CODE:ETHNIC_SUBGROUP_CODE. | `10:1001`, `10:1002`, `10:1003` |
| 2 | `ETHNIC_GROUP_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Ethnic group name. | `Black or African American` |
| 3 | `ETHNIC_SUBGROUP_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Ethnic subgroup name. | `African American`, `African`, `Caribbean` |
| 4 | `ETHNIC_CODE` | varchar(127) / VARCHAR | NULL / yes |  | Ethnic group code. | `10` |
| 5 | `ETHNIC_SUBGROUP_CODE` | varchar(127) / VARCHAR | NULL / yes | (UK) | Ethnic subgroup code. | `1001`, `1002`, `1003` |
| 6 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### SUBJECT_ATTRIBUTE

Lookup of subject attributes such as General Institute Requirements (GIR, e.g. CAL1 = Calculus I).

**Rows:** 104 &nbsp; **Columns:** 7 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `SUBJECT_ATTRIBUTE_CODE`  

**Referenced by:** [`COURSE_CATALOG_SUBJECT_OFFERED`](#course_catalog_subject_offered).`GIR_ATTRIBUTE`, [`DRUPAL_COURSE_CATALOG`](#drupal_course_catalog).`GIR_ATTRIBUTE`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `SUBJECT_ATTRIBUTE_CODE` | varchar(127) / VARCHAR | NULL / yes | PK | Subject attribute code (e.g. CAL1). | `CAL1`, `CAL2`, `CHEM` |
| 2 | `SUBJECT_ATTRIBUTE_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Attribute type (A, N). | `A` |
| 3 | `SUBJECT_ATTRIBUTE_SHORT_DESC` | varchar(127) / VARCHAR | NULL / no (41) |  | Short description of the attribute. | `Calculus I`, `Calculus II`, `Chemistry` |
| 4 | `SUBJECT_ATTRIBUTE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Description of the attribute. | `Calculus I`, `Calculus II`, `Chemistry` |
| 5 | `SUBJECT_ATTRIBUTE_REPORT_DESC` | varchar(127) / VARCHAR | NULL / no (95) |  | Description used in reports. |  |
| 6 | `LAST_ACTIVITY_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date of the last change of the record in the source system. | `26-APR-93`, `27-NOV-93` |
| 7 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### SUBJECT_ENROLLABLE

Subjects that students can enroll in per term (here cross-registration subjects, e.g. Harvard HAA.*), with master subject and cluster.

**Rows:** 10,000 &nbsp; **Columns:** 11 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `TERM_CODE, SUBJECT_ID`  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 6/6 values (100%) found
* `OFFER_DEPT_CODE` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 1/1 values (100%) found
* `SUBJECT_GROUP_ID` → [`SUBJECT_GROUPING`](#subject_grouping).`SUBJECT_GROUPING_KEY`: 0/6 values (0%) found (by name; no match in extract)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | PK, FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). | `2013FA` |
| 2 | `SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | PK | Subject (class) number, e.g. 6.003 (subject code "." subject number). | `HAA.4935`, `HAA.1892`, `HAA.2385` |
| 3 | `SUBJECT_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | Subject title. | `Microbio of Soil & Water`, `Psy1010:Human Intelligence &IQ`, `Jewish Studies 160` |
| 4 | `SUBJECT_TITLE_LONG` | varchar(127) / VARCHAR | NULL / yes |  | Long subject title. | `Microbio of Soil & Water`, `Psy1010:Human Intelligence &IQ`, `Jewish Studies 160` |
| 5 | `MASTER_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes |  | Master subject id (the leading subject of a joint/meets-with cluster). *(constant in this extract)* | `HAA.0000` |
| 6 | `ULT_MASTER_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes |  | Ultimate master subject id (top of the master chain). *(constant in this extract)* | `HAA.0000` |
| 7 | `CLUSTER_LIST` | varchar(127) / VARCHAR | NULL / yes |  | Comma-separated list of subjects in the cluster. | `HAA.0000, HAA.0018, HAA.0021…` |
| 8 | `OFFER_DEPT_CODE` | varchar(127) / VARCHAR | NULL / yes | FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Code of the department offering the subject. *(constant in this extract)* | `NIH` |
| 9 | `OFFER_SCHOOL_CODE` | varchar(127) / VARCHAR | NULL / yes |  | Code of the offering school. *(constant in this extract)* | `Z` |
| 10 | `SUBJECT_GROUP_ID` | varchar(127) / VARCHAR | NULL / yes | FK → SUBJECT_GROUPING.SUBJECT_GROUPING_KEY | Id (GUID) of the subject group the subject belongs to. | `C90336067F566377E0440003BACE…` |
| 11 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### SUBJECT_GROUPING

Subject groups (clusters of joint/meets-with subjects) per term and department.

**Rows:** 10,000 &nbsp; **Columns:** 7 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `SUBJECT_GROUPING_KEY, DEPARTMENT_CODE`  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 126/127 values (99%) found
* `DEPARTMENT_CODE` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 64/64 values (100%) found

**Referenced by:** [`SUBJECT_ENROLLABLE`](#subject_enrollable).`SUBJECT_GROUP_ID`, [`SUBJECT_OFFERED`](#subject_offered).`SUBJECT_GROUPING_KEY`, [`SUBJECT_OFFERED_SUMMARY`](#subject_offered_summary).`SUBJECT_GROUPING_KEY`, [`SUBJECT_SUMMARY`](#subject_summary).`SUBJECT_GROUP_ID`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `SUBJECT_GROUPING_KEY` | varchar(127) / VARCHAR | NULL / yes | PK | Key (GUID) of the subject group / cluster. | `86CD64966D9E0327E0440003BACE…`, `86CD649615310327E0440003BACE…`, `9F9E6370016144C9E0533D2F0912…` |
| 2 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). | `2010SU`, `2005SU`, `2020SP` |
| 3 | `DEPARTMENT_CODE` | varchar(127) / VARCHAR | NULL / yes | PK, FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Department code of the group. | `NIH` |
| 4 | `DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Department name. | `Harvard Cross-Enrollment Prog` |
| 5 | `DEPARTMENT_FULL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Department code and name combined. | `NIH-Harvard Cross-Enrollment…` |
| 6 | `SCHOOL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | School name. | `Non-MIT` |
| 7 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### SUBJECT_IAP_SCHEDULE

Schedule of IAP sessions (place, time, date, remarks) for term 2021JA.

**Rows:** 1,199 &nbsp; **Columns:** 10 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key:** none identified.  
**Note:** No key: SUBJECT_ID and SESSION_NUMBER are always NULL; 352 fully duplicated rows.  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 1/1 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). *(constant in this extract)* | `2021JA` |
| 2 | `SUBJECT_ID` | varchar(127) / VARCHAR | NULL / no (1,199) |  | Subject (class) number, e.g. 6.003 (subject code "." subject number). *Always NULL in this extract.* |  |
| 3 | `SESSION_NUMBER` | int / INTEGER | NULL / no (1,199) |  | Session number. *Always NULL in this extract.* |  |
| 4 | `MEET_PLACE` | varchar(127) / VARCHAR | NULL / no (116) |  | Meeting room (building-room) or location text. | `Zoom link below`, `Zoom` |
| 5 | `MEET_START_TIME` | varchar(127) / VARCHAR | NULL / no (62) |  | Session start time (HHMMAM/PM). | `0100PM` |
| 6 | `MEET_END_TIME` | varchar(127) / VARCHAR | NULL / no (62) |  | Session end time (HHMMAM/PM). | `0300PM` |
| 7 | `IAP_DAY` | varchar(127) / VARCHAR | NULL / no (1,199) |  | Weekday of the IAP session. *Always NULL in this extract.* |  |
| 8 | `IAP_DATE` | varchar(255) / VARCHAR | NULL / no (69) |  | Date of the IAP session. | `11-JAN-21`, `28-JAN-21`, `25-JAN-21` |
| 9 | `REMARKS` | varchar(127) / VARCHAR | NULL / no (763) |  | Remarks (e.g. Zoom link). | `https://mit.zoom.us/j/342373…`, `https://mit.zoom.us/j/733060…`, `https://mit.zoom.us/j/027781…` |
| 10 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |

### SUBJECT_OFFERED

Subject offering fact at section level: one row per subject, section and term with master subject, department, cluster, enrollment and flags.

**Rows:** 10,000 &nbsp; **Columns:** 47 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `SUBJECT_OFFERED_composite_subject_key_idx` (COMPOSITE_SUBJECT_KEY), `SUBJECT_OFFERED_course_number_idx` (COURSE_NUMBER), `SUBJECT_OFFERED_hgn_code_idx` (HGN_CODE), `SUBJECT_OFFERED_master_subject_id_idx` (MASTER_SUBJECT_ID), `SUBJECT_OFFERED_master_subject_id_sort_idx` (MASTER_SUBJECT_ID_SORT), `SUBJECT_OFFERED_meet_place_idx` (MEET_PLACE), `SUBJECT_OFFERED_offer_dept_code_idx` (OFFER_DEPT_CODE), `SUBJECT_OFFERED_responsible_faculty_mit_id_idx` (RESPONSIBLE_FACULTY_MIT_ID), `SUBJECT_OFFERED_section_id_idx` (SECTION_ID), `SUBJECT_OFFERED_subject_grouping_key_idx` (SUBJECT_GROUPING_KEY), `SUBJECT_OFFERED_subject_id_idx` (SUBJECT_ID), `SUBJECT_OFFERED_subject_id_sort_idx` (SUBJECT_ID_SORT), `SUBJECT_OFFERED_subject_offered_summary_key_idx` (SUBJECT_OFFERED_SUMMARY_KEY), `SUBJECT_OFFERED_subject_summary_key_idx` (SUBJECT_SUMMARY_KEY), `SUBJECT_OFFERED_term_code_idx` (TERM_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `SUBJECT_KEY`  
**Note:** SUBJECT_OFFERED_SUMMARY_KEY and SUBJECT_SUMMARY_KEY are also unique here.  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 27/27 values (100%) found
* `OFFER_DEPT_CODE` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 1/1 values (100%) found
* `COURSE_NUMBER` → [`SIS_SUBJECT_CODE`](#sis_subject_code).`SUBJECT_CODE`: 1/1 values (100%) found
* `MASTER_COURSE_NUMBER` → [`SIS_SUBJECT_CODE`](#sis_subject_code).`SUBJECT_CODE`: 1/1 values (100%) found
* `RESPONSIBLE_FACULTY_MIT_ID` → [`EMPLOYEE_DIRECTORY`](#employee_directory).`MIT_ID`: no values found (person reference; only ~50% match because the directory extract is partial)
* `SUBJECT_OFFERED_SUMMARY_KEY` → [`SUBJECT_OFFERED_SUMMARY`](#subject_offered_summary).`SUBJECT_OFFERED_SUMMARY_KEY`: 252/10000 values (3%) found (by name; low overlap in extract)
* `SUBJECT_SUMMARY_KEY` → [`SUBJECT_SUMMARY`](#subject_summary).`SUBJECT_SUMMARY_KEY`: 0/10000 values (0%) found (by name; low overlap in extract)
* `SUBJECT_GROUPING_KEY` → [`SUBJECT_GROUPING`](#subject_grouping).`SUBJECT_GROUPING_KEY`: 4/27 values (15%) found (by name; low overlap in extract)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `SUBJECT_KEY` | varchar(127) / VARCHAR | NULL / yes | PK | Key of the subject offering (subject + section + term). | `HAA16560002012JA`, `HAA50580002012JA`, `HAA50580002014JA` |
| 2 | `SUBJECT_OFFERED_SUMMARY_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, (UK), FK → SUBJECT_OFFERED_SUMMARY.SUBJECT_OFFERED_SUMMARY_KEY | Key of the subject offering summary (SUBJECT_ID + TERM_CODE). | `HAA.16562012JA`, `HAA.50582012JA`, `HAA.50582014JA` |
| 3 | `MASTER_SUBJECT_KEY` | varchar(127) / VARCHAR | NULL / yes |  | Key of the master subject offering (master subject + section + term). | `HAA00000002012JA`, `HAA00000002014JA` |
| 4 | `COMPOSITE_SUBJECT_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX | Key of the master subject in the term (MASTER_SUBJECT_ID + TERM_CODE). | `HAA.00002012JA`, `HAA.00002014JA` |
| 5 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). | `2012JA`, `2014JA` |
| 6 | `MASTER_COURSE_NUMBER` | varchar(127) / VARCHAR | NULL / yes | FK → SIS_SUBJECT_CODE.SUBJECT_CODE | Course number (subject code) of the master subject. *(constant in this extract)* | `HAA` |
| 7 | `MASTER_COURSE_NUMBER_SORT` | varchar(127) / VARCHAR | NULL / yes |  | Master course number padded for sorting. *(constant in this extract)* | `HAA` |
| 8 | `MASTER_COURSE_NUMBER_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Name of the master course (department). *(constant in this extract)* | `Harvard, Arts and Sciences` |
| 9 | `MASTER_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX | Master subject id (the leading subject of a joint/meets-with cluster). *(constant in this extract)* | `HAA.0000` |
| 10 | `MASTER_SUBJECT_ID_SORT` | varchar(127) / VARCHAR | NULL / yes | IDX | MASTER_SUBJECT_ID padded for sorting. *(constant in this extract)* | `HAA.0000` |
| 11 | `COURSE_NUMBER` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SIS_SUBJECT_CODE.SUBJECT_CODE | Course number (= subject code, e.g. 6, 18, HAA). *(constant in this extract)* | `HAA` |
| 12 | `COURSE_NUMBER_SORT` | varchar(127) / VARCHAR | NULL / yes |  | Course number padded for sorting. *(constant in this extract)* | `HAA` |
| 13 | `COURSE_NUMBER_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Name of the course (department). *(constant in this extract)* | `Harvard, Arts and Sciences` |
| 14 | `SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX | Subject (class) number, e.g. 6.003 (subject code "." subject number). | `HAA.1656`, `HAA.5058`, `HAA.4644` |
| 15 | `SUBJECT_ID_SORT` | varchar(127) / VARCHAR | NULL / yes | IDX | SUBJECT_ID padded for correct sorting. | `HAA.1656`, `HAA.5058`, `HAA.4644` |
| 16 | `SUBJECT_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | Subject title. | `Industial East Asia`, `Spanish 44:Spanish Culture`, `Gov 1747:Contemp Glob Pol` |
| 17 | `SECTION_ID` | varchar(127) / VARCHAR | NULL / yes | IDX | Section id (L01 lecture, R01 recitation, B01 lab, 000 master...). *(constant in this extract)* | `0` |
| 18 | `IS_MASTER_SECTION` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: master section. *(constant in this extract)* | `Y` |
| 19 | `IS_LECTURE_SECTION` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: lecture section. *(constant in this extract)* | `N` |
| 20 | `IS_LAB_SECTION` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: lab section. *(constant in this extract)* | `N` |
| 21 | `IS_RECITATION_SECTION` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: recitation section. *(constant in this extract)* | `N` |
| 22 | `IS_DESIGN_SECTION` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: design section. *(constant in this extract)* | `N` |
| 23 | `OFFER_DEPT_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Code of the department offering the subject. *(constant in this extract)* | `NIH` |
| 24 | `OFFER_DEPT_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Name of the offering department. *(constant in this extract)* | `Harvard Cross-Enrollment Prog` |
| 25 | `OFFER_SCHOOL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Name of the offering school. *(constant in this extract)* | `Non-MIT` |
| 26 | `RESPONSIBLE_FACULTY_NAME` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Name of the responsible faculty member ("Last, First"). *Always NULL in this extract.* |  |
| 27 | `RESPONSIBLE_FACULTY_MIT_ID` | varchar(127) / VARCHAR | NULL / no (10,000) | IDX, FK → EMPLOYEE_DIRECTORY.MIT_ID | MIT id of the responsible faculty member. *Always NULL in this extract.* |  |
| 28 | `MEET_TIME` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Meeting days/time (e.g. MWF11, TR1-2.30). *Always NULL in this extract.* |  |
| 29 | `MEET_PLACE` | varchar(127) / VARCHAR | NULL / no (10,000) | IDX | Meeting room (building-room) or location text. *Always NULL in this extract.* |  |
| 30 | `CLUSTER_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Cluster type (J=joint, M=meets with, S=school-wide elective). *(constant in this extract)* | `S` |
| 31 | `CLUSTER_TYPE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Description of the cluster type. *(constant in this extract)* | `SWE: School-Wide Electives` |
| 32 | `CLUSTER_LIST` | varchar(127) / VARCHAR | NULL / no (4) |  | Comma-separated list of subjects in the cluster. | `HAA.0000, HAA.0023, HAA.0029…`, `HAA.0000, HAA.0018, HAA.0021…` |
| 33 | `HGN_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX | Graduate level code (U=undergraduate, G=graduate, H=high graduate, N=not for graduate credit). | `N` |
| 34 | `HGN_CODE_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Description of the HGN code. | `Not for graduate credit` |
| 35 | `FORM_TYPE` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Registration form type. *Always NULL in this extract.* |  |
| 36 | `FORM_TYPE_DESC` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Description of the registration form type. *Always NULL in this extract.* |  |
| 37 | `SUBJECT_ENROLLMENT_NUMBER` | int / INTEGER | NULL / yes |  | Enrollment of the subject. *(constant in this extract)* | `0` |
| 38 | `SECTION_ENROLLMENT_NUMBER` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Enrollment of the section. *Always NULL in this extract.* |  |
| 39 | `CLUSTER_ENROLLMENT_NUMBER` | int / INTEGER | NULL / no (4) |  | Enrollment of the whole cluster. *(constant in this extract)* | `0` |
| 40 | `EVALUATE_THIS_SUBJECT` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: subject is included in subject evaluations. *(constant in this extract)* | `N` |
| 41 | `IS_OSE_SUBJECT` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: subject is evaluated by online subject evaluation (OSE). *(constant in this extract)* | `N` |
| 42 | `IS_CREATED_BY_DATA_WAREHOUSE` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: row was generated by the warehouse (not in source). *(constant in this extract)* | `N` |
| 43 | `SUBJECT_GROUPING_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SUBJECT_GROUPING.SUBJECT_GROUPING_KEY | Key (GUID) of the subject group / cluster. | `AF14BDF68B835DB5E0440003BACE…`, `E871D5B8C0BD4E1DE0433D2F0912…` |
| 44 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |
| 45 | `NUM_ENROLLED_STUDENTS` | int / INTEGER | NULL / yes |  | Number of enrolled students. *(constant in this extract)* | `0` |
| 46 | `SUBJECT_SUMMARY_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, (UK), FK → SUBJECT_SUMMARY.SUBJECT_SUMMARY_KEY | Key of the subject summary (SUBJECT_ID + TERM_CODE). | `HAA.16562012JA`, `HAA.50582012JA`, `HAA.50582014JA` |
| 47 | `IS_REPEATABLE_SUBJECT` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: subject can be repeated for credit. *(constant in this extract)* | `N` |

### SUBJECT_OFFERED_SUMMARY

Subject offering summary: one row per subject and term with units, cluster, faculty and enrollment numbers.

**Rows:** 10,000 &nbsp; **Columns:** 29 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `SUBJECT_OFFERED_SUMMARY_composite_subject_key_idx` (COMPOSITE_SUBJECT_KEY), `SUBJECT_OFFERED_SUMMARY_course_number_idx` (COURSE_NUMBER), `SUBJECT_OFFERED_SUMMARY_hgn_code_idx` (HGN_CODE), `SUBJECT_OFFERED_SUMMARY_master_subject_id_idx` (MASTER_SUBJECT_ID), `SUBJECT_OFFERED_SUMMARY_master_subject_id_sort_idx` (MASTER_SUBJECT_ID_SORT), `SUBJECT_OFFERED_SUMMARY_offer_dept_code_idx` (OFFER_DEPT_CODE), `SUBJECT_OFFERED_SUMMARY_responsible_faculty_mit_id_idx` (RESPONSIBLE_FACULTY_MIT_ID), `SUBJECT_OFFERED_SUMMARY_subject_grouping_key_idx` (SUBJECT_GROUPING_KEY), `SUBJECT_OFFERED_SUMMARY_subject_id_idx` (SUBJECT_ID), `SUBJECT_OFFERED_SUMMARY_subject_id_sort_idx` (SUBJECT_ID_SORT), `SUBJECT_OFFERED_SUMMARY_subject_offered_summary_key_idx` (SUBJECT_OFFERED_SUMMARY_KEY), `SUBJECT_OFFERED_SUMMARY_subject_summary_key_idx` (SUBJECT_SUMMARY_KEY), `SUBJECT_OFFERED_SUMMARY_term_code_idx` (TERM_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `SUBJECT_OFFERED_SUMMARY_KEY`  
**Note:** Key = SUBJECT_ID + TERM_CODE; SUBJECT_SUMMARY_KEY holds the same value.  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 123/123 values (100%) found
* `OFFER_DEPT_CODE` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 50/51 values (98%) found
* `COURSE_NUMBER` → [`SIS_SUBJECT_CODE`](#sis_subject_code).`SUBJECT_CODE`: 110/110 values (100%) found
* `RESPONSIBLE_FACULTY_MIT_ID` → [`EMPLOYEE_DIRECTORY`](#employee_directory).`MIT_ID`: 204/379 values (54%) found (person reference; only ~50% match because the directory extract is partial)
* `SUBJECT_SUMMARY_KEY` → [`SUBJECT_SUMMARY`](#subject_summary).`SUBJECT_SUMMARY_KEY`: 138/10000 values (1%) found (by name; low overlap in extract)
* `SUBJECT_GROUPING_KEY` → [`SUBJECT_GROUPING`](#subject_grouping).`SUBJECT_GROUPING_KEY`: 192/2772 values (7%) found (by name; low overlap in extract)

**Referenced by:** [`SUBJECT_OFFERED`](#subject_offered).`SUBJECT_OFFERED_SUMMARY_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `SUBJECT_OFFERED_SUMMARY_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Key of the subject offering summary (SUBJECT_ID + TERM_CODE). | `HAA.69042016FA`, `HAA.83272013FA`, `HAA.57712016FA` |
| 2 | `COMPOSITE_SUBJECT_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX | Key of the master subject in the term (MASTER_SUBJECT_ID + TERM_CODE). | `HAA.00002016FA`, `HAA.00002013FA` |
| 3 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). | `2016FA`, `2013FA` |
| 4 | `COURSE_NUMBER` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SIS_SUBJECT_CODE.SUBJECT_CODE | Course number (= subject code, e.g. 6, 18, HAA). | `HAA` |
| 5 | `SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX | Subject (class) number, e.g. 6.003 (subject code "." subject number). | `HAA.6904`, `HAA.8327`, `HAA.5771` |
| 6 | `SUBJECT_ID_SORT` | varchar(127) / VARCHAR | NULL / yes | IDX | SUBJECT_ID padded for correct sorting. | `HAA.6904`, `HAA.8327`, `HAA.5771` |
| 7 | `SUBJECT_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | Subject title. | `Intermediate Japanese II`, `Eng 10A: British Writers`, `Biology of Cancer Cell` |
| 8 | `MASTER_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX | Master subject id (the leading subject of a joint/meets-with cluster). | `HAA.0000` |
| 9 | `MASTER_SUBJECT_ID_SORT` | varchar(127) / VARCHAR | NULL / yes | IDX | MASTER_SUBJECT_ID padded for sorting. | `HAA.0000` |
| 10 | `CLUSTER_TYPE` | varchar(127) / VARCHAR | NULL / no (2,054) |  | Cluster type (J=joint, M=meets with, S=school-wide elective). | `S` |
| 11 | `CLUSTER_TYPE_DESC` | varchar(127) / VARCHAR | NULL / no (2,054) |  | Description of the cluster type. | `SWE: School-Wide Electives` |
| 12 | `CLUSTER_LIST` | varchar(127) / VARCHAR | NULL / no (2,447) |  | Comma-separated list of subjects in the cluster. | `HAA.0000, HAA.0018, HAA.0021…`, `HAA.0000, HAA.0018, HAA.0021…` |
| 13 | `HGN_CODE` | varchar(127) / VARCHAR | NULL / no (9) | IDX | Graduate level code (U=undergraduate, G=graduate, H=high graduate, N=not for graduate credit). | `N`, `G` |
| 14 | `HGN_CODE_DESC` | varchar(127) / VARCHAR | NULL / no (9) |  | Description of the HGN code. | `Not for graduate credit`, `Graduate program` |
| 15 | `OFFER_DEPT_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Code of the department offering the subject. | `NIH` |
| 16 | `OFFER_DEPT_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Name of the offering department. | `Harvard Cross-Enrollment Prog` |
| 17 | `OFFER_SCHOOL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Name of the offering school. | `Non-MIT` |
| 18 | `RESPONSIBLE_FACULTY_NAME` | varchar(127) / VARCHAR | NULL / no (7,085) |  | Name of the responsible faculty member ("Last, First"). |  |
| 19 | `RESPONSIBLE_FACULTY_MIT_ID` | varchar(127) / VARCHAR | NULL / no (7,082) | IDX, FK → EMPLOYEE_DIRECTORY.MIT_ID | MIT id of the responsible faculty member. |  |
| 20 | `TOTAL_UNITS` | int / INTEGER | NULL / no (9) |  | Total units (lecture + lab + preparation). | `15`, `1` |
| 21 | `LECTURE_UNITS` | int / INTEGER | NULL / no (9) |  | Units (credit hours/week) for lectures. | `0` |
| 22 | `LAB_UNITS` | int / INTEGER | NULL / no (9) |  | Units for lab work. | `15`, `1` |
| 23 | `PREPARATION_UNITS` | int / INTEGER | NULL / no (9) |  | Units for preparation/homework. | `0` |
| 24 | `SUBJECT_ENROLLMENT_NUMBER` | int / INTEGER | NULL / yes |  | Enrollment of the subject. | `0` |
| 25 | `CLUSTER_ENROLLMENT_NUMBER` | int / INTEGER | NULL / no (2,447) |  | Enrollment of the whole cluster. | `195`, `159` |
| 26 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `19-DEC-24` |
| 27 | `NUM_ENROLLED_STUDENTS` | int / INTEGER | NULL / yes |  | Number of enrolled students. | `0` |
| 28 | `SUBJECT_GROUPING_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SUBJECT_GROUPING.SUBJECT_GROUPING_KEY | Key (GUID) of the subject group / cluster. | `208D0F8A76F709FBE0533D2F0912…`, `C90336067F566377E0440003BACE…` |
| 29 | `SUBJECT_SUMMARY_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, (UK), FK → SUBJECT_SUMMARY.SUBJECT_SUMMARY_KEY | Key of the subject summary (SUBJECT_ID + TERM_CODE). | `HAA.69042016FA`, `HAA.83272013FA`, `HAA.57712016FA` |

### SUBJECT_SELECTOR

Subject/cluster selector for reporting tools. EMPTY in this database.

**Rows:** 0 &nbsp; **Columns:** 16 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `SUBJECT_SUMMARY_KEY` *(inferred from naming; table is empty)*  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: no values found
* `DEPARTMENT_CODE` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: no values found
* `SUBJECT_SUMMARY_KEY` → [`SUBJECT_SUMMARY`](#subject_summary).`SUBJECT_SUMMARY_KEY`: no values found (by name (table empty))

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `SUBJECT_SUMMARY_KEY` | varchar(127) / VARCHAR | NULL / - | PK?, FK → SUBJECT_SUMMARY.SUBJECT_SUMMARY_KEY | Key of the subject summary (SUBJECT_ID + TERM_CODE). |  |
| 2 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / - | FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). |  |
| 3 | `SUBJECT_ID` | varchar(127) / VARCHAR | NULL / - |  | Subject (class) number, e.g. 6.003 (subject code "." subject number). |  |
| 4 | `SUBJECT_ID_SORT` | varchar(127) / VARCHAR | NULL / - |  | SUBJECT_ID padded for correct sorting. |  |
| 5 | `SUBJECT_OR_CLUSTER` | varchar(127) / VARCHAR | NULL / - |  | Subject id or cluster id the subject is reported under. |  |
| 6 | `MASTER_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / - |  | Master subject id (the leading subject of a joint/meets-with cluster). |  |
| 7 | `ULT_MASTER_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / - |  | Ultimate master subject id (top of the master chain). |  |
| 8 | `CLUSTER_TYPE` | varchar(127) / VARCHAR | NULL / - |  | Cluster type (J=joint, M=meets with, S=school-wide elective). |  |
| 9 | `CLUSTER_TYPE_DESC` | varchar(127) / VARCHAR | NULL / - |  | Description of the cluster type. |  |
| 10 | `CLUSTER_LIST` | varchar(127) / VARCHAR | NULL / - |  | Comma-separated list of subjects in the cluster. |  |
| 11 | `DEPARTMENT_CODE` | varchar(127) / VARCHAR | NULL / - | FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Academic department code (e.g. 6, 18, IDS). |  |
| 12 | `DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / - |  | Department name. |  |
| 13 | `SCHOOL_CODE` | varchar(127) / VARCHAR | NULL / - |  | School code (E=Engineering, S=Science, H=HASS, M=Management, A=Architecture, W=Computing, ...). |  |
| 14 | `SCHOOL_NAME` | varchar(127) / VARCHAR | NULL / - |  | School name. |  |
| 15 | `SUBJECT_GROUP_ID` | varchar(127) / VARCHAR | NULL / - |  | Id (GUID) of the subject group the subject belongs to. |  |
| 16 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / - |  | Date the row was loaded into the data warehouse (DD-MON-YY). |  |

### SUBJECT_SUMMARY

Subject summary per term with units and detailed enrollment counts (first week, fifth week, credit vs. listener) for subject and cluster.

**Rows:** 10,000 &nbsp; **Columns:** 41 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `SUBJECT_SUMMARY_master_subject_id_idx` (MASTER_SUBJECT_ID), `SUBJECT_SUMMARY_master_subject_id_sort_idx` (MASTER_SUBJECT_ID_SORT), `SUBJECT_SUMMARY_subject_id_idx` (SUBJECT_ID), `SUBJECT_SUMMARY_subject_id_sort_idx` (SUBJECT_ID_SORT), `SUBJECT_SUMMARY_subject_summary_key_idx` (SUBJECT_SUMMARY_KEY), `SUBJECT_SUMMARY_term_code_idx` (TERM_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `SUBJECT_SUMMARY_KEY`  
**Note:** Key = SUBJECT_ID + TERM_CODE.  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 120/120 values (100%) found
* `DEPARTMENT_CODE` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 58/58 values (100%) found
* `SUBJECT_GROUP_ID` → [`SUBJECT_GROUPING`](#subject_grouping).`SUBJECT_GROUPING_KEY`: 171/2261 values (8%) found (8% match in extract)

**Referenced by:** [`SUBJECT_OFFERED`](#subject_offered).`SUBJECT_SUMMARY_KEY`, [`SUBJECT_OFFERED_SUMMARY`](#subject_offered_summary).`SUBJECT_SUMMARY_KEY`, [`SUBJECT_SELECTOR`](#subject_selector).`SUBJECT_SUMMARY_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `SUBJECT_SUMMARY_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Key of the subject summary (SUBJECT_ID + TERM_CODE). | `21F.5032007FA`, `ESD.THG2015FA`, `5.432002SP` |
| 2 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). | `2007FA`, `2015FA`, `2002SP` |
| 3 | `SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX | Subject (class) number, e.g. 6.003 (subject code "." subject number). | `21F.503`, `ESD.THG`, `5.43` |
| 4 | `SUBJECT_ID_SORT` | varchar(127) / VARCHAR | NULL / yes | IDX | SUBJECT_ID padded for correct sorting. | `21F.503`, `ESD.THG`, `5.43` |
| 5 | `SUBJECT_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | Subject title. | `Intermediate Japanese I`, `ESD Graduate Thesis`, `Advanced Organic Chemistry` |
| 6 | `SUBJECT_OR_CLUSTER` | varchar(127) / VARCHAR | NULL / yes |  | Subject id or cluster id the subject is reported under. | `21F.503`, `ESD.THG`, `5.43` |
| 7 | `MASTER_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX | Master subject id (the leading subject of a joint/meets-with cluster). | `21F.503`, `ESD.THG`, `5.43` |
| 8 | `MASTER_SUBJECT_ID_SORT` | varchar(127) / VARCHAR | NULL / no (40) | IDX | MASTER_SUBJECT_ID padded for sorting. | `21F.503`, `ESD.THG`, `5.43` |
| 9 | `ULT_MASTER_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / no (40) |  | Ultimate master subject id (top of the master chain). | `21F.503`, `ESD.THG`, `5.43` |
| 10 | `CLUSTER_TYPE` | varchar(127) / VARCHAR | NULL / no (1,888) |  | Cluster type (J=joint, M=meets with, S=school-wide elective). | `J` |
| 11 | `CLUSTER_TYPE_DESC` | varchar(127) / VARCHAR | NULL / no (1,892) |  | Description of the cluster type. | `Joint subject` |
| 12 | `CLUSTER_LIST` | varchar(127) / VARCHAR | NULL / no (1,923) |  | Comma-separated list of subjects in the cluster. | `3.43, 6.720` |
| 13 | `DEPARTMENT_CODE` | varchar(127) / VARCHAR | NULL / yes | FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Academic department code (e.g. 6, 18, IDS). | `21F`, `ESD`, `5` |
| 14 | `DEPARTMENT_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Department name. | `Global Studies & Languages`, `Engineering Systems Division`, `Chemistry` |
| 15 | `SCHOOL_CODE` | varchar(127) / VARCHAR | NULL / no (42) |  | School code (E=Engineering, S=Science, H=HASS, M=Management, A=Architecture, W=Computing, ...). | `H`, `E`, `S` |
| 16 | `SCHOOL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | School name. | `Hum, Arts & Social Sciences`, `Engineering`, `Science` |
| 17 | `TOTAL_UNITS` | int / INTEGER | NULL / no (40) |  | Total units (lecture + lab + preparation). | `12`, `1` |
| 18 | `LECTURE_UNITS` | int / INTEGER | NULL / no (40) |  | Units (credit hours/week) for lectures. | `4`, `0` |
| 19 | `LAB_UNITS` | int / INTEGER | NULL / no (40) |  | Units for lab work. | `0`, `1` |
| 20 | `PREP_UNITS` | int / INTEGER | NULL / no (40) |  | Units for preparation/homework. | `8`, `0` |
| 21 | `DESIGN_UNITS` | int / INTEGER | NULL / no (43) |  | Units of engineering design content. | `0` |
| 22 | `SUBJECT_ENROLLMENT_NUMBER` | int / INTEGER | NULL / yes |  | Enrollment of the subject. | `45`, `203`, `26` |
| 23 | `CLUSTER_ENROLLMENT_NUMBER` | int / INTEGER | NULL / no (1,923) |  | Enrollment of the whole cluster. | `30` |
| 24 | `SUBJECT_GROUP_ID` | varchar(127) / VARCHAR | NULL / yes | FK → SUBJECT_GROUPING.SUBJECT_GROUPING_KEY | Id (GUID) of the subject group the subject belongs to. | `86CD64962C150327E0440003BACE…`, `F9E8CEBB9F5A7CCFE0433D2F0912…`, `86CD6495D8560327E0440003BACE…` |
| 25 | `SUBJECT_ENROLLMENT_FIRST_WEEK` | int / INTEGER | NULL / yes |  | Subject enrollment in the first week. | `51`, `205`, `27` |
| 26 | `CLUSTER_ENROLLMENT_FIRST_WEEK` | int / INTEGER | NULL / yes |  | Cluster enrollment in the first week. | `51`, `205`, `27` |
| 27 | `SUBJECT_ENROLLMENT_FIFTH_WEEK` | int / INTEGER | NULL / yes |  | Subject enrollment in the fifth week. | `48`, `204`, `26` |
| 28 | `CLUSTER_ENROLLMENT_FIFTH_WEEK` | int / INTEGER | NULL / yes |  | Cluster enrollment in the fifth week. | `48`, `204`, `26` |
| 29 | `SUBJECT_ENROLLMENT_CREDIT` | int / INTEGER | NULL / yes |  | Subject enrollment for credit. | `43`, `203`, `26` |
| 30 | `SUBJECT_ENROLLMENT_LISTEN` | int / INTEGER | NULL / yes |  | Subject enrollment as listener. | `2`, `0`, `5` |
| 31 | `CLUSTER_ENROLLMENT_CREDIT` | int / INTEGER | NULL / yes |  | Cluster enrollment for credit. | `43`, `203`, `26` |
| 32 | `CLUSTER_ENROLLMENT_LISTEN` | int / INTEGER | NULL / yes |  | Cluster enrollment as listener. | `2`, `0`, `5` |
| 33 | `SUBJECT_ENROLLMENT_1ST_CREDIT` | int / INTEGER | NULL / yes |  | Subject enrollment for credit, first week. | `49`, `205`, `27` |
| 34 | `SUBJECT_ENROLLMENT_1ST_LISTEN` | int / INTEGER | NULL / yes |  | Subject enrollment as listener, first week. | `2`, `0`, `5` |
| 35 | `CLUSTER_ENROLLMENT_1ST_CREDIT` | int / INTEGER | NULL / yes |  | Cluster enrollment for credit, first week. | `49`, `205`, `27` |
| 36 | `CLUSTER_ENROLLMENT_1ST_LISTEN` | int / INTEGER | NULL / yes |  | Cluster enrollment as listener, first week. | `2`, `0`, `5` |
| 37 | `SUBJECT_ENROLLMENT_5TH_CREDIT` | int / INTEGER | NULL / yes |  | Subject enrollment for credit, fifth week. | `46`, `204`, `26` |
| 38 | `SUBJECT_ENROLLMENT_5TH_LISTEN` | int / INTEGER | NULL / yes |  | Subject enrollment as listener, fifth week. | `2`, `0`, `5` |
| 39 | `CLUSTER_ENROLLMENT_5TH_CREDIT` | int / INTEGER | NULL / yes |  | Cluster enrollment for credit, fifth week. | `46`, `204`, `26` |
| 40 | `CLUSTER_ENROLLMENT_5TH_LISTEN` | int / INTEGER | NULL / yes |  | Cluster enrollment as listener, fifth week. | `2`, `0`, `5` |
| 41 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `20-DEC-24` |

### TIME_DAY

Day-level time dimension: calendar date with fiscal period/year, calendar period, weekday, academic term and financial-aid year.

**Rows:** 10,000 &nbsp; **Columns:** 15 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `TIME_DAY_academic_term_code_idx` (ACADEMIC_TERM_CODE), `TIME_DAY_calendar_date_idx` (CALENDAR_DATE), `TIME_DAY_fiscal_period_idx` (FISCAL_PERIOD)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `CALENDAR_DATE`  

**Foreign keys:**

* `ACADEMIC_TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 279/279 values (100%) found
* `FISCAL_PERIOD` → [`TIME_MONTH`](#time_month).`FISCAL_PERIOD`: 480/1026 values (47%) found (47% match - TIME_MONTH extract does not cover all periods)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FISCAL_PERIOD` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → TIME_MONTH.FISCAL_PERIOD | Fiscal period (YYYYPP) of the day. | `197506`, `198711`, `198312` |
| 2 | `FISCAL_YEAR` | varchar(127) / VARCHAR | NULL / yes |  | Fiscal year (July-June, named after the ending year). | `1975`, `1987`, `1983` |
| 3 | `FISCAL_PERIOD_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Readable fiscal period (e.g. "FY 1996 Period 2"). | `FY 1975 Period 6`, `FY 1987 Period 11`, `FY 1983 Period 12` |
| 4 | `CALENDAR_PERIOD` | varchar(127) / VARCHAR | NULL / yes |  | Calendar month YYYYMM. | `197412`, `198705`, `198306` |
| 5 | `CALENDAR_PERIOD_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Readable calendar month (e.g. "August 1995"). | `December 1974`, `May 1987`, `June 1983` |
| 6 | `CALENDAR_YEAR` | varchar(127) / VARCHAR | NULL / yes |  | Calendar year. | `1974`, `1987`, `1983` |
| 7 | `START_DATE` | varchar(255) / VARCHAR | NULL / yes |  | First day of the fiscal period the day belongs to. | `01-DEC-74`, `01-MAY-87`, `01-JUN-83` |
| 8 | `END_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Last day of the fiscal period the day belongs to. | `31-DEC-74`, `31-MAY-87`, `30-JUN-83` |
| 9 | `CALENDAR_DATE` | varchar(255) / VARCHAR | NULL / yes | IDX, PK | The calendar date (DD-MON-YY). | `27-DEC-74`, `13-MAY-87`, `26-JUN-83` |
| 10 | `DAY_OF_WEEK` | varchar(127) / VARCHAR | NULL / yes |  | Weekday name (blank padded). | `Friday`, `Wednesday`, `Sunday` |
| 11 | `FINANCIAL_AID_YEAR` | varchar(127) / VARCHAR | NULL / no (6,315) |  | Financial aid year associated with the period. | `2021`, `2002` |
| 12 | `FINANCIAL_AID_YEAR_DESC` | varchar(127) / VARCHAR | NULL / no (6,315) |  | Readable financial aid year (e.g. "Aid Year 1995-96"). | `Aid Year 2020-2021`, `Aid Year 2001-2002` |
| 13 | `ACADEMIC_YEAR` | varchar(127) / VARCHAR | NULL / no (1,579) |  | Academic year (year in which the academic year ends, e.g. 2025 = 2024-2025). | `1975`, `1987`, `1983` |
| 14 | `ACADEMIC_TERM_CODE` | varchar(127) / VARCHAR | NULL / no (2,742) | IDX, FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code (YYYYTT) the day belongs to. | `1987SP`, `1983SU`, `2020SU` |
| 15 | `ACADEMIC_TERM_DESCRIPTION` | varchar(127) / VARCHAR | NULL / no (2,742) |  | Readable academic term name. | `Spring Term 1986-1987`, `Summer Term 1983`, `Summer Term 2020` |

### TIME_MONTH

Month-level time dimension keyed by fiscal period (MIT fiscal year starts in July; period 01 = July) with calendar month, quarter, academic term and flags.

**Rows:** 640 &nbsp; **Columns:** 23 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `TIME_MONTH_fiscal_period_idx` (FISCAL_PERIOD), `TIME_MONTH_fiscal_year_idx` (FISCAL_YEAR), `TIME_MONTH_fy_quarter_code_idx` (FY_QUARTER_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `TIME_MONTH_KEY`  
**Note:** TIME_MONTH_KEY = FISCAL_PERIOD (YYYYPP).  

**Foreign keys:**

* `ACADEMIC_TERM` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 141/141 values (100%) found
* `FY_QUARTER_CODE` → [`TIME_QUARTER`](#time_quarter).`FY_QUARTER_CODE`: 144/160 values (90%) found (90% match (TIME_QUARTER starts in FY2014))

**Referenced by:** [`ESTIMATED_SURCHARGES_ESTONLY`](#estimated_surcharges_estonly).`TIME_MONTH_KEY`, [`FCLT_BUILDING_ADDRESS_HIST`](#fclt_building_address_hist).`FISCAL_PERIOD`, [`FCLT_BUILDING_HIST`](#fclt_building_hist).`FISCAL_PERIOD`, [`FCLT_BUILDING_HIST_1`](#fclt_building_hist_1).`FISCAL_PERIOD`, [`FCLT_FLOOR_HIST`](#fclt_floor_hist).`FISCAL_PERIOD`, [`FCLT_MAJOR_USE_HIST`](#fclt_major_use_hist).`FISCAL_PERIOD`, [`FCLT_ORGANIZATION_HIST`](#fclt_organization_hist).`FISCAL_PERIOD`, [`FCLT_ROOMS_HIST`](#fclt_rooms_hist).`FISCAL_PERIOD`, [`FRC_FISCAL_PERIODS`](#frc_fiscal_periods).`FISCAL_PERIOD`, [`FRC_FISCAL_PERIODS`](#frc_fiscal_periods).`TIME_MONTH_KEY`, [`TIME_DAY`](#time_day).`FISCAL_PERIOD`, [`TIME_QUARTER`](#time_quarter).`QUARTER_END_FP`, [`TIME_QUARTER`](#time_quarter).`QUARTER_START_FP`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `IS_CLOSING_PERIOD` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: fiscal closing period (13-16). | `N` |
| 2 | `FISCAL_PERIOD_SELECTOR` | varchar(127) / VARCHAR | NULL / yes | (UK) | Fiscal period with calendar month, used in report prompts. | `199602 -- August 1995`, `199601 -- July 1995`, `199607 -- January 1996` |
| 3 | `IS_CURRENT_FISCAL_YEAR` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: current fiscal year. | `N` |
| 4 | `TIME_MONTH_KEY` | varchar(127) / VARCHAR | NULL / yes | PK | Key of the month in TIME_MONTH (= fiscal period YYYYPP). | `199602`, `199601`, `199607` |
| 5 | `FISCAL_PERIOD` | varchar(127) / VARCHAR | NULL / yes | IDX | Fiscal period YYYYPP (MIT fiscal year starts in July; PP=01 is July, 13-16 are closing periods). | `199602`, `199601`, `199607` |
| 6 | `FISCAL_PERIOD_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Readable fiscal period (e.g. "FY 1996 Period 2"). | `FY 1996 Period 2`, `FY 1996 Period 1`, `FY 1996 Period 7` |
| 7 | `FISCAL_YEAR` | varchar(127) / VARCHAR | NULL / yes | IDX | Fiscal year (July-June, named after the ending year). | `1996`, `1997` |
| 8 | `FISCAL_YEAR_QUARTER` | varchar(127) / VARCHAR | NULL / yes |  | Readable fiscal quarter (e.g. "FY 1996 Quarter 1"). | `FY 1996 Quarter 1`, `FY 1996 Quarter 3`, `FY 1997 Quarter 1` |
| 9 | `FY_QUARTER_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → TIME_QUARTER.FY_QUARTER_CODE | Fiscal quarter code (e.g. FY2014Q1). | `FY1996Q1`, `FY1996Q3`, `FY1997Q1` |
| 10 | `CALENDAR_PERIOD` | varchar(127) / VARCHAR | NULL / yes |  | Calendar month YYYYMM. | `199508`, `199507`, `199601` |
| 11 | `CALENDAR_PERIOD_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Readable calendar month (e.g. "August 1995"). | `August 1995`, `July 1995`, `January 1996` |
| 12 | `CALENDAR_YEAR` | varchar(127) / VARCHAR | NULL / yes |  | Calendar year. | `1995`, `1996` |
| 13 | `START_DATE` | varchar(255) / VARCHAR | NULL / yes |  | First day of the period. | `01-AUG-95`, `01-JUL-95`, `01-JAN-96` |
| 14 | `END_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Last day of the period. | `31-AUG-95`, `31-JUL-95`, `31-JAN-96` |
| 15 | `CALENDAR_MONTH` | varchar(127) / VARCHAR | NULL / yes |  | Calendar month number (1-12). | `8`, `7`, `1` |
| 16 | `CALENDAR_MONTH_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Calendar month name. | `August`, `July`, `January` |
| 17 | `IS_CURRENT_FISCAL_PERIOD` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: current fiscal period. | `N` |
| 18 | `IS_PREVIOUS_FISCAL_PERIOD` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: previous fiscal period. | `N` |
| 19 | `ACADEMIC_YEAR` | varchar(127) / VARCHAR | NULL / no (78) |  | Academic year (year in which the academic year ends, e.g. 2025 = 2024-2025). | `1995`, `1996` |
| 20 | `ACADEMIC_TERM` | varchar(127) / VARCHAR | NULL / no (78) | FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code (YYYYTT) the month belongs to. | `1995SU`, `1996JA`, `1996SU` |
| 21 | `ACADEMIC_TERM_DESCRIPTION` | varchar(127) / VARCHAR | NULL / no (78) |  | Readable academic term name. | `Summer Term 1995`, `January Term 1995-1996`, `Summer Term 1996` |
| 22 | `FINANCIAL_AID_YEAR` | varchar(127) / VARCHAR | NULL / no (165) |  | Financial aid year associated with the period. | `1996`, `1997` |
| 23 | `FINANCIAL_AID_YEAR_DESC` | varchar(127) / VARCHAR | NULL / no (165) |  | Readable financial aid year (e.g. "Aid Year 1995-96"). | `Aid Year 1995-96`, `Aid Year 1996-97` |

### TIME_QUARTER

Fiscal quarter dimension with calendar quarter, start/end dates and periods, and certification schedule dates (payroll effort certification).

**Rows:** 144 &nbsp; **Columns:** 20 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `TIME_QUARTER_fiscal_year_idx` (FISCAL_YEAR), `TIME_QUARTER_fy_quarter_code_idx` (FY_QUARTER_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `FY_QUARTER_CODE`  
**Note:** Almost every column is unique; FY_QUARTER_CODE is referenced from TIME_MONTH, PAYROLL_EDACCA_CERT_SCHED_KEY is an alternate key.  

**Foreign keys:**

* `QUARTER_START_FP` → [`TIME_MONTH`](#time_month).`FISCAL_PERIOD`: 144/144 values (100%) found (logical reference)
* `QUARTER_END_FP` → [`TIME_MONTH`](#time_month).`FISCAL_PERIOD`: 144/144 values (100%) found (logical reference)

**Referenced by:** [`TIME_MONTH`](#time_month).`FY_QUARTER_CODE`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `FISCAL_YEAR` | varchar(127) / VARCHAR | NULL / yes | IDX | Fiscal year (July-June, named after the ending year). | `2014`, `2026`, `2004` |
| 2 | `FY_QUARTER_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Fiscal quarter code (e.g. FY2014Q1). | `FY2014Q1`, `FY2026Q3`, `FY2026Q4` |
| 3 | `FY_QUARTER_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Readable fiscal quarter name. | `FY 2014 Quarter 1`, `FY 2026 Quarter 3`, `FY 2026 Quarter 4` |
| 4 | `CY_QUARTER_CODE` | varchar(127) / VARCHAR | NULL / yes | (UK) | Calendar quarter code (e.g. CY2013Q3). | `CY2013Q3`, `CY2026Q1`, `CY2026Q2` |
| 5 | `CY_QUARTER_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Readable calendar quarter name. | `CY 2013 Quarter 3`, `CY 2026 Quarter 1`, `CY 2026 Quarter 2` |
| 6 | `CALENDAR_YEAR` | varchar(127) / VARCHAR | NULL / yes |  | Calendar year. | `2013`, `2026`, `2004` |
| 7 | `QUARTER_START_DATE` | varchar(255) / VARCHAR | NULL / yes |  | First day of the quarter. | `01-JUL-13`, `01-JAN-26`, `01-APR-26` |
| 8 | `QUARTER_END_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Last day of the quarter. | `30-SEP-13`, `31-MAR-26`, `30-JUN-26` |
| 9 | `QUARTER_START_FP` | varchar(127) / VARCHAR | NULL / yes | (UK), FK → TIME_MONTH.FISCAL_PERIOD | First fiscal period (YYYYPP) of the quarter. | `201401`, `202607`, `202610` |
| 10 | `QUARTER_END_FP` | varchar(127) / VARCHAR | NULL / yes | (UK), FK → TIME_MONTH.FISCAL_PERIOD | Last fiscal period (YYYYPP) of the quarter. | `201403`, `202609`, `202612` |
| 11 | `QUARTER_CERT_OPEN` | varchar(255) / VARCHAR | NULL / yes |  | Date the effort certification for the quarter opens. | `01-OCT-13`, `01-APR-26`, `01-JUL-26` |
| 12 | `QUARTER_CERT_EXPECTED` | varchar(255) / VARCHAR | NULL / yes |  | Date the effort certification is expected to be completed. | `30-NOV-13`, `31-MAY-26`, `31-AUG-26` |
| 13 | `QUARTER_CERT_DUE` | varchar(255) / VARCHAR | NULL / yes |  | Due date of the effort certification. | `31-DEC-13`, `30-JUN-26`, `30-SEP-26` |
| 14 | `IS_CURRENT_QUARTER` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: current quarter. | `N` |
| 15 | `IS_NEXT_QUARTER` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: next quarter. *(constant in this extract)* | `N` |
| 16 | `IS_PREVIOUS_QUARTER` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: previous quarter. *(constant in this extract)* | `N` |
| 17 | `IS_PAST_QUARTER` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: quarter lies in the past. | `Y`, `N` |
| 18 | `IS_FUTURE_QUARTER` | varchar(127) / VARCHAR | NULL / yes |  | Y/N flag: quarter lies in the future. | `N`, `Y` |
| 19 | `PAYROLL_EDACCA_CERT_SCHED_KEY` | varchar(127) / VARCHAR | NULL / yes | (UK) | Key of the payroll effort-certification schedule (= first fiscal period of the quarter). | `201401`, `202603`, `202604` |
| 20 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `20-DEC-24` |

### TIP_DETAIL

Textbook Information Program (TIP) fact: links subject offerings to required/recommended course materials (books) with material status.

**Rows:** 10,000 &nbsp; **Columns:** 8 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `TIP_DETAIL_subject_id_idx` (SUBJECT_ID), `TIP_DETAIL_term_code_idx` (TERM_CODE), `TIP_DETAIL_tip_material_key_idx` (TIP_MATERIAL_KEY), `TIP_DETAIL_tip_material_status_key_idx` (TIP_MATERIAL_STATUS_KEY), `TIP_DETAIL_tip_subject_offered_key_idx` (TIP_SUBJECT_OFFERED_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `` *(candidate key; not fully unique in the data)*  
**Note:** (TIP_SUBJECT_OFFERED_KEY, TIP_MATERIAL_KEY) has 62 duplicates; TIP_SUBJECT_OFFERED_KEY is NULL in 733 rows.  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 63/63 values (100%) found
* `TIP_SUBJECT_OFFERED_KEY` → [`TIP_SUBJECT_OFFERED`](#tip_subject_offered).`TIP_SUBJECT_OFFERED_KEY`: 443/7340 values (6%) found (by name; 6% match (partial extract))
* `TIP_MATERIAL_KEY` → [`TIP_MATERIAL`](#tip_material).`TIP_MATERIAL_KEY`: 1658/7360 values (23%) found (by name; 23% match (partial extract))
* `TIP_MATERIAL_STATUS_KEY` → [`TIP_MATERIAL_STATUS`](#tip_material_status).`TIP_MATERIAL_STATUS_KEY`: 12/12 values (100%) found

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `TIP_SUBJECT_OFFERED_KEY` | varchar(127) / VARCHAR | NULL / no (733) | IDX, FK → TIP_SUBJECT_OFFERED.TIP_SUBJECT_OFFERED_KEY | Key of the TIP subject offering. |  |
| 2 | `TIP_MATERIAL_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → TIP_MATERIAL.TIP_MATERIAL_KEY | Key of the course material (ISBN/title + term). | `N/ACourse has no materials` |
| 3 | `TIP_MATERIAL_STATUS_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → TIP_MATERIAL_STATUS.TIP_MATERIAL_STATUS_KEY | Material status key. | `NM` |
| 4 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / no (164) | IDX, FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). |  |
| 5 | `SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX | Subject (class) number, e.g. 6.003 (subject code "." subject number). | `1.968`, `1.39`, `1.969` |
| 6 | `ISBN` | varchar(127) / VARCHAR | NULL / no (2,249) |  | ISBN of the book. |  |
| 7 | `RECORD_COUNT` | int / INTEGER | NULL / yes |  | Constant 1; used for counting rows in reports. *(constant in this extract)* | `1` |
| 8 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `20-DEC-24` |

### TIP_MATERIAL

Textbook/course material dimension: ISBN, title, author, edition, publisher, year and prices.

**Rows:** 10,000 &nbsp; **Columns:** 12 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `TIP_MATERIAL_tip_material_key_idx` (TIP_MATERIAL_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `TIP_MATERIAL_KEY` *(intended; not unique/not null in the data)*  
**Note:** Intended key TIP_MATERIAL_KEY has 9,942 distinct values in 10,000 rows.  

**Referenced by:** [`TIP_DETAIL`](#tip_detail).`TIP_MATERIAL_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `TIP_MATERIAL_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK* | Key of the course material (ISBN/title + term). | `N/ACourse has no materials20…`, `N/ACourse has no materials20…`, `N/ACourse has no materials20…` |
| 2 | `ISBN` | varchar(127) / VARCHAR | NULL / no (17) |  | ISBN of the book. | `9780486161976`, `9780486153803` |
| 3 | `TITLE` | varchar(127) / VARCHAR | NULL / no (1) |  | Book / material title. | `Course has no materials`, `Course Has No Materials`, `Ebk The Emperor Of Ice-Cream…` |
| 4 | `AUTHOR` | varchar(127) / VARCHAR | NULL / no (230) |  | Author. | `Course has no materials`, `Course Has No Materials`, `Stevens` |
| 5 | `EDITION` | varchar(127) / VARCHAR | NULL / no (7,061) |  | Edition. |  |
| 6 | `PUBLISHER` | varchar(127) / VARCHAR | NULL / no (142) |  | Publisher. | `Yuzu` |
| 7 | `YEAR` | varchar(127) / VARCHAR | NULL / no (3,259) |  | Publication year. |  |
| 8 | `NEW_SHELF_PRICE` | int / INTEGER | NULL / no (1,014) |  | Price new (bookstore). | `0`, `6`, `4` |
| 9 | `USED_SHELF_PRICE` | int / INTEGER | NULL / no (1,014) |  | Price used (bookstore). | `0` |
| 10 | `RENTAL_NEW_PRICE` | int / INTEGER | NULL / yes |  | Rental price new. | `0` |
| 11 | `RENTAL_USED_PRICE` | int / INTEGER | NULL / yes |  | Rental price used. | `0` |
| 12 | `MATERIAL_INFO_SOURCE` | varchar(127) / VARCHAR | NULL / yes |  | Source of the material info (ISBN, COOP, OTI). | `ISBN`, `COOP` |

### TIP_MATERIAL_STATUS

Lookup of textbook material status codes (required, recommended, no materials, ...).

**Rows:** 12 &nbsp; **Columns:** 4 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `TIP_MATERIAL_STATUS_tip_material_status_key_idx` (TIP_MATERIAL_STATUS_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `TIP_MATERIAL_STATUS_KEY`  

**Referenced by:** [`TIP_DETAIL`](#tip_detail).`TIP_MATERIAL_STATUS_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `TIP_MATERIAL_STATUS_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Material status key. | `PC`, `NL`, `NM` |
| 2 | `TIP_MATERIAL_STATUS_CODE` | varchar(127) / VARCHAR | NULL / yes | (UK) | Material status code. | `PC`, `NL`, `NM` |
| 3 | `TIP_MATERIAL_STATUS` | varchar(127) / VARCHAR | NULL / no (4) |  | Material status description. | `Val-u option`, `Course has no materials`, `Electronic options` |
| 4 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `20-DEC-24` |

### TIP_SUBJECT_OFFERED

Subject offerings as used by the Textbook Information Program: subject, department, school, responsible faculty, enrollment and "no course material" flag.

**Rows:** 10,000 &nbsp; **Columns:** 21 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `TIP_SUBJECT_OFFERED_master_subject_id_idx` (MASTER_SUBJECT_ID), `TIP_SUBJECT_OFFERED_master_subject_id_sort_idx` (MASTER_SUBJECT_ID_SORT), `TIP_SUBJECT_OFFERED_offer_dept_code_idx` (OFFER_DEPT_CODE), `TIP_SUBJECT_OFFERED_responsible_faculty_mit_id_idx` (RESPONSIBLE_FACULTY_MIT_ID), `TIP_SUBJECT_OFFERED_subject_id_idx` (SUBJECT_ID), `TIP_SUBJECT_OFFERED_subject_id_sort_idx` (SUBJECT_ID_SORT), `TIP_SUBJECT_OFFERED_term_code_idx` (TERM_CODE), `TIP_SUBJECT_OFFERED_tip_subject_offered_key_idx` (TIP_SUBJECT_OFFERED_KEY)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `TIP_SUBJECT_OFFERED_KEY`  
**Note:** Key = MASTER/SUBJECT id + section + TERM_CODE (e.g. 0053010002005JA).  

**Foreign keys:**

* `TERM_CODE` → [`ACADEMIC_TERMS_ALL`](#academic_terms_all).`TERM_CODE`: 126/126 values (100%) found
* `OFFER_DEPT_CODE` → [`SIS_DEPARTMENT`](#sis_department).`DEPARTMENT_CODE`: 60/62 values (97%) found
* `COURSE_NUMBER` → [`SIS_SUBJECT_CODE`](#sis_subject_code).`SUBJECT_CODE`: 58/58 values (100%) found
* `MASTER_COURSE_NUMBER` → [`SIS_SUBJECT_CODE`](#sis_subject_code).`SUBJECT_CODE`: 58/58 values (100%) found
* `RESPONSIBLE_FACULTY_MIT_ID` → [`EMPLOYEE_DIRECTORY`](#employee_directory).`MIT_ID`: 1316/2468 values (53%) found (person reference; only ~50% match because the directory extract is partial)

**Referenced by:** [`TIP_DETAIL`](#tip_detail).`TIP_SUBJECT_OFFERED_KEY`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `TIP_SUBJECT_OFFERED_KEY` | varchar(127) / VARCHAR | NULL / yes | IDX, PK | Key of the TIP subject offering. | `0053010002005JA`, `018URW0002021JA`, `015S150002024SP` |
| 2 | `TERM_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → ACADEMIC_TERMS_ALL.TERM_CODE | Academic term code YYYYTT (TT: FA=Fall, JA=January/IAP, SP=Spring, SU=Summer; YYYY = academic year end). | `2005JA`, `2021JA`, `2024SP` |
| 3 | `IS_NO_COURSE_MATERIAL` | varchar(127) / VARCHAR | NULL / no (7,929) |  | Y/N flag: subject has no course material. |  |
| 4 | `MASTER_COURSE_NUMBER` | varchar(127) / VARCHAR | NULL / yes | FK → SIS_SUBJECT_CODE.SUBJECT_CODE | Course number (subject code) of the master subject. | `5`, `18`, `15` |
| 5 | `MASTER_COURSE_NUMBER_SORT` | varchar(127) / VARCHAR | NULL / yes |  | Master course number padded for sorting. | `5`, `18`, `15` |
| 6 | `MASTER_COURSE_NUMBER_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Name of the master course (department). | `Chemistry`, `Mathematics`, `Management` |
| 7 | `MASTER_SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX | Master subject id (the leading subject of a joint/meets-with cluster). | `5.301`, `18.URW`, `15.S15` |
| 8 | `MASTER_SUBJECT_ID_SORT` | varchar(127) / VARCHAR | NULL / yes | IDX | MASTER_SUBJECT_ID padded for sorting. | `5.301`, `18.URW`, `15.S15` |
| 9 | `COURSE_NUMBER` | varchar(127) / VARCHAR | NULL / yes | FK → SIS_SUBJECT_CODE.SUBJECT_CODE | Course number (= subject code, e.g. 6, 18, HAA). | `5`, `18`, `15` |
| 10 | `COURSE_NUMBER_SORT` | varchar(127) / VARCHAR | NULL / yes |  | Course number padded for sorting. | `5`, `18`, `15` |
| 11 | `COURSE_NUMBER_DESC` | varchar(127) / VARCHAR | NULL / yes |  | Name of the course (department). | `Chemistry`, `Mathematics`, `Management` |
| 12 | `SUBJECT_ID` | varchar(127) / VARCHAR | NULL / yes | IDX | Subject (class) number, e.g. 6.003 (subject code "." subject number). | `5.301`, `18.URW`, `15.S15` |
| 13 | `SUBJECT_ID_SORT` | varchar(127) / VARCHAR | NULL / yes | IDX | SUBJECT_ID padded for correct sorting. | `5.301`, `18.URW`, `15.S15` |
| 14 | `SUBJECT_TITLE` | varchar(127) / VARCHAR | NULL / yes |  | Subject title. | `Chemistry Lab Techniques`, `Undergrad Research Wellesley`, `Special Seminar in Management` |
| 15 | `OFFER_DEPT_CODE` | varchar(127) / VARCHAR | NULL / yes | IDX, FK → SIS_DEPARTMENT.DEPARTMENT_CODE | Code of the department offering the subject. | `5`, `18`, `15` |
| 16 | `OFFER_DEPT_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Name of the offering department. | `Chemistry`, `Mathematics`, `Management` |
| 17 | `OFFER_SCHOOL_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Name of the offering school. | `Science`, `Sloan School of Management`, `Hum, Arts & Social Sciences` |
| 18 | `RESPONSIBLE_FACULTY_NAME` | varchar(127) / VARCHAR | NULL / no (1,705) |  | Name of the responsible faculty member ("Last, First"). | `Ryan, Mario`, `Newman, Halima`, `Morales, Brianna` |
| 19 | `RESPONSIBLE_FACULTY_MIT_ID` | varchar(127) / VARCHAR | NULL / no (1,704) | IDX, FK → EMPLOYEE_DIRECTORY.MIT_ID | MIT id of the responsible faculty member. | `924267278`, `943887141`, `977751802` |
| 20 | `NUM_ENROLLED_STUDENTS` | int / INTEGER | NULL / yes |  | Number of enrolled students. | `8`, `1`, `55` |
| 21 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `20-DEC-24` |

### TOP_LEVEL_DOMAIN

Lookup of Internet top-level domains (COM, EDU, country codes) with description.

**Rows:** 249 &nbsp; **Columns:** 4 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `TOP_LEVEL_DOMAIN_KEY` *(intended; not unique/not null in the data)*  
**Note:** Unique, but one NULL key: the row for Namibia, whose code "NA" was most likely converted to NULL during the MySQL/CSV load.  

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `TOP_LEVEL_DOMAIN_KEY` | varchar(127) / VARCHAR | NULL / no (1) | PK* | Top-level domain key (= TOP_LEVEL_DOMAIN). | `COM`, `EDU`, `NET` |
| 2 | `TOP_LEVEL_DOMAIN` | varchar(127) / VARCHAR | NULL / no (1) |  | Top-level domain (COM, EDU, DE, ...). | `COM`, `EDU`, `NET` |
| 3 | `TOP_LEVEL_DOMAIN_DESCRIPTION` | varchar(127) / VARCHAR | NULL / yes |  | Description (country or organization type). | `Company`, `Educational Institution`, `Network Provider` |
| 4 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). | `17-JUN-99` |

### WAREHOUSE_USERS

Users of the data warehouse: MIT id, Kerberos name, name, e-mail, office, unit and type (employee/student).

**Rows:** 10,000 &nbsp; **Columns:** 15 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (single):** `MIT_ID`  

**Foreign keys:**

* `UNIT_ID` → [`HR_ORG_UNIT`](#hr_org_unit).`HR_DEPARTMENT_CODE_OLD`: 240/314 values (76%) found (logical reference, 76% match)

**Referenced by:** [`MOIRA_LIST_DETAIL`](#moira_list_detail).`MOIRA_LIST_MEMBER`, [`PERSON_AUTH_AREA`](#person_auth_area).`USER_NAME`, [`ROLES_FIN_PA`](#roles_fin_pa).`USERNAME`

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `MIT_ID` | varchar(127) / VARCHAR | NULL / yes | PK | MIT person identifier (9 digits). | `958946860`, `964347934`, `979663341` |
| 2 | `KRB_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Kerberos user name (MIT login). | `bronwyng`, `ameerar`, `kevinr9` |
| 3 | `KRB_NAME_UPPERCASE` | varchar(127) / VARCHAR | NULL / no (1) |  | Kerberos user name in uppercase. | `BRONWYNG`, `AMEERAR`, `KEVINR9` |
| 4 | `LAST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Last name. | `Garrison`, `Roberson`, `Rowe` |
| 5 | `FIRST_NAME` | varchar(127) / VARCHAR | NULL / yes |  | First name. | `Bronwyn`, `Ameera`, `Kevin` |
| 6 | `MIDDLE_NAME` | varchar(127) / VARCHAR | NULL / no (4,804) |  | Middle name / initial. | `Horne`, `J` |
| 7 | `EMAIL_ADDRESS` | varchar(127) / VARCHAR | NULL / yes |  | E-mail address. | `bronwyng@gmail.business.com`, `ameerar@worker.com`, `kevinr9@worker.com` |
| 8 | `OFFICE_LOCATION` | varchar(127) / VARCHAR | NULL / no (1,061) |  | Office room (building-room). | `LL-LI-217B`, `NE49-480`, `39-686E` |
| 9 | `OFFICE_PHONE` | varchar(127) / VARCHAR | NULL / no (1,743) |  | Office phone number. | `9338962684`, `7628527178`, `5367174319` |
| 10 | `UNIT_ID` | varchar(127) / VARCHAR | NULL / no (77) | FK → HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD | Org unit id (old HR department number). | `310000`, `061000`, `423301` |
| 11 | `UNIT_NAME` | varchar(127) / VARCHAR | NULL / no (77) |  | Org unit name. | `Lincoln Laboratory`, `Aeronautics and Astronautics`, `VPF - Financial Operations` |
| 12 | `TITLE` | varchar(127) / VARCHAR | NULL / no (10,000) |  | Job title. *Always NULL in this extract.* |  |
| 13 | `YEAR` | varchar(127) / VARCHAR | NULL / no (9,977) |  | Student year (for students). |  |
| 14 | `TYPE` | varchar(127) / VARCHAR | NULL / yes |  | Type of user (EMPLOYEE or STUDENT). | `EMPLOYEE` |
| 15 | `APPOINTMENT_TYPE` | varchar(127) / VARCHAR | NULL / no (100) |  | Appointment type (Primary Appointment, ...). *(constant in this extract)* | `Primary Appointment` |

### ZIP_CANADA

Canadian postal codes with city and province (extract: Newfoundland only).

**Rows:** 10,000 &nbsp; **Columns:** 6 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `POSTAL_CODE, CITY_NAME`  

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `POSTAL_CODE` | varchar(127) / VARCHAR | NULL / yes | PK | Postal / ZIP code (leading zero lost, e.g. 2142 = 02142). | `A0G 4P0`, `A0G 4R0`, `A0G 4S0` |
| 2 | `CITY_NAME` | varchar(127) / VARCHAR | NULL / yes | PK | City name. | `Wareham-Centreville`, `Wesleyville`, `Valley Pond` |
| 3 | `CITY_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | City type code (D=default, A=acceptable, N=not acceptable name). | `D` |
| 4 | `PROVINCE_ABBR` | varchar(127) / VARCHAR | NULL / yes |  | Province abbreviation. *(constant in this extract)* | `NL` |
| 5 | `PROVINCE_NAME` | varchar(127) / VARCHAR | NULL / yes |  | Province name. *(constant in this extract)* | `Newfoundland` |
| 6 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `25-MAY-23` |

### ZIP_USA

US ZIP codes with city, county and state (extract: Puerto Rico and a few states).

**Rows:** 10,000 &nbsp; **Columns:** 8 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** none  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key (composite):** `ZIP_CODE, CITY_NAME`  
**Note:** ZIP codes lost their leading zeros (e.g. 00623 stored as 623).  

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `STATE_NAME` | varchar(127) / VARCHAR | NULL / yes |  | State name. | `Puerto Rico` |
| 2 | `WAREHOUSE_LOAD_DATE` | varchar(255) / VARCHAR | NULL / yes |  | Date the row was loaded into the data warehouse (DD-MON-YY). *(constant in this extract)* | `25-MAY-23` |
| 3 | `ZIP_CODE` | varchar(127) / VARCHAR | NULL / yes | PK | ZIP code (leading zeros lost). | `623` |
| 4 | `ZIP_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | ZIP type (S=standard, P=PO box, U=unique, M=military). | `S` |
| 5 | `CITY_NAME` | varchar(127) / VARCHAR | NULL / yes | PK | City name. | `Est De Miramar`, `Est Reales`, `Ext Elizabeth` |
| 6 | `CITY_TYPE` | varchar(127) / VARCHAR | NULL / yes |  | City type code (D=default, A=acceptable, N=not acceptable name). | `N` |
| 7 | `COUNTY_NAME` | varchar(127) / VARCHAR | NULL / yes |  | County name. | `Cabo Rojo` |
| 8 | `STATE_ABBR` | varchar(127) / VARCHAR | NULL / yes |  | State abbreviation. | `PR` |

### ZPM_ROOMS_LOAD

Room load file (ZPM): building/room, component, floor, space usage, space unit, HR org unit and access level.

**Rows:** 10,000 &nbsp; **Columns:** 7 &nbsp; **MySQL engine:** InnoDB  
**MySQL indexes:** `ZPM_ROOMS_LOAD_hr_org_unit_id_idx` (HR_ORG_UNIT_ID), `ZPM_ROOMS_LOAD_space_unit_code_idx` (SPACE_UNIT_CODE)  
**MySQL constraints:** none declared (no PRIMARY KEY / UNIQUE / FOREIGN KEY / NOT NULL)  
**Primary key:** none identified.  
**Note:** Intended key BUILDING_ROOM has 9,334 distinct values in 10,000 rows; 77 fully duplicated rows.  

**Foreign keys:**

* `HR_ORG_UNIT_ID` → [`HR_ORG_UNIT_NEW`](#hr_org_unit_new).`HR_ORG_UNIT_ID`: 66/66 values (100%) found
* `BUILDING_COMPONENT` → [`FCLT_BUILDING`](#fclt_building).`FCLT_BUILDING_KEY`: 34/34 values (100%) found (building component = building number)
* `SPACE_UNIT_CODE` → [`SPACE_UNIT`](#space_unit).`SPACE_UNIT_CODE`: 66/66 values (100%) found
* `FLOOR` → [`SPACE_FLOOR`](#space_floor).`FLOOR_KEY`: 27/27 values (100%) found
* `SPACE_USAGE` → [`SPACE_USAGE`](#space_usage).`SPACE_USAGE`: 41/41 values (100%) found (logical reference by usage name)

| # | Column | Data type (MySQL / DuckDB) | Not null (declared / observed) | Key | Description | Sample values |
|---|---|---|---|---|---|---|
| 1 | `BUILDING_ROOM` | varchar(127) / VARCHAR | NULL / yes |  | Building and room ("14-0551"). | `1-073`, `1-035`, `1-061` |
| 2 | `BUILDING_COMPONENT` | varchar(127) / VARCHAR | NULL / yes | FK → FCLT_BUILDING.FCLT_BUILDING_KEY | Building component (= building number). | `1` |
| 3 | `FLOOR` | varchar(127) / VARCHAR | NULL / yes | FK → SPACE_FLOOR.FLOOR_KEY | Floor code (references SPACE_FLOOR). | `0` |
| 4 | `SPACE_USAGE` | varchar(127) / VARCHAR | NULL / yes | FK → SPACE_USAGE.SPACE_USAGE | Space usage name. | `DSGN STUDIO`, `ARC ROOM` |
| 5 | `SPACE_UNIT_CODE` | varchar(127) / VARCHAR | NULL / no (3) | IDX, FK → SPACE_UNIT.SPACE_UNIT_CODE | Space unit code (department number). | `591000` |
| 6 | `HR_ORG_UNIT_ID` | varchar(127) / VARCHAR | NULL / no (3) | IDX, FK → HR_ORG_UNIT_NEW.HR_ORG_UNIT_ID | HR organizational unit id (8 digits). | `10000853` |
| 7 | `ACCESS_LEVEL` | varchar(127) / VARCHAR | NULL / yes |  | Access level (0-3). | `3` |

