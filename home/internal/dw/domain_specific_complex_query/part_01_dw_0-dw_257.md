---
layout: default1
---
# dev.json: domain-specific complex query (part 1/10)

258 entries: dw_0 to dw_257.

## dw_0

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> what is the maximum number of enrolled students in any course offered by that department in 2019,  
> what is the name of the responsible faculty member for that course,  
> and what is the average number of enrolled students for all such courses in that department,  
> considering only courses where the maximum number of enrolled students is greater than 5,  
> and only including departments of Mathematics (Course 18) and Chemistry (Course 5)?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, lso.NUM_ENROLLED_STUDENTS AS MAX_NUM_ENROLLED_STUDENTS, lso.RESPONSIBLE_FACULTY_NAME,
            lso.OFFER_DEPT_CODE
     FROM SIS_DEPARTMENT sd
     JOIN LIBRARY_SUBJECT_OFFERED lso ON sd.DEPARTMENT_CODE = lso.OFFER_DEPT_CODE
     WHERE lso.TERM_CODE LIKE '2019%'
         AND ((sd.DEPARTMENT_NAME = 'Mathematics')
              OR (lso.OFFER_DEPT_NAME = 'Chemistry'))
         AND lso.NUM_ENROLLED_STUDENTS > 5
         AND lso.NUM_ENROLLED_STUDENTS =
             (SELECT MAX(lso2.NUM_ENROLLED_STUDENTS)
              FROM LIBRARY_SUBJECT_OFFERED lso2
              WHERE lso2.OFFER_DEPT_CODE = lso.OFFER_DEPT_CODE
                  AND lso2.TERM_CODE LIKE '2019%'
                  AND lso2.NUM_ENROLLED_STUDENTS > 5))
SELECT ic.DEPARTMENT_NAME, ic.MAX_NUM_ENROLLED_STUDENTS, ic.RESPONSIBLE_FACULTY_NAME, avg_stats.avg_num_enrolled_students
FROM inner_cte ic
JOIN
    (SELECT lso.OFFER_DEPT_CODE, AVG(lso.NUM_ENROLLED_STUDENTS) AS avg_num_enrolled_students
     FROM LIBRARY_SUBJECT_OFFERED lso
     WHERE lso.TERM_CODE LIKE '2019%'
         AND lso.NUM_ENROLLED_STUDENTS > 5
         AND (lso.OFFER_DEPT_CODE = 18
              OR lso.OFFER_DEPT_CODE = 5)
     GROUP BY lso.OFFER_DEPT_CODE) avg_stats ON ic.OFFER_DEPT_CODE = avg_stats.OFFER_DEPT_CODE
ORDER BY ic.DEPARTMENT_NAME;
```

### Tables

`LIBRARY_SUBJECT_OFFERED`, `TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| maximum number of enrolled students | `LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| course | `LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS`<br>`LIBRARY_SUBJECT_OFFERED.RESPONSIBLE_FACULTY_NAME`<br>`LIBRARY_SUBJECT_OFFERED.OFFER_DEPT_CODE`<br>`LIBRARY_SUBJECT_OFFERED.TERM_CODE` |
| responsible faculty member | `LIBRARY_SUBJECT_OFFERED.RESPONSIBLE_FACULTY_NAME` |
| average number of enrolled students | `LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| 2019 | `LIBRARY_SUBJECT_OFFERED.TERM_CODE` |
| Mathematics (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`LIBRARY_SUBJECT_OFFERED.OFFER_DEPT_CODE` |
| Chemistry (Course 5) | `LIBRARY_SUBJECT_OFFERED.OFFER_DEPT_NAME`<br>`LIBRARY_SUBJECT_OFFERED.OFFER_DEPT_CODE` |
| maximum number of enrolled students is greater than 5 | `LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |

### Join keys

- `LIBRARY_SUBJECT_OFFERED.OFFER_DEPT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For each department,  
> what is the maximum number of enrolled students in any course offered by that department in 2019,  
> and what is the name of the responsible faculty member for that course,  
> considering only courses where the maximum number of enrolled students is greater than 5,  
> and only including departments of Mathematics (Course 18) and Chemistry (Course 5)?

```sql
SELECT sd.DEPARTMENT_NAME, lso.NUM_ENROLLED_STUDENTS AS MAX_NUM_ENROLLED_STUDENTS, lso.RESPONSIBLE_FACULTY_NAME
FROM SIS_DEPARTMENT sd
JOIN LIBRARY_SUBJECT_OFFERED lso ON sd.DEPARTMENT_CODE = lso.OFFER_DEPT_CODE
WHERE lso.TERM_CODE LIKE '2019%'
    AND ((sd.DEPARTMENT_NAME = 'Mathematics')
         OR (lso.OFFER_DEPT_NAME = 'Chemistry'))
    AND lso.NUM_ENROLLED_STUDENTS > 5
    AND lso.NUM_ENROLLED_STUDENTS =
        (SELECT MAX(lso2.NUM_ENROLLED_STUDENTS)
         FROM LIBRARY_SUBJECT_OFFERED lso2
         WHERE lso2.OFFER_DEPT_CODE = lso.OFFER_DEPT_CODE
             AND lso2.TERM_CODE LIKE '2019%'
             AND lso2.NUM_ENROLLED_STUDENTS > 5)
ORDER BY sd.DEPARTMENT_NAME;
```

---

## dw_1

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each assignable organization (excluding 'ADMISSIONS' and those with organization IDs '138' and '250'),  
> provide the organization name, the average and variance of the HR department codes for its associated HR org units, and the number of HR org units per organization,  
> considering only those with a non-null HR department code.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT FCLT_ORGANIZATION.ORGANIZATION_NAME, HR_ORG_UNIT.HR_ORG_UNIT_ID, HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD
     FROM FCLT_ORGANIZATION
     JOIN HR_ORG_UNIT ON FCLT_ORGANIZATION.HR_ORG_UNIT_ID = HR_ORG_UNIT.HR_ORG_UNIT_ID
     WHERE FCLT_ORGANIZATION.ASSIGNABLE = 1
         AND HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD IS NOT NULL
         AND FCLT_ORGANIZATION.ORGANIZATION_NAME != 'ADMISSIONS'
         AND FCLT_ORGANIZATION.ORGANIZATION_ID NOT IN ('138', '250'))
SELECT inner_cte.ORGANIZATION_NAME, AVG(inner_cte.HR_DEPARTMENT_CODE_OLD) AS avg_dept_code,
       VARIANCE(inner_cte.HR_DEPARTMENT_CODE_OLD) AS dept_code_variance, COUNT(inner_cte.HR_ORG_UNIT_ID) AS num_hr_org_units
FROM inner_cte
GROUP BY inner_cte.ORGANIZATION_NAME
ORDER BY dept_code_variance DESC;
```

### Tables

`FCLT_ORGANIZATION`, `HR_ORG_UNIT`

### Column mapping

| Phrase | Columns |
|---|---|
| assignable organization | `FCLT_ORGANIZATION.ORGANIZATION_NAME`<br>`FCLT_ORGANIZATION.ASSIGNABLE` |
| organization name | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| organization IDs | `FCLT_ORGANIZATION.ORGANIZATION_ID` |
| HR department codes | `HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD` |
| HR org units | `HR_ORG_UNIT.HR_ORG_UNIT_ID` |
| number of HR org units | `HR_ORG_UNIT.HR_ORG_UNIT_ID` |
| non-null HR department code | `HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD` |

### Join keys

- `FCLT_ORGANIZATION.HR_ORG_UNIT_ID` = `HR_ORG_UNIT.HR_ORG_UNIT_ID`

### Domain knowledge

- "admissions" is predicated by "TABLE.ORGANIZATION_NAME = 'ADMISSIONS'"
- "exclude organizations '138' and '250'" is predicated by "TABLE.ORGANIZATION_ID NOT IN ('138', '250')"
- "admissions" is predicated by "TABLE.ORGANIZATION_NAME = 'ADMISSIONS'"

### Sub-questions

#### 1.

> For each organization,  
> provide the organization name and calculate the average and variance of the HR department codes for its associated HR org units,  
> considering only organizations that are assignable, have a non-null HR department code, and are not the 'ADMISSIONS' organization.  
> Additionally, exclude organizations with organization IDs '138' and '250'.

```sql
SELECT FCLT_ORGANIZATION.ORGANIZATION_NAME, AVG(HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD) AS avg_dept_code,
       VARIANCE(HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD) AS dept_code_variance
FROM FCLT_ORGANIZATION
JOIN HR_ORG_UNIT ON FCLT_ORGANIZATION.HR_ORG_UNIT_ID = HR_ORG_UNIT.HR_ORG_UNIT_ID
WHERE FCLT_ORGANIZATION.ASSIGNABLE = 1
    AND HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD IS NOT NULL
    AND FCLT_ORGANIZATION.ORGANIZATION_NAME != 'ADMISSIONS'
    AND FCLT_ORGANIZATION.ORGANIZATION_ID NOT IN ('138', '250')
GROUP BY FCLT_ORGANIZATION.ORGANIZATION_NAME
ORDER BY dept_code_variance DESC;
```

---

## dw_2

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> what is the standard deviation (using STDDEV only and never STDDEV_POP) of the department budget codes among its departments,  
> what is the full name of the school,  
> and how many unique subject codes are associated with the departments in that school?  
> Only include schools that have a department named "Political Science".  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.SCHOOL_NAME, STDDEV(sd.DEPT_BUDGET_CODE) AS dept_budget_code_stddev, sd.SCHOOL_NAME AS school_full_name
     FROM SIS_DEPARTMENT sd
     WHERE sd.SCHOOL_NAME IN
             (SELECT SCHOOL_NAME
              FROM SIS_DEPARTMENT
              WHERE DEPARTMENT_NAME = 'Political Science')
     GROUP BY sd.SCHOOL_NAME
     HAVING COUNT(sd.DEPT_BUDGET_CODE) > 0)
SELECT icte.SCHOOL_NAME, icte.dept_budget_code_stddev, icte.school_full_name,
       COUNT(DISTINCT ssc.SUBJECT_CODE) AS unique_subject_codes
FROM inner_cte icte
LEFT JOIN SIS_DEPARTMENT sd ON icte.SCHOOL_NAME = sd.SCHOOL_NAME
LEFT JOIN SIS_SUBJECT_CODE ssc ON sd.DEPARTMENT_CODE = ssc.DEPARTMENT_CODE
GROUP BY icte.SCHOOL_NAME, icte.dept_budget_code_stddev, icte.school_full_name
```

### Tables

`SIS_DEPARTMENT`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `SIS_DEPARTMENT.SCHOOL_NAME` |
| standard deviation of the department budget codes | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| full name of the school | `SIS_DEPARTMENT.SCHOOL_NAME` |
| unique subject codes | `SIS_SUBJECT_CODE.SUBJECT_CODE` |
| departments | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department named "Political Science" | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.SCHOOL_CODE` = `SIS_SUBJECT_CODE.SCHOOL_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Political Science" is predicated by "TABLE.DEPARTMENT = '17'"

### Sub-questions

#### 1.

> For each school,  
> what is the standard deviation of the department budget codes among its departments,  
> what is the full name of the school,  
> and only include schools that have a department named "Political Science"?

```sql
SELECT sd.SCHOOL_NAME, STDDEV(sd.DEPT_BUDGET_CODE) AS dept_budget_code_stddev, sd.SCHOOL_NAME AS school_full_name
FROM SIS_DEPARTMENT sd
WHERE sd.SCHOOL_NAME IN
        (SELECT SCHOOL_NAME
         FROM SIS_DEPARTMENT
         WHERE DEPARTMENT_NAME = 'Political Science')
GROUP BY sd.SCHOOL_NAME
HAVING COUNT(sd.DEPT_BUDGET_CODE) > 0 ;
```

---

## dw_3

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For the top 10 degree-granting departments (excluding Political Science),  
> provide the department name, school name, the total number of unique courses they offer, and indicate whether the department is a 'LARGE_DEPT' (if it offers at least 20% more courses than the average among these departments), 'SMALL_DEPT' (if it offers at least 20% fewer), or 'AVERAGE' otherwise.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT SIS_DEPARTMENT.DEPARTMENT_NAME, SIS_DEPARTMENT.SCHOOL_NAME, COUNT(DISTINCT CIS_COURSE_CATALOG.SUBJECT_ID) AS total_courses
     FROM SIS_DEPARTMENT
     JOIN CIS_COURSE_CATALOG ON SIS_DEPARTMENT.DEPARTMENT_CODE = CIS_COURSE_CATALOG.DEPARTMENT_CODE
     JOIN SIS_SUBJECT_CODE ON CIS_COURSE_CATALOG.DEPARTMENT_CODE = SIS_SUBJECT_CODE.DEPARTMENT_CODE
     WHERE SIS_DEPARTMENT.IS_DEGREE_GRANTING = 'Y'
         AND SIS_DEPARTMENT.SCHOOL_NAME IS NOT NULL
         AND SIS_DEPARTMENT.DEPARTMENT_NAME <> 'Political Science'
         AND SIS_DEPARTMENT.DEPARTMENT_CODE <> '17'
     GROUP BY SIS_DEPARTMENT.DEPARTMENT_NAME, SIS_DEPARTMENT.SCHOOL_NAME
     ORDER BY total_courses DESC
     LIMIT 10), avg_cte AS
    (SELECT AVG(total_courses) AS avg_courses
     FROM inner_cte)
SELECT i.DEPARTMENT_NAME, i.SCHOOL_NAME, i.total_courses,
       CASE WHEN i.total_courses > a.avg_courses * 1.2 THEN 'LARGE_DEPT' WHEN i.total_courses < a.avg_courses * 0.8 THEN 'SMALL_DEPT' ELSE 'AVERAGE'
       END AS dept_size_category
FROM inner_cte i
CROSS JOIN avg_cte a;
```

### Tables

`SIS_DEPARTMENT`, `CIS_COURSE_CATALOG`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting departments | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| unique courses they offer | `CIS_COURSE_CATALOG.SUBJECT_ID` |
| Political Science | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |
| LARGE_DEPT | `CIS_COURSE_CATALOG.SUBJECT_ID` |
| SMALL_DEPT | `CIS_COURSE_CATALOG.SUBJECT_ID` |
| AVERAGE | `CIS_COURSE_CATALOG.SUBJECT_ID` |

### Join keys

- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Course 17" is predicated by "TABLE.DEPARTMENT_CODE = '17'"

### Sub-questions

#### 1.

> List the top 10 departments by the number of unique courses they offer,  
> including the department name, school name, and the total number of courses,  
> but only for departments that are degree granting, belong to a school with a non-null name, and are not the Political Science department (Course 17).

```sql
SELECT SIS_DEPARTMENT.DEPARTMENT_NAME, SIS_DEPARTMENT.SCHOOL_NAME, COUNT(DISTINCT CIS_COURSE_CATALOG.SUBJECT_ID) AS total_courses
FROM SIS_DEPARTMENT
JOIN CIS_COURSE_CATALOG ON SIS_DEPARTMENT.DEPARTMENT_CODE = CIS_COURSE_CATALOG.DEPARTMENT_CODE
JOIN SIS_SUBJECT_CODE ON CIS_COURSE_CATALOG.DEPARTMENT_CODE = SIS_SUBJECT_CODE.DEPARTMENT_CODE
WHERE SIS_DEPARTMENT.IS_DEGREE_GRANTING = 'Y'
    AND SIS_DEPARTMENT.SCHOOL_NAME IS NOT NULL
    AND SIS_DEPARTMENT.DEPARTMENT_NAME <> 'Political Science'
    AND SIS_DEPARTMENT.DEPARTMENT_CODE <> '17'
GROUP BY SIS_DEPARTMENT.DEPARTMENT_NAME, SIS_DEPARTMENT.SCHOOL_NAME
ORDER BY total_courses DESC
LIMIT 10;
```

---

## dw_4

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the academic year description and the geometric mean of the total units for subjects offered in terms where the material status is 'U' and the department is Mathematics (Course 18),  
> and only include those academic years where this geometric mean is greater than the overall geometric mean of total units for all such subjects across all years?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, EXP(AVG(LN(ccso.TOTAL_UNITS))) AS geometric_mean_total_units
     FROM LIBRARY_RESERVE_MATRL_DETAIL lrm
     JOIN ACADEMIC_TERMS AT ON lrm.TERM_CODE = at.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
     WHERE lrm.LIBRARY_MATERIAL_STATUS_KEY = 'U'
         AND ccso.TOTAL_UNITS > 0
         AND ccso.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC)
SELECT ACADEMIC_YEAR, ACADEMIC_YEAR_DESC, geometric_mean_total_units
FROM inner_cte
WHERE geometric_mean_total_units >
        (SELECT EXP(AVG(LN(ccso.TOTAL_UNITS)))
         FROM LIBRARY_RESERVE_MATRL_DETAIL lrm
         JOIN ACADEMIC_TERMS AT ON lrm.TERM_CODE = at.TERM_CODE
         JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
         WHERE lrm.LIBRARY_MATERIAL_STATUS_KEY = 'U'
             AND ccso.TOTAL_UNITS > 0
             AND ccso.DEPARTMENT_NAME = 'Mathematics')
ORDER BY geometric_mean_total_units DESC;
```

### Tables

`LIBRARY_RESERVE_MATRL_DETAIL`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| geometric mean of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| material status is 'U' | `LIBRARY_RESERVE_MATRL_DETAIL.LIBRARY_MATERIAL_STATUS_KEY` |
| department is Mathematics (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `LIBRARY_RESERVE_MATRL_DETAIL.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the academic year description and the geometric mean of the total units for subjects offered in terms where the material status is 'U' and the department is Mathematics (Course 18)?

```sql
SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, EXP(AVG(LN(ccso.TOTAL_UNITS))) AS geometric_mean_total_units
FROM LIBRARY_RESERVE_MATRL_DETAIL lrm
JOIN ACADEMIC_TERMS AT ON lrm.TERM_CODE = at.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
WHERE lrm.LIBRARY_MATERIAL_STATUS_KEY = 'U'
    AND ccso.TOTAL_UNITS > 0
    AND ccso.DEPARTMENT_NAME = 'Mathematics'
GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC
ORDER BY geometric_mean_total_units DESC;
```

---

## dw_5

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the coefficient of variation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered by that department (considering only subjects with more than 0 total units), and the department phone number.  
> Only include departments that have at least one subject with more than 0 total units,  
> and restrict the results to the Mathematics department (Course 18).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, STDDEV_SAMP(sos.TOTAL_UNITS) / AVG(sos.TOTAL_UNITS) AS coefficient_of_variation
     FROM SIS_DEPARTMENT sd
     JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
     WHERE sd.DEPARTMENT_NAME = 'Mathematics'
         AND sos.TOTAL_UNITS > 0
     GROUP BY sd.DEPARTMENT_NAME)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.coefficient_of_variation, ad.DEPARTMENT_PHONE_NUMBER
FROM inner_cte
LEFT JOIN SIS_DEPARTMENT sd ON inner_cte.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
LEFT JOIN SIS_ADMIN_DEPARTMENT ad ON sd.DEPARTMENT_CODE = ad.SIS_ADMIN_DEPARTMENT_CODE;
```

### Tables

`SIS_ADMIN_DEPARTMENT`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| coefficient of variation of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| subjects offered | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| department phone number | `SIS_ADMIN_DEPARTMENT.DEPARTMENT_PHONE_NUMBER` |
| departments | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department, give the department name and the coefficient of variation of the total units for subjects offered by that department,  
> considering only departments that have at least one subject with more than 0 total units,  
> and restrict the results to the Mathematics department (Course 18).

```sql
SELECT sd.DEPARTMENT_NAME, STDDEV_SAMP(sos.TOTAL_UNITS) / AVG(sos.TOTAL_UNITS) AS coefficient_of_variation
FROM SIS_DEPARTMENT sd
JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
WHERE sd.DEPARTMENT_NAME = 'Mathematics'
    AND sos.TOTAL_UNITS > 0
GROUP BY sd.DEPARTMENT_NAME;
```

---

## dw_6

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> provide the academic year description and the total number of units for all subjects offered in terms with a term status of 'Previous',  
> where the total number of units is greater than 100,  
> and only include subjects offered by the Mathematics department (Course 18).  
> Additionally,  
> for each such academic year, report the number of subjects that are classified as undergraduate (HGN_DESC = 'Undergraduate'),  
> and only include academic years where at least 60% of the subjects are undergraduate.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ata.ACADEMIC_YEAR_DESC, SUM(ccso.TOTAL_UNITS) AS total_units
     FROM ACADEMIC_TERMS_ALL ata
     JOIN ACADEMIC_TERMS AT ON ata.TERM_CODE = at.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
     WHERE at.TERM_STATUS = 'Previous'
         AND ccso.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY ata.ACADEMIC_YEAR_DESC
     HAVING SUM(ccso.TOTAL_UNITS) > 100),
     SubjectCounts AS
    (SELECT ata.ACADEMIC_YEAR_DESC, COUNT(*) AS total_subjects,
            COUNT(CASE WHEN ccso.HGN_DESC = 'Undergraduate' THEN 1
                  END) AS undergraduate_subjects
     FROM ACADEMIC_TERMS_ALL ata
     JOIN ACADEMIC_TERMS AT ON ata.TERM_CODE = at.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
     WHERE at.TERM_STATUS = 'Previous'
         AND ccso.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY ata.ACADEMIC_YEAR_DESC)
SELECT ic.ACADEMIC_YEAR_DESC, ic.total_units, sc.undergraduate_subjects, sc.total_subjects
FROM inner_cte ic
JOIN SubjectCounts sc ON ic.ACADEMIC_YEAR_DESC = sc.ACADEMIC_YEAR_DESC
WHERE sc.undergraduate_subjects > 0.6 * sc.total_subjects;
```

### Tables

`ACADEMIC_TERMS_ALL`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| academic year description | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| total number of units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS`<br>`COURSE_CATALOG_SUBJECT_OFFERED.HGN_DESC` |
| term status | `ACADEMIC_TERMS.TERM_STATUS` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| undergraduate | `COURSE_CATALOG_SUBJECT_OFFERED.HGN_DESC` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `ACADEMIC_TERMS_ALL.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year, give the academic year description and calculate the total number of units for all subjects offered in terms with a term status of 'Previous',  
> where the total number of units is greater than 100,  
> and only include subjects offered by the Mathematics department (Course 18).

```sql
SELECT ata.ACADEMIC_YEAR_DESC, SUM(ccso.TOTAL_UNITS) AS total_units
FROM ACADEMIC_TERMS_ALL ata
JOIN ACADEMIC_TERMS AT ON ata.TERM_CODE = at.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
WHERE at.TERM_STATUS = 'Previous'
    AND ccso.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ata.ACADEMIC_YEAR_DESC
HAVING SUM(ccso.TOTAL_UNITS) > 100;
```

---

## dw_7

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department in the 2022 academic year,  
> provide the department name, the average, range, and variance of the total units for letter graded subjects,  
> along with the school name and department phone number.  
> Only include departments that are degree-granting and exclude the Biology department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, AVG(ccso.TOTAL_UNITS) AS avg_total_units,
            MAX(ccso.TOTAL_UNITS) - MIN(ccso.TOTAL_UNITS) AS range_total_units, VARIANCE(ccso.TOTAL_UNITS) AS var_total_units
     FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
     JOIN SIS_DEPARTMENT sd ON ccso.DEPARTMENT_CODE = sd.DEPARTMENT_CODE
     WHERE ccso.ACADEMIC_YEAR = 2022
         AND ccso.GRADE_TYPE = 'L'
         AND sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '7'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.avg_total_units, inner_cte.range_total_units, inner_cte.var_total_units,
       sd.SCHOOL_NAME, ad.DEPARTMENT_PHONE_NUMBER
FROM inner_cte
LEFT JOIN SIS_DEPARTMENT sd ON inner_cte.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
LEFT JOIN SIS_ADMIN_DEPARTMENT ad ON sd.DEPARTMENT_CODE = ad.SIS_ADMIN_DEPARTMENT_CODE
ORDER BY inner_cte.DEPARTMENT_NAME;
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_DEPARTMENT`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| 2022 academic year | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| average of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| range of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| variance of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| letter graded subjects | `COURSE_CATALOG_SUBJECT_OFFERED.GRADE_TYPE` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| department phone number | `SIS_ADMIN_DEPARTMENT.DEPARTMENT_PHONE_NUMBER` |
| degree-granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Biology department | `SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`
- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Biology" is predicated by "TABLE.DEPARTMENT_CODE = '7'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the average, range, and variance of the total units for subjects offered in the 2022 academic year that are letter graded,  
> but only include departments that are degree-granting and exclude the Biology department.

```sql
SELECT sd.DEPARTMENT_NAME, AVG(ccso.TOTAL_UNITS) AS avg_total_units,
       MAX(ccso.TOTAL_UNITS) - MIN(ccso.TOTAL_UNITS) AS range_total_units, VARIANCE(ccso.TOTAL_UNITS) AS var_total_units
FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
JOIN SIS_DEPARTMENT sd ON ccso.DEPARTMENT_CODE = sd.DEPARTMENT_CODE
WHERE ccso.ACADEMIC_YEAR = 2022
    AND ccso.GRADE_TYPE = 'L'
    AND sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_CODE <> '7'
GROUP BY sd.DEPARTMENT_NAME ;
```

---

## dw_8

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> what is the geometric mean of the clearing cost collector values for all departments in that school,  
> considering only departments where the clearing cost collector is greater than zero,  
> and excluding the Mathematics department (Course 18)?  
> Show the school name and the geometric mean.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, d.SCHOOL_NAME, EXP(AVG(LN(a.CLEARING_COST_COLLECTOR))) AS geometric_mean
     FROM SIS_DEPARTMENT d
     JOIN SIS_ADMIN_DEPARTMENT a ON d.DEPARTMENT_CODE = a.SIS_ADMIN_DEPARTMENT_CODE
     WHERE a.CLEARING_COST_COLLECTOR > 0
         AND d.DEPARTMENT_NAME != 'Mathematics'
     GROUP BY d.DEPARTMENT_NAME, d.SCHOOL_NAME)
SELECT SCHOOL_NAME, EXP(AVG(LN(geometric_mean))) AS school_geometric_mean
FROM inner_cte
GROUP BY SCHOOL_NAME
ORDER BY school_geometric_mean DESC;
```

### Tables

`SIS_DEPARTMENT`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `SIS_DEPARTMENT.SCHOOL_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| geometric mean | `SIS_ADMIN_DEPARTMENT.CLEARING_COST_COLLECTOR` |
| clearing cost collector | `SIS_ADMIN_DEPARTMENT.CLEARING_COST_COLLECTOR` |
| departments | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> what is the geometric mean of the clearing cost collector values for that department,  
> considering only departments where the clearing cost collector is greater than zero,  
> and excluding the Mathematics department (Course 18)?  
> Show the department name and the geometric mean.

```sql
SELECT d.DEPARTMENT_NAME, EXP(AVG(LN(a.CLEARING_COST_COLLECTOR))) AS geometric_mean
FROM SIS_DEPARTMENT d
JOIN SIS_ADMIN_DEPARTMENT a ON d.DEPARTMENT_CODE = a.SIS_ADMIN_DEPARTMENT_CODE
WHERE a.CLEARING_COST_COLLECTOR > 0
    AND d.DEPARTMENT_NAME != 'Mathematics'
GROUP BY d.DEPARTMENT_NAME
ORDER BY geometric_mean DESC;
```

---

## dw_9

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> List the subject IDs, the corresponding subject titles from the library, the department names from TIP, and the total number of such subjects per department,  
> for each subject offered in both the library and TIP systems in 2019,  
> where the maximum number of enrolled students in the library offering is greater than 5 and the department name from TIP is 'Chemistry'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT lso.MASTER_SUBJECT_ID_SORT, MAX(lso.NUM_ENROLLED_STUDENTS) AS max_num_enrolled_students,
            lso.SUBJECT_TITLE AS library_subject_title, tso.OFFER_DEPT_NAME AS tip_department_name, lso.SUBJECT_ID AS library_subject_id
     FROM LIBRARY_SUBJECT_OFFERED lso
     JOIN TIP_SUBJECT_OFFERED tso ON lso.MASTER_SUBJECT_ID_SORT = tso.MASTER_SUBJECT_ID_SORT
     WHERE lso.TERM_CODE LIKE '2019%'
         AND tso.OFFER_DEPT_NAME = 'Chemistry'
     GROUP BY lso.MASTER_SUBJECT_ID_SORT, lso.SUBJECT_TITLE, tso.OFFER_DEPT_NAME, lso.SUBJECT_ID
     HAVING max_num_enrolled_students > 5)
SELECT inner_cte.library_subject_id, inner_cte.library_subject_title, inner_cte.tip_department_name,
       dept_counts.total_subjects_per_department
FROM inner_cte
JOIN
    (SELECT tip.OFFER_DEPT_NAME, COUNT(DISTINCT lso.MASTER_SUBJECT_ID_SORT) AS total_subjects_per_department
     FROM LIBRARY_SUBJECT_OFFERED lso
     JOIN TIP_SUBJECT_OFFERED tip ON lso.MASTER_SUBJECT_ID_SORT = tip.MASTER_SUBJECT_ID_SORT
     WHERE lso.TERM_CODE LIKE '2019%'
         AND tip.OFFER_DEPT_NAME = 'Chemistry'
     GROUP BY tip.OFFER_DEPT_NAME) dept_counts ON inner_cte.tip_department_name = dept_counts.OFFER_DEPT_NAME;
```

### Tables

`LIBRARY_SUBJECT_OFFERED`, `TIP_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| subject IDs | `LIBRARY_SUBJECT_OFFERED.SUBJECT_ID` |
| subject titles from the library | `LIBRARY_SUBJECT_OFFERED.SUBJECT_TITLE` |
| department names from TIP | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| total number of such subjects per department | `LIBRARY_SUBJECT_OFFERED.MASTER_SUBJECT_ID_SORT`<br>`TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| subjects offered in both the library and TIP systems in 2019 | `LIBRARY_SUBJECT_OFFERED.MASTER_SUBJECT_ID_SORT`<br>`TIP_SUBJECT_OFFERED.MASTER_SUBJECT_ID_SORT`<br>`LIBRARY_SUBJECT_OFFERED.TERM_CODE` |
| maximum number of enrolled students in the library offering | `LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| department name from TIP is 'Chemistry' | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |

### Join keys

- `LIBRARY_SUBJECT_OFFERED.MASTER_SUBJECT_ID_SORT` = `TIP_SUBJECT_OFFERED.MASTER_SUBJECT_ID_SORT`

### Domain knowledge

- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For each subject offered in both the library and TIP systems in 2019,  
> what is the maximum number of enrolled students in the library offering, the subject title from the library, and the department name from TIP, for subjects where the maximum number of enrolled students in the library is greater than 5,  
> and where the department name from TIP is 'Chemistry' (i.e., Course 5)?

```sql
SELECT lso.MASTER_SUBJECT_ID_SORT, MAX(lso.NUM_ENROLLED_STUDENTS) AS max_num_enrolled_students,
       lso.SUBJECT_TITLE AS library_subject_title, tso.OFFER_DEPT_NAME AS tip_department_name
FROM LIBRARY_SUBJECT_OFFERED lso
JOIN TIP_SUBJECT_OFFERED tso ON lso.MASTER_SUBJECT_ID_SORT = tso.MASTER_SUBJECT_ID_SORT
WHERE lso.TERM_CODE LIKE '2019%'
    AND tso.OFFER_DEPT_NAME = 'Chemistry'
GROUP BY lso.MASTER_SUBJECT_ID_SORT, lso.SUBJECT_TITLE, tso.OFFER_DEPT_NAME
HAVING max_num_enrolled_students > 5 ;
```

---

## dw_10

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department that is degree-granting, has a department budget code above 100000, and is not the Political Science department, give the department code, department name, school name, the number of unique courses offered by the department, the total number of units for all those courses, and the number of unique subject codes associated with those courses.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, d.SCHOOL_NAME, COUNT(DISTINCT c.SUBJECT_CODE) AS num_unique_courses,
            SUM(c.TOTAL_UNITS) AS total_units
     FROM SIS_DEPARTMENT d
     JOIN CIS_COURSE_CATALOG c ON d.DEPARTMENT_CODE = c.DEPARTMENT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND d.DEPT_BUDGET_CODE > 100000
         AND d.DEPARTMENT_NAME <> 'Political Science'
         AND d.DEPARTMENT_CODE <> '17'
     GROUP BY d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, d.SCHOOL_NAME)
SELECT i.DEPARTMENT_CODE, i.DEPARTMENT_NAME, i.SCHOOL_NAME, i.num_unique_courses, i.total_units,
       COUNT(DISTINCT s.SUBJECT_CODE) AS num_unique_subject_codes
FROM inner_cte i
JOIN SIS_DEPARTMENT d ON i.DEPARTMENT_CODE = d.DEPARTMENT_CODE
JOIN CIS_COURSE_CATALOG c ON d.DEPARTMENT_CODE = c.DEPARTMENT_CODE
JOIN SIS_SUBJECT_CODE s ON c.SUBJECT_CODE = s.SUBJECT_CODE
GROUP BY i.DEPARTMENT_CODE, i.DEPARTMENT_NAME, i.SCHOOL_NAME, i.num_unique_courses, i.total_units
ORDER BY i.DEPARTMENT_CODE;
```

### Tables

`SIS_DEPARTMENT`, `CIS_COURSE_CATALOG`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |
| degree-granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department budget code | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| Political Science | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| number of unique courses | `CIS_COURSE_CATALOG.SUBJECT_CODE` |
| total number of units | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| unique subject codes | `SIS_SUBJECT_CODE.SUBJECT_CODE` |

### Join keys

- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_CODE = '17'"

### Sub-questions

#### 1.

> For each department that is degree-granting, has a department budget code above 100000, and is not the Political Science department, give the department code, department name, school name, the number of unique courses offered by the department, and the total number of units for all those courses,  
> excluding the Political Science department (Course 17).

```sql
SELECT d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, d.SCHOOL_NAME, COUNT(DISTINCT c.SUBJECT_CODE) AS num_unique_courses,
       SUM(c.TOTAL_UNITS) AS total_units
FROM SIS_DEPARTMENT d
JOIN CIS_COURSE_CATALOG c ON d.DEPARTMENT_CODE = c.DEPARTMENT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND d.DEPT_BUDGET_CODE > 100000
    AND d.DEPARTMENT_NAME <> 'Political Science'
    AND d.DEPARTMENT_CODE <> '17'
GROUP BY d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, d.SCHOOL_NAME
ORDER BY d.DEPARTMENT_CODE ;
```

---

## dw_11

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department (only Chemistry and Biology),  
> what is the average of the range of enrolled students per subject (where each subject has at least one associated course material),  
> grouped by department?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT tso.OFFER_DEPT_NAME, tso.SUBJECT_ID,
            MAX(tso.NUM_ENROLLED_STUDENTS) - MIN(tso.NUM_ENROLLED_STUDENTS) AS enrolled_range
     FROM TIP_SUBJECT_OFFERED tso
     JOIN TIP_DETAIL td ON tso.SUBJECT_ID = td.SUBJECT_ID
     WHERE tso.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')
         AND td.TIP_MATERIAL_STATUS_KEY IS NOT NULL
         AND td.TIP_MATERIAL_STATUS_KEY <> 'NM'
     GROUP BY tso.OFFER_DEPT_NAME, tso.SUBJECT_ID)
SELECT OFFER_DEPT_NAME, AVG(enrolled_range) AS avg_enrolled_range_per_subject
FROM inner_cte
GROUP BY OFFER_DEPT_NAME;
```

### Tables

`TIP_SUBJECT_OFFERED`, `TIP_DETAIL`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| Chemistry | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| Biology | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subject | `TIP_SUBJECT_OFFERED.SUBJECT_ID` |
| course material | `TIP_DETAIL.TIP_MATERIAL_STATUS_KEY` |

### Join keys

- `TIP_DETAIL.SUBJECT_ID` = `TIP_SUBJECT_OFFERED.SUBJECT_ID`

### Domain knowledge

- "biology and chemistry department" is predicated by "TABLE.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 7" is predicated by "TABLE.OFFER_DEPT_NAME = 'Biology'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the range and variance of the number of enrolled students in its offered subjects that have at least one associated course material,  
> but only include the Chemistry and Biology departments (i.e., Course 5 and Course 7).

```sql
SELECT tso.OFFER_DEPT_NAME, MAX(tso.NUM_ENROLLED_STUDENTS) - MIN(tso.NUM_ENROLLED_STUDENTS) AS enrolled_range,
       VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrolled_variance
FROM TIP_SUBJECT_OFFERED tso
JOIN TIP_DETAIL td ON tso.SUBJECT_ID = td.SUBJECT_ID
WHERE tso.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')
    AND td.TIP_MATERIAL_STATUS_KEY IS NOT NULL
    AND td.TIP_MATERIAL_STATUS_KEY <> 'NM'
GROUP BY tso.OFFER_DEPT_NAME;
```

---

## dw_12

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each building type,  
> show the building type name, the ownership type, and calculate the average, range, and variance of the number of rooms in building history records for buildings of that type and ownership type that are located on the MIT site,  
> but exclude buildings that are classified as residential.  
> For each building type, include a grand total for all ownership types in the format of (building type, null, total statistics).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT FCLT_BUILDING.BUILDING_TYPE, FCLT_BUILDING.OWNERSHIP_TYPE, FCLT_BUILDING_HIST.NUM_OF_ROOMS
     FROM FCLT_BUILDING
     JOIN FCLT_BUILDING_HIST ON FCLT_BUILDING.FCLT_BUILDING_KEY = FCLT_BUILDING_HIST.FCLT_BUILDING_KEY
     WHERE FCLT_BUILDING_HIST.SITE = 'MIT'
         AND FCLT_BUILDING.BUILDING_TYPE <> 'RESIDENT')
SELECT BUILDING_TYPE, OWNERSHIP_TYPE, AVG(NUM_OF_ROOMS) AS avg_num_rooms,
       MAX(NUM_OF_ROOMS) - MIN(NUM_OF_ROOMS) AS num_rooms_range, VARIANCE(NUM_OF_ROOMS) AS num_rooms_variance
FROM inner_cte
GROUP BY BUILDING_TYPE, OWNERSHIP_TYPE WITH ROLLUP
HAVING BUILDING_TYPE IS NOT NULL
ORDER BY BUILDING_TYPE, OWNERSHIP_TYPE
```

### Tables

`FCLT_BUILDING`, `FCLT_BUILDING_HIST`

### Column mapping

| Phrase | Columns |
|---|---|
| building type | `FCLT_BUILDING.BUILDING_TYPE` |
| building type name | `FCLT_BUILDING.BUILDING_TYPE` |
| ownership type | `FCLT_BUILDING.OWNERSHIP_TYPE` |
| number of rooms | `FCLT_BUILDING_HIST.NUM_OF_ROOMS` |
| building history records | `FCLT_BUILDING_HIST.NUM_OF_ROOMS` |
| MIT site | `FCLT_BUILDING_HIST.SITE` |
| residential | `FCLT_BUILDING.BUILDING_TYPE` |

### Join keys

- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_BUILDING_HIST.FCLT_BUILDING_KEY`

### Domain knowledge

- "residential" is predicated by "TABLE.BUILDING_TYPE = 'RESIDENT'"
- "buildings at MIT" is predicated by "TABLE.SITE = 'MIT'"

### Sub-questions

#### 1.

> For each building type,  
> show the building type name and calculate the average, range, and variance of the number of rooms in building history records for buildings of that type that are located on the MIT site,  
> but exclude buildings that are classified as residential.

```sql
SELECT FCLT_BUILDING.BUILDING_TYPE, AVG(FCLT_BUILDING_HIST.NUM_OF_ROOMS) AS avg_num_rooms,
       MAX(FCLT_BUILDING_HIST.NUM_OF_ROOMS) - MIN(FCLT_BUILDING_HIST.NUM_OF_ROOMS) AS num_rooms_range, VARIANCE(FCLT_BUILDING_HIST.NUM_OF_ROOMS) AS num_rooms_variance
FROM FCLT_BUILDING
JOIN FCLT_BUILDING_HIST ON FCLT_BUILDING.FCLT_BUILDING_KEY = FCLT_BUILDING_HIST.FCLT_BUILDING_KEY
WHERE FCLT_BUILDING_HIST.SITE = 'MIT'
    AND FCLT_BUILDING.BUILDING_TYPE <> 'RESIDENT'
GROUP BY FCLT_BUILDING.BUILDING_TYPE
ORDER BY num_rooms_range DESC;
```

---

## dw_13

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department offering Chemistry courses that have at least one library reserve material and are offered in terms with a term status indicator of 'P',  
> what is the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the number of enrolled students,  
> and for each such department,  
> which term had the highest number of enrolled students in these courses,  
> along with the corresponding term code and enrolled student count?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT tso.OFFER_DEPT_NAME, tso.TERM_CODE, tso.NUM_ENROLLED_STUDENTS
     FROM TIP_SUBJECT_OFFERED tso
     JOIN LIBRARY_RESERVE_MATRL_DETAIL lrm ON tso.TERM_CODE = lrm.TERM_CODE
     AND tso.SUBJECT_ID = lrm.SUBJECT_ID
     JOIN ACADEMIC_TERMS_ALL ata ON tso.TERM_CODE = ata.TERM_CODE
     WHERE tso.OFFER_DEPT_NAME = 'Chemistry'
         AND ata.TERM_STATUS_INDICATOR = 'P')
SELECT ic.OFFER_DEPT_NAME, AVG(ic.NUM_ENROLLED_STUDENTS) AS avg_enrolled_students,
       VARIANCE(ic.NUM_ENROLLED_STUDENTS) AS var_enrolled_students, STDDEV(ic.NUM_ENROLLED_STUDENTS) AS stddev_enrolled_students,
       tmax.TERM_CODE AS term_with_max_enrollment, tmax.max_enrolled_students
FROM inner_cte ic
JOIN
    (SELECT OFFER_DEPT_NAME, TERM_CODE, NUM_ENROLLED_STUDENTS AS max_enrolled_students
     FROM
         (SELECT OFFER_DEPT_NAME, TERM_CODE, NUM_ENROLLED_STUDENTS,
                 ROW_NUMBER() OVER (PARTITION BY OFFER_DEPT_NAME
                                    ORDER BY NUM_ENROLLED_STUDENTS DESC) AS rn
          FROM inner_cte) ranked
     WHERE rn = 1) tmax ON ic.OFFER_DEPT_NAME = tmax.OFFER_DEPT_NAME
GROUP BY ic.OFFER_DEPT_NAME, tmax.TERM_CODE, tmax.max_enrolled_students ;
```

### Tables

`ACADEMIC_TERMS_ALL`, `TIP_SUBJECT_OFFERED`, `LIBRARY_RESERVE_MATRL_DETAIL`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| Chemistry | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| courses | `TIP_SUBJECT_OFFERED.SUBJECT_ID` |
| library reserve material | `LIBRARY_RESERVE_MATRL_DETAIL.SUBJECT_ID` |
| term status indicator | `ACADEMIC_TERMS_ALL.TERM_STATUS_INDICATOR` |
| terms | `TIP_SUBJECT_OFFERED.TERM_CODE`<br>`ACADEMIC_TERMS_ALL.TERM_CODE` |
| average of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| variance of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| standard deviation of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| term with highest number of enrolled students | `TIP_SUBJECT_OFFERED.TERM_CODE`<br>`TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| term code | `TIP_SUBJECT_OFFERED.TERM_CODE` |
| enrolled student count | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`
- `LIBRARY_RESERVE_MATRL_DETAIL.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For each department offering courses,  
> what is the average, variance, and standard deviation of the number of enrolled students in Chemistry courses that have at least one library reserve material and are offered in terms with a term status indicator of 'P'?

```sql
SELECT tso.OFFER_DEPT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrolled_students,
       VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS var_enrolled_students, STDDEV(tso.NUM_ENROLLED_STUDENTS) AS stddev_enrolled_students
FROM TIP_SUBJECT_OFFERED tso
JOIN LIBRARY_RESERVE_MATRL_DETAIL lrm ON tso.TERM_CODE = lrm.TERM_CODE
AND tso.SUBJECT_ID = lrm.SUBJECT_ID
JOIN ACADEMIC_TERMS_ALL ata ON tso.TERM_CODE = ata.TERM_CODE
WHERE tso.OFFER_DEPT_NAME = 'Chemistry'
    AND ata.TERM_STATUS_INDICATOR = 'P'
GROUP BY tso.OFFER_DEPT_NAME;
```

---

## dw_14

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the range, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered by that department (considering only subjects with more than 0 total units,  
> where the department is degree granting,  
> and excluding the Biology and Chemistry departments),  
> and for each such department,  
> list the subject id and total units for subjects whose total units exceed the average total units for that department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, sos.SUBJECT_ID, sos.TOTAL_UNITS
     FROM SIS_DEPARTMENT sd
     JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
     WHERE sos.TOTAL_UNITS > 0
         AND sd.IS_DEGREE_GRANTING = 'Y'
         AND sos.OFFER_DEPT_NAME NOT IN ('Biology', 'Chemistry')),
     dept_stats AS
    (SELECT DEPARTMENT_NAME, MAX(TOTAL_UNITS) - MIN(TOTAL_UNITS) AS total_units_range,
            VARIANCE(TOTAL_UNITS) AS total_units_variance, STDDEV(TOTAL_UNITS) AS total_units_stddev, AVG(TOTAL_UNITS) AS avg_total_units
     FROM inner_cte
     GROUP BY DEPARTMENT_NAME)
SELECT s.DEPARTMENT_NAME, ds.total_units_range, ds.total_units_variance, ds.total_units_stddev, s.SUBJECT_ID,
       s.TOTAL_UNITS
FROM inner_cte s
JOIN dept_stats ds ON s.DEPARTMENT_NAME = ds.DEPARTMENT_NAME
WHERE s.TOTAL_UNITS > ds.avg_total_units
ORDER BY s.DEPARTMENT_NAME, s.SUBJECT_ID ;
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| range of total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| variance of total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| standard deviation of total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| subjects | `SUBJECT_OFFERED_SUMMARY.SUBJECT_ID` |
| subject id | `SUBJECT_OFFERED_SUMMARY.SUBJECT_ID` |
| degree granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Biology | `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_NAME` |
| Chemistry | `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "biology and chemistry department" is predicated by "TABLE.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')"
- "Course 7" is predicated by "TABLE.OFFER_DEPT_NAME = 'Biology'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For each department,  
> provide the department name and the range, variance, and standard deviation of the total units for subjects offered by that department,  
> considering only subjects with more than 0 total units,  
> where the department is degree granting,  
> and excluding the Biology and Chemistry departments.

```sql
SELECT sd.DEPARTMENT_NAME, MAX(sos.TOTAL_UNITS) - MIN(sos.TOTAL_UNITS) AS total_units_range,
       VARIANCE(sos.TOTAL_UNITS) AS total_units_variance, STDDEV(sos.TOTAL_UNITS) AS total_units_stddev
FROM SIS_DEPARTMENT sd
JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
WHERE sos.TOTAL_UNITS > 0
    AND sd.IS_DEGREE_GRANTING = 'Y'
    AND sos.OFFER_DEPT_NAME NOT IN ('Biology', 'Chemistry')
GROUP BY sd.DEPARTMENT_NAME
ORDER BY sd.DEPARTMENT_NAME ;
```

---

## dw_15

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each student in the Political Science department,  
> show their first name, last name, email address, department name, school name, the maximum department budget code for each student considering the current row and the next 2 rows ordered by last name, and also include the department full name,  
> where the student year is 'G' and the department is degree granting.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t1.FIRST_NAME, t1.LAST_NAME, t1.EMAIL_ADDRESS, t1.DEPARTMENT_NAME, t0.SCHOOL_NAME,
            MAX(t0.DEPT_BUDGET_CODE) OVER (
                                           ORDER BY t1.LAST_NAME ROWS BETWEEN CURRENT ROW AND 2 FOLLOWING) AS MAX_DEPT_BUDGET_CODE, t1.DEPARTMENT, t0.DEPARTMENT_CODE
     FROM SIS_DEPARTMENT t0
     JOIN MIT_STUDENT_DIRECTORY t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT
     WHERE t1.STUDENT_YEAR = 'G'
         AND t0.IS_DEGREE_GRANTING = 'Y'
         AND t0.DEPARTMENT_NAME = 'Political Science')
SELECT i.FIRST_NAME, i.LAST_NAME, i.EMAIL_ADDRESS, i.DEPARTMENT_NAME, i.SCHOOL_NAME, i.MAX_DEPT_BUDGET_CODE,
       d.DEPARTMENT_FULL_NAME
FROM inner_cte i
JOIN SIS_DEPARTMENT d ON i.DEPARTMENT = d.DEPARTMENT_CODE;
```

### Tables

`SIS_DEPARTMENT`, `MIT_STUDENT_DIRECTORY`

### Column mapping

| Phrase | Columns |
|---|---|
| student | `MIT_STUDENT_DIRECTORY.FIRST_NAME`<br>`MIT_STUDENT_DIRECTORY.LAST_NAME`<br>`MIT_STUDENT_DIRECTORY.EMAIL_ADDRESS` |
| first name | `MIT_STUDENT_DIRECTORY.FIRST_NAME` |
| last name | `MIT_STUDENT_DIRECTORY.LAST_NAME` |
| email address | `MIT_STUDENT_DIRECTORY.EMAIL_ADDRESS` |
| department name | `MIT_STUDENT_DIRECTORY.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| maximum department budget code | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| department full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| Political Science | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| student year | `MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |
| degree granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |

### Join keys

- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"

### Sub-questions

#### 1.

> For each student in the Political Science department,  
> show their first name, last name, email address, department name, school name, and the maximum department budget code for each student considering the current row and the next 2 rows ordered by last name,  
> where the student year is 'G' and the department is degree granting.

```sql
SELECT t1.FIRST_NAME, t1.LAST_NAME, t1.EMAIL_ADDRESS, t1.DEPARTMENT_NAME, t0.SCHOOL_NAME,
       MAX(t0.DEPT_BUDGET_CODE) OVER (
                                      ORDER BY t1.LAST_NAME ROWS BETWEEN CURRENT ROW AND 2 FOLLOWING)
FROM SIS_DEPARTMENT t0
JOIN MIT_STUDENT_DIRECTORY t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT
WHERE t1.STUDENT_YEAR = 'G'
    AND t0.IS_DEGREE_GRANTING = 'Y'
    AND t0.DEPARTMENT_NAME = 'Political Science'
```

---

## dw_16

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding Mathematics),  
> show the department name, each subject code, the subject code description, the graduate level of the subject, and the average and variance of the ASCII values of the course numbers for that department's subject codes.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, s.COURSE_NUMBER
     FROM SIS_DEPARTMENT d
     JOIN SIS_SUBJECT_CODE s ON d.DEPARTMENT_CODE = s.DEPARTMENT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND d.DEPARTMENT_NAME != 'Mathematics')
SELECT sd.DEPARTMENT_NAME, sc.SUBJECT_CODE, sc.SUBJECT_CODE_DESC, scd.GRADUATE_LEVEL,
       AVG(ASCII(inner_cte.COURSE_NUMBER)) AS avg_course_number_ascii, VARIANCE(ASCII(inner_cte.COURSE_NUMBER)) AS var_course_number_ascii
FROM SIS_DEPARTMENT sd
JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
JOIN SIS_SUBJECT_CODE sc ON scd.COURSE = sc.COURSE_NUMBER
JOIN inner_cte ON sd.DEPARTMENT_NAME = inner_cte.DEPARTMENT_NAME
GROUP BY sd.DEPARTMENT_NAME, sc.SUBJECT_CODE, sc.SUBJECT_CODE_DESC, scd.GRADUATE_LEVEL
ORDER BY var_course_number_ascii DESC;
```

### Tables

`SIS_DEPARTMENT`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| subject code | `SIS_SUBJECT_CODE.SUBJECT_CODE` |
| subject code description | `SIS_SUBJECT_CODE.SUBJECT_CODE_DESC` |
| graduate level | `SIS_COURSE_DESCRIPTION.GRADUATE_LEVEL` |
| course numbers | `SIS_SUBJECT_CODE.COURSE_NUMBER` |
| Mathematics | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> provide the department name and calculate the average and variance of the department's subject codes' course numbers (using their ASCII values),  
> considering only departments that are degree granting and excluding the Mathematics department (Course 18).

```sql
SELECT d.DEPARTMENT_NAME, AVG(ASCII(s.COURSE_NUMBER)) AS avg_course_number_ascii,
       VARIANCE(ASCII(s.COURSE_NUMBER)) AS var_course_number_ascii
FROM SIS_DEPARTMENT d
JOIN SIS_SUBJECT_CODE s ON d.DEPARTMENT_CODE = s.DEPARTMENT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND d.DEPARTMENT_NAME != 'Mathematics'
GROUP BY d.DEPARTMENT_NAME
ORDER BY var_course_number_ascii DESC;
```

---

## dw_17

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic building at MIT with more than 10 rooms (excluding the 'Ray and Maria Stata Center'),  
> list the building key, building name, building type, the number of historical records, the total assignable area from the building history, and the average assignable area per historical record,  
> but only include buildings where the total assignable area is greater than the average total assignable area across all such buildings.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fb.FCLT_BUILDING_KEY, fb.BUILDING_NAME, fb.BUILDING_TYPE,
            COUNT(fbh.FCLT_BUILDING_HIST_KEY) AS num_historical_records, SUM(fbh.ASSIGNABLE_AREA) AS total_assignable_area
     FROM FCLT_BUILDING fb
     JOIN FCLT_BUILDING_HIST fbh ON fb.FCLT_BUILDING_KEY = fbh.FCLT_BUILDING_KEY
     AND fb.ACCESS_LEVEL_CODE = fbh.ACCESS_LEVEL_CODE
     WHERE fb.BUILDING_TYPE = 'ACADEMIC'
         AND fb.NUM_OF_ROOMS > 10
         AND fb.SITE = 'MIT'
         AND fb.BUILDING_NAME <> 'Ray and Maria Stata Center'
         AND fb.FCLT_BUILDING_KEY <> '32'
     GROUP BY fb.FCLT_BUILDING_KEY, fb.BUILDING_NAME, fb.BUILDING_TYPE)
SELECT FCLT_BUILDING_KEY, BUILDING_NAME, BUILDING_TYPE, num_historical_records, total_assignable_area,
       (total_assignable_area * 1.0 / num_historical_records) AS avg_assignable_area_per_record
FROM inner_cte
WHERE total_assignable_area >
        (SELECT AVG(total_assignable_area)
         FROM inner_cte);
```

### Tables

`FCLT_BUILDING`, `FCLT_BUILDING_HIST`

### Column mapping

| Phrase | Columns |
|---|---|
| academic building | `FCLT_BUILDING.BUILDING_TYPE` |
| MIT | `FCLT_BUILDING.SITE` |
| more than 10 rooms | `FCLT_BUILDING.NUM_OF_ROOMS` |
| Ray and Maria Stata Center | `FCLT_BUILDING.BUILDING_NAME` |
| building key | `FCLT_BUILDING.FCLT_BUILDING_KEY` |
| building name | `FCLT_BUILDING.BUILDING_NAME` |
| building type | `FCLT_BUILDING.BUILDING_TYPE` |
| number of historical records | `FCLT_BUILDING_HIST.FCLT_BUILDING_HIST_KEY` |
| total assignable area | `FCLT_BUILDING_HIST.ASSIGNABLE_AREA` |
| average assignable area per historical record | `FCLT_BUILDING_HIST.ASSIGNABLE_AREA`<br>`FCLT_BUILDING_HIST.FCLT_BUILDING_HIST_KEY` |

### Join keys

- `FCLT_BUILDING.ACCESS_LEVEL_CODE` = `FCLT_BUILDING_HIST.ACCESS_LEVEL_CODE`

### Domain knowledge

- "buildings at MIT" is predicated by "TABLE.SITE = 'MIT'"
- "Stata building" is predicated by "TABLE.BUILDING_NAME = 'Ray and Maria Stata Center'"
- "Stata building" is predicated by "TABLE.BUILDING_KEY = '32'"

### Sub-questions

#### 1.

> For each building,  
> list the building key, building name, building type, the number of historical records, and the total assignable area from the building history for buildings that are of type 'ACADEMIC', have more than 10 rooms, are located at MIT, and exclude buildings named 'Ray and Maria Stata Center'.

```sql
SELECT fb.FCLT_BUILDING_KEY, fb.BUILDING_NAME, fb.BUILDING_TYPE,
       COUNT(fbh.FCLT_BUILDING_HIST_KEY) AS num_historical_records, SUM(fbh.ASSIGNABLE_AREA) AS total_assignable_area
FROM FCLT_BUILDING fb
JOIN FCLT_BUILDING_HIST fbh ON fb.FCLT_BUILDING_KEY = fbh.FCLT_BUILDING_KEY
AND fb.ACCESS_LEVEL_CODE = fbh.ACCESS_LEVEL_CODE
WHERE fb.BUILDING_TYPE = 'ACADEMIC'
    AND fb.NUM_OF_ROOMS > 10
    AND fb.SITE = 'MIT'
    AND fb.BUILDING_NAME <> 'Ray and Maria Stata Center'
    AND fb.FCLT_BUILDING_KEY <> '32'
GROUP BY fb.FCLT_BUILDING_KEY, fb.BUILDING_NAME, fb.BUILDING_TYPE
```

---

## dw_18

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> list the department name, the total number of graduate students whose department is degree granting, whose student year is 'G', and who are in the Mathematics department (Course 18),  
> along with the school name and the department's full name.  
> Do not repeat the department name if it is the same as the previous row.  
> Sort the table by department name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, COUNT(msd.FULL_NAME) AS total_graduate_students
     FROM SIS_DEPARTMENT sd
     JOIN MIT_STUDENT_DIRECTORY msd ON sd.DEPARTMENT_CODE = msd.DEPARTMENT
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND msd.STUDENT_YEAR = 'G'
         AND sd.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT CASE
           WHEN LAG(inner_cte.DEPARTMENT_NAME) OVER (
                                                     ORDER BY inner_cte.DEPARTMENT_NAME) = inner_cte.DEPARTMENT_NAME THEN NULL ELSE inner_cte.DEPARTMENT_NAME
       END AS department_name, inner_cte.total_graduate_students, sd.SCHOOL_NAME, sd.DEPARTMENT_FULL_NAME
FROM inner_cte
LEFT JOIN SIS_DEPARTMENT sd ON inner_cte.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
ORDER BY inner_cte.DEPARTMENT_NAME;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `MIT_STUDENT_DIRECTORY`

### Column mapping

| Phrase | Columns |
|---|---|
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| total number of graduate students | `MIT_STUDENT_DIRECTORY.FULL_NAME`<br>`MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |
| degree granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Mathematics department (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| department's full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the total number of graduate students whose department is degree granting, whose student year is 'G', and who are in the Mathematics department (Course 18).

```sql
SELECT sd.DEPARTMENT_NAME, COUNT(msd.FULL_NAME) AS total_graduate_students
FROM SIS_DEPARTMENT sd
JOIN MIT_STUDENT_DIRECTORY msd ON sd.DEPARTMENT_CODE = msd.DEPARTMENT
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND msd.STUDENT_YEAR = 'G'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
GROUP BY sd.DEPARTMENT_NAME;
```

---

## dw_19

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> list the department name, the average, range, and variance of the total units for subjects offered in the 2022 academic year that are degree granting and have at least one subject with more than 9 total units,  
> but only include departments that are not 'Mathematics' (Course 18).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME, COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS
     FROM SIS_SUBJECT_CODE
     JOIN SIS_COURSE_DESCRIPTION ON SIS_SUBJECT_CODE.COURSE_NUMBER = SIS_COURSE_DESCRIPTION.COURSE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ON SIS_COURSE_DESCRIPTION.COURSE = COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE
     WHERE COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR = 2022
         AND SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING = 'Y'
         AND SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME <> 'Mathematics'
         AND SIS_COURSE_DESCRIPTION.DEPARTMENT <> '18')
SELECT ic.DEPARTMENT_NAME, AVG(ic.TOTAL_UNITS) AS avg_total_units,
       MAX(ic.TOTAL_UNITS) - MIN(ic.TOTAL_UNITS) AS total_units_range, VARIANCE(ic.TOTAL_UNITS) AS total_units_variance
FROM inner_cte ic
JOIN
    (SELECT DEPARTMENT_NAME
     FROM inner_cte
     WHERE TOTAL_UNITS > 9
     GROUP BY DEPARTMENT_NAME) dept_with_high_unit ON ic.DEPARTMENT_NAME = dept_with_high_unit.DEPARTMENT_NAME
GROUP BY ic.DEPARTMENT_NAME
ORDER BY total_units_range DESC;
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_COURSE_DESCRIPTION`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME`<br>`SIS_COURSE_DESCRIPTION.DEPARTMENT` |
| department name | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| average of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| range of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| variance of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects offered | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` |
| 2022 academic year | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| degree granting | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| more than 9 total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| not 'Mathematics' (Course 18) | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME`<br>`SIS_COURSE_DESCRIPTION.DEPARTMENT` |

### Join keys

- `SIS_COURSE_DESCRIPTION.COURSE` = `SIS_SUBJECT_CODE.COURSE_NUMBER`
- `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` = `SIS_COURSE_DESCRIPTION.COURSE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT = '18'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the average, range, and variance of the total units for subjects offered in the 2022 academic year that are degree granting,  
> but only include departments that are not 'Mathematics' (Course 18).

```sql
SELECT SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME, AVG(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS avg_total_units,
       MAX(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) - MIN(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS total_units_range, VARIANCE(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS total_units_variance
FROM SIS_SUBJECT_CODE
JOIN SIS_COURSE_DESCRIPTION ON SIS_SUBJECT_CODE.COURSE_NUMBER = SIS_COURSE_DESCRIPTION.COURSE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ON SIS_COURSE_DESCRIPTION.COURSE = COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE
WHERE COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR = 2022
    AND SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING = 'Y'
    AND SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME <> 'Mathematics'
    AND SIS_COURSE_DESCRIPTION.DEPARTMENT <> '18'
GROUP BY SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME
ORDER BY total_units_range DESC;
```

---

## dw_20

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> show the department name, department full name, the number of graduate students in that department whose department is degree granting, and the highest dense rank over the school code among those students,  
> ordered by school code.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPT_NAME_IN_COMMENCEMENT_BK AS department_name, sd.DEPARTMENT_FULL_NAME AS department_full_name, msd.FULL_NAME AS student_full_name,
            msd.EMAIL_ADDRESS AS student_email_address, DENSE_RANK() OVER (
                                                                           ORDER BY sd.SCHOOL_CODE) AS school_code_dense_rank, sd.DEPARTMENT_CODE
     FROM MIT_STUDENT_DIRECTORY msd
     JOIN SIS_DEPARTMENT sd ON msd.DEPARTMENT = sd.DEPARTMENT_CODE
     WHERE msd.STUDENT_YEAR = 'G'
         AND sd.IS_DEGREE_GRANTING = 'Y')
SELECT department_name, department_full_name, COUNT(student_full_name) AS num_graduate_students,
       MAX(school_code_dense_rank) AS highest_school_code_dense_rank
FROM inner_cte
GROUP BY department_name, department_full_name
ORDER BY department_name;
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_DEPARTMENT`, `MIT_STUDENT_DIRECTORY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department name | `SIS_DEPARTMENT.DEPT_NAME_IN_COMMENCEMENT_BK` |
| department full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| graduate students | `MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |
| degree granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| school code | `SIS_DEPARTMENT.SCHOOL_CODE` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`
- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Mathematics" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> Show the department name, department full name, student full name, and student email address,  
> along with dense ranks over the school code,  
> ordered by school code, for students whose student year is 'G', whose department is degree granting, and who are in the Mathematics department.

```sql
SELECT sd.DEPT_NAME_IN_COMMENCEMENT_BK AS department_name, sd.DEPARTMENT_FULL_NAME AS department_full_name, msd.FULL_NAME AS student_full_name,
       msd.EMAIL_ADDRESS AS student_email_address, DENSE_RANK() OVER (
                                                                      ORDER BY sd.SCHOOL_CODE) AS school_code_dense_rank
FROM MIT_STUDENT_DIRECTORY msd
JOIN SIS_DEPARTMENT sd ON msd.DEPARTMENT = sd.DEPARTMENT_CODE
WHERE msd.STUDENT_YEAR = 'G'
    AND sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_CODE = '18';
```

---

## dw_21

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> what is the department code, department name, and the highest number of enrolled students in any subject offered, for departments that are degree-granting and specifically for the Mathematics department,  
> where the number of enrolled students is between 1 and 10 or the department budget code is at least 90000, and the department budget code is between 90000 and 200000?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME, MIN(tso.NUM_ENROLLED_STUDENTS) AS min_num_enrolled_students,
            AVG(sd.DEPT_BUDGET_CODE) AS avg_dept_budget_code
     FROM SIS_DEPARTMENT sd
     JOIN TIP_SUBJECT_OFFERED tso ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_NAME = 'Mathematics'
         AND ((tso.NUM_ENROLLED_STUDENTS BETWEEN 1 AND 10)
              OR (sd.DEPT_BUDGET_CODE >= 90000))
         AND sd.DEPT_BUDGET_CODE BETWEEN 90000 AND 200000
     GROUP BY sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME)
SELECT sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME, MAX(tso.NUM_ENROLLED_STUDENTS) AS highest_num_enrolled_students
FROM SIS_DEPARTMENT sd
JOIN TIP_SUBJECT_OFFERED tso ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
    AND ((tso.NUM_ENROLLED_STUDENTS BETWEEN 1 AND 10)
         OR (sd.DEPT_BUDGET_CODE >= 90000))
    AND sd.DEPT_BUDGET_CODE BETWEEN 90000 AND 200000
GROUP BY sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_COURSE_DESCRIPTION`

### Column mapping

| Phrase | Columns |
|---|---|
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| highest number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| degree-granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| department budget code | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department, give the department code, department name, and the minimum number of enrolled students and the average department budget code where the number of enrolled students is between 1 and 10 or the department budget code is at least 90000, and the department budget code is between 90000 and 200000, for departments that are degree-granting and specifically for the Mathematics department?

```sql
SELECT sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME, MIN(tso.NUM_ENROLLED_STUDENTS) AS min_num_enrolled_students,
       AVG(sd.DEPT_BUDGET_CODE) AS avg_dept_budget_code
FROM SIS_DEPARTMENT sd
JOIN TIP_SUBJECT_OFFERED tso ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
    AND ((tso.NUM_ENROLLED_STUDENTS BETWEEN 1 AND 10)
         OR (sd.DEPT_BUDGET_CODE >= 90000))
    AND sd.DEPT_BUDGET_CODE BETWEEN 90000 AND 200000
GROUP BY sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME ;
```

---

## dw_22

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> list the academic year description and the subject code for subjects offered by the Mathematics department (Course 18) that have a total units value greater than the average total units for Mathematics subjects in that academic year.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ata.ACADEMIC_YEAR_DESC, ccso.SUBJECT_CODE, ccso.TOTAL_UNITS
     FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
     JOIN ACADEMIC_TERMS_ALL ata ON ccso.TERM_CODE = ata.TERM_CODE
     WHERE ccso.DEPARTMENT_NAME = 'Mathematics')
SELECT i.ACADEMIC_YEAR_DESC, i.SUBJECT_CODE, i.TOTAL_UNITS
FROM inner_cte i
JOIN
    (SELECT ACADEMIC_YEAR_DESC, AVG(TOTAL_UNITS) AS avg_units
     FROM inner_cte
     GROUP BY ACADEMIC_YEAR_DESC) a ON i.ACADEMIC_YEAR_DESC = a.ACADEMIC_YEAR_DESC
WHERE i.TOTAL_UNITS > a.avg_units
ORDER BY i.ACADEMIC_YEAR_DESC, i.SUBJECT_CODE;
```

### Tables

`ACADEMIC_TERMS_ALL`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| academic year description | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| subject code | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year, give the academic year description and the coefficient of variation of the total units for subjects offered in terms within that year,  
> but only include subjects offered by the Mathematics department (Course 18).

```sql
SELECT ata.ACADEMIC_YEAR_DESC,
       (STDDEV_SAMP(ccso.TOTAL_UNITS) / NULLIF(AVG(ccso.TOTAL_UNITS), 0)) AS coefficient_of_variation
FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
JOIN ACADEMIC_TERMS_ALL ata ON ccso.TERM_CODE = ata.TERM_CODE
WHERE ccso.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ata.ACADEMIC_YEAR_DESC
ORDER BY ata.ACADEMIC_YEAR_DESC;
```

---

## dw_23

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding Chemistry and Biology),  
> what are the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the total units of courses offered by that department (considering only courses with more than 0 total units),  
> along with the number of unique students in each department?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, AVG(ccc.TOTAL_UNITS) AS avg_total_units, VARIANCE(ccc.TOTAL_UNITS) AS total_units_variance,
            STDDEV(ccc.TOTAL_UNITS) AS total_units_stddev
     FROM SIS_DEPARTMENT sd
     JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND ccc.TOTAL_UNITS > 0
         AND sd.DEPARTMENT_NAME NOT IN ('Chemistry', 'Biology')
     GROUP BY sd.DEPARTMENT_NAME)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.avg_total_units, inner_cte.total_units_variance, inner_cte.total_units_stddev,
       COUNT(DISTINCT msd.FULL_NAME) AS num_students
FROM inner_cte
JOIN SIS_DEPARTMENT sd ON inner_cte.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
JOIN MIT_STUDENT_DIRECTORY msd ON sd.DEPARTMENT_NAME = msd.DEPARTMENT_NAME
GROUP BY inner_cte.DEPARTMENT_NAME, inner_cte.avg_total_units, inner_cte.total_units_variance, inner_cte.total_units_stddev
ORDER BY inner_cte.total_units_variance DESC;
```

### Tables

`MIT_STUDENT_DIRECTORY`, `SIS_DEPARTMENT`, `CIS_COURSE_CATALOG`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Chemistry | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Biology | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| average of the total units of courses | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| variance of the total units of courses | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| standard deviation of the total units of courses | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| courses offered by that department | `CIS_COURSE_CATALOG.DEPARTMENT_CODE`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |
| courses with more than 0 total units | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| number of unique students in each department | `MIT_STUDENT_DIRECTORY.FULL_NAME`<br>`MIT_STUDENT_DIRECTORY.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "biology department" is predicated by "LOWER(TABLE.DLC_NAME) = LOWER('Biology')"
- "Chemistry" is predicated by "TABLE.DEPARTMENT_CODE = '5'"
- "Biology" is predicated by "TABLE.DEPARTMENT_CODE = '7'"

### Sub-questions

#### 1.

> For each department,  
> what are the average, variance, and standard deviation of the total units of courses offered by that department,  
> considering only departments that are degree granting, courses that have more than 0 total units,  
> and excluding the Chemistry and Biology departments?

```sql
SELECT sd.DEPARTMENT_NAME, AVG(ccc.TOTAL_UNITS) AS avg_total_units, VARIANCE(ccc.TOTAL_UNITS) AS total_units_variance,
       STDDEV(ccc.TOTAL_UNITS) AS total_units_stddev
FROM SIS_DEPARTMENT sd
JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND ccc.TOTAL_UNITS > 0
    AND sd.DEPARTMENT_NAME NOT IN ('Chemistry', 'Biology')
GROUP BY sd.DEPARTMENT_NAME
ORDER BY total_units_variance DESC;
```

---

## dw_24

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> provide the academic year description and calculate the highest average total units for subjects offered in current terms by each department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC, COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME,
            AVG(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS avg_total_units
     FROM COURSE_CATALOG_SUBJECT_OFFERED
     JOIN ACADEMIC_TERMS_ALL ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS_ALL.TERM_CODE
     JOIN ACADEMIC_TERM_PARAMETER ON ACADEMIC_TERMS_ALL.TERM_CODE = ACADEMIC_TERM_PARAMETER.TERM_CODE
     WHERE ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM = 'Y'
         AND COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS > 0
     GROUP BY ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC, COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME)
SELECT ACADEMIC_YEAR, ACADEMIC_YEAR_DESC, MAX(avg_total_units) AS highest_avg_total_units
FROM inner_cte
GROUP BY ACADEMIC_YEAR, ACADEMIC_YEAR_DESC
ORDER BY highest_avg_total_units DESC;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS_ALL`, `ACADEMIC_TERM_PARAMETER`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| highest average total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| offered in current terms | `ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM` |
| department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `ACADEMIC_TERM_PARAMETER.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> provide the academic year description and calculate the average and standard deviation of the total units for subjects offered in terms that are marked as the current term and are offered by the Mathematics department (Course 18).

```sql
SELECT ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC,
       AVG(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS avg_total_units, STDDEV(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS stddev_total_units
FROM COURSE_CATALOG_SUBJECT_OFFERED
JOIN ACADEMIC_TERMS_ALL ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS_ALL.TERM_CODE
JOIN ACADEMIC_TERM_PARAMETER ON ACADEMIC_TERMS_ALL.TERM_CODE = ACADEMIC_TERM_PARAMETER.TERM_CODE
WHERE ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM = 'Y'
    AND COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS > 0
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC
ORDER BY stddev_total_units DESC;
```

---

## dw_25

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department's full name and the maximum, minimum, and average total units for subjects offered by that department in the academic year 2024,  
> but only include departments that are degree-granting and exclude the Biology department (Course 7).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_FULL_NAME, ccso.TOTAL_UNITS
     FROM SIS_DEPARTMENT sd
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON sd.DEPARTMENT_CODE = ccso.DEPARTMENT_CODE
     WHERE ccso.ACADEMIC_YEAR = 2024
         AND sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '7')
SELECT DEPARTMENT_FULL_NAME, MAX(TOTAL_UNITS) AS max_total_units, MIN(TOTAL_UNITS) AS min_total_units,
       AVG(TOTAL_UNITS) AS avg_total_units
FROM inner_cte
GROUP BY DEPARTMENT_FULL_NAME
HAVING COUNT(TOTAL_UNITS) > 0;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| department's full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| maximum total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| minimum total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| average total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects offered | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| academic year 2024 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| degree-granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Biology department (Course 7) | `SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Biology" is predicated by "TABLE.DEPARTMENT_CODE = '7'"

### Sub-questions

#### 1.

> For each department,  
> provide the department's full name and calculate the range and variance of the total units for subjects offered by that department in the academic year 2024,  
> but only include departments that are degree-granting and exclude the Biology department (Course 7).

```sql
SELECT sd.DEPARTMENT_FULL_NAME, MAX(ccso.TOTAL_UNITS) - MIN(ccso.TOTAL_UNITS) AS total_units_range,
       VARIANCE(ccso.TOTAL_UNITS) AS total_units_variance
FROM SIS_DEPARTMENT sd
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON sd.DEPARTMENT_CODE = ccso.DEPARTMENT_CODE
WHERE ccso.ACADEMIC_YEAR = 2024
    AND sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_CODE <> '7'
GROUP BY sd.DEPARTMENT_FULL_NAME
HAVING COUNT(ccso.TOTAL_UNITS) > 0
```

---

## dw_26

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> From the top 10 buildings with the highest number of rooms that have area greater than 50 and access level equal to 1 (excluding rooms assigned to the department of facilities), display each building's name, total qualifying room count, the average area of these rooms, and the organization most represented among these rooms along with the count of rooms for that organization.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fr.FCLT_ROOM_KEY, fr.AREA, fr.ORGANIZATION_NAME, fb.BUILDING_NAME, fr.FCLT_BUILDING_KEY
     FROM FCLT_ROOMS fr
     JOIN FCLT_BUILDING fb ON fr.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
     WHERE fr.AREA > 50
         AND fr.ACCESS_LEVEL = 1
         AND fr.ORGANIZATION_NAME <> 'DP OF FACILITIES')
SELECT icte.BUILDING_NAME, COUNT(icte.FCLT_ROOM_KEY) AS Qualifying_Room_Count, AVG(icte.AREA) AS Avg_Room_Area,
       org_stats.Most_Represented_Organization, org_stats.Room_Count
FROM inner_cte icte
LEFT JOIN
    (SELECT icte2.FCLT_BUILDING_KEY, icte2.ORGANIZATION_NAME AS Most_Represented_Organization,
            COUNT(icte2.FCLT_ROOM_KEY) AS Room_Count,
            ROW_NUMBER() OVER (PARTITION BY icte2.FCLT_BUILDING_KEY
                               ORDER BY COUNT(icte2.FCLT_ROOM_KEY) DESC) AS rn
     FROM inner_cte icte2
     GROUP BY icte2.FCLT_BUILDING_KEY, icte2.ORGANIZATION_NAME) org_stats ON icte.FCLT_BUILDING_KEY = org_stats.FCLT_BUILDING_KEY
AND org_stats.rn = 1
GROUP BY icte.BUILDING_NAME, org_stats.Most_Represented_Organization, org_stats.Room_Count
ORDER BY Qualifying_Room_Count DESC
LIMIT 10;
```

### Tables

`FCLT_ROOMS`, `FCLT_BUILDING`

### Column mapping

| Phrase | Columns |
|---|---|
| buildings | `FCLT_BUILDING.BUILDING_NAME`<br>`FCLT_ROOMS.FCLT_BUILDING_KEY` |
| building's name | `FCLT_BUILDING.BUILDING_NAME` |
| number of rooms | `FCLT_ROOMS.FCLT_ROOM_KEY`<br>`FCLT_BUILDING.FCLT_BUILDING_KEY` |
| area greater than 50 | `FCLT_ROOMS.AREA` |
| access level equal to 1 | `FCLT_ROOMS.ACCESS_LEVEL` |
| excluding rooms assigned to the department of facilities | `FCLT_ROOMS.ORGANIZATION_NAME` |
| total qualifying room count | `FCLT_ROOMS.FCLT_ROOM_KEY` |
| average area of these rooms | `FCLT_ROOMS.AREA` |
| organization most represented among these rooms | `FCLT_ROOMS.ORGANIZATION_NAME` |
| count of rooms for that organization | `FCLT_ROOMS.FCLT_ROOM_KEY`<br>`FCLT_ROOMS.ORGANIZATION_NAME` |

### Join keys

- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_ROOMS.FCLT_BUILDING_KEY`

### Domain knowledge

- "department of facilities" is predicated by "TABLE.ORGANIZATION_NAME = 'DP OF FACILITIES'"
- "Stata building" is predicated by "TABLE.BUILDING_KEY = '32'

### Sub-questions

#### 1.

> Show the room key, area, and organization name for each room in the Stata building,  
> along with the building name and the dense rank of each room within its building,  
> ordered by building key, for rooms with area greater than 50 and access level equal to 1,  
> excluding rooms assigned to the department of facilities.

```sql
SELECT fr.FCLT_ROOM_KEY, fr.AREA, fr.ORGANIZATION_NAME, fb.BUILDING_NAME,
       DENSE_RANK() OVER (PARTITION BY fr.FCLT_BUILDING_KEY
                          ORDER BY fr.FCLT_ROOM_KEY) AS room_dense_rank
FROM FCLT_ROOMS fr
JOIN FCLT_BUILDING fb ON fr.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
WHERE fr.FCLT_BUILDING_KEY = '32'
    AND fr.AREA > 50
    AND fr.ACCESS_LEVEL = 1
    AND fr.ORGANIZATION_NAME <> 'DP OF FACILITIES'
ORDER BY fr.FCLT_BUILDING_KEY, fr.FCLT_ROOM_KEY;
```

---

## dw_27

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department that is not the Mathematics department (Course 18) and has a maximum CIP program code among its courses greater than 120000,  
> what is the department's full name and the phone number of its corresponding administrative department?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, MAX(scd.CIP_PROGRAM_CODE) AS MAX_CIP_PROGRAM_CODE, sd.DEPARTMENT_FULL_NAME
     FROM SIS_DEPARTMENT sd
     JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_NAME <> 'Mathematics'
         AND scd.CIP_PROGRAM_CODE > 120000
     GROUP BY sd.DEPARTMENT_NAME, sd.DEPARTMENT_FULL_NAME)
SELECT i.DEPARTMENT_NAME, i.MAX_CIP_PROGRAM_CODE, i.DEPARTMENT_FULL_NAME, sad.DEPARTMENT_PHONE_NUMBER
FROM inner_cte i
JOIN SIS_ADMIN_DEPARTMENT sad ON i.DEPARTMENT_NAME = sad.SIS_ADMIN_DEPARTMENT_NAME;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| not the Mathematics department (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| maximum CIP program code among its courses | `SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE` |
| greater than 120000 | `SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE` |
| department's full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| phone number of its corresponding administrative department | `SIS_ADMIN_DEPARTMENT.DEPARTMENT_PHONE_NUMBER` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> what is the maximum CIP program code among its courses,  
> and what is the full department name,  
> considering only departments that grant degrees, have a maximum CIP program code greater than 120000, and are not the Mathematics department (Course 18)?

```sql
SELECT sd.DEPARTMENT_NAME, MAX(scd.CIP_PROGRAM_CODE) AS MAX_CIP_PROGRAM_CODE, sd.DEPARTMENT_FULL_NAME
FROM SIS_DEPARTMENT sd
JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_NAME <> 'Mathematics'
    AND scd.CIP_PROGRAM_CODE > 120000
GROUP BY sd.DEPARTMENT_NAME, sd.DEPARTMENT_FULL_NAME;
```

---

## dw_28

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each building type,  
> what is the building type name, the geometric mean of the area of rooms (AREA) in buildings of that type (considering only rooms with area greater than 0 and buildings with more than 0 rooms), and the average assignable area of those buildings,  
> only including buildings that are academic buildings and are located at MIT?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fb.BUILDING_TYPE AS building_type_name, fb.FCLT_BUILDING_KEY, EXP(AVG(LOG(fr.AREA))) AS geometric_mean_area
     FROM FCLT_ROOMS fr
     JOIN FCLT_BUILDING fb ON fr.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
     WHERE fr.AREA > 0
         AND fb.NUM_OF_ROOMS > 0
         AND fb.BUILDING_TYPE = 'ACADEMIC'
         AND fb.SITE = 'MIT'
     GROUP BY fb.BUILDING_TYPE, fb.FCLT_BUILDING_KEY)
SELECT ic.building_type_name, AVG(ic.geometric_mean_area) AS avg_geometric_mean_area,
       AVG(fb.ASSIGNABLE_AREA) AS avg_assignable_area
FROM inner_cte ic
JOIN FCLT_BUILDING fb ON ic.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
GROUP BY ic.building_type_name;
```

### Tables

`FCLT_ROOMS`, `FCLT_BUILDING_HIST`, `FCLT_BUILDING`

### Column mapping

| Phrase | Columns |
|---|---|
| building type | `FCLT_BUILDING.BUILDING_TYPE` |
| building type name | `FCLT_BUILDING.BUILDING_TYPE` |
| area of rooms | `FCLT_ROOMS.AREA` |
| rooms with area greater than 0 | `FCLT_ROOMS.AREA` |
| buildings with more than 0 rooms | `FCLT_BUILDING.NUM_OF_ROOMS` |
| average assignable area | `FCLT_BUILDING.ASSIGNABLE_AREA` |
| academic buildings | `FCLT_BUILDING.BUILDING_TYPE` |
| located at MIT | `FCLT_BUILDING.SITE` |

### Join keys

- `FCLT_BUILDING_HIST.FCLT_BUILDING_KEY` = `FCLT_ROOMS.FCLT_BUILDING_KEY`
- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_BUILDING_HIST.FCLT_BUILDING_KEY`

### Domain knowledge

- "academic building" is predicated by "TABLE.BUILDING_TYPE = 'ACADEMIC'"
- "buildings at MIT" is predicated by "TABLE.SITE = 'MIT'"
- "academic building" is predicated by "TABLE.BUILDING_TYPE = 'ACADEMIC'"

### Sub-questions

#### 1.

> For each building type,  
> what is the building type name and the geometric mean of the area of rooms (AREA) in buildings of that type,  
> considering only rooms with area greater than 0 and buildings with more than 0 rooms,  
> and only including buildings that are academic buildings and are located at MIT?

```sql
SELECT fb.BUILDING_TYPE AS building_type_name, EXP(AVG(LOG(fr.AREA))) AS geometric_mean_area
FROM FCLT_ROOMS fr
JOIN FCLT_BUILDING fb ON fr.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
WHERE fr.AREA > 0
    AND fb.NUM_OF_ROOMS > 0
    AND fb.BUILDING_TYPE = 'ACADEMIC'
    AND fb.SITE = 'MIT'
GROUP BY fb.BUILDING_TYPE ;
```

---

## dw_29

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For subjects offered by departments in the School of Engineering, that are in the Department of Electrical Engineering and Computer Science (Course 6),  
> show the subject ID, subject title, department name, department full name, the course description, and the rank of each subject within its department (ordered by subject ID),  
> but only include subjects from degree-granting courses.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sos.SUBJECT_ID, sos.SUBJECT_TITLE, sd.DEPARTMENT_NAME, sd.DEPARTMENT_FULL_NAME,
            RANK() OVER (PARTITION BY sd.DEPARTMENT_NAME
                         ORDER BY sos.SUBJECT_ID) AS subject_rank_in_department
     FROM SUBJECT_OFFERED_SUMMARY sos
     JOIN SIS_DEPARTMENT sd ON sos.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
     WHERE sd.SCHOOL_NAME = 'Engineering'
         AND sd.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'
         AND sd.IS_DEGREE_GRANTING = 'Y')
SELECT ic.SUBJECT_ID, ic.SUBJECT_TITLE, ic.DEPARTMENT_NAME, ic.DEPARTMENT_FULL_NAME, scd.COURSE_DESCRIPTION_LONG,
       ic.subject_rank_in_department
FROM inner_cte ic
JOIN SIS_COURSE_DESCRIPTION scd ON ic.DEPARTMENT_NAME = scd.DEPARTMENT_NAME
ORDER BY ic.SUBJECT_ID;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| subject ID | `SUBJECT_OFFERED_SUMMARY.SUBJECT_ID` |
| subject title | `SUBJECT_OFFERED_SUMMARY.SUBJECT_TITLE` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| course description | `SIS_COURSE_DESCRIPTION.COURSE_DESCRIPTION_LONG` |
| rank of each subject within its department | `SUBJECT_OFFERED_SUMMARY.SUBJECT_ID`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |
| School of Engineering | `SIS_DEPARTMENT.SCHOOL_NAME` |
| Department of Electrical Engineering and Computer Science | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| degree-granting courses | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Course 6" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"

### Sub-questions

#### 1.

> For subjects offered by departments in the School of Engineering, that are in the Department of Electrical Engineering and Computer Science (Course 6),  
> show the subject ID, subject title, department name, department full name, and the rank of each subject within its department (ordered by subject ID),  
> but only include subjects from degree-granting courses.

```sql
SELECT sos.SUBJECT_ID, sos.SUBJECT_TITLE, sd.DEPARTMENT_NAME, sd.DEPARTMENT_FULL_NAME,
       RANK() OVER (PARTITION BY sd.DEPARTMENT_NAME
                    ORDER BY sos.SUBJECT_ID) AS subject_rank_in_department
FROM SUBJECT_OFFERED_SUMMARY sos
JOIN SIS_DEPARTMENT sd ON sos.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
WHERE sd.SCHOOL_NAME = 'Engineering'
    AND sd.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'
    AND sd.IS_DEGREE_GRANTING = 'Y'
ORDER BY sos.SUBJECT_ID;
```

---

## dw_30

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department and school,  
> what are the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered by that department,  
> considering only departments that grant degrees and subjects with more than 0 total units, and specifically for the Mathematics department (Course 18)?  
> Additionally,  
> for each school, include a grand total for all departments in the format of (null, school name, average, variance, stddev).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, d.SCHOOL_NAME, AVG(s.TOTAL_UNITS) AS avg_total_units,
            VARIANCE(s.TOTAL_UNITS) AS total_units_variance, STDDEV(s.TOTAL_UNITS) AS total_units_stddev
     FROM SIS_DEPARTMENT d
     JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND s.TOTAL_UNITS > 0
         AND d.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY d.DEPARTMENT_NAME, d.SCHOOL_NAME),
     RollupResults AS
    (SELECT DEPARTMENT_NAME, SCHOOL_NAME, AVG(avg_total_units) AS avg_total_units,
            VARIANCE(total_units_variance) AS total_units_variance, STDDEV(total_units_stddev) AS total_units_stddev
     FROM inner_cte
     GROUP BY DEPARTMENT_NAME, SCHOOL_NAME WITH ROLLUP
     HAVING AVG(avg_total_units) IS NOT NULL)
SELECT rr.DEPARTMENT_NAME, rr.SCHOOL_NAME, rr.avg_total_units, rr.total_units_variance, rr.total_units_stddev
FROM RollupResults rr
ORDER BY rr.SCHOOL_NAME, rr.DEPARTMENT_NAME ;
```

### Tables

`SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| school | `SIS_DEPARTMENT.SCHOOL_NAME` |
| average of total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| variance of total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| standard deviation of total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| departments that grant degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| subjects with more than 0 total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| Mathematics department (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> what are the average, variance, and standard deviation of the total units for subjects offered by that department,  
> considering only departments that grant degrees, subjects with more than 0 total units, and specifically for the Mathematics department (Course 18)?

```sql
SELECT d.DEPARTMENT_NAME, AVG(s.TOTAL_UNITS) AS avg_total_units, VARIANCE(s.TOTAL_UNITS) AS total_units_variance,
       STDDEV(s.TOTAL_UNITS) AS total_units_stddev
FROM SIS_DEPARTMENT d
JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND s.TOTAL_UNITS > 0
    AND d.DEPARTMENT_NAME = 'Mathematics'
GROUP BY d.DEPARTMENT_NAME
ORDER BY total_units_variance DESC;
```

---

## dw_31

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each subject offered by departments in the School of Engineering (excluding Chemistry and Biology),  
> what is the minimum number of enrolled students for that subject, the total number of departments offering such subjects, and whether the minimum enrollment is below 5 ('LOW_ENROLLMENT'), above 50 ('HIGH_ENROLLMENT'), or otherwise 'AVERAGE_ENROLLMENT'?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT MIN(tso.NUM_ENROLLED_STUDENTS) AS min_enrolled, COUNT(DISTINCT sd.DEPARTMENT_CODE) AS total_departments
     FROM TIP_SUBJECT_OFFERED tso
     JOIN STUDENT_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
     WHERE sd.SCHOOL_NAME = 'Engineering'
         AND tso.OFFER_DEPT_NAME NOT IN ('Chemistry', 'Biology'))
SELECT tso.SUBJECT_TITLE, tso.OFFER_DEPT_NAME, tso.NUM_ENROLLED_STUDENTS, inner_cte.total_departments,
       CASE WHEN tso.NUM_ENROLLED_STUDENTS < 5 THEN 'LOW_ENROLLMENT' WHEN tso.NUM_ENROLLED_STUDENTS > 50 THEN 'HIGH_ENROLLMENT' ELSE 'AVERAGE_ENROLLMENT'
       END AS enrollment_category
FROM TIP_SUBJECT_OFFERED tso
JOIN STUDENT_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
CROSS JOIN inner_cte
WHERE sd.SCHOOL_NAME = 'Engineering'
    AND tso.OFFER_DEPT_NAME NOT IN ('Chemistry', 'Biology');
```

### Tables

`TIP_SUBJECT_OFFERED`, `STUDENT_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| subject | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| departments | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME`<br>`STUDENT_DEPARTMENT.DEPARTMENT_CODE` |
| School of Engineering | `STUDENT_DEPARTMENT.SCHOOL_NAME` |
| Chemistry | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| Biology | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| minimum number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| total number of departments | `STUDENT_DEPARTMENT.DEPARTMENT_CODE` |
| enrollment | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |

### Join keys

- `STUDENT_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`

### Domain knowledge

- "biology and chemistry department" is predicated by "TABLE.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 7" is predicated by "TABLE.OFFER_DEPT_NAME = 'Biology'"

### Sub-questions

#### 1.

> What is the minimum number of enrolled students and the total number of departments for subjects offered by departments in the School of Engineering, specifically excluding the Chemistry and Biology departments?

```sql
SELECT MIN(tso.NUM_ENROLLED_STUDENTS) AS min_enrolled, COUNT(DISTINCT sd.DEPARTMENT_CODE) AS total_departments
FROM TIP_SUBJECT_OFFERED tso
JOIN STUDENT_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
WHERE sd.SCHOOL_NAME = 'Engineering'
    AND tso.OFFER_DEPT_NAME NOT IN ('Chemistry', 'Biology');
```

---

## dw_32

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the average and variance of the number of students enrolled in courses,  
> considering only courses that are offered in the fall term, have at least 1 enrolled student, and are offered by the Mathematics department (Course 18)?  
> Additionally,  
> for each academic year,  
> provide a grand total row showing the overall average and variance across all such courses in all years.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC, LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS
     FROM LIBRARY_SUBJECT_OFFERED
     JOIN ACADEMIC_TERMS_ALL ON LIBRARY_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS_ALL.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ON ACADEMIC_TERMS_ALL.TERM_CODE = COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE
     WHERE COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM = 'Y'
         AND LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS > 0
         AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics')
SELECT ACADEMIC_YEAR_DESC, AVG(NUM_ENROLLED_STUDENTS) AS avg_enrolled,
       VARIANCE(NUM_ENROLLED_STUDENTS) AS enrolled_variance
FROM inner_cte
GROUP BY ACADEMIC_YEAR_DESC WITH ROLLUP
HAVING COUNT(*) > 0
ORDER BY CASE WHEN ACADEMIC_YEAR_DESC IS NULL THEN 1 ELSE 0
         END, enrolled_variance DESC ;
```

### Tables

`LIBRARY_SUBJECT_OFFERED`, `ACADEMIC_TERMS_ALL`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| average of the number of students enrolled | `LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| variance of the number of students enrolled | `LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| fall term | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM` |
| at least 1 enrolled student | `LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `LIBRARY_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the average and variance of the number of students enrolled in courses,  
> considering only courses that are offered in the fall term, have at least 1 enrolled student, and are offered by the Mathematics department (Course 18)?  
> Please provide the academic year description, the average number of enrolled students, and the variance of enrolled students.

```sql
SELECT ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC, AVG(LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS avg_enrolled,
       VARIANCE(LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_variance
FROM LIBRARY_SUBJECT_OFFERED
JOIN ACADEMIC_TERMS_ALL ON LIBRARY_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS_ALL.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ON ACADEMIC_TERMS_ALL.TERM_CODE = COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE
WHERE COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM = 'Y'
    AND LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS > 0
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC
ORDER BY enrolled_variance DESC;
```

---

## dw_33

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each DLC in the history department,  
> provide the DLC name, the average and variance of the organization numbers for organizations associated with that DLC (excluding organizations '138' and '250',  
> and only considering organizations with non-null organization number and DLC key), and also report the total number of organizations per DLC that meet these criteria.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fodk.DLC_KEY, fo.DLC_NAME, AVG(fo.ORGANIZATION_NUMBER) AS avg_organization_number,
            VARIANCE(fo.ORGANIZATION_NUMBER) AS var_organization_number
     FROM FCLT_ORG_DLC_KEY fodk
     JOIN FCLT_ORGANIZATION fo ON fodk.FCLT_ORGANIZATION_KEY = fo.FCLT_ORGANIZATION_KEY
     WHERE fo.ORGANIZATION_NUMBER IS NOT NULL
         AND fodk.DLC_KEY IS NOT NULL
         AND LOWER(fo.DLC_NAME) = LOWER('History')
         AND fo.ORGANIZATION_ID NOT IN ('138', '250')
     GROUP BY fodk.DLC_KEY, fo.DLC_NAME)
SELECT ic.DLC_KEY, ic.DLC_NAME, ic.avg_organization_number, ic.var_organization_number,
       COUNT(fo.FCLT_ORGANIZATION_KEY) AS organization_count
FROM inner_cte ic
JOIN FCLT_ORG_DLC_KEY fodk ON ic.DLC_KEY = fodk.DLC_KEY
JOIN FCLT_ORGANIZATION fo ON fodk.FCLT_ORGANIZATION_KEY = fo.FCLT_ORGANIZATION_KEY
WHERE fo.ORGANIZATION_NUMBER IS NOT NULL
    AND fodk.DLC_KEY IS NOT NULL
    AND LOWER(fo.DLC_NAME) = LOWER('History')
    AND fo.ORGANIZATION_ID NOT IN ('138', '250')
GROUP BY ic.DLC_KEY, ic.DLC_NAME, ic.avg_organization_number, ic.var_organization_number
```

### Tables

`FCLT_ORG_DLC_KEY`, `FCLT_ORGANIZATION`

### Column mapping

| Phrase | Columns |
|---|---|
| DLC | `FCLT_ORG_DLC_KEY.DLC_KEY`<br>`FCLT_ORGANIZATION.DLC_NAME` |
| DLC name | `FCLT_ORGANIZATION.DLC_NAME` |
| average of the organization numbers | `FCLT_ORGANIZATION.ORGANIZATION_NUMBER` |
| variance of the organization numbers | `FCLT_ORGANIZATION.ORGANIZATION_NUMBER` |
| organizations | `FCLT_ORGANIZATION.FCLT_ORGANIZATION_KEY`<br>`FCLT_ORGANIZATION.ORGANIZATION_NUMBER`<br>`FCLT_ORGANIZATION.ORGANIZATION_ID` |
| excluding organizations '138' and '250' | `FCLT_ORGANIZATION.ORGANIZATION_ID` |
| non-null organization number | `FCLT_ORGANIZATION.ORGANIZATION_NUMBER` |
| non-null DLC key | `FCLT_ORG_DLC_KEY.DLC_KEY` |
| total number of organizations per DLC | `FCLT_ORGANIZATION.FCLT_ORGANIZATION_KEY`<br>`FCLT_ORG_DLC_KEY.DLC_KEY` |
| history department | `FCLT_ORGANIZATION.DLC_NAME` |

### Join keys

- `FCLT_ORGANIZATION.FCLT_ORGANIZATION_KEY` = `FCLT_ORG_DLC_KEY.FCLT_ORGANIZATION_KEY`

### Domain knowledge

- "history department" is predicated by "LOWER(TABLE.DLC_NAME) = LOWER('History')"
- "exclude organizations '138' and '250'" is predicated by "TABLE.ORGANIZATION_ID NOT IN ('138', '250')"
- "Departments, Laboratories, and Centers" are abbreviated by "DLCs"

### Sub-questions

#### 1.

> For each DLC in the history department, give the DLC name and calculate the average and variance of the organization numbers for organizations associated with that DLC,  
> considering only organizations that have a non-null organization number and a non-null DLC key,  
> and excluding organizations '138' and '250'.

```sql
SELECT fodk.DLC_KEY, fo.DLC_NAME, AVG(fo.ORGANIZATION_NUMBER) AS avg_organization_number,
       VARIANCE(fo.ORGANIZATION_NUMBER) AS var_organization_number
FROM FCLT_ORG_DLC_KEY fodk
JOIN FCLT_ORGANIZATION fo ON fodk.FCLT_ORGANIZATION_KEY = fo.FCLT_ORGANIZATION_KEY
WHERE fo.ORGANIZATION_NUMBER IS NOT NULL
    AND fodk.DLC_KEY IS NOT NULL
    AND LOWER(fo.DLC_NAME) = LOWER('History')
    AND fo.ORGANIZATION_ID NOT IN ('138', '250')
GROUP BY fodk.DLC_KEY, fo.DLC_NAME
```

---

## dw_34

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> which Mathematics subject offered in regular terms starting after January 1, 2010 had the highest total units,  
> and what was the range and variance of total units for that year?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at.ACADEMIC_YEAR, ccso.SUBJECT_TITLE, ccso.TOTAL_UNITS
     FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
     JOIN ACADEMIC_TERMS AT ON ccso.EFFECTIVE_TERM_CODE = at.TERM_CODE
     WHERE ccso.DEPARTMENT_NAME = 'Mathematics'
         AND at.TERM_START_DATE > '2010-01-01'
         AND at.IS_REGULAR_TERM = 'Y')
SELECT ic.ACADEMIC_YEAR, ic.SUBJECT_TITLE AS subject_with_max_units, ic.TOTAL_UNITS AS max_total_units,
       stats.total_units_range, stats.total_units_variance
FROM inner_cte ic
JOIN
    (SELECT ACADEMIC_YEAR, MAX(TOTAL_UNITS) AS max_total_units,
            MAX(TOTAL_UNITS) - MIN(TOTAL_UNITS) AS total_units_range, VARIANCE(TOTAL_UNITS) AS total_units_variance
     FROM inner_cte
     GROUP BY ACADEMIC_YEAR) stats ON ic.ACADEMIC_YEAR = stats.ACADEMIC_YEAR
AND ic.TOTAL_UNITS = stats.max_total_units
ORDER BY ic.ACADEMIC_YEAR;
```

### Tables

`ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| Mathematics subject | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE`<br>`COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| regular terms | `ACADEMIC_TERMS.IS_REGULAR_TERM` |
| starting after January 1, 2010 | `ACADEMIC_TERMS.TERM_START_DATE` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| range of total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| variance of total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the range and variance of the total units for subjects offered in terms that start after January 1, 2010 and are regular terms, specifically for subjects in the Mathematics department?

```sql
SELECT at.ACADEMIC_YEAR, MAX(ccso.TOTAL_UNITS) - MIN(ccso.TOTAL_UNITS) AS total_units_range,
       VARIANCE(ccso.TOTAL_UNITS) AS total_units_variance
FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
JOIN ACADEMIC_TERMS AT ON ccso.EFFECTIVE_TERM_CODE = at.TERM_CODE
WHERE ccso.DEPARTMENT_NAME = 'Mathematics'
    AND at.TERM_START_DATE > '2010-01-01'
    AND at.IS_REGULAR_TERM = 'Y'
GROUP BY at.ACADEMIC_YEAR
ORDER BY at.ACADEMIC_YEAR;
```

---

## dw_35

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding Political Science),  
> list the department name, the total number of unique subject titles they offered with at least one enrolled student, and the total number of enrolled students in those subjects.  
> Additionally,  
> for each school, include a grand total row showing the total number of unique subject titles and total enrolled students across all its degree-granting departments (excluding Political Science).  
> Show only the top 10 departments by unique subject count within each school.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, d.SCHOOL_NAME, COUNT(DISTINCT s.SUBJECT_TITLE) AS subject_count,
            SUM(s.NUM_ENROLLED_STUDENTS) AS total_enrolled
     FROM SIS_DEPARTMENT d
     JOIN TIP_SUBJECT_OFFERED t ON d.DEPARTMENT_CODE = t.OFFER_DEPT_CODE
     JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND s.NUM_ENROLLED_STUDENTS > 0
         AND d.DEPARTMENT_NAME != 'Political Science'
         AND d.DEPARTMENT_CODE != '17'
     GROUP BY d.DEPARTMENT_NAME, d.SCHOOL_NAME)
SELECT SCHOOL_NAME, DEPARTMENT_NAME, subject_count, total_enrolled
FROM
    (SELECT SCHOOL_NAME, DEPARTMENT_NAME, subject_count, total_enrolled,
            ROW_NUMBER() OVER (PARTITION BY SCHOOL_NAME
                               ORDER BY subject_count DESC) AS rn
     FROM inner_cte) ranked
WHERE rn <= 10
UNION ALL
SELECT SCHOOL_NAME, NULL AS DEPARTMENT_NAME, SUM(subject_count) AS subject_count,
       SUM(total_enrolled) AS total_enrolled
FROM inner_cte
GROUP BY SCHOOL_NAME
ORDER BY SCHOOL_NAME, DEPARTMENT_NAME ;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| unique subject titles | `SUBJECT_OFFERED_SUMMARY.SUBJECT_TITLE` |
| offered | `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |
| enrolled student | `SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |
| school | `SIS_DEPARTMENT.SCHOOL_NAME` |
| Political Science | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_CODE = '17'"

### Sub-questions

#### 1.

> List the top 10 departments by the number of unique subjects they offered,  
> including the department name and the total count of unique subject titles, for departments that are degree granting, have at least one subject with more than 0 enrolled students, and exclude the Political Science department (Course 17).

```sql
SELECT d.DEPARTMENT_NAME, COUNT(DISTINCT s.SUBJECT_TITLE) AS subject_count
FROM SIS_DEPARTMENT d
JOIN TIP_SUBJECT_OFFERED t ON d.DEPARTMENT_CODE = t.OFFER_DEPT_CODE
JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND s.NUM_ENROLLED_STUDENTS > 0
    AND d.DEPARTMENT_NAME != 'Political Science'
    AND d.DEPARTMENT_CODE != '17'
GROUP BY d.DEPARTMENT_NAME
ORDER BY subject_count DESC
LIMIT 10;
```

---

## dw_36

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> List the minimum department budget code, the sum of total units, and the number of unique courses for each department whose name includes 'Engineering', that are degree granting, and that are not the Mechanical Engineering department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT MIN(sd.DEPT_BUDGET_CODE) AS min_budget_code, SUM(ccc.TOTAL_UNITS) AS total_units_sum, sd.DEPARTMENT_CODE
     FROM SIS_ADMIN_DEPARTMENT sad
     JOIN SIS_DEPARTMENT sd ON sad.SIS_ADMIN_DEPARTMENT_CODE = sd.DEPARTMENT_CODE
     JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
     WHERE sd.DEPARTMENT_NAME LIKE '%Engineering%'
         AND sd.IS_DEGREE_GRANTING = 'Y'
         AND UPPER(sad.SIS_ADMIN_DEPARTMENT_NAME) <> 'MECHANICAL ENGINEERING'
     GROUP BY sd.DEPARTMENT_CODE)
SELECT sd.DEPARTMENT_NAME, inner_cte.min_budget_code, inner_cte.total_units_sum,
       COUNT(DISTINCT ccc.SUBJECT_NUMBER) AS unique_courses
FROM inner_cte
JOIN SIS_DEPARTMENT sd ON inner_cte.DEPARTMENT_CODE = sd.DEPARTMENT_CODE
JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
GROUP BY sd.DEPARTMENT_NAME, inner_cte.min_budget_code, inner_cte.total_units_sum;
```

### Tables

`SIS_ADMIN_DEPARTMENT`, `SIS_DEPARTMENT`, `CIS_COURSE_CATALOG`

### Column mapping

| Phrase | Columns |
|---|---|
| department budget code | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| total units | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| courses | `CIS_COURSE_CATALOG.SUBJECT_NUMBER` |
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Engineering | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| degree granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Mechanical Engineering | `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_NAME` |

### Join keys

- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "Mechanical Engineering" is predicated by "UPPER(TABLE.SIS_ADMIN_DEPARTMENT_NAME) = 'MECHANICAL ENGINEERING'"
- "Course 2" is predicated by "UPPER(TABLE.SIS_ADMIN_DEPARTMENT_NAME) = 'MECHANICAL ENGINEERING'"

### Sub-questions

#### 1.

> What is the minimum department budget code and the sum of total units for courses in departments whose name includes 'Engineering', that are degree granting, and that are not the Mechanical Engineering department?

```sql
SELECT MIN(sd.DEPT_BUDGET_CODE) AS min_budget_code, SUM(ccc.TOTAL_UNITS) AS total_units_sum
FROM SIS_ADMIN_DEPARTMENT sad
JOIN SIS_DEPARTMENT sd ON sad.SIS_ADMIN_DEPARTMENT_CODE = sd.DEPARTMENT_CODE
JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
WHERE sd.DEPARTMENT_NAME LIKE '%Engineering%'
    AND sd.IS_DEGREE_GRANTING = 'Y'
    AND UPPER(sad.SIS_ADMIN_DEPARTMENT_NAME) <> 'MECHANICAL ENGINEERING';
```

---

## dw_37

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> From the top 10 IAP activities offered in the 2021 January term that are associated with at least one subject with more than 3 lecture units and offered by the Mathematics department, display each activity's title, the term description, the maximum number of lecture units among its associated catalog subjects, and the subject title with the highest lecture units.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT iap.ACTIVITY_TITLE, at.TERM_DESCRIPTION, MAX(ccso.LECTURE_UNITS) AS max_lecture_units
     FROM IAP_SUBJECT_DETAIL iap
     JOIN ACADEMIC_TERMS AT ON iap.TERM_CODE = at.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.TERM_CODE
     WHERE iap.TERM_CODE = '2021JA'
         AND ccso.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY iap.ACTIVITY_TITLE, at.TERM_DESCRIPTION
     HAVING MAX(ccso.LECTURE_UNITS) > 3)
SELECT icte.ACTIVITY_TITLE, icte.TERM_DESCRIPTION, icte.max_lecture_units, ccso.SUBJECT_TITLE
FROM inner_cte icte
JOIN IAP_SUBJECT_DETAIL iap ON icte.ACTIVITY_TITLE = iap.ACTIVITY_TITLE
JOIN ACADEMIC_TERMS AT ON iap.TERM_CODE = at.TERM_CODE
AND at.TERM_DESCRIPTION = icte.TERM_DESCRIPTION
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.TERM_CODE
WHERE ccso.DEPARTMENT_NAME = 'Mathematics'
    AND ccso.LECTURE_UNITS = icte.max_lecture_units
ORDER BY icte.max_lecture_units DESC
LIMIT 10;
```

### Tables

`IAP_SUBJECT_DETAIL`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| IAP activities | `IAP_SUBJECT_DETAIL.ACTIVITY_TITLE` |
| activity's title | `IAP_SUBJECT_DETAIL.ACTIVITY_TITLE` |
| term description | `ACADEMIC_TERMS.TERM_DESCRIPTION` |
| maximum number of lecture units | `COURSE_CATALOG_SUBJECT_OFFERED.LECTURE_UNITS` |
| catalog subjects | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| subject title with the highest lecture units | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| 2021 January term | `IAP_SUBJECT_DETAIL.TERM_CODE`<br>`ACADEMIC_TERMS.TERM_DESCRIPTION` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| lecture units | `COURSE_CATALOG_SUBJECT_OFFERED.LECTURE_UNITS` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `IAP_SUBJECT_DETAIL.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each IAP activity offered in the 2021 January term that is associated with at least one subject with more than 3 lecture units and offered by the Mathematics department,  
> what is the maximum number of lecture units among its associated catalog subjects,  
> along with the activity title and the term description?

```sql
SELECT iap.ACTIVITY_TITLE, at.TERM_DESCRIPTION, MAX(ccso.LECTURE_UNITS) AS max_lecture_units
FROM IAP_SUBJECT_DETAIL iap
JOIN ACADEMIC_TERMS AT ON iap.TERM_CODE = at.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.TERM_CODE
WHERE iap.TERM_CODE = '2021JA'
    AND ccso.DEPARTMENT_NAME = 'Mathematics'
GROUP BY iap.ACTIVITY_TITLE, at.TERM_DESCRIPTION
HAVING MAX(ccso.LECTURE_UNITS) > 3;
```

---

## dw_38

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the standard deviation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered by that department, and the corresponding school name,  
> considering only departments that have offered more than five subjects,  
> and restrict the results to the Mathematics department (Course 18).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, STDDEV_SAMP(sos.TOTAL_UNITS) AS total_units_stddev
     FROM SIS_DEPARTMENT sd
     JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
     WHERE sd.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY sd.DEPARTMENT_NAME
     HAVING COUNT(sos.SUBJECT_ID) > 5)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.total_units_stddev, sd.SCHOOL_NAME
FROM inner_cte
JOIN SIS_DEPARTMENT sd ON inner_cte.DEPARTMENT_NAME = sd.DEPARTMENT_NAME;
```

### Tables

`SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| standard deviation of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| subjects offered | `SUBJECT_OFFERED_SUMMARY.SUBJECT_ID` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> provide the department name and the standard deviation of the total units for subjects offered by that department,  
> considering only departments that have offered more than five subjects,  
> and restrict the results to the Mathematics department (Course 18).

```sql
SELECT sd.DEPARTMENT_NAME, STDDEV_SAMP(sos.TOTAL_UNITS) AS total_units_stddev
FROM SIS_DEPARTMENT sd
JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
WHERE sd.DEPARTMENT_NAME = 'Mathematics'
GROUP BY sd.DEPARTMENT_NAME
HAVING COUNT(sos.SUBJECT_ID) > 5
```

---

## dw_39

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department hierarchy level 2 name and organization name where the organization is assignable and the organization is not 'ADMISSIONS',  
> and excluding organizations with ORGANIZATION_ID '138' and '250', give the number of organizations and the minimum organization number,  
> but only for those department hierarchy level 2 and organization name pairs where the number of organizations exceeds the average number of organizations per department hierarchy level 2 name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT m.MASTER_DEPT_HIER_LEVEL_2_NAME, f.ORGANIZATION_NAME, COUNT(f.FCLT_ORGANIZATION_KEY) AS organization_count,
            MIN(f.ORGANIZATION_NUMBER) AS min_organization_number
     FROM MASTER_DEPT_HIERARCHY m
     JOIN FCLT_ORGANIZATION f ON m.DLC_KEY = f.DLC_KEY
     WHERE f.ASSIGNABLE = 1
         AND f.ORGANIZATION_NAME != 'ADMISSIONS'
         AND f.ORGANIZATION_ID NOT IN ('138', '250')
     GROUP BY m.MASTER_DEPT_HIER_LEVEL_2_NAME, f.ORGANIZATION_NAME),
     avg_org_count AS
    (SELECT MASTER_DEPT_HIER_LEVEL_2_NAME, AVG(organization_count) AS avg_count
     FROM inner_cte
     GROUP BY MASTER_DEPT_HIER_LEVEL_2_NAME)
SELECT i.MASTER_DEPT_HIER_LEVEL_2_NAME, i.ORGANIZATION_NAME, i.organization_count, i.min_organization_number
FROM inner_cte i
JOIN avg_org_count a ON i.MASTER_DEPT_HIER_LEVEL_2_NAME = a.MASTER_DEPT_HIER_LEVEL_2_NAME
WHERE i.organization_count > a.avg_count;
```

### Tables

`MASTER_DEPT_HIERARCHY`, `FCLT_ORGANIZATION`

### Column mapping

| Phrase | Columns |
|---|---|
| department hierarchy level 2 name | `MASTER_DEPT_HIERARCHY.MASTER_DEPT_HIER_LEVEL_2_NAME` |
| organization name | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| organization is assignable | `FCLT_ORGANIZATION.ASSIGNABLE` |
| organization is not 'ADMISSIONS' | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| ORGANIZATION_ID '138' and '250' | `FCLT_ORGANIZATION.ORGANIZATION_ID` |
| number of organizations | `FCLT_ORGANIZATION.FCLT_ORGANIZATION_KEY` |
| minimum organization number | `FCLT_ORGANIZATION.ORGANIZATION_NUMBER` |

### Join keys

- `FCLT_ORGANIZATION.DLC_KEY` = `MASTER_DEPT_HIERARCHY.DLC_KEY`

### Domain knowledge

- "admissions" is predicated by "TABLE.ORGANIZATION_NAME = 'ADMISSIONS'"
- "exclude organizations '138' and '250'" is predicated by "TABLE.ORGANIZATION_ID NOT IN ('138', '250')"

### Sub-questions

#### 1.

> For each department hierarchy level 2 name and organization name where the organization is assignable and the organization is not 'ADMISSIONS',  
> and excluding organizations with ORGANIZATION_ID '138' and '250', give the number of organizations and the minimum organization number.

```sql
SELECT m.MASTER_DEPT_HIER_LEVEL_2_NAME, f.ORGANIZATION_NAME, COUNT(f.FCLT_ORGANIZATION_KEY) AS organization_count,
       MIN(f.ORGANIZATION_NUMBER) AS min_organization_number
FROM MASTER_DEPT_HIERARCHY m
JOIN FCLT_ORGANIZATION f ON m.DLC_KEY = f.DLC_KEY
WHERE f.ASSIGNABLE = 1
    AND f.ORGANIZATION_NAME != 'ADMISSIONS'
    AND f.ORGANIZATION_ID NOT IN ('138', '250')
GROUP BY m.MASTER_DEPT_HIER_LEVEL_2_NAME, f.ORGANIZATION_NAME;
```

---

## dw_40

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the academic year description,  
> and what are the variance and standard deviation (using STDDEV only and never STDDEV_POP) of the number of Mathematics department subjects offered in the fall term that are not variable units,  
> grouped by academic year and department,  
> and what is the highest such count for any department in each year?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, ccso.DEPARTMENT_NAME, COUNT(ccso.SUBJECT_ID) AS num_subjects
     FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
     JOIN ACADEMIC_TERMS AT ON ccso.TERM_CODE = at.TERM_CODE
     WHERE ccso.IS_OFFERED_FALL_TERM = 'Y'
         AND ccso.IS_VARIABLE_UNITS = 'N'
         AND ccso.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, ccso.DEPARTMENT_NAME)
SELECT ACADEMIC_YEAR, ACADEMIC_YEAR_DESC, VARIANCE(num_subjects) AS variance_num_subjects,
       STDDEV(num_subjects) AS stddev_num_subjects, MAX(num_subjects) AS max_num_subjects
FROM inner_cte
GROUP BY ACADEMIC_YEAR, ACADEMIC_YEAR_DESC
ORDER BY ACADEMIC_YEAR;
```

### Tables

`SUBJECT_OFFERED`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| variance | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| standard deviation | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| number of Mathematics department subjects offered in the fall term | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME`<br>`COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM`<br>`COURSE_CATALOG_SUBJECT_OFFERED.IS_VARIABLE_UNITS`<br>`COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| not variable units | `COURSE_CATALOG_SUBJECT_OFFERED.IS_VARIABLE_UNITS` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| fall term | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM` |
| grouped by academic year and department | `ACADEMIC_TERMS.ACADEMIC_YEAR`<br>`COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| highest such count for any department in each year | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID`<br>`COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME`<br>`ACADEMIC_TERMS.ACADEMIC_YEAR` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the academic year description,  
> and what are the variance and standard deviation of the total units of subjects offered in that year,  
> considering only subjects that are offered in the fall term, are not variable units, and are offered by the Mathematics department (Course 18)?

```sql
SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, VARIANCE(ccso.TOTAL_UNITS) AS variance_total_units,
       STDDEV(ccso.TOTAL_UNITS) AS stddev_total_units
FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
JOIN ACADEMIC_TERMS AT ON ccso.TERM_CODE = at.TERM_CODE
WHERE ccso.IS_OFFERED_FALL_TERM = 'Y'
    AND ccso.IS_VARIABLE_UNITS = 'N'
    AND ccso.DEPARTMENT_NAME = 'Mathematics'
GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC
ORDER BY at.ACADEMIC_YEAR;
```

---

## dw_41

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> provide the academic year description and calculate the average and variance of the total units for subjects offered in terms that are not the current term, have a term status indicator of 'P', are offered by the Mathematics department, and are full term subjects.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, AVG(ccso.TOTAL_UNITS) AS avg_total_units,
            VARIANCE(ccso.TOTAL_UNITS) AS total_units_variance
     FROM ACADEMIC_TERMS_ALL ata
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON ata.TERM_CODE = ccso.TERM_CODE
     WHERE ata.IS_CURRENT_TERM = 'N'
         AND ata.TERM_STATUS_INDICATOR = 'P'
         AND ccso.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC)
SELECT ic.ACADEMIC_YEAR, ic.ACADEMIC_YEAR_DESC, ic.avg_total_units, ic.total_units_variance
FROM inner_cte ic
JOIN ACADEMIC_TERMS_ALL ata ON ic.ACADEMIC_YEAR = ata.ACADEMIC_YEAR
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON ata.TERM_CODE = ccso.TERM_CODE
WHERE ccso.TERM_DURATION = 'Full Term Subject'
GROUP BY ic.ACADEMIC_YEAR, ic.ACADEMIC_YEAR_DESC, ic.avg_total_units, ic.total_units_variance
ORDER BY ic.total_units_variance DESC;
```

### Tables

`ACADEMIC_TERMS_ALL`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| average of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| variance of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| not the current term | `ACADEMIC_TERMS_ALL.IS_CURRENT_TERM` |
| term status indicator of 'P' | `ACADEMIC_TERMS_ALL.TERM_STATUS_INDICATOR` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| full term subjects | `COURSE_CATALOG_SUBJECT_OFFERED.TERM_DURATION` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> provide the academic year description and calculate the average and variance of the total units for subjects offered in terms that are not the current term, have a term status indicator of 'P', and are offered by the Mathematics department.

```sql
SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, AVG(ccso.TOTAL_UNITS) AS avg_total_units,
       VARIANCE(ccso.TOTAL_UNITS) AS total_units_variance
FROM ACADEMIC_TERMS_ALL ata
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON ata.TERM_CODE = ccso.TERM_CODE
WHERE ata.IS_CURRENT_TERM = 'N'
    AND ata.TERM_STATUS_INDICATOR = 'P'
    AND ccso.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC
ORDER BY total_units_variance DESC;
```

---

## dw_42

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the range and variance of the number of enrolled students in courses,  
> considering only courses that are offered in the fall term, have more than zero enrolled students, and are offered by the Mathematics department (Course 18)?  
> Additionally,  
> for each academic year, classify the year as 'HIGH_VARIANCE' if the enrolled_variance is at least 20% greater than the average variance across all years, 'LOW_VARIANCE' if it is at least 20% less than the average, or 'AVERAGE' otherwise.  
> Show the academic year, enrolled_range, enrolled_variance, and the variance_category.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS.ACADEMIC_YEAR,
            MAX(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) - MIN(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_range, VARIANCE(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_variance
     FROM COURSE_CATALOG_SUBJECT_OFFERED
     JOIN ACADEMIC_TERMS ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
     JOIN TIP_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = TIP_SUBJECT_OFFERED.TERM_CODE
     WHERE COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM = 'Y'
         AND TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS > 0
         AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY ACADEMIC_TERMS.ACADEMIC_YEAR)
SELECT inner_cte.ACADEMIC_YEAR, inner_cte.enrolled_range, inner_cte.enrolled_variance,
       CASE WHEN inner_cte.enrolled_variance > avg_stats.avg_variance * 1.2 THEN 'HIGH_VARIANCE' WHEN inner_cte.enrolled_variance < avg_stats.avg_variance * 0.8 THEN 'LOW_VARIANCE' ELSE 'AVERAGE'
       END AS variance_category
FROM inner_cte
CROSS JOIN
    (SELECT AVG(enrolled_variance) AS avg_variance
     FROM inner_cte) avg_stats
ORDER BY inner_cte.enrolled_range DESC;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS`, `TIP_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| courses | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| fall term | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| enrolled_range | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| enrolled_variance | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the range and variance of the number of enrolled students in courses,  
> considering only courses that are offered in the fall term, have more than zero enrolled students, and are offered by the Mathematics department (Course 18)?  
> Show the academic year and these two statistics.

```sql
SELECT ACADEMIC_TERMS.ACADEMIC_YEAR,
       MAX(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) - MIN(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_range, VARIANCE(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_variance
FROM COURSE_CATALOG_SUBJECT_OFFERED
JOIN ACADEMIC_TERMS ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
JOIN TIP_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = TIP_SUBJECT_OFFERED.TERM_CODE
WHERE COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM = 'Y'
    AND TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS > 0
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ACADEMIC_TERMS.ACADEMIC_YEAR
ORDER BY enrolled_range DESC;
```

---

## dw_43

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> list the department name, school name, subject code description, and the number of subjects offered by degree-granting departments (excluding 'Political Science' and Course 17) that have offered at least one subject in the 'Engineering' school, and include a grand total of subjects per school in the format (null, school name, null, total subjects).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, d.SCHOOL_NAME, s.SUBJECT_CODE_DESC, COUNT(sos.SUBJECT_OFFERED_SUMMARY_KEY) AS num_subjects
     FROM SIS_SUBJECT_CODE s
     JOIN SIS_DEPARTMENT d ON s.DEPARTMENT_CODE = d.DEPARTMENT_CODE
     JOIN SUBJECT_OFFERED_SUMMARY sos ON d.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND sos.OFFER_SCHOOL_NAME = 'Engineering'
         AND d.DEPARTMENT_NAME <> 'Political Science'
         AND d.DEPARTMENT_CODE <> '17'
     GROUP BY d.DEPARTMENT_NAME, d.SCHOOL_NAME, s.SUBJECT_CODE_DESC)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.SCHOOL_NAME, inner_cte.SUBJECT_CODE_DESC,
       SUM(inner_cte.num_subjects) AS total_subjects
FROM inner_cte
GROUP BY inner_cte.SCHOOL_NAME, inner_cte.DEPARTMENT_NAME, inner_cte.SUBJECT_CODE_DESC WITH ROLLUP
HAVING SUM(inner_cte.num_subjects) > 0
ORDER BY inner_cte.SCHOOL_NAME, inner_cte.DEPARTMENT_NAME, inner_cte.SUBJECT_CODE_DESC
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `SIS_DEPARTMENT.SCHOOL_NAME`<br>`SUBJECT_OFFERED_SUMMARY.OFFER_SCHOOL_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| subject code description | `SIS_SUBJECT_CODE.SUBJECT_CODE_DESC` |
| number of subjects | `SUBJECT_OFFERED_SUMMARY.SUBJECT_OFFERED_SUMMARY_KEY` |
| degree-granting departments | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Political Science | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Course 17 | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| Engineering | `SUBJECT_OFFERED_SUMMARY.OFFER_SCHOOL_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Course 17" is predicated by "TABLE.DEPARTMENT_CODE = '17'"

### Sub-questions

#### 1.

> List the top 10 departments by the number of subjects they offered,  
> including the department name, the school name, and the subject code description, for departments that are degree granting, have offered at least one subject in the 'Engineering' school, and are not the 'Political Science' department (Course 17).

```sql
SELECT d.DEPARTMENT_NAME, d.SCHOOL_NAME, s.SUBJECT_CODE_DESC, COUNT(sos.SUBJECT_OFFERED_SUMMARY_KEY) AS num_subjects
FROM SIS_SUBJECT_CODE s
JOIN SIS_DEPARTMENT d ON s.DEPARTMENT_CODE = d.DEPARTMENT_CODE
JOIN SUBJECT_OFFERED_SUMMARY sos ON d.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND sos.OFFER_SCHOOL_NAME = 'Engineering'
    AND d.DEPARTMENT_NAME <> 'Political Science'
    AND d.DEPARTMENT_CODE <> '17'
GROUP BY d.DEPARTMENT_NAME, d.SCHOOL_NAME, s.SUBJECT_CODE_DESC
ORDER BY num_subjects DESC
LIMIT 10;
```

---

## dw_44

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each subject title offered by the "Harvard Cross-Enrollment Prog" department with a total number of units greater than 0,  
> and excluding subjects from the Chemistry department,  
> what is the variance of the record count for tip details associated with that subject?  
> Additionally,  
> for each department name,  
> provide a grand total variance across all its subject titles in the format (department name, null, total variance).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ss.SUBJECT_TITLE, ss.DEPARTMENT_NAME, VARIANCE(td.RECORD_COUNT) AS record_count_variance
     FROM TIP_DETAIL td
     JOIN SUBJECT_OFFERED so ON td.TERM_CODE = so.TERM_CODE
     JOIN SUBJECT_SUMMARY ss ON so.TERM_CODE = ss.TERM_CODE
     WHERE so.OFFER_DEPT_NAME = 'Harvard Cross-Enrollment Prog'
         AND ss.TOTAL_UNITS > 0
         AND so.OFFER_DEPT_NAME != 'Chemistry'
     GROUP BY ss.SUBJECT_TITLE, ss.DEPARTMENT_NAME)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.SUBJECT_TITLE, SUM(inner_cte.record_count_variance) AS total_record_count_variance
FROM inner_cte
GROUP BY inner_cte.DEPARTMENT_NAME, inner_cte.SUBJECT_TITLE WITH ROLLUP
HAVING SUM(inner_cte.record_count_variance) IS NOT NULL
ORDER BY inner_cte.DEPARTMENT_NAME, inner_cte.SUBJECT_TITLE
```

### Tables

`TIP_DETAIL`, `SUBJECT_OFFERED`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| subject title | `SUBJECT_SUMMARY.SUBJECT_TITLE` |
| Harvard Cross-Enrollment Prog department | `SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| total number of units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| Chemistry department | `SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| variance of the record count for tip details | `TIP_DETAIL.RECORD_COUNT` |
| department name | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |

### Join keys

- `SUBJECT_OFFERED.TERM_CODE` = `TIP_DETAIL.TERM_CODE`
- `SUBJECT_OFFERED.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For each subject title,  
> what is the variance of the record count for tip details associated with that subject,  
> considering only subjects offered by the "Harvard Cross-Enrollment Prog" department, with a total number of units greater than 0,  
> and excluding subjects from the Chemistry department?

```sql
SELECT ss.SUBJECT_TITLE, VARIANCE(td.RECORD_COUNT) AS record_count_variance
FROM TIP_DETAIL td
JOIN SUBJECT_OFFERED so ON td.TERM_CODE = so.TERM_CODE
JOIN SUBJECT_SUMMARY ss ON so.TERM_CODE = ss.TERM_CODE
WHERE so.OFFER_DEPT_NAME = 'Harvard Cross-Enrollment Prog'
    AND ss.TOTAL_UNITS > 0
    AND so.OFFER_DEPT_NAME != 'Chemistry'
GROUP BY ss.SUBJECT_TITLE
ORDER BY record_count_variance DESC;
```

---

## dw_45

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each organization,  
> what is the geometric mean of the old department codes for all associated HR organization units where the old department code is greater than zero,  
> excluding organizations '138' and '250',  
> and only for organizations that are not 'CAMBRIDGE-MIT INST'?  
> Additionally,  
> for each result,  
> show the corresponding HR organization unit title and department name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT FCLT_ORGANIZATION.ORGANIZATION_NAME, EXP(AVG(LN(HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD))) AS geometric_mean,
            FCLT_ORGANIZATION.HR_ORG_UNIT_ID
     FROM FCLT_ORGANIZATION
     JOIN HR_ORG_UNIT ON FCLT_ORGANIZATION.HR_ORG_UNIT_ID = HR_ORG_UNIT.HR_ORG_UNIT_ID
     WHERE HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD > 0
         AND FCLT_ORGANIZATION.ORGANIZATION_ID NOT IN ('138', '250')
         AND FCLT_ORGANIZATION.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')
     GROUP BY FCLT_ORGANIZATION.ORGANIZATION_NAME, FCLT_ORGANIZATION.HR_ORG_UNIT_ID)
SELECT inner_cte.ORGANIZATION_NAME, inner_cte.geometric_mean, HR_ORG_UNIT.HR_ORG_UNIT_TITLE, HR_ORG_UNIT.HR_DEPARTMENT_NAME
FROM inner_cte
JOIN HR_ORG_UNIT ON inner_cte.HR_ORG_UNIT_ID = HR_ORG_UNIT.HR_ORG_UNIT_ID
ORDER BY inner_cte.geometric_mean DESC;
```

### Tables

`FCLT_ORGANIZATION`, `HR_ORG_UNIT`

### Column mapping

| Phrase | Columns |
|---|---|
| organization | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| geometric mean of the old department codes | `HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD` |
| old department code | `HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD` |
| HR organization unit title | `HR_ORG_UNIT.HR_ORG_UNIT_TITLE` |
| department name | `HR_ORG_UNIT.HR_DEPARTMENT_NAME` |
| organizations '138' and '250' | `FCLT_ORGANIZATION.ORGANIZATION_ID` |
| CAMBRIDGE-MIT INST | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |

### Join keys

- `FCLT_ORGANIZATION.HR_ORG_UNIT_ID` = `HR_ORG_UNIT.HR_ORG_UNIT_ID`

### Domain knowledge

- "exclude organizations '138' and '250'" is predicated by "TABLE.ORGANIZATION_ID NOT IN ('138', '250')"
- "except Cambridge-MIT Institute" is predicated by "TABLE.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')"

### Sub-questions

#### 1.

> For each organization,  
> what is the geometric mean of the old department codes for all associated HR organization units where the old department code is greater than zero,  
> excluding organizations '138' and '250',  
> and only for organizations that are not 'CAMBRIDGE-MIT INST'?  
> Show the organization name and the geometric mean.

```sql
SELECT FCLT_ORGANIZATION.ORGANIZATION_NAME, EXP(AVG(LN(HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD))) AS geometric_mean
FROM FCLT_ORGANIZATION
JOIN HR_ORG_UNIT ON FCLT_ORGANIZATION.HR_ORG_UNIT_ID = HR_ORG_UNIT.HR_ORG_UNIT_ID
WHERE HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD > 0
    AND FCLT_ORGANIZATION.ORGANIZATION_ID NOT IN ('138', '250')
    AND FCLT_ORGANIZATION.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')
GROUP BY FCLT_ORGANIZATION.ORGANIZATION_NAME
ORDER BY geometric_mean DESC;
```

---

## dw_46

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> show the academic year description, the coefficient of variation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered in regular terms by the Mathematics department (Course 18), and the total number of Mathematics subjects offered in those terms.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC,
            (STDDEV_SAMP(ss.TOTAL_UNITS) / NULLIF(AVG(ss.TOTAL_UNITS), 0)) AS coefficient_of_variation_total_units
     FROM ACADEMIC_TERMS AT
     JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
     WHERE at.IS_REGULAR_TERM = 'Y'
         AND ss.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC)
SELECT inner_cte.ACADEMIC_YEAR, inner_cte.ACADEMIC_YEAR_DESC, inner_cte.coefficient_of_variation_total_units,
       subject_counts.total_subjects
FROM inner_cte
JOIN
    (SELECT at.ACADEMIC_YEAR, COUNT(DISTINCT ss.SUBJECT_ID) AS total_subjects
     FROM ACADEMIC_TERMS AT
     JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
     WHERE at.IS_REGULAR_TERM = 'Y'
         AND ss.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY at.ACADEMIC_YEAR) AS subject_counts ON inner_cte.ACADEMIC_YEAR = subject_counts.ACADEMIC_YEAR
ORDER BY inner_cte.ACADEMIC_YEAR;
```

### Tables

`ACADEMIC_TERM_PARAMETER`, `ACADEMIC_TERMS`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| coefficient of variation of the total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| subjects | `SUBJECT_SUMMARY.SUBJECT_ID` |
| regular terms | `ACADEMIC_TERMS.IS_REGULAR_TERM` |
| Mathematics department (Course 18) | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `ACADEMIC_TERM_PARAMETER.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year, give the academic year description and the coefficient of variation of the total units for subjects offered in regular terms by the Mathematics department (Course 18).

```sql
SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC,
       (STDDEV_SAMP(ss.TOTAL_UNITS) / NULLIF(AVG(ss.TOTAL_UNITS), 0)) AS coefficient_of_variation_total_units
FROM ACADEMIC_TERMS AT
JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
WHERE at.IS_REGULAR_TERM = 'Y'
    AND ss.DEPARTMENT_NAME = 'Mathematics'
GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC
ORDER BY at.ACADEMIC_YEAR;
```

---

## dw_47

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each type of space usage in the Stata building (excluding usage types that include 'STORAGE'),  
> what is the name of the space usage and the highest variance of the square footage of rooms used for that purpose in any building room,  
> considering only rooms with more than 10 square feet?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT su.SPACE_USAGE, sd.BUILDING_ROOM, VARIANCE(sd.ROOM_SQUARE_FOOTAGE) AS variance_square_footage
     FROM SPACE_DETAIL sd
     JOIN SPACE_USAGE su ON sd.SPACE_USAGE_KEY = su.SPACE_USAGE_KEY
     WHERE sd.BUILDING_KEY = '32'
         AND sd.ROOM_SQUARE_FOOTAGE > 10
         AND su.SPACE_USAGE NOT LIKE '%STORAGE%'
     GROUP BY su.SPACE_USAGE, sd.BUILDING_ROOM)
SELECT SPACE_USAGE, MAX(variance_square_footage) AS highest_variance_square_footage
FROM inner_cte
GROUP BY SPACE_USAGE;
```

### Tables

`SPACE_DETAIL`, `SPACE_USAGE`

### Column mapping

| Phrase | Columns |
|---|---|
| space usage | `SPACE_USAGE.SPACE_USAGE` |
| Stata building | `SPACE_DETAIL.BUILDING_KEY` |
| usage types | `SPACE_USAGE.SPACE_USAGE` |
| square footage | `SPACE_DETAIL.ROOM_SQUARE_FOOTAGE` |
| rooms | `SPACE_DETAIL.BUILDING_ROOM` |
| more than 10 square feet | `SPACE_DETAIL.ROOM_SQUARE_FOOTAGE` |

### Join keys

- `SPACE_DETAIL.SPACE_USAGE_KEY` = `SPACE_USAGE.SPACE_USAGE_KEY`

### Domain knowledge

- "exclude usage types that include 'STORAGE'" is predicated by "TABLE.SPACE_USAGE NOT LIKE '%STORAGE%'"
- "Stata building" is predicated by "TABLE.BUILDING_KEY = '32'

### Sub-questions

#### 1.

> For each type of space usage,  
> what is the name of the space usage and the variance of the square footage of rooms used for that purpose in the Stata building,  
> considering only rooms with more than 10 square feet and excluding usage types that include 'STORAGE'?

```sql
SELECT su.SPACE_USAGE, VARIANCE(sd.ROOM_SQUARE_FOOTAGE) AS variance_square_footage
FROM SPACE_DETAIL sd
JOIN SPACE_USAGE su ON sd.SPACE_USAGE_KEY = su.SPACE_USAGE_KEY
WHERE sd.BUILDING_KEY = '32'
    AND sd.ROOM_SQUARE_FOOTAGE > 10
    AND su.SPACE_USAGE NOT LIKE '%STORAGE%'
GROUP BY su.SPACE_USAGE;
```

---

## dw_48

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the average and standard deviation (using STDDEV only and never STDDEV_POP) of the total number of units for subjects offered by that department (considering only subjects with more than 0 total units and at least 1 enrolled student), and indicate whether the department's average total units is at least 10% higher than the overall average (label as 'HIGH_AVERAGE'), at least 10% lower (label as 'LOW_AVERAGE'), or otherwise 'AVERAGE'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, AVG(sos.TOTAL_UNITS) AS avg_total_units, STDDEV(sos.TOTAL_UNITS) AS stddev_total_units
     FROM SIS_DEPARTMENT sd
     JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
     WHERE sos.TOTAL_UNITS > 0
         AND sos.NUM_ENROLLED_STUDENTS >= 1
     GROUP BY sd.DEPARTMENT_NAME), overall_avg AS
    (SELECT AVG(avg_total_units) AS overall_avg_total_units
     FROM inner_cte)
SELECT i.DEPARTMENT_NAME, i.avg_total_units, i.stddev_total_units,
       CASE WHEN i.avg_total_units > o.overall_avg_total_units * 1.1 THEN 'HIGH_AVERAGE' WHEN i.avg_total_units < o.overall_avg_total_units * 0.9 THEN 'LOW_AVERAGE' ELSE 'AVERAGE'
       END AS average_category
FROM inner_cte i
CROSS JOIN overall_avg o;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| average of the total number of units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| standard deviation of the total number of units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| subjects offered by that department | `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE` |
| subjects with more than 0 total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| at least 1 enrolled student | `SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For each department,  
> provide the department name and calculate the average and standard deviation of the total number of units for subjects offered by that department,  
> considering only subjects with more than 0 total units and at least 1 enrolled student,  
> and restrict the results to the Mathematics department (Course 18).

```sql
SELECT sd.DEPARTMENT_NAME, AVG(sos.TOTAL_UNITS) AS avg_total_units, STDDEV(sos.TOTAL_UNITS) AS stddev_total_units
FROM SIS_DEPARTMENT sd
JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
WHERE sd.DEPARTMENT_CODE = '18'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
    AND sos.TOTAL_UNITS > 0
    AND sos.NUM_ENROLLED_STUDENTS >= 1
GROUP BY sd.DEPARTMENT_NAME;
```

---

## dw_49

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> what is the average, minimum, and maximum total units for subjects offered by that department,  
> considering only departments that have offered more than five subjects,  
> only including subjects offered by the School of Engineering,  
> and only for departments that are degree-granting and are not the Political Science department?  
> Also,  
> for each department, indicate whether the average total units is above 10 ('ABOVE_AVERAGE'), below 6 ('BELOW_AVERAGE'), or otherwise 'AVERAGE'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT scd.DEPARTMENT_NAME, STDDEV_SAMP(sos.TOTAL_UNITS) AS stddev_total_units
     FROM SIS_COURSE_DESCRIPTION scd
     JOIN SUBJECT_OFFERED_SUMMARY sos ON scd.COURSE = sos.COURSE_NUMBER
     WHERE sos.OFFER_SCHOOL_NAME = 'Engineering'
         AND scd.IS_DEGREE_GRANTING = 'Y'
         AND scd.DEPARTMENT_NAME <> 'Political Science'
     GROUP BY scd.DEPARTMENT_NAME
     HAVING COUNT(sos.SUBJECT_ID) > 5)
SELECT scd.DEPARTMENT_NAME, AVG(sos.TOTAL_UNITS) AS avg_total_units, MIN(sos.TOTAL_UNITS) AS min_total_units,
       MAX(sos.TOTAL_UNITS) AS max_total_units,
       CASE WHEN AVG(sos.TOTAL_UNITS) > 10 THEN 'ABOVE_AVERAGE' WHEN AVG(sos.TOTAL_UNITS) < 6 THEN 'BELOW_AVERAGE' ELSE 'AVERAGE'
       END AS avg_units_category
FROM SIS_COURSE_DESCRIPTION scd
JOIN SUBJECT_OFFERED_SUMMARY sos ON scd.COURSE = sos.COURSE_NUMBER
JOIN inner_cte ic ON scd.DEPARTMENT_NAME = ic.DEPARTMENT_NAME
WHERE sos.OFFER_SCHOOL_NAME = 'Engineering'
    AND scd.IS_DEGREE_GRANTING = 'Y'
    AND scd.DEPARTMENT_NAME <> 'Political Science'
GROUP BY scd.DEPARTMENT_NAME
HAVING COUNT(sos.SUBJECT_ID) > 5 ;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| average total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| minimum total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| maximum total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| subjects offered | `SUBJECT_OFFERED_SUMMARY.SUBJECT_ID` |
| School of Engineering | `SUBJECT_OFFERED_SUMMARY.OFFER_SCHOOL_NAME` |
| degree-granting | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| Political Science | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |

### Join keys

- `SIS_COURSE_DESCRIPTION.COURSE` = `SUBJECT_OFFERED_SUMMARY.COURSE_NUMBER`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"

### Sub-questions

#### 1.

> For each department,  
> what is the standard deviation of the total units for subjects offered by that department,  
> considering only departments that have offered more than five subjects,  
> only including subjects offered by the School of Engineering,  
> and only for departments that are degree-granting and are not the Political Science department?

```sql
SELECT scd.DEPARTMENT_NAME, STDDEV_SAMP(sos.TOTAL_UNITS) AS stddev_total_units
FROM SIS_COURSE_DESCRIPTION scd
JOIN SUBJECT_OFFERED_SUMMARY sos ON scd.COURSE = sos.COURSE_NUMBER
WHERE sos.OFFER_SCHOOL_NAME = 'Engineering'
    AND scd.IS_DEGREE_GRANTING = 'Y'
    AND scd.DEPARTMENT_NAME <> 'Political Science'
GROUP BY scd.DEPARTMENT_NAME
HAVING COUNT(sos.SUBJECT_ID) > 5 ;
```

---

## dw_50

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> How many subjects offered in 2021 that are not for graduate credit, are listed as undergraduate in the course catalog, are in the Mathematics department, and are also offered by the School of Science?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT COUNT(*) AS undergrad_subjects_2021
     FROM SUBJECT_OFFERED_SUMMARY s
     JOIN CIS_COURSE_CATALOG c ON s.HGN_CODE = c.HGN_CODE
     WHERE s.TERM_CODE LIKE '2021%'
         AND c.SCHOOL_WIDE_ELECTIVES = 'U'
         AND c.DEPARTMENT_NAME = 'Mathematics')
SELECT COUNT(*) AS undergrad_subjects_2021_science
FROM SUBJECT_OFFERED_SUMMARY s
JOIN CIS_COURSE_CATALOG c ON s.HGN_CODE = c.HGN_CODE
WHERE s.TERM_CODE LIKE '2021%'
    AND c.SCHOOL_WIDE_ELECTIVES = 'U'
    AND c.DEPARTMENT_NAME = 'Mathematics'
    AND s.OFFER_SCHOOL_NAME = 'Science';
```

### Tables

`SUBJECT_OFFERED_SUMMARY`, `CIS_COURSE_CATALOG`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects offered in 2021 | `SUBJECT_OFFERED_SUMMARY.TERM_CODE` |
| not for graduate credit | `CIS_COURSE_CATALOG.SCHOOL_WIDE_ELECTIVES` |
| undergraduate in the course catalog | `CIS_COURSE_CATALOG.SCHOOL_WIDE_ELECTIVES` |
| Mathematics department | `CIS_COURSE_CATALOG.DEPARTMENT_NAME` |
| offered by the School of Science | `SUBJECT_OFFERED_SUMMARY.OFFER_SCHOOL_NAME` |

### Join keys

- `CIS_COURSE_CATALOG.HGN_CODE` = `SUBJECT_OFFERED_SUMMARY.HGN_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Mathematics" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> How many subjects offered in 2021 that are not for graduate credit, are listed as undergraduate in the course catalog, and are in the Mathematics department?

```sql
SELECT COUNT(*) AS undergrad_subjects_2021
FROM SUBJECT_OFFERED_SUMMARY s
JOIN CIS_COURSE_CATALOG c ON s.HGN_CODE = c.HGN_CODE
WHERE s.TERM_CODE LIKE '2021%'
    AND c.SCHOOL_WIDE_ELECTIVES = 'U'
    AND c.DEPARTMENT_NAME = 'Mathematics';
```

---

## dw_51

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For students whose year is 'G' and whose department is degree-granting and is 'Political Science',  
> show their full name, email address, department name, subject code, and subject code description,  
> and for each department, also show the total number of such students in that department.  
> Only include students whose department code is '17'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t2.FULL_NAME, t2.EMAIL_ADDRESS, t2.DEPARTMENT_NAME, t0.SUBJECT_CODE, t0.SUBJECT_CODE_DESC
     FROM SIS_SUBJECT_CODE t0
     JOIN SIS_DEPARTMENT t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT_CODE
     JOIN MIT_STUDENT_DIRECTORY t2 ON t1.DEPARTMENT_CODE = t2.DEPARTMENT
     WHERE t2.STUDENT_YEAR = 'G'
         AND t1.IS_DEGREE_GRANTING = 'Y'
         AND t1.DEPARTMENT_NAME = 'Political Science'
         AND t1.DEPARTMENT_CODE = '17')
SELECT inner_cte.FULL_NAME, inner_cte.EMAIL_ADDRESS, inner_cte.DEPARTMENT_NAME, inner_cte.SUBJECT_CODE,
       inner_cte.SUBJECT_CODE_DESC, COUNT(*) OVER (PARTITION BY inner_cte.DEPARTMENT_NAME) AS total_students_in_department
FROM inner_cte;
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_DEPARTMENT`, `MIT_STUDENT_DIRECTORY`

### Column mapping

| Phrase | Columns |
|---|---|
| full name | `MIT_STUDENT_DIRECTORY.FULL_NAME` |
| email address | `MIT_STUDENT_DIRECTORY.EMAIL_ADDRESS` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`MIT_STUDENT_DIRECTORY.DEPARTMENT` |
| subject code | `SIS_SUBJECT_CODE.SUBJECT_CODE` |
| subject code description | `SIS_SUBJECT_CODE.SUBJECT_CODE_DESC` |
| students whose year is 'G' | `MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |
| degree-granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Political Science | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department code is '17' | `SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`
- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_CODE = '17'"

### Sub-questions

#### 1.

> For students whose year is 'G' and whose department is degree-granting and is 'Political Science',  
> show their full name, email address, department name, and assign row numbers within a window of 2 preceding and 1 following rows ordered by full name,  
> including the subject code and subject code description for each student's department,  
> and only include students whose department code is '17'.

```sql
SELECT t2.FULL_NAME, t2.EMAIL_ADDRESS, t2.DEPARTMENT_NAME, t0.SUBJECT_CODE, t0.SUBJECT_CODE_DESC,
       ROW_NUMBER() OVER (
                          ORDER BY t2.FULL_NAME ROWS BETWEEN 2 PRECEDING AND 1 FOLLOWING) AS window_column
FROM SIS_SUBJECT_CODE t0
JOIN SIS_DEPARTMENT t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT_CODE
JOIN MIT_STUDENT_DIRECTORY t2 ON t1.DEPARTMENT_CODE = t2.DEPARTMENT
WHERE t2.STUDENT_YEAR = 'G'
    AND t1.IS_DEGREE_GRANTING = 'Y'
    AND t1.DEPARTMENT_NAME = 'Political Science'
    AND t1.DEPARTMENT_CODE = '17'
```

---

## dw_52

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> list the academic year description, the range, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the total units offered per academic term in that year for the Mathematics department (Course 18), and classify each year as 'HIGH_VARIABILITY' if the standard deviation (using STDDEV only and never STDDEV_POP) is at least 20% greater than the average standard deviation (using STDDEV only and never STDDEV_POP) across all years, 'LOW_VARIABILITY' if it is at least 20% less, or 'AVERAGE' otherwise.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at.ACADEMIC_YEAR_DESC, at.TERM_CODE, SUM(ss.TOTAL_UNITS) AS total_units_per_term
     FROM ACADEMIC_TERMS AT
     JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
     WHERE ss.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY at.ACADEMIC_YEAR_DESC, at.TERM_CODE),
     year_stats AS
    (SELECT ACADEMIC_YEAR_DESC, MAX(total_units_per_term) - MIN(total_units_per_term) AS units_range,
            VARIANCE(total_units_per_term) AS units_variance, STDDEV(total_units_per_term) AS units_stddev
     FROM inner_cte
     GROUP BY ACADEMIC_YEAR_DESC)
SELECT ys.ACADEMIC_YEAR_DESC, ys.units_range, ys.units_variance, ys.units_stddev,
       CASE WHEN ys.units_stddev > avg_stats.avg_stddev * 1.2 THEN 'HIGH_VARIABILITY' WHEN ys.units_stddev < avg_stats.avg_stddev * 0.8 THEN 'LOW_VARIABILITY' ELSE 'AVERAGE'
       END AS variability_category
FROM year_stats ys
CROSS JOIN
    (SELECT AVG(units_stddev) AS avg_stddev
     FROM year_stats) avg_stats
ORDER BY ys.ACADEMIC_YEAR_DESC;
```

### Tables

`ACADEMIC_TERMS`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| academic year description | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| total units offered | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| academic term | `ACADEMIC_TERMS.TERM_CODE` |
| Mathematics department | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the range, variance, and standard deviation of the total units offered per academic term in that year for the Mathematics department (Course 18)?

```sql
WITH term_units AS
    (SELECT at.ACADEMIC_YEAR_DESC, at.TERM_CODE, SUM(ss.TOTAL_UNITS) AS total_units_per_term
     FROM ACADEMIC_TERMS AT
     JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
     WHERE ss.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY at.ACADEMIC_YEAR_DESC, at.TERM_CODE)
SELECT ACADEMIC_YEAR_DESC, MAX(total_units_per_term) - MIN(total_units_per_term) AS units_range,
       VARIANCE(total_units_per_term) AS units_variance, STDDEV(total_units_per_term) AS units_stddev
FROM term_units
GROUP BY ACADEMIC_YEAR_DESC
ORDER BY ACADEMIC_YEAR_DESC ;
```

---

## dw_53

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department,  
> what is the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the number of enrolled students in undergraduate subjects offered by that department,  
> and which departments have an average enrollment greater than the overall average for all degree-granting departments?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrollment,
            VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrollment_variance, STDDEV(tso.NUM_ENROLLED_STUDENTS) AS enrollment_stddev
     FROM TIP_SUBJECT_OFFERED tso
     JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
     JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND scd.COURSE_LEVEL = 'U'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT DEPARTMENT_NAME, avg_enrollment, enrollment_variance, enrollment_stddev
FROM inner_cte
WHERE avg_enrollment >
        (SELECT AVG(avg_enrollment)
         FROM inner_cte)
ORDER BY enrollment_variance DESC;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_COURSE_DESCRIPTION`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| average of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| variance of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| standard deviation of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| undergraduate subjects | `SIS_COURSE_DESCRIPTION.COURSE_LEVEL` |
| offered by that department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`SIS_COURSE_DESCRIPTION.DEPARTMENT` |
| average enrollment greater than the overall average | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> what is the average, variance, and standard deviation of the number of enrolled students in undergraduate subjects offered by that department,  
> considering only departments that are degree granting and only including the Mathematics department (Course 18)?

```sql
SELECT sd.DEPARTMENT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrollment,
       VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrollment_variance, STDDEV(tso.NUM_ENROLLED_STUDENTS) AS enrollment_stddev
FROM TIP_SUBJECT_OFFERED tso
JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND scd.COURSE_LEVEL = 'U'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
GROUP BY sd.DEPARTMENT_NAME
ORDER BY enrollment_variance DESC;
```

---

## dw_54

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the variance and standard deviation (using STDDEV only and never STDDEV_POP) of the total units of all subjects offered in that year,  
> considering only subjects that are offered in the current term and are from the Mathematics department (Course 18)?  
> Additionally,  
> for each department,  
> show the same statistics,  
> and for each academic year and department, include a grand total for all subjects in the format of (academic year, department, null, total units statistics).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT a.ACADEMIC_YEAR, c.DEPARTMENT_NAME, c.TOTAL_UNITS
     FROM COURSE_CATALOG_SUBJECT_OFFERED c
     JOIN ACADEMIC_TERMS_ALL a ON c.TERM_CODE = a.TERM_CODE
     JOIN ACADEMIC_TERM_PARAMETER p ON a.TERM_CODE = p.TERM_CODE
     WHERE c.IS_OFFERED_THIS_YEAR = 'Y'
         AND p.IS_CURRENT_TERM = 'Y'
         AND c.DEPARTMENT_NAME = 'Mathematics'),
     RollupResults AS
    (SELECT ACADEMIC_YEAR, DEPARTMENT_NAME, VARIANCE(TOTAL_UNITS) AS total_units_variance,
            STDDEV(TOTAL_UNITS) AS total_units_stddev
     FROM inner_cte
     GROUP BY ACADEMIC_YEAR, DEPARTMENT_NAME WITH ROLLUP
     HAVING COUNT(*) > 0)
SELECT rr.ACADEMIC_YEAR, rr.DEPARTMENT_NAME, rr.total_units_variance, rr.total_units_stddev
FROM RollupResults rr
ORDER BY rr.ACADEMIC_YEAR, rr.DEPARTMENT_NAME
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS_ALL`, `ACADEMIC_TERM_PARAMETER`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| variance of total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| standard deviation of total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects offered in the current term | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_THIS_YEAR`<br>`ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `ACADEMIC_TERM_PARAMETER.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the variance and standard deviation of the total units of all subjects offered in that year,  
> considering only subjects that are offered in the current term and are from the Mathematics department (Course 18)?

```sql
SELECT a.ACADEMIC_YEAR, VARIANCE(c.TOTAL_UNITS) AS total_units_variance, STDDEV(c.TOTAL_UNITS) AS total_units_stddev
FROM COURSE_CATALOG_SUBJECT_OFFERED c
JOIN ACADEMIC_TERMS_ALL a ON c.TERM_CODE = a.TERM_CODE
JOIN ACADEMIC_TERM_PARAMETER p ON a.TERM_CODE = p.TERM_CODE
WHERE c.IS_OFFERED_THIS_YEAR = 'Y'
    AND p.IS_CURRENT_TERM = 'Y'
    AND c.DEPARTMENT_NAME = 'Mathematics'
GROUP BY a.ACADEMIC_YEAR
ORDER BY total_units_variance DESC;
```

---

## dw_55

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> provide the academic year, the academic year description, the average and standard deviation (using STDDEV only and never STDDEV_POP) of the total units for subjects that are offered in the fall term, have a material status of 'U' in the library reserve, and are offered by the Mathematics department (Course 18).  
> Additionally, indicate whether the average total units for that year is at least 10% greater than the overall average (label as 'HIGH_AVERAGE'), at least 10% less than the overall average (label as 'LOW_AVERAGE'), or otherwise 'AVERAGE'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, AVG(ccso.TOTAL_UNITS) AS avg_total_units,
            STDDEV(ccso.TOTAL_UNITS) AS stddev_total_units
     FROM LIBRARY_RESERVE_MATRL_DETAIL lrm
     JOIN ACADEMIC_TERMS AT ON lrm.TERM_CODE = at.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
     WHERE lrm.LIBRARY_MATERIAL_STATUS_KEY = 'U'
         AND ccso.DEPARTMENT_NAME = 'Mathematics'
         AND ccso.IS_OFFERED_FALL_TERM = 'Y'
     GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC)
SELECT icte.ACADEMIC_YEAR, icte.ACADEMIC_YEAR_DESC, icte.avg_total_units, icte.stddev_total_units,
       CASE WHEN icte.avg_total_units > overall.overall_avg * 1.1 THEN 'HIGH_AVERAGE' WHEN icte.avg_total_units < overall.overall_avg * 0.9 THEN 'LOW_AVERAGE' ELSE 'AVERAGE'
       END AS average_category
FROM inner_cte icte
CROSS JOIN
    (SELECT AVG(ccso.TOTAL_UNITS) AS overall_avg
     FROM LIBRARY_RESERVE_MATRL_DETAIL lrm
     JOIN ACADEMIC_TERMS AT ON lrm.TERM_CODE = at.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
     WHERE lrm.LIBRARY_MATERIAL_STATUS_KEY = 'U'
         AND ccso.DEPARTMENT_NAME = 'Mathematics'
         AND ccso.IS_OFFERED_FALL_TERM = 'Y') overall
ORDER BY icte.ACADEMIC_YEAR;
```

### Tables

`LIBRARY_RESERVE_MATRL_DETAIL`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| average of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| standard deviation of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| fall term | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM` |
| material status of 'U' in the library reserve | `LIBRARY_RESERVE_MATRL_DETAIL.LIBRARY_MATERIAL_STATUS_KEY` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `LIBRARY_RESERVE_MATRL_DETAIL.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year, give the academic year, the academic year description and find the average and standard deviation of the total units for subjects that are offered in the fall term, have a material status of 'U' in the library reserve, and are offered by the Mathematics department (Course 18).

```sql
SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, AVG(ccso.TOTAL_UNITS) AS avg_total_units,
       STDDEV(ccso.TOTAL_UNITS) AS stddev_total_units
FROM LIBRARY_RESERVE_MATRL_DETAIL lrm
JOIN ACADEMIC_TERMS AT ON lrm.TERM_CODE = at.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
WHERE lrm.LIBRARY_MATERIAL_STATUS_KEY = 'U'
    AND ccso.DEPARTMENT_NAME = 'Mathematics'
    AND ccso.IS_OFFERED_FALL_TERM = 'Y'
GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC
ORDER BY at.ACADEMIC_YEAR
```

---

## dw_56

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For subjects offered in the academic year 2024 with a total of 12 units in the Mathematics department,  
> show the subject code, subject number, subject title, department name, term description, the rank of each subject within its department ordered by subject code,  
> as well as the school name and the total number of subjects in the department for that term.  
> Do not repeat the term if it is the same as the previous row.  
> Sort the table by term and department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.SUBJECT_CODE, t0.SUBJECT_NUMBER, t0.SUBJECT_TITLE, t0.DEPARTMENT_NAME, t1.TERM_DESCRIPTION,
            RANK() OVER (PARTITION BY t0.DEPARTMENT_NAME
                         ORDER BY t0.SUBJECT_CODE) AS window_column, t0.TERM_CODE
     FROM COURSE_CATALOG_SUBJECT_OFFERED t0
     JOIN ACADEMIC_TERMS t1 ON t0.EFFECTIVE_TERM_CODE = t1.TERM_CODE
     JOIN SUBJECT_SUMMARY t2 ON t1.TERM_CODE = t2.TERM_CODE
     WHERE t0.ACADEMIC_YEAR = 2024
         AND t0.TOTAL_UNITS = 12
         AND t0.DEPARTMENT_NAME = 'Mathematics')
SELECT CASE
           WHEN LAG(inner_cte.TERM_DESCRIPTION) OVER (
                                                      ORDER BY inner_cte.TERM_DESCRIPTION,
                                                      inner_cte.DEPARTMENT_NAME) = inner_cte.TERM_DESCRIPTION THEN NULL ELSE inner_cte.TERM_DESCRIPTION
       END AS term_description, inner_cte.DEPARTMENT_NAME, inner_cte.SUBJECT_CODE, inner_cte.SUBJECT_NUMBER,
       inner_cte.SUBJECT_TITLE, inner_cte.window_column AS subject_rank_in_dept, sd.SCHOOL_NAME,
       dept_stats.subject_count_in_dept
FROM inner_cte
LEFT JOIN SUBJECT_SUMMARY ss ON inner_cte.TERM_CODE = ss.TERM_CODE
AND inner_cte.SUBJECT_CODE = ss.DEPARTMENT_CODE
LEFT JOIN SIS_DEPARTMENT sd ON inner_cte.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
LEFT JOIN
    (SELECT t0.TERM_CODE, t0.DEPARTMENT_NAME, COUNT(*) AS subject_count_in_dept
     FROM COURSE_CATALOG_SUBJECT_OFFERED t0
     WHERE t0.ACADEMIC_YEAR = 2024
         AND t0.TOTAL_UNITS = 12
         AND t0.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY t0.TERM_CODE, t0.DEPARTMENT_NAME) dept_stats ON inner_cte.TERM_CODE = dept_stats.TERM_CODE
AND inner_cte.DEPARTMENT_NAME = dept_stats.DEPARTMENT_NAME
ORDER BY inner_cte.TERM_DESCRIPTION, inner_cte.DEPARTMENT_NAME, inner_cte.SUBJECT_CODE;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE`<br>`COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_NUMBER`<br>`COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| subject code | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` |
| subject number | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_NUMBER` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| department name | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| academic year 2024 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| 12 units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| term description | `ACADEMIC_TERMS.TERM_DESCRIPTION` |
| rank of each subject within its department ordered by subject code | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE`<br>`COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| total number of subjects in the department for that term | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME`<br>`COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For subjects offered in the academic year 2024 with a total of 12 units in the Mathematics department,  
> show the subject code, subject number, subject title, department name, term description, and the rank of each subject within its department ordered by subject code.

```sql
SELECT t0.SUBJECT_CODE, t0.SUBJECT_NUMBER, t0.SUBJECT_TITLE, t0.DEPARTMENT_NAME, t1.TERM_DESCRIPTION,
       RANK() OVER (PARTITION BY t0.DEPARTMENT_NAME
                    ORDER BY t0.SUBJECT_CODE) AS window_column
FROM COURSE_CATALOG_SUBJECT_OFFERED t0
JOIN ACADEMIC_TERMS t1 ON t0.EFFECTIVE_TERM_CODE = t1.TERM_CODE
JOIN SUBJECT_SUMMARY t2 ON t1.TERM_CODE = t2.TERM_CODE
WHERE t0.ACADEMIC_YEAR = 2024
    AND t0.TOTAL_UNITS = 12
    AND t0.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_57

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> what is the minimum academic year and the sum of total units for subjects that are offered in the fall term and have library reserve material details with material status 'U'?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT MIN(at.ACADEMIC_YEAR) AS min_academic_year, SUM(ccso.TOTAL_UNITS) AS sum_total_units, ccso.DEPARTMENT_NAME
     FROM LIBRARY_RESERVE_MATRL_DETAIL lrd
     JOIN ACADEMIC_TERMS AT ON lrd.TERM_CODE = at.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.TERM_CODE
     AND lrd.SUBJECT_ID = ccso.SUBJECT_ID
     WHERE lrd.LIBRARY_MATERIAL_STATUS_KEY = 'U'
         AND ccso.IS_OFFERED_FALL_TERM = 'Y'
     GROUP BY ccso.DEPARTMENT_NAME)
SELECT DEPARTMENT_NAME, min_academic_year, sum_total_units
FROM inner_cte;
```

### Tables

`LIBRARY_RESERVE_MATRL_DETAIL`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| minimum academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| sum of total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| fall term | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM` |
| library reserve material details | `LIBRARY_RESERVE_MATRL_DETAIL.LIBRARY_MATERIAL_STATUS_KEY` |
| material status 'U' | `LIBRARY_RESERVE_MATRL_DETAIL.LIBRARY_MATERIAL_STATUS_KEY` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `LIBRARY_RESERVE_MATRL_DETAIL.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> What is the minimum academic year and the sum of total units for subjects that are offered in the fall term and belong to the Mathematics department,  
> considering only library reserve material details with material status 'U'?

```sql
SELECT MIN(at.ACADEMIC_YEAR) AS min_academic_year, SUM(ccso.TOTAL_UNITS) AS sum_total_units
FROM LIBRARY_RESERVE_MATRL_DETAIL lrd
JOIN ACADEMIC_TERMS AT ON lrd.TERM_CODE = at.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.TERM_CODE
AND lrd.SUBJECT_ID = ccso.SUBJECT_ID
WHERE lrd.LIBRARY_MATERIAL_STATUS_KEY = 'U'
    AND ccso.IS_OFFERED_FALL_TERM = 'Y'
    AND ccso.DEPARTMENT_NAME = 'Mathematics';
```

---

## dw_58

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department that grants degrees (excluding Chemistry and Biology),  
> what is the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the number of enrolled students in subjects offered by that department,  
> along with the department's full name, the school name, and the number of unique subjects offered by the department,  
> considering only departments that offer more than 5 unique subjects?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_CODE, sd.DEPARTMENT_FULL_NAME, sd.SCHOOL_NAME,
            AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrolled_students, VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS var_enrolled_students,
            STDDEV(tso.NUM_ENROLLED_STUDENTS) AS stddev_enrolled_students
     FROM SIS_DEPARTMENT sd
     JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE NOT IN ('5', '7')
     GROUP BY sd.DEPARTMENT_CODE, sd.DEPARTMENT_FULL_NAME, sd.SCHOOL_NAME)
SELECT ic.DEPARTMENT_CODE, ic.DEPARTMENT_FULL_NAME, ic.SCHOOL_NAME, ic.avg_enrolled_students, ic.var_enrolled_students,
       ic.stddev_enrolled_students, subj_counts.num_unique_subjects
FROM inner_cte ic
JOIN
    (SELECT sd.DEPARTMENT_CODE, COUNT(DISTINCT tso.SUBJECT_ID) AS num_unique_subjects
     FROM SIS_DEPARTMENT sd
     JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE NOT IN ('5', '7')
     GROUP BY sd.DEPARTMENT_CODE) subj_counts ON ic.DEPARTMENT_CODE = subj_counts.DEPARTMENT_CODE
WHERE subj_counts.num_unique_subjects > 5;
```

### Tables

`SIS_DEPARTMENT`, `TIP_SUBJECT_OFFERED`, `STUDENT_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| department that grants degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| excluding Chemistry and Biology | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| average of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| variance of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| standard deviation of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| department's full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| number of unique subjects offered by the department | `TIP_SUBJECT_OFFERED.SUBJECT_ID` |
| departments that offer more than 5 unique subjects | `TIP_SUBJECT_OFFERED.SUBJECT_ID` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `STUDENT_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "exclude organizations '101' and '103'" is predicated by "TABLE.ORGANIZATION_ID NOT IN ('101', '103')"
- "Chemistry" is predicated by "TABLE.DEPARTMENT_CODE = '5'"
- "Biology" is predicated by "TABLE.DEPARTMENT_CODE = '7'"

### Sub-questions

#### 1.

> For each department,  
> what is the average, variance, and standard deviation of the number of enrolled students in subjects offered by that department,  
> along with the department's full name and the school name,  
> considering only departments that grant degrees and excluding the Chemistry and Biology departments?

```sql
SELECT sd.DEPARTMENT_CODE, sd.DEPARTMENT_FULL_NAME, sd.SCHOOL_NAME,
       AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrolled_students, VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS var_enrolled_students,
       STDDEV(tso.NUM_ENROLLED_STUDENTS) AS stddev_enrolled_students
FROM SIS_DEPARTMENT sd
JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_CODE NOT IN ('5', '7')
GROUP BY sd.DEPARTMENT_CODE, sd.DEPARTMENT_FULL_NAME, sd.SCHOOL_NAME
```

---

## dw_59

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each floor in the Stata building (building 32),  
> what is the largest room square footage and the name of the building room with that largest square footage, for rooms loaded into the warehouse on 19-DEC-24, with a largest room square footage greater than 100, and also display the total number of rooms on that floor that meet these criteria?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sf.FLOOR_NAME, sd.BUILDING_ROOM_NAME, sd.ROOM_SQUARE_FOOTAGE, sd.FLOOR_KEY
     FROM SPACE_DETAIL sd
     JOIN SPACE_FLOOR sf ON sd.FLOOR_KEY = sf.FLOOR_KEY
     WHERE sd.BUILDING_KEY = 32
         AND sd.WAREHOUSE_LOAD_DATE = '19-DEC-24'
         AND sd.ROOM_SQUARE_FOOTAGE > 100
         AND sd.ROOM_SQUARE_FOOTAGE =
             (SELECT MAX(sd2.ROOM_SQUARE_FOOTAGE)
              FROM SPACE_DETAIL sd2
              WHERE sd2.BUILDING_KEY = 32
                  AND sd2.FLOOR_KEY = sd.FLOOR_KEY
                  AND sd2.WAREHOUSE_LOAD_DATE = '19-DEC-24'))
SELECT ic.FLOOR_NAME, ic.BUILDING_ROOM_NAME, ic.ROOM_SQUARE_FOOTAGE, cnt.Total_Rooms_On_Floor
FROM inner_cte ic
JOIN
    (SELECT sd.FLOOR_KEY, COUNT(*) AS Total_Rooms_On_Floor
     FROM SPACE_DETAIL sd
     WHERE sd.BUILDING_KEY = 32
         AND sd.WAREHOUSE_LOAD_DATE = '19-DEC-24'
         AND sd.ROOM_SQUARE_FOOTAGE > 100
     GROUP BY sd.FLOOR_KEY) cnt ON ic.FLOOR_KEY = cnt.FLOOR_KEY
ORDER BY ic.FLOOR_NAME;
```

### Tables

`SPACE_DETAIL`, `SPACE_FLOOR`

### Column mapping

| Phrase | Columns |
|---|---|
| floor | `SPACE_FLOOR.FLOOR_NAME` |
| Stata building | `SPACE_DETAIL.BUILDING_KEY` |
| building 32 | `SPACE_DETAIL.BUILDING_KEY` |
| largest room square footage | `SPACE_DETAIL.ROOM_SQUARE_FOOTAGE` |
| name of the building room | `SPACE_DETAIL.BUILDING_ROOM_NAME` |
| rooms loaded into the warehouse on 19-DEC-24 | `SPACE_DETAIL.WAREHOUSE_LOAD_DATE` |
| largest room square footage greater than 100 | `SPACE_DETAIL.ROOM_SQUARE_FOOTAGE` |
| total number of rooms on that floor | `SPACE_DETAIL.FLOOR_KEY` |

### Join keys

- `SPACE_DETAIL.FLOOR_KEY` = `SPACE_FLOOR.FLOOR_KEY`

### Domain knowledge

- "Stata building" is predicated by "TABLE.BUILDING_NAME = 'Ray and Maria Stata Center'"
- "Stata building" is predicated by "TABLE.BUILDING_KEY = '32'"

### Sub-questions

#### 1.

> For each floor,  
> what is the largest room square footage and the name of the building room with that largest square footage, for rooms loaded into the warehouse on 19-DEC-24, with a largest room square footage greater than 100,  
> and only for rooms in the Stata building (building 32)?

```sql
SELECT sf.FLOOR_NAME, sd.BUILDING_ROOM_NAME, sd.ROOM_SQUARE_FOOTAGE
FROM SPACE_DETAIL sd
JOIN SPACE_FLOOR sf ON sd.FLOOR_KEY = sf.FLOOR_KEY
WHERE sd.BUILDING_KEY = 32
    AND sd.WAREHOUSE_LOAD_DATE = '19-DEC-24'
    AND sd.ROOM_SQUARE_FOOTAGE > 100
    AND sd.ROOM_SQUARE_FOOTAGE =
        (SELECT MAX(sd2.ROOM_SQUARE_FOOTAGE)
         FROM SPACE_DETAIL sd2
         WHERE sd2.BUILDING_KEY = 32
             AND sd2.FLOOR_KEY = sd.FLOOR_KEY
             AND sd2.WAREHOUSE_LOAD_DATE = '19-DEC-24')
ORDER BY sf.FLOOR_NAME;
```

---

## dw_60

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> provide the school's full name and, among its degree-granting departments (excluding the Biology department), report the maximum and minimum variance of CIP program codes among their degree-granting courses.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_FULL_NAME, sd.SCHOOL_NAME, MAX(scd.CIP_PROGRAM_CODE) - MIN(scd.CIP_PROGRAM_CODE) AS cip_code_range,
            VARIANCE(scd.CIP_PROGRAM_CODE) AS cip_code_variance
     FROM SIS_DEPARTMENT sd
     JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND scd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '7'
     GROUP BY sd.DEPARTMENT_FULL_NAME, sd.SCHOOL_NAME)
SELECT SCHOOL_NAME, MAX(cip_code_variance) AS max_cip_code_variance,
       MIN(cip_code_variance) AS min_cip_code_variance
FROM inner_cte
GROUP BY SCHOOL_NAME;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| school's full name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| degree-granting departments | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Biology department | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| CIP program codes | `SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE` |
| degree-granting courses | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "biology department" is predicated by "LOWER(TABLE.DLC_NAME) = LOWER('Biology')"
- "Biology" is predicated by "TABLE.DEPARTMENT_CODE = '7'"

### Sub-questions

#### 1.

> For each department,  
> provide the department's full name and calculate the range and variance of CIP program codes among its courses,  
> considering only departments that grant degrees and courses that are degree-granting,  
> but exclude the Biology department (Course 7) from the results.

```sql
SELECT sd.DEPARTMENT_FULL_NAME, MAX(scd.CIP_PROGRAM_CODE) - MIN(scd.CIP_PROGRAM_CODE) AS cip_code_range,
       VARIANCE(scd.CIP_PROGRAM_CODE) AS cip_code_variance
FROM SIS_DEPARTMENT sd
JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND scd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_CODE <> '7'
GROUP BY sd.DEPARTMENT_FULL_NAME;
```

---

## dw_61

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> list the department name, the average and variance of the number of enrolled students in subjects offered by that department (considering only subjects with more than 0 enrolled students and courses that are degree-granting,  
> and excluding 'Political Science' (Course 17)),  
> but only include those departments where the average enrollment is greater than the overall average enrollment across all such departments.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrollment,
            VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrollment_variance
     FROM TIP_SUBJECT_OFFERED tso
     JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
     JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
     WHERE tso.NUM_ENROLLED_STUDENTS > 0
         AND scd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '17'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT ic.DEPARTMENT_NAME, ic.avg_enrollment, ic.enrollment_variance
FROM inner_cte ic
JOIN
    (SELECT AVG(avg_enrollment) AS overall_avg_enrollment
     FROM inner_cte) oa ON ic.avg_enrollment > oa.overall_avg_enrollment
ORDER BY ic.enrollment_variance DESC;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_COURSE_DESCRIPTION`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subjects offered by that department | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS`<br>`TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |
| subjects with more than 0 enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| courses that are degree-granting | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| Political Science (Course 17) | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| average enrollment | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| variance of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Course 17" is predicated by "TABLE.DEPARTMENT_CODE = '17'"

### Sub-questions

#### 1.

> For each department,  
> what is the average and variance of the number of enrolled students in subjects offered by that department,  
> considering only subjects with more than 0 enrolled students and courses that are degree-granting,  
> and only include departments that are not 'Political Science' (Course 17)?

```sql
SELECT sd.DEPARTMENT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrollment,
       VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrollment_variance
FROM TIP_SUBJECT_OFFERED tso
JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
WHERE tso.NUM_ENROLLED_STUDENTS > 0
    AND scd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_CODE <> '17'
GROUP BY sd.DEPARTMENT_NAME
ORDER BY enrollment_variance DESC;
```

---

## dw_62

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department in the Mathematics school,  
> what is the highest number of enrolled students in any subject offered in the term '2014FA' with more than 5 enrolled students?  
> Show the department name and the highest number of enrolled students.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t1.SUBJECT_CODE, t1.SUBJECT_CODE_DESC, t1.DEPARTMENT_NAME, t1.SCHOOL_NAME, t2.SUBJECT_TITLE,
            t2.NUM_ENROLLED_STUDENTS,
            ROW_NUMBER() OVER (PARTITION BY t1.DEPARTMENT_NAME
                               ORDER BY t1.SUBJECT_CODE) AS window_column
     FROM SIS_SUBJECT_CODE t1
     JOIN LIBRARY_SUBJECT_OFFERED t2 ON t1.COURSE_NUMBER = t2.COURSE_NUMBER
     WHERE t2.TERM_CODE = '2014FA'
         AND t2.NUM_ENROLLED_STUDENTS > 5
         AND t1.DEPARTMENT_NAME = 'Mathematics'
         AND t1.DEPARTMENT_NAME = 'Mathematics')
SELECT DEPARTMENT_NAME, MAX(NUM_ENROLLED_STUDENTS) AS highest_enrollment
FROM inner_cte
GROUP BY DEPARTMENT_NAME;
```

### Tables

`SIS_SUBJECT_CODE`, `LIBRARY_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_SUBJECT_CODE.DEPARTMENT_NAME` |
| Mathematics school | `SIS_SUBJECT_CODE.SCHOOL_NAME` |
| number of enrolled students | `LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subject | `LIBRARY_SUBJECT_OFFERED.SUBJECT_TITLE` |
| term '2014FA' | `LIBRARY_SUBJECT_OFFERED.TERM_CODE` |

### Join keys

- `LIBRARY_SUBJECT_OFFERED.COURSE_NUMBER` = `SIS_SUBJECT_CODE.COURSE_NUMBER`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For subjects offered in the term '2014FA' with more than 5 enrolled students in the Mathematics department (Course 18),  
> show the subject code, subject code description, department name, school name, subject title, number of enrolled students, and assign row numbers within each department name group ordered by subject code.

```sql
SELECT t1.SUBJECT_CODE, t1.SUBJECT_CODE_DESC, t1.DEPARTMENT_NAME, t1.SCHOOL_NAME, t2.SUBJECT_TITLE,
       t2.NUM_ENROLLED_STUDENTS,
       ROW_NUMBER() OVER (PARTITION BY t1.DEPARTMENT_NAME
                          ORDER BY t1.SUBJECT_CODE) AS window_column
FROM SIS_SUBJECT_CODE t1
JOIN LIBRARY_SUBJECT_OFFERED t2 ON t1.COURSE_NUMBER = t2.COURSE_NUMBER
WHERE t2.TERM_CODE = '2014FA'
    AND t2.NUM_ENROLLED_STUDENTS > 5
    AND t1.DEPARTMENT_NAME = 'Mathematics'
    AND t1.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_63

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic building at MIT, give the building name and the highest average area of rooms located on floors with an access level of 2,  
> grouped by floor.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fb.BUILDING_NAME, ff.FLOOR, AVG(fr.AREA) AS avg_room_area
     FROM FCLT_ROOMS fr
     JOIN FCLT_FLOOR ff ON fr.FCLT_BUILDING_KEY = ff.FCLT_BUILDING_KEY
     AND fr.FLOOR = ff.FLOOR
     JOIN FCLT_BUILDING fb ON fr.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
     WHERE ff.ACCESS_LEVEL = 2
         AND fb.BUILDING_TYPE = 'ACADEMIC'
         AND fb.SITE = 'MIT'
     GROUP BY fb.BUILDING_NAME, ff.FLOOR)
SELECT BUILDING_NAME, MAX(avg_room_area) AS highest_avg_room_area
FROM inner_cte
GROUP BY BUILDING_NAME
ORDER BY BUILDING_NAME;
```

### Tables

`FCLT_ROOMS`, `FCLT_FLOOR`, `FCLT_BUILDING`

### Column mapping

| Phrase | Columns |
|---|---|
| academic building | `FCLT_BUILDING.BUILDING_TYPE`<br>`FCLT_BUILDING.SITE` |
| building name | `FCLT_BUILDING.BUILDING_NAME` |
| area of rooms | `FCLT_ROOMS.AREA` |
| floors | `FCLT_FLOOR.FLOOR` |
| access level of 2 | `FCLT_FLOOR.ACCESS_LEVEL` |

### Join keys

- `FCLT_FLOOR.FCLT_BUILDING_KEY` = `FCLT_ROOMS.FCLT_BUILDING_KEY`
- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_FLOOR.FCLT_BUILDING_KEY`

### Domain knowledge

- "academic building" is predicated by "TABLE.BUILDING_TYPE = 'ACADEMIC'"
- "buildings at MIT" is predicated by "TABLE.SITE = 'MIT'"
- "buildings at MIT" is predicated by "TABLE.SITE = 'MIT'"

### Sub-questions

#### 1.

> For each academic building at MIT, give the building name and calculate the average and variance of the area of rooms located on floors with an access level of 2.

```sql
SELECT fb.BUILDING_NAME, AVG(fr.AREA) AS avg_room_area, VARIANCE(fr.AREA) AS var_room_area
FROM FCLT_ROOMS fr
JOIN FCLT_FLOOR ff ON fr.FCLT_BUILDING_KEY = ff.FCLT_BUILDING_KEY
AND fr.FLOOR = ff.FLOOR
JOIN FCLT_BUILDING fb ON fr.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
WHERE ff.ACCESS_LEVEL = 2
    AND fb.BUILDING_TYPE = 'ACADEMIC'
    AND fb.SITE = 'MIT'
GROUP BY fb.BUILDING_NAME
ORDER BY fb.BUILDING_NAME
```

---

## dw_64

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the range, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the number of enrolled students per subject offered by that department (considering only subjects with at least one enrolled student and departments that grant degrees),  
> as well as the school name and department phone number.  
> Only include the Mathematics department (Course 18).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, MAX(tso.NUM_ENROLLED_STUDENTS) - MIN(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_range,
            VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_variance, STDDEV(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_stddev
     FROM TIP_SUBJECT_OFFERED tso
     JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
     WHERE tso.NUM_ENROLLED_STUDENTS >= 1
         AND sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.enrolled_students_range, inner_cte.enrolled_students_variance,
       inner_cte.enrolled_students_stddev, sd.SCHOOL_NAME, ad.DEPARTMENT_PHONE_NUMBER
FROM inner_cte
LEFT JOIN SIS_DEPARTMENT sd ON inner_cte.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
LEFT JOIN SIS_ADMIN_DEPARTMENT ad ON sd.DEPARTMENT_CODE = ad.SIS_ADMIN_DEPARTMENT_CODE ;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_COURSE_DESCRIPTION`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| range of enrolled students per subject | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| variance of enrolled students per subject | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| standard deviation of enrolled students per subject | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subjects with at least one enrolled student | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| departments that grant degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| department phone number | `SIS_ADMIN_DEPARTMENT.DEPARTMENT_PHONE_NUMBER` |
| Mathematics department (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department, give the department name and provide the range, variance, and standard deviation of the number of enrolled students per subject offered by that department,  
> considering only subjects with at least one enrolled student and departments that grant degrees,  
> but only include the Mathematics department (Course 18).

```sql
SELECT sd.DEPARTMENT_NAME, MAX(tso.NUM_ENROLLED_STUDENTS) - MIN(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_range,
       VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_variance, STDDEV(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_stddev
FROM TIP_SUBJECT_OFFERED tso
JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
WHERE tso.NUM_ENROLLED_STUDENTS >= 1
    AND sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
GROUP BY sd.DEPARTMENT_NAME ;
```

---

## dw_65

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding 'NIE') in the Mathematics department (Course 18),  
> what are the minimum total units and average lecture units for subjects where the total units are between 6 and 15 or the lecture units are at least 3,  
> and only include those departments where the average lecture units for these subjects is greater than the overall average lecture units for such subjects across all departments?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sdo.DEPARTMENT_CODE, MIN(ccso.TOTAL_UNITS) AS min_total_units, AVG(ccso.LECTURE_UNITS) AS avg_lecture_units
     FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
     JOIN SIS_DEPARTMENT sdo ON ccso.DEPARTMENT_CODE = sdo.DEPARTMENT_CODE
     WHERE (ccso.TOTAL_UNITS BETWEEN 6 AND 15
            OR ccso.LECTURE_UNITS >= 3)
         AND sdo.DEPARTMENT_CODE != 'NIE'
         AND sdo.IS_DEGREE_GRANTING = 'Y'
         AND sdo.DEPARTMENT_CODE = '18'
     GROUP BY sdo.DEPARTMENT_CODE)
SELECT icte.DEPARTMENT_CODE, icte.min_total_units, icte.avg_lecture_units
FROM inner_cte icte
WHERE icte.avg_lecture_units >
        (SELECT AVG(ccso.LECTURE_UNITS)
         FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
         JOIN SIS_DEPARTMENT sdo ON ccso.DEPARTMENT_CODE = sdo.DEPARTMENT_CODE
         WHERE (ccso.TOTAL_UNITS BETWEEN 6 AND 15
                OR ccso.LECTURE_UNITS >= 3)
             AND sdo.DEPARTMENT_CODE != 'NIE'
             AND sdo.IS_DEGREE_GRANTING = 'Y'
             AND sdo.DEPARTMENT_CODE = '18') ;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| excluding 'NIE' | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| Mathematics department (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| minimum total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| average lecture units | `COURSE_CATALOG_SUBJECT_OFFERED.LECTURE_UNITS` |
| total units between 6 and 15 | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| lecture units at least 3 | `COURSE_CATALOG_SUBJECT_OFFERED.LECTURE_UNITS` |
| departments where the average lecture units ... is greater than the overall average lecture units | `COURSE_CATALOG_SUBJECT_OFFERED.LECTURE_UNITS` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Mathematics" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> What are the minimum total units and average lecture units for each department,  
> considering only subjects where the total units are between 6 and 15 or the lecture units are at least 3,  
> and only including departments whose department code is not 'NIE' and that are degree-granting,  
> and only for the Mathematics department (Course 18)?

```sql
SELECT sdo.DEPARTMENT_CODE, MIN(ccso.TOTAL_UNITS) AS min_total_units, AVG(ccso.LECTURE_UNITS) AS avg_lecture_units
FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
JOIN SIS_DEPARTMENT sdo ON ccso.DEPARTMENT_CODE = sdo.DEPARTMENT_CODE
WHERE (ccso.TOTAL_UNITS BETWEEN 6 AND 15
       OR ccso.LECTURE_UNITS >= 3)
    AND sdo.DEPARTMENT_CODE != 'NIE'
    AND sdo.IS_DEGREE_GRANTING = 'Y'
    AND sdo.DEPARTMENT_CODE = '18'
GROUP BY sdo.DEPARTMENT_CODE ;
```

---

## dw_66

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the academic year description and the variance of the total units for subjects that are offered in the fall term, have a non-null subject title, are in the Mathematics department (Course 18), and have at least one associated library reserve material?  
> For each academic year, also include a grand total row for all such subjects in the format of (null, null, total variance).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, VARIANCE(ccso.TOTAL_UNITS) AS variance_total_units
     FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
     JOIN ACADEMIC_TERMS AT ON ccso.TERM_CODE = at.TERM_CODE
     WHERE ccso.IS_OFFERED_FALL_TERM = 'Y'
         AND ccso.DEPARTMENT_NAME = 'Mathematics'
         AND ccso.SUBJECT_TITLE IS NOT NULL
     GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC)
SELECT ic.ACADEMIC_YEAR, ic.ACADEMIC_YEAR_DESC, ic.variance_total_units
FROM
    (SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, VARIANCE(ccso.TOTAL_UNITS) AS variance_total_units
     FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
     JOIN ACADEMIC_TERMS AT ON ccso.TERM_CODE = at.TERM_CODE
     JOIN LIBRARY_RESERVE_MATRL_DETAIL lrm ON ccso.SUBJECT_ID = lrm.SUBJECT_ID
     AND ccso.TERM_CODE = lrm.TERM_CODE
     WHERE ccso.IS_OFFERED_FALL_TERM = 'Y'
         AND ccso.DEPARTMENT_NAME = 'Mathematics'
         AND ccso.SUBJECT_TITLE IS NOT NULL
     GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC WITH ROLLUP) ic
WHERE ic.variance_total_units IS NOT NULL
ORDER BY ic.ACADEMIC_YEAR, ic.ACADEMIC_YEAR_DESC
```

### Tables

`LIBRARY_RESERVE_MATRL_DETAIL`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| variance of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| fall term | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| library reserve material | `LIBRARY_RESERVE_MATRL_DETAIL.SUBJECT_ID`<br>`LIBRARY_RESERVE_MATRL_DETAIL.TERM_CODE` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `LIBRARY_RESERVE_MATRL_DETAIL.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the academic year description and the variance of the total units for subjects that are offered in the fall term, have a non-null subject title, and are in the Mathematics department (Course 18)?

```sql
SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, VARIANCE(ccso.TOTAL_UNITS) AS variance_total_units
FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
JOIN ACADEMIC_TERMS AT ON ccso.TERM_CODE = at.TERM_CODE
WHERE ccso.IS_OFFERED_FALL_TERM = 'Y'
    AND ccso.DEPARTMENT_NAME = 'Mathematics'
    AND ccso.SUBJECT_TITLE IS NOT NULL
GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC
ORDER BY at.ACADEMIC_YEAR;
```

---

## dw_67

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For the top 10 academic years by the number of subjects offered in the fall term by the Mathematics department, also provide the start and end dates of each term.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, at.TERM_DESCRIPTION, COUNT(DISTINCT c.SUBJECT_ID) AS num_subjects
     FROM COURSE_CATALOG_SUBJECT_OFFERED c
     JOIN ACADEMIC_TERMS AT ON at.TERM_CODE = c.EFFECTIVE_TERM_CODE
     WHERE c.DEPARTMENT_NAME = 'Mathematics'
         AND c.IS_OFFERED_FALL_TERM = 'Y'
     GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, at.TERM_DESCRIPTION)
SELECT i.ACADEMIC_YEAR, i.ACADEMIC_YEAR_DESC, i.TERM_DESCRIPTION, i.num_subjects, at.TERM_START_DATE, at.TERM_END_DATE
FROM inner_cte i
JOIN ACADEMIC_TERMS AT ON i.ACADEMIC_YEAR = at.ACADEMIC_YEAR
AND i.TERM_DESCRIPTION = at.TERM_DESCRIPTION
ORDER BY i.num_subjects DESC
LIMIT 10;
```

### Tables

`ACADEMIC_TERM_PARAMETER`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic years | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| number of subjects offered | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| fall term | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| start dates | `ACADEMIC_TERMS.TERM_START_DATE` |
| end dates | `ACADEMIC_TERMS.TERM_END_DATE` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `ACADEMIC_TERM_PARAMETER.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> List the top 10 academic years by the number of subjects offered in the fall term by the Mathematics department,  
> including the academic year description and the term description.

```sql
SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, at.TERM_DESCRIPTION, COUNT(DISTINCT c.SUBJECT_ID) AS num_subjects
FROM COURSE_CATALOG_SUBJECT_OFFERED c
JOIN ACADEMIC_TERMS AT ON at.TERM_CODE = c.EFFECTIVE_TERM_CODE
WHERE c.DEPARTMENT_NAME = 'Mathematics'
    AND c.IS_OFFERED_FALL_TERM = 'Y'
GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, at.TERM_DESCRIPTION
ORDER BY num_subjects DESC
LIMIT 10;
```

---

## dw_68

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department,  
> what is the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the number of enrolled students in undergraduate subjects offered by that department,  
> and for each department,  
> what is the subject with the highest enrollment and its enrollment count?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, tso.SUBJECT_TITLE, tso.NUM_ENROLLED_STUDENTS
     FROM TIP_SUBJECT_OFFERED tso
     JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
     JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND scd.COURSE_LEVEL = 'U')
SELECT ic.DEPARTMENT_NAME, AVG(ic.NUM_ENROLLED_STUDENTS) AS avg_enrollment,
       VARIANCE(ic.NUM_ENROLLED_STUDENTS) AS enrollment_variance, STDDEV(ic.NUM_ENROLLED_STUDENTS) AS enrollment_stddev,
       max_subj.SUBJECT_TITLE AS highest_enrolled_subject, max_subj.NUM_ENROLLED_STUDENTS AS highest_enrollment
FROM inner_cte ic
LEFT JOIN
    (SELECT DEPARTMENT_NAME, SUBJECT_TITLE, NUM_ENROLLED_STUDENTS
     FROM
         (SELECT DEPARTMENT_NAME, SUBJECT_TITLE, NUM_ENROLLED_STUDENTS,
                 ROW_NUMBER() OVER (PARTITION BY DEPARTMENT_NAME
                                    ORDER BY NUM_ENROLLED_STUDENTS DESC) AS rn
          FROM inner_cte) ranked
     WHERE rn = 1) max_subj ON ic.DEPARTMENT_NAME = max_subj.DEPARTMENT_NAME
GROUP BY ic.DEPARTMENT_NAME, max_subj.SUBJECT_TITLE, max_subj.NUM_ENROLLED_STUDENTS
ORDER BY enrollment_variance DESC;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_COURSE_DESCRIPTION`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| undergraduate subjects | `SIS_COURSE_DESCRIPTION.COURSE_LEVEL`<br>`TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| average | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| variance | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| standard deviation | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subject with the highest enrollment | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE`<br>`TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| enrollment count | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> what is the average, variance, and standard deviation of the number of enrolled students in undergraduate subjects offered by that department,  
> considering only departments that are degree granting and only including the Mathematics department (Course 18)?

```sql
SELECT sd.DEPARTMENT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrollment,
       VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrollment_variance, STDDEV(tso.NUM_ENROLLED_STUDENTS) AS enrollment_stddev
FROM TIP_SUBJECT_OFFERED tso
JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND scd.COURSE_LEVEL = 'U'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
GROUP BY sd.DEPARTMENT_NAME
ORDER BY enrollment_variance DESC;
```

---

## dw_69

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department hierarchy level 2 name and organization name where the organization is assignable, the organization is not 'Cambridge-MIT Institute', and the department hierarchy level 3 name is 'School of Engineering',  
> provide the number of organizations and the minimum organization number.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT mdh.MASTER_DEPT_HIER_LEVEL_2_NAME, fo.ORGANIZATION_NAME, COUNT(fo.FCLT_ORGANIZATION_KEY) AS num_organizations,
            MIN(fo.ORGANIZATION_NUMBER) AS min_organization_number
     FROM FCLT_ORGANIZATION fo
     JOIN MASTER_DEPT_HIERARCHY mdh ON fo.DLC_KEY = mdh.DLC_KEY
     WHERE fo.ASSIGNABLE = 1
         AND fo.ORGANIZATION_NAME <> 'CAMBRIDGE-MIT INST'
     GROUP BY mdh.MASTER_DEPT_HIER_LEVEL_2_NAME, fo.ORGANIZATION_NAME)
SELECT icte.MASTER_DEPT_HIER_LEVEL_2_NAME, icte.ORGANIZATION_NAME, icte.num_organizations, icte.min_organization_number
FROM inner_cte icte
JOIN MASTER_DEPT_HIERARCHY mdh2 ON icte.MASTER_DEPT_HIER_LEVEL_2_NAME = mdh2.MASTER_DEPT_HIER_LEVEL_2_NAME
WHERE mdh2.MASTER_DEPT_HIER_LEVEL_3_NAME = 'School of Engineering'
```

### Tables

`MASTER_DEPT_HIERARCHY`, `FCLT_ORGANIZATION`, `FCLT_ORG_DLC_KEY`

### Column mapping

| Phrase | Columns |
|---|---|
| department hierarchy level 2 name | `MASTER_DEPT_HIERARCHY.MASTER_DEPT_HIER_LEVEL_2_NAME` |
| organization name | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| organization is assignable | `FCLT_ORGANIZATION.ASSIGNABLE` |
| organization is not 'Cambridge-MIT Institute' | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| department hierarchy level 3 name is 'School of Engineering' | `MASTER_DEPT_HIERARCHY.MASTER_DEPT_HIER_LEVEL_3_NAME` |
| number of organizations | `FCLT_ORGANIZATION.FCLT_ORGANIZATION_KEY` |
| minimum organization number | `FCLT_ORGANIZATION.ORGANIZATION_NUMBER` |

### Join keys

- `FCLT_ORGANIZATION.DLC_KEY` = `MASTER_DEPT_HIERARCHY.DLC_KEY`
- `FCLT_ORGANIZATION.DLC_KEY` = `FCLT_ORG_DLC_KEY.DLC_KEY`

### Domain knowledge

- "except Cambridge-MIT Institute" is predicated by "TABLE.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')"
- "Departments, Laboratories, and Centers" are abbreviated by "DLCs"

### Sub-questions

#### 1.

> For each department hierarchy level 2 name and organization name where the organization is assignable and the organization is not 'Cambridge-MIT Institute', give the number of organizations and the minimum organization number.

```sql
SELECT mdh.MASTER_DEPT_HIER_LEVEL_2_NAME, fo.ORGANIZATION_NAME, COUNT(fo.FCLT_ORGANIZATION_KEY) AS num_organizations,
       MIN(fo.ORGANIZATION_NUMBER) AS min_organization_number
FROM FCLT_ORGANIZATION fo
JOIN MASTER_DEPT_HIERARCHY mdh ON fo.DLC_KEY = mdh.DLC_KEY
WHERE fo.ASSIGNABLE = 1
    AND fo.ORGANIZATION_NAME <> 'CAMBRIDGE-MIT INST'
GROUP BY mdh.MASTER_DEPT_HIER_LEVEL_2_NAME, fo.ORGANIZATION_NAME
```

---

## dw_70

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> Show the department names, the corresponding SIS subject code, subject code descriptions, graduate level, the total number of courses per department,  
> and for each department, the minimum number of enrolled students in Chemistry department subjects offered in '2019FA' with course materials and more than 0 enrolled students, calculated in a window of 3 preceding and 1 following row ordered by department name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.SUBJECT_TITLE, t0.OFFER_DEPT_NAME, t0.OFFER_SCHOOL_NAME, t1.DEPARTMENT_FULL_NAME,
            MIN(t0.NUM_ENROLLED_STUDENTS) OVER (
                                                ORDER BY t1.DEPARTMENT_NAME ROWS BETWEEN 3 PRECEDING AND 1 FOLLOWING) AS window_column
     FROM TIP_SUBJECT_OFFERED t0
     JOIN SIS_DEPARTMENT t1 ON t0.OFFER_DEPT_CODE = t1.DEPARTMENT_CODE
     JOIN SIS_ADMIN_DEPARTMENT t2 ON t1.DEPARTMENT_CODE = t2.SIS_ADMIN_DEPARTMENT_CODE
     WHERE t0.TERM_CODE = '2019FA'
         AND t0.NUM_ENROLLED_STUDENTS > 0
         AND t0.OFFER_DEPT_NAME = 'Chemistry'
         AND t0.IS_NO_COURSE_MATERIAL = 'N')
SELECT sd.DEPARTMENT_NAME, sc.SUBJECT_CODE, sc.SUBJECT_CODE_DESC, scd.GRADUATE_LEVEL, Total_Courses.Total_Courses,
       inner_cte.window_column
FROM SIS_DEPARTMENT sd
JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
JOIN SIS_SUBJECT_CODE sc ON scd.COURSE = sc.COURSE_NUMBER
JOIN
    (SELECT sd.DEPARTMENT_NAME, COUNT(DISTINCT COURSE_NUMBER) AS Total_Courses
     FROM SIS_DEPARTMENT sd
     JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
     JOIN SIS_SUBJECT_CODE sc ON scd.COURSE = sc.COURSE_NUMBER
     GROUP BY DEPARTMENT_NAME) AS Total_Courses ON sd.DEPARTMENT_NAME = Total_Courses.DEPARTMENT_NAME
LEFT JOIN inner_cte ON sd.DEPARTMENT_NAME = inner_cte.OFFER_DEPT_NAME;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| department names | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| SIS subject code | `SIS_SUBJECT_CODE.SUBJECT_CODE` |
| subject code descriptions | `SIS_SUBJECT_CODE.SUBJECT_CODE_DESC` |
| graduate level | `SIS_COURSE_DESCRIPTION.GRADUATE_LEVEL` |
| total number of courses per department | `SIS_COURSE_DESCRIPTION.COURSE`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |
| minimum number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| Chemistry department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| subjects offered in '2019FA' | `TIP_SUBJECT_OFFERED.TERM_CODE` |
| course materials | `TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL` |
| enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "courses with materials" is predicated by "TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL = 'N'"
- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For subjects offered in the term '2019FA' with more than 0 enrolled students, offered by the Chemistry department (Course 5),  
> show the subject title, offering department name, school name, department full name, and the minimum number of enrolled students in a window of 3 preceding and 1 following row ordered by the department name,  
> and only include courses that have course materials.

```sql
SELECT t0.SUBJECT_TITLE, t0.OFFER_DEPT_NAME, t0.OFFER_SCHOOL_NAME, t1.DEPARTMENT_FULL_NAME,
       MIN(t0.NUM_ENROLLED_STUDENTS) OVER (
                                           ORDER BY t1.DEPARTMENT_NAME ROWS BETWEEN 3 PRECEDING AND 1 FOLLOWING) AS window_column
FROM TIP_SUBJECT_OFFERED t0
JOIN SIS_DEPARTMENT t1 ON t0.OFFER_DEPT_CODE = t1.DEPARTMENT_CODE
JOIN SIS_ADMIN_DEPARTMENT t2 ON t1.DEPARTMENT_CODE = t2.SIS_ADMIN_DEPARTMENT_CODE
WHERE t0.TERM_CODE = '2019FA'
    AND t0.NUM_ENROLLED_STUDENTS > 0
    AND t0.OFFER_DEPT_NAME = 'Chemistry'
    AND t0.IS_NO_COURSE_MATERIAL = 'N'
```

---

## dw_71

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> provide the school name, the average and variance of the department budget codes for all departments and subject codes associated with that school, and also include the total number of unique subject codes per school.  
> Only include the departments Mathematics, Physics, and Chemistry.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT SIS_DEPARTMENT.SCHOOL_NAME, SIS_DEPARTMENT.DEPT_BUDGET_CODE, SIS_SUBJECT_CODE.SUBJECT_CODE
     FROM SIS_DEPARTMENT
     JOIN SIS_SUBJECT_CODE ON SIS_DEPARTMENT.SCHOOL_CODE = SIS_SUBJECT_CODE.SCHOOL_CODE
     WHERE SIS_DEPARTMENT.DEPT_BUDGET_CODE IS NOT NULL
         AND SIS_DEPARTMENT.DEPARTMENT_NAME IN ('Mathematics', 'Physics', 'Chemistry', 'Biology')
         AND SIS_DEPARTMENT.DEPARTMENT_NAME <> 'Biology')
SELECT SCHOOL_NAME, AVG(DEPT_BUDGET_CODE) AS avg_budget, VARIANCE(DEPT_BUDGET_CODE) AS budget_variance,
       COUNT(DISTINCT SUBJECT_CODE) AS num_unique_subject_codes
FROM inner_cte
GROUP BY SCHOOL_NAME
ORDER BY budget_variance DESC;
```

### Tables

`SIS_DEPARTMENT`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `SIS_DEPARTMENT.SCHOOL_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| average of the department budget codes | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| variance of the department budget codes | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| department budget codes | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| departments | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Mathematics | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Physics | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Chemistry | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| subject codes | `SIS_SUBJECT_CODE.SUBJECT_CODE` |
| number of unique subject codes | `SIS_SUBJECT_CODE.SUBJECT_CODE` |

### Join keys

- `SIS_DEPARTMENT.SCHOOL_CODE` = `SIS_SUBJECT_CODE.SCHOOL_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Physics" is predicated by "TABLE.DEPARTMENT_NAME = 'Physics'"
- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "biology department" is predicated by "LOWER(TABLE.DLC_NAME) = LOWER('Biology')"
- "Mathematics" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Physics" is predicated by "TABLE.DEPARTMENT_NAME = 'Physics'"
- "Chemistry" is predicated by "TABLE.DEPARTMENT_NAME = 'Chemistry'"
- "Biology" is predicated by "TABLE.DEPARTMENT_NAME = 'Biology'"

### Sub-questions

#### 1.

> For each school,  
> provide the school name and calculate the average and variance of the department budget codes for all departments and subject codes associated with that school,  
> but only include the departments Mathematics, Physics, and Chemistry.

```sql
SELECT SIS_DEPARTMENT.SCHOOL_NAME, AVG(SIS_DEPARTMENT.DEPT_BUDGET_CODE) AS avg_budget,
       VARIANCE(SIS_DEPARTMENT.DEPT_BUDGET_CODE) AS budget_variance
FROM SIS_DEPARTMENT
JOIN SIS_SUBJECT_CODE ON SIS_DEPARTMENT.SCHOOL_CODE = SIS_SUBJECT_CODE.SCHOOL_CODE
WHERE SIS_DEPARTMENT.DEPT_BUDGET_CODE IS NOT NULL
    AND SIS_DEPARTMENT.DEPARTMENT_NAME IN ('Mathematics', 'Physics', 'Chemistry', 'Biology')
    AND SIS_DEPARTMENT.DEPARTMENT_NAME <> 'Biology'
GROUP BY SIS_DEPARTMENT.SCHOOL_NAME
ORDER BY budget_variance DESC;
```

---

## dw_72

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each subject code and department name in the Mathematics department,  
> where the course is degree granting and the subject is offered in the current academic year,  
> provide the number of unique subject titles, the minimum total units, and indicate whether the minimum total units is above, below, or equal to the average total units for that department and subject code this year.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ssc.SUBJECT_CODE, ssc.DEPARTMENT_NAME, COUNT(DISTINCT ccso.SUBJECT_TITLE) AS num_unique_subject_titles,
            MIN(ccso.TOTAL_UNITS) AS min_total_units
     FROM SIS_SUBJECT_CODE ssc
     JOIN SIS_COURSE_DESCRIPTION scd ON ssc.SUBJECT_CODE = scd.COURSE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON scd.COURSE = ccso.SUBJECT_CODE
     WHERE ssc.DEPARTMENT_NAME = 'Mathematics'
         AND scd.IS_DEGREE_GRANTING = 'Y'
         AND ccso.ACADEMIC_YEAR = YEAR(CURDATE())
     GROUP BY ssc.SUBJECT_CODE, ssc.DEPARTMENT_NAME),
     avg_units_cte AS
    (SELECT ssc.SUBJECT_CODE, ssc.DEPARTMENT_NAME, AVG(ccso.TOTAL_UNITS) AS avg_total_units
     FROM SIS_SUBJECT_CODE ssc
     JOIN SIS_COURSE_DESCRIPTION scd ON ssc.SUBJECT_CODE = scd.COURSE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON scd.COURSE = ccso.SUBJECT_CODE
     WHERE ssc.DEPARTMENT_NAME = 'Mathematics'
         AND scd.IS_DEGREE_GRANTING = 'Y'
         AND ccso.ACADEMIC_YEAR = YEAR(CURDATE())
     GROUP BY ssc.SUBJECT_CODE, ssc.DEPARTMENT_NAME)
SELECT i.SUBJECT_CODE, i.DEPARTMENT_NAME, i.num_unique_subject_titles, i.min_total_units, a.avg_total_units,
       CASE WHEN i.min_total_units > a.avg_total_units THEN 'ABOVE_AVERAGE' WHEN i.min_total_units < a.avg_total_units THEN 'BELOW_AVERAGE' ELSE 'EQUAL_TO_AVERAGE'
       END AS min_units_category
FROM inner_cte i
JOIN avg_units_cte a ON i.SUBJECT_CODE = a.SUBJECT_CODE
AND i.DEPARTMENT_NAME = a.DEPARTMENT_NAME;
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_COURSE_DESCRIPTION`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| subject code | `SIS_SUBJECT_CODE.SUBJECT_CODE` |
| department name | `SIS_SUBJECT_CODE.DEPARTMENT_NAME` |
| Mathematics department | `SIS_SUBJECT_CODE.DEPARTMENT_NAME` |
| degree granting | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| subject is offered in the current academic year | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| unique subject titles | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| minimum total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| average total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |

### Join keys

- `SIS_COURSE_DESCRIPTION.COURSE` = `SIS_SUBJECT_CODE.SUBJECT_CODE`
- `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` = `SIS_COURSE_DESCRIPTION.COURSE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each subject code and department name in the Mathematics department,  
> where the course is degree granting and the subject is offered in the current academic year, give the number of unique subject titles and the minimum total units.

```sql
SELECT ssc.SUBJECT_CODE, ssc.DEPARTMENT_NAME, COUNT(DISTINCT ccso.SUBJECT_TITLE) AS num_unique_subject_titles,
       MIN(ccso.TOTAL_UNITS) AS min_total_units
FROM SIS_SUBJECT_CODE ssc
JOIN SIS_COURSE_DESCRIPTION scd ON ssc.SUBJECT_CODE = scd.COURSE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON scd.COURSE = ccso.SUBJECT_CODE
WHERE ssc.DEPARTMENT_NAME = 'Mathematics'
    AND scd.IS_DEGREE_GRANTING = 'Y'
    AND ccso.ACADEMIC_YEAR = YEAR(CURDATE())
GROUP BY ssc.SUBJECT_CODE, ssc.DEPARTMENT_NAME;
```

---

## dw_73

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the academic year description, the standard deviation (using STDDEV only and never STDDEV_POP) of the total units of all subjects offered in that year by the Mathematics department (considering only years with more than 10 subjects),  
> and for each subject in those years,  
> what is the subject id, its total units, and the deviation of its total units from the average total units for that year?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, STDDEV(ccso.TOTAL_UNITS) AS stddev_total_units
     FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
     JOIN ACADEMIC_TERMS_ALL ata ON ccso.TERM_CODE = ata.TERM_CODE
     WHERE ccso.DEPARTMENT_NAME = 'Mathematics'
         AND ccso.TOTAL_UNITS IS NOT NULL
     GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC
     HAVING COUNT(ccso.SUBJECT_ID) > 10),
     avg_units_per_year AS
    (SELECT ata.ACADEMIC_YEAR, AVG(ccso.TOTAL_UNITS) AS avg_total_units
     FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
     JOIN ACADEMIC_TERMS_ALL ata ON ccso.TERM_CODE = ata.TERM_CODE
     WHERE ccso.DEPARTMENT_NAME = 'Mathematics'
         AND ccso.TOTAL_UNITS IS NOT NULL
     GROUP BY ata.ACADEMIC_YEAR)
SELECT i.ACADEMIC_YEAR, i.ACADEMIC_YEAR_DESC, i.stddev_total_units, ccso.SUBJECT_ID, ccso.TOTAL_UNITS,
       (ccso.TOTAL_UNITS - a.avg_total_units) AS deviation_from_avg
FROM inner_cte i
JOIN avg_units_per_year a ON i.ACADEMIC_YEAR = a.ACADEMIC_YEAR
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON ccso.DEPARTMENT_NAME = 'Mathematics'
AND ccso.TOTAL_UNITS IS NOT NULL
JOIN ACADEMIC_TERMS_ALL ata ON ccso.TERM_CODE = ata.TERM_CODE
AND ata.ACADEMIC_YEAR = i.ACADEMIC_YEAR
ORDER BY i.ACADEMIC_YEAR, ccso.SUBJECT_ID ;
```

### Tables

`LIBRARY_RESERVE_MATRL_DETAIL`, `ACADEMIC_TERMS_ALL`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| standard deviation of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects offered | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| average total units for that year | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `LIBRARY_RESERVE_MATRL_DETAIL.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the academic year description and the standard deviation of the total units of all subjects offered in that year by the Mathematics department,  
> considering only years with more than 10 subjects?

```sql
SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, STDDEV(ccso.TOTAL_UNITS) AS stddev_total_units
FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
JOIN ACADEMIC_TERMS_ALL ata ON ccso.TERM_CODE = ata.TERM_CODE
WHERE ccso.DEPARTMENT_NAME = 'Mathematics'
    AND ccso.TOTAL_UNITS IS NOT NULL
GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC
HAVING COUNT(ccso.SUBJECT_ID) > 10
ORDER BY ata.ACADEMIC_YEAR;
```

---

## dw_74

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> From the top 10 departments with the highest number of graduate students in degree-granting departments, display each department's name, total graduate student count, the school it belongs to, the most common course description among its graduate students, and the count of students in that course.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, COUNT(msd.FULL_NAME) AS total_graduate_students, sd.SCHOOL_NAME, sd.DEPARTMENT_CODE
     FROM SIS_DEPARTMENT sd
     JOIN MIT_STUDENT_DIRECTORY msd ON sd.DEPARTMENT_CODE = msd.DEPARTMENT
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND msd.STUDENT_YEAR = 'G'
     GROUP BY sd.DEPARTMENT_NAME, sd.SCHOOL_NAME, sd.DEPARTMENT_CODE)
SELECT ic.DEPARTMENT_NAME, ic.total_graduate_students, ic.SCHOOL_NAME, cdc.COURSE_DESCRIPTION AS Most_Common_Course,
       cdc.Student_Count
FROM
    (SELECT *
     FROM inner_cte
     ORDER BY total_graduate_students DESC
     LIMIT 10) ic
LEFT JOIN
    (SELECT sd.DEPARTMENT_CODE, scd.COURSE_DESCRIPTION, COUNT(msd.FULL_NAME) AS Student_Count, @rank := IF(@current_dept = sd.DEPARTMENT_CODE,

                                                                                                            @rank + 1,
                                                                                                            1) AS `Rank`, @current_dept := sd.DEPARTMENT_CODE
     FROM SIS_DEPARTMENT sd
     JOIN MIT_STUDENT_DIRECTORY msd ON sd.DEPARTMENT_CODE = msd.DEPARTMENT
     JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
     CROSS JOIN
         (SELECT @rank := 0, @current_dept := '') vars
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND msd.STUDENT_YEAR = 'G'
     GROUP BY sd.DEPARTMENT_CODE, scd.COURSE_DESCRIPTION
     ORDER BY sd.DEPARTMENT_CODE, Student_Count DESC) cdc ON ic.DEPARTMENT_CODE = cdc.DEPARTMENT_CODE
AND cdc.`Rank` = 1
ORDER BY ic.total_graduate_students DESC;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `MIT_STUDENT_DIRECTORY`

### Column mapping

| Phrase | Columns |
|---|---|
| departments | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department's name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| total graduate student count | `MIT_STUDENT_DIRECTORY.FULL_NAME` |
| graduate students | `MIT_STUDENT_DIRECTORY.FULL_NAME`<br>`MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |
| degree-granting departments | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| school | `SIS_DEPARTMENT.SCHOOL_NAME` |
| school it belongs to | `SIS_DEPARTMENT.SCHOOL_NAME` |
| most common course description | `SIS_COURSE_DESCRIPTION.COURSE_DESCRIPTION` |
| course description | `SIS_COURSE_DESCRIPTION.COURSE_DESCRIPTION` |
| count of students in that course | `MIT_STUDENT_DIRECTORY.FULL_NAME` |
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`MIT_STUDENT_DIRECTORY.DEPARTMENT`<br>`SIS_COURSE_DESCRIPTION.DEPARTMENT` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the total number of graduate students whose department is degree granting, whose student year is 'G', and who are in the Mathematics department (Course 18).

```sql
SELECT sd.DEPARTMENT_NAME, COUNT(msd.FULL_NAME) AS total_graduate_students
FROM SIS_DEPARTMENT sd
JOIN MIT_STUDENT_DIRECTORY msd ON sd.DEPARTMENT_CODE = msd.DEPARTMENT
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND msd.STUDENT_YEAR = 'G'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
GROUP BY sd.DEPARTMENT_NAME;
```

---

## dw_75

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each DLC,  
> what is the DLC key, DLC name, the number of unique organizations, and the total number of assignable organizations,  
> considering only DLCs that have at least one assignable organization, whose DLC name contains the word 'Office', and that are not the biology department?  
> Additionally,  
> for each such DLC,  
> what is the average organization level of its assignable organizations?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DLC_KEY, o.DLC_NAME, COUNT(DISTINCT o.FCLT_ORGANIZATION_KEY) AS organization_count,
            SUM(CASE WHEN o.ASSIGNABLE = 1 THEN 1 ELSE 0
                END) AS assignable_organization_count
     FROM FCLT_ORG_DLC_KEY d
     JOIN FCLT_ORGANIZATION o ON d.DLC_KEY = o.DLC_KEY
     WHERE o.ASSIGNABLE = 1
         AND o.DLC_NAME LIKE '%Office%'
         AND LOWER(o.DLC_NAME) != LOWER('Biology')
     GROUP BY d.DLC_KEY, o.DLC_NAME)
SELECT i.DLC_KEY, i.DLC_NAME, i.organization_count, i.assignable_organization_count,
       AVG(o.ORGANIZATION_LEVEL) AS avg_assignable_org_level
FROM inner_cte i
JOIN FCLT_ORGANIZATION o ON i.DLC_KEY = o.DLC_KEY
WHERE o.ASSIGNABLE = 1
GROUP BY i.DLC_KEY, i.DLC_NAME, i.organization_count, i.assignable_organization_count;
```

### Tables

`FCLT_ORG_DLC_KEY`, `FCLT_ORGANIZATION`

### Column mapping

| Phrase | Columns |
|---|---|
| DLC key | `FCLT_ORG_DLC_KEY.DLC_KEY` |
| DLC name | `FCLT_ORGANIZATION.DLC_NAME` |
| number of unique organizations | `FCLT_ORGANIZATION.FCLT_ORGANIZATION_KEY` |
| total number of assignable organizations | `FCLT_ORGANIZATION.ASSIGNABLE` |
| at least one assignable organization | `FCLT_ORGANIZATION.ASSIGNABLE` |
| DLC name contains the word 'Office' | `FCLT_ORGANIZATION.DLC_NAME` |
| not the biology department | `FCLT_ORGANIZATION.DLC_NAME` |
| average organization level of its assignable organizations | `FCLT_ORGANIZATION.ORGANIZATION_LEVEL` |

### Join keys

- `FCLT_ORGANIZATION.DLC_KEY` = `FCLT_ORG_DLC_KEY.DLC_KEY`

### Domain knowledge

- "biology department" is predicated by "LOWER(TABLE.DLC_NAME) = LOWER('Biology')"
- "Departments, Laboratories, and Centers" are abbreviated by "DLCs"

### Sub-questions

#### 1.

> For each DLC,  
> what is the DLC key, DLC name, the number of unique organizations, and the total number of assignable organizations,  
> considering only DLCs that have at least one assignable organization, whose DLC name contains the word 'Office', and that are not the biology department?

```sql
SELECT d.DLC_KEY, o.DLC_NAME, COUNT(DISTINCT o.FCLT_ORGANIZATION_KEY) AS organization_count,
       SUM(CASE WHEN o.ASSIGNABLE = 1 THEN 1 ELSE 0
           END) AS assignable_organization_count
FROM FCLT_ORG_DLC_KEY d
JOIN FCLT_ORGANIZATION o ON d.DLC_KEY = o.DLC_KEY
WHERE o.ASSIGNABLE = 1
    AND o.DLC_NAME LIKE '%Office%'
    AND LOWER(o.DLC_NAME) != LOWER('Biology')
GROUP BY d.DLC_KEY, o.DLC_NAME;
```

---

## dw_76

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For all buildings on the MIT site that are academic buildings with more than 50 rooms (according to the building history) and are specifically the Ray and Maria Stata Center,  
> list each floor's number, the total assignable area on that floor, and the total non-assignable area,  
> ordered by floor number.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT COUNT(DISTINCT ff.FCLT_FLOOR_KEY) AS num_floors
     FROM FCLT_FLOOR ff
     JOIN FCLT_BUILDING fb ON ff.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
     JOIN FCLT_BUILDING_HIST fbh ON fb.FCLT_BUILDING_KEY = fbh.FCLT_BUILDING_KEY
     WHERE fb.SITE = 'MIT'
         AND fbh.NUM_OF_ROOMS > 50
         AND fbh.BUILDING_TYPE = 'ACADEMIC'
         AND (fb.BUILDING_NAME = 'Ray and Maria Stata Center'
              OR fb.FCLT_BUILDING_KEY = '32'))
SELECT ff.FLOOR, SUM(ff.ASSIGNABLE_AREA) AS total_assignable_area,
       SUM(ff.NON_ASSIGNABLE_AREA) AS total_non_assignable_area
FROM FCLT_FLOOR ff
JOIN FCLT_BUILDING fb ON ff.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
JOIN FCLT_BUILDING_HIST fbh ON fb.FCLT_BUILDING_KEY = fbh.FCLT_BUILDING_KEY
WHERE fb.SITE = 'MIT'
    AND fbh.NUM_OF_ROOMS > 50
    AND fbh.BUILDING_TYPE = 'ACADEMIC'
    AND (fb.BUILDING_NAME = 'Ray and Maria Stata Center'
         OR fb.FCLT_BUILDING_KEY = '32')
GROUP BY ff.FLOOR
ORDER BY ff.FLOOR;
```

### Tables

`FCLT_FLOOR`, `FCLT_BUILDING`, `FCLT_BUILDING_HIST`

### Column mapping

| Phrase | Columns |
|---|---|
| buildings | `FCLT_BUILDING.FCLT_BUILDING_KEY`<br>`FCLT_BUILDING.BUILDING_NAME` |
| MIT site | `FCLT_BUILDING.SITE` |
| academic buildings | `FCLT_BUILDING_HIST.BUILDING_TYPE` |
| more than 50 rooms | `FCLT_BUILDING_HIST.NUM_OF_ROOMS` |
| Ray and Maria Stata Center | `FCLT_BUILDING.BUILDING_NAME`<br>`FCLT_BUILDING.FCLT_BUILDING_KEY` |
| floor's number | `FCLT_FLOOR.FLOOR` |
| total assignable area | `FCLT_FLOOR.ASSIGNABLE_AREA` |
| total non-assignable area | `FCLT_FLOOR.NON_ASSIGNABLE_AREA` |

### Join keys

- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_FLOOR.FCLT_BUILDING_KEY`
- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_BUILDING_HIST.FCLT_BUILDING_KEY`

### Domain knowledge

- "academic building" is predicated by "TABLE.BUILDING_TYPE = 'ACADEMIC'"
- "Stata building" is predicated by "TABLE.BUILDING_NAME = 'Ray and Maria Stata Center'"
- "Stata building" is predicated by "TABLE.BUILDING_KEY = '32'" and "TABLE.BUILDING_COMPONENT = '32'"

### Sub-questions

#### 1.

> How many floors are there in buildings that are located on the MIT site, have more than 50 rooms according to the building history, and are academic buildings, specifically in the Ray and Maria Stata Center?

```sql
SELECT COUNT(DISTINCT ff.FCLT_FLOOR_KEY) AS num_floors
FROM FCLT_FLOOR ff
JOIN FCLT_BUILDING fb ON ff.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
JOIN FCLT_BUILDING_HIST fbh ON fb.FCLT_BUILDING_KEY = fbh.FCLT_BUILDING_KEY
WHERE fb.SITE = 'MIT'
    AND fbh.NUM_OF_ROOMS > 50
    AND fbh.BUILDING_TYPE = 'ACADEMIC'
    AND (fb.BUILDING_NAME = 'Ray and Maria Stata Center'
         OR fb.FCLT_BUILDING_KEY = '32');
```

---

## dw_77

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each DLC in the history department,  
> provide the DLC name, the average and variance of the organization numbers for organizations associated with that DLC (excluding organizations '138' and '250' and only considering non-null organization numbers and DLC keys), and classify each DLC as 'HIGH_VARIANCE' if the variance is at least 20% greater than the average variance across all such DLCs, 'LOW_VARIANCE' if the variance is at least 20% less than the average variance, or 'AVERAGE' otherwise.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fodk.DLC_KEY, fo.DLC_NAME, AVG(fo.ORGANIZATION_NUMBER) AS avg_organization_number,
            VARIANCE(fo.ORGANIZATION_NUMBER) AS var_organization_number
     FROM FCLT_ORG_DLC_KEY fodk
     JOIN FCLT_ORGANIZATION fo ON fodk.FCLT_ORGANIZATION_KEY = fo.FCLT_ORGANIZATION_KEY
     WHERE fo.ORGANIZATION_NUMBER IS NOT NULL
         AND fodk.DLC_KEY IS NOT NULL
         AND LOWER(fo.DLC_NAME) = LOWER('History')
         AND fo.ORGANIZATION_ID NOT IN ('138', '250')
     GROUP BY fodk.DLC_KEY, fo.DLC_NAME), variance_benchmark AS
    (SELECT AVG(var_organization_number) AS avg_variance
     FROM inner_cte)
SELECT i.DLC_KEY, i.DLC_NAME, i.avg_organization_number, i.var_organization_number,
       CASE WHEN i.var_organization_number > v.avg_variance * 1.2 THEN 'HIGH_VARIANCE' WHEN i.var_organization_number < v.avg_variance * 0.8 THEN 'LOW_VARIANCE' ELSE 'AVERAGE'
       END AS variance_category
FROM inner_cte i
CROSS JOIN variance_benchmark v;
```

### Tables

`FCLT_ORG_DLC_KEY`, `FCLT_ORGANIZATION`

### Column mapping

| Phrase | Columns |
|---|---|
| DLC | `FCLT_ORG_DLC_KEY.DLC_KEY`<br>`FCLT_ORGANIZATION.DLC_NAME` |
| DLC name | `FCLT_ORGANIZATION.DLC_NAME` |
| organization numbers | `FCLT_ORGANIZATION.ORGANIZATION_NUMBER` |
| organizations | `FCLT_ORGANIZATION.ORGANIZATION_ID` |
| history department | `FCLT_ORGANIZATION.DLC_NAME` |
| average | `FCLT_ORGANIZATION.ORGANIZATION_NUMBER` |
| variance | `FCLT_ORGANIZATION.ORGANIZATION_NUMBER` |

### Join keys

- `FCLT_ORGANIZATION.FCLT_ORGANIZATION_KEY` = `FCLT_ORG_DLC_KEY.FCLT_ORGANIZATION_KEY`

### Domain knowledge

- "history department" is predicated by "LOWER(TABLE.DLC_NAME) = LOWER('History')"
- "exclude organizations '138' and '250'" is predicated by "TABLE.ORGANIZATION_ID NOT IN ('138', '250')"
- "Departments, Laboratories, and Centers" are abbreviated by "DLCs"

### Sub-questions

#### 1.

> For each DLC in the history department, give the DLC name and calculate the average and variance of the organization numbers for organizations associated with that DLC,  
> considering only organizations that have a non-null organization number and a non-null DLC key,  
> and excluding organizations '138' and '250'.

```sql
SELECT fodk.DLC_KEY, fo.DLC_NAME, AVG(fo.ORGANIZATION_NUMBER) AS avg_organization_number,
       VARIANCE(fo.ORGANIZATION_NUMBER) AS var_organization_number
FROM FCLT_ORG_DLC_KEY fodk
JOIN FCLT_ORGANIZATION fo ON fodk.FCLT_ORGANIZATION_KEY = fo.FCLT_ORGANIZATION_KEY
WHERE fo.ORGANIZATION_NUMBER IS NOT NULL
    AND fodk.DLC_KEY IS NOT NULL
    AND LOWER(fo.DLC_NAME) = LOWER('History')
    AND fo.ORGANIZATION_ID NOT IN ('138', '250')
GROUP BY fodk.DLC_KEY, fo.DLC_NAME
```

---

## dw_78

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each postal code in Cambridge,  
> list the building name, building number, floor number, assignable area, and the total assignable area for all academic Maclaurin Buildings in that postal code.  
> Also, include a grand total of assignable area for all such buildings across all postal codes.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t2.BUILDING_NAME, t2.BUILDING_NUMBER, t1.FLOOR, t1.ASSIGNABLE_AREA, t0.POSTAL_CODE
     FROM FCLT_BUILDING_ADDRESS t0
     JOIN FCLT_FLOOR t1 ON t0.FCLT_BUILDING_KEY = t1.FCLT_BUILDING_KEY
     JOIN FCLT_BUILDING t2 ON t1.FCLT_BUILDING_KEY = t2.FCLT_BUILDING_KEY
     WHERE t0.CITY = 'CAMBRIDGE'
         AND t1.ASSIGNABLE_AREA > 0
         AND t2.BUILDING_TYPE = 'ACADEMIC'
         AND t2.BUILDING_NAME = 'MACLAURIN BUILDINGS (3)')
SELECT POSTAL_CODE, BUILDING_NAME, BUILDING_NUMBER,
FLOOR, ASSIGNABLE_AREA,
       SUM(ASSIGNABLE_AREA) OVER (PARTITION BY POSTAL_CODE) AS total_assignable_area_per_postal_code
FROM inner_cte
UNION ALL
SELECT NULL AS POSTAL_CODE, NULL AS BUILDING_NAME, NULL AS BUILDING_NUMBER, NULL AS
FLOOR, NULL AS ASSIGNABLE_AREA,
       SUM(ASSIGNABLE_AREA) AS total_assignable_area_per_postal_code
FROM inner_cte;
```

### Tables

`FCLT_BUILDING_ADDRESS`, `FCLT_FLOOR`, `FCLT_BUILDING`

### Column mapping

| Phrase | Columns |
|---|---|
| postal code | `FCLT_BUILDING_ADDRESS.POSTAL_CODE` |
| Cambridge | `FCLT_BUILDING_ADDRESS.CITY` |
| building name | `FCLT_BUILDING.BUILDING_NAME` |
| building number | `FCLT_BUILDING.BUILDING_NUMBER` |
| floor number | `FCLT_FLOOR.FLOOR` |
| assignable area | `FCLT_FLOOR.ASSIGNABLE_AREA` |
| total assignable area for all academic Maclaurin Buildings in that postal code | `FCLT_FLOOR.ASSIGNABLE_AREA` |
| academic Maclaurin Buildings | `FCLT_BUILDING.BUILDING_TYPE`<br>`FCLT_BUILDING.BUILDING_NAME` |
| grand total of assignable area for all such buildings across all postal codes | `FCLT_FLOOR.ASSIGNABLE_AREA` |

### Join keys

- `FCLT_BUILDING_ADDRESS.FCLT_BUILDING_KEY` = `FCLT_FLOOR.FCLT_BUILDING_KEY`
- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_FLOOR.FCLT_BUILDING_KEY`

### Domain knowledge

- "academic building" is predicated by "TABLE.BUILDING_TYPE = 'ACADEMIC'"
- "Maclaurin Buildings" is predicated by "TABLE.BUILDING_NAME = 'MACLAURIN BUILDINGS (3)'"
- "Maclaurin Buildings" is predicated by "TABLE.BUILDING_KEY = 3" and "TABLE.BUILDING_COMPONENT = '3'"

### Sub-questions

#### 1.

> For buildings located in the city of CAMBRIDGE with a non-zero assignable area on their floors, and that are academic buildings,  
> show the building name, building number, floor number, assignable area, building address postal code, and assign row numbers within each postal code group ordered by building number.  
> Additionally, restrict the results to buildings that are Maclaurin Buildings.

```sql
SELECT t2.BUILDING_NAME, t2.BUILDING_NUMBER, t1.FLOOR, t1.ASSIGNABLE_AREA, t0.POSTAL_CODE,
       ROW_NUMBER() OVER (PARTITION BY t0.POSTAL_CODE
                          ORDER BY t2.BUILDING_NUMBER) AS window_column
FROM FCLT_BUILDING_ADDRESS t0
JOIN FCLT_FLOOR t1 ON t0.FCLT_BUILDING_KEY = t1.FCLT_BUILDING_KEY
JOIN FCLT_BUILDING t2 ON t1.FCLT_BUILDING_KEY = t2.FCLT_BUILDING_KEY
WHERE t0.CITY = 'CAMBRIDGE'
    AND t1.ASSIGNABLE_AREA > 0
    AND t2.BUILDING_TYPE = 'ACADEMIC'
    AND t2.BUILDING_NAME = 'MACLAURIN BUILDINGS (3)'
```

---

## dw_79

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For all rooms with an area greater than 400 in the Stata building,  
> show the room key, building room, area, the subject title and academic year of each course meeting in that room that is offered by the Computer Science department, and also include the department name and the rank of each room within its building (ordered by room key).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.FCLT_ROOM_KEY, t0.BUILDING_ROOM, t0.AREA, t1.SUBJECT_TITLE, t1.ACADEMIC_YEAR,
            RANK() OVER (PARTITION BY t0.FCLT_BUILDING_KEY
                         ORDER BY t0.FCLT_ROOM_KEY) AS window_column
     FROM FCLT_ROOMS t0
     JOIN COURSE_CATALOG_SUBJECT_OFFERED t1 ON t0.FCLT_ROOM_KEY = t1.MEET_PLACE
     WHERE t0.AREA > 400
         AND t0.FCLT_BUILDING_KEY = 32
         AND t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci')
SELECT inner_cte.FCLT_ROOM_KEY, inner_cte.BUILDING_ROOM, inner_cte.AREA, inner_cte.SUBJECT_TITLE, inner_cte.ACADEMIC_YEAR,
       t1.DEPARTMENT_NAME, inner_cte.window_column
FROM inner_cte
JOIN COURSE_CATALOG_SUBJECT_OFFERED t1 ON inner_cte.SUBJECT_TITLE = t1.SUBJECT_TITLE
AND inner_cte.ACADEMIC_YEAR = t1.ACADEMIC_YEAR
```

### Tables

`FCLT_ROOMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| rooms | `FCLT_ROOMS.FCLT_ROOM_KEY`<br>`FCLT_ROOMS.BUILDING_ROOM` |
| area greater than 400 | `FCLT_ROOMS.AREA` |
| Stata building | `FCLT_ROOMS.FCLT_BUILDING_KEY` |
| room key | `FCLT_ROOMS.FCLT_ROOM_KEY` |
| building room | `FCLT_ROOMS.BUILDING_ROOM` |
| area | `FCLT_ROOMS.AREA` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| academic year | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| Computer Science department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| department name | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| rank of each room within its building | `FCLT_ROOMS.FCLT_BUILDING_KEY`<br>`FCLT_ROOMS.FCLT_ROOM_KEY` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.MEET_PLACE` = `FCLT_ROOMS.FCLT_ROOM_KEY`

### Domain knowledge

- "Computer Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"
- "Stata building" is predicated by "TABLE.BUILDING_NAME = 'Ray and Maria Stata Center'"
- "Stata building" is predicated by "TABLE.BUILDING_KEY = '32'"
- "Course 6" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"

### Sub-questions

#### 1.

> For all rooms with an area greater than 400 in the Stata building,  
> show the room key, building room, area, the subject title of the course meeting in that room that is offered by the Computer Science department, the academic year, and the rank of each room within its building (ordered by room key).

```sql
SELECT t0.FCLT_ROOM_KEY, t0.BUILDING_ROOM, t0.AREA, t1.SUBJECT_TITLE, t1.ACADEMIC_YEAR,
       RANK() OVER (PARTITION BY t0.FCLT_BUILDING_KEY
                    ORDER BY t0.FCLT_ROOM_KEY) AS window_column
FROM FCLT_ROOMS t0
JOIN COURSE_CATALOG_SUBJECT_OFFERED t1 ON t0.FCLT_ROOM_KEY = t1.MEET_PLACE
WHERE t0.AREA > 400
    AND t0.FCLT_BUILDING_KEY = 32
    AND t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'
```

---

## dw_80

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each organization,  
> what is the highest HR department code (old) among its associated HR org units,  
> what is the HR department name,  
> and what is the corresponding HR org unit title,  
> considering only organizations whose highest HR department code (old) is greater than 500000,  
> and excluding organizations named 'ADMISSIONS'?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fo.ORGANIZATION_NAME, MAX(hou.HR_DEPARTMENT_CODE_OLD) AS max_hr_dept_code_old, hou.HR_DEPARTMENT_NAME
     FROM FCLT_ORG_DLC_KEY fodk
     JOIN FCLT_ORGANIZATION fo ON fodk.DLC_KEY = fo.DLC_KEY
     JOIN HR_ORG_UNIT hou ON fo.DLC_KEY = hou.DLC_KEY
     WHERE fo.ORGANIZATION_NAME <> 'ADMISSIONS'
     GROUP BY fo.ORGANIZATION_NAME, hou.HR_DEPARTMENT_NAME
     HAVING MAX(hou.HR_DEPARTMENT_CODE_OLD) > 500000)
SELECT inner_cte.ORGANIZATION_NAME, inner_cte.max_hr_dept_code_old, inner_cte.HR_DEPARTMENT_NAME, hou.HR_ORG_UNIT_TITLE
FROM inner_cte
JOIN FCLT_ORGANIZATION fo ON inner_cte.ORGANIZATION_NAME = fo.ORGANIZATION_NAME
JOIN HR_ORG_UNIT hou ON fo.DLC_KEY = hou.DLC_KEY
AND inner_cte.HR_DEPARTMENT_NAME = hou.HR_DEPARTMENT_NAME
AND inner_cte.max_hr_dept_code_old = hou.HR_DEPARTMENT_CODE_OLD;
```

### Tables

`FCLT_ORG_DLC_KEY`, `FCLT_ORGANIZATION`, `HR_ORG_UNIT`

### Column mapping

| Phrase | Columns |
|---|---|
| organization | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| highest HR department code (old) | `HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD` |
| HR department name | `HR_ORG_UNIT.HR_DEPARTMENT_NAME` |
| HR org unit title | `HR_ORG_UNIT.HR_ORG_UNIT_TITLE` |
| organizations named 'ADMISSIONS' | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |

### Join keys

- `FCLT_ORGANIZATION.DLC_KEY` = `FCLT_ORG_DLC_KEY.DLC_KEY`
- `FCLT_ORGANIZATION.DLC_KEY` = `HR_ORG_UNIT.DLC_KEY`

### Domain knowledge

- "admissions" is predicated by "TABLE.ORGANIZATION_NAME = 'ADMISSIONS'"
- "Admissions" is predicated by "TABLE.ORGANIZATION_NAME = 'ADMISSIONS'"

### Sub-questions

#### 1.

> For each organization,  
> what is the highest HR department code (old) among its associated HR org units,  
> and what is the HR department name,  
> considering only organizations whose highest HR department code (old) is greater than 500000,  
> and excluding organizations named 'ADMISSIONS'?

```sql
SELECT fo.ORGANIZATION_NAME, MAX(hou.HR_DEPARTMENT_CODE_OLD) AS max_hr_dept_code_old, hou.HR_DEPARTMENT_NAME
FROM FCLT_ORG_DLC_KEY fodk
JOIN FCLT_ORGANIZATION fo ON fodk.DLC_KEY = fo.DLC_KEY
JOIN HR_ORG_UNIT hou ON fo.DLC_KEY = hou.DLC_KEY
WHERE fo.ORGANIZATION_NAME <> 'ADMISSIONS'
GROUP BY fo.ORGANIZATION_NAME, hou.HR_DEPARTMENT_NAME
HAVING MAX(hou.HR_DEPARTMENT_CODE_OLD) > 500000;
```

---

## dw_81

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department that grants degrees,  
> what are the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered by that department,  
> considering only subjects with more than 0 total units,  
> and only include those departments whose average total units is above the overall average total units across all degree-granting departments?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, AVG(s.TOTAL_UNITS) AS avg_total_units, VARIANCE(s.TOTAL_UNITS) AS total_units_variance,
            STDDEV(s.TOTAL_UNITS) AS total_units_stddev
     FROM SIS_DEPARTMENT d
     JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND s.TOTAL_UNITS > 0
     GROUP BY d.DEPARTMENT_NAME)
SELECT i.DEPARTMENT_NAME, i.avg_total_units, i.total_units_variance, i.total_units_stddev
FROM inner_cte i
JOIN
    (SELECT AVG(avg_total_units) AS overall_avg
     FROM
         (SELECT d.DEPARTMENT_NAME, AVG(s.TOTAL_UNITS) AS avg_total_units
          FROM SIS_DEPARTMENT d
          JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
          WHERE d.IS_DEGREE_GRANTING = 'Y'
              AND s.TOTAL_UNITS > 0
          GROUP BY d.DEPARTMENT_NAME) dept_avgs) o ON i.avg_total_units > o.overall_avg
ORDER BY i.total_units_variance DESC;
```

### Tables

`SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| grants degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| total units for subjects | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| subjects offered by that department | `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |
| average total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| variance of total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| standard deviation of total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| subjects with more than 0 total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> what are the average, variance, and standard deviation of the total units for subjects offered by that department,  
> considering only departments that grant degrees, subjects with more than 0 total units, and specifically for the Mathematics department (Course 18)?

```sql
SELECT d.DEPARTMENT_NAME, AVG(s.TOTAL_UNITS) AS avg_total_units, VARIANCE(s.TOTAL_UNITS) AS total_units_variance,
       STDDEV(s.TOTAL_UNITS) AS total_units_stddev
FROM SIS_DEPARTMENT d
JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND s.TOTAL_UNITS > 0
    AND d.DEPARTMENT_NAME = 'Mathematics'
GROUP BY d.DEPARTMENT_NAME
ORDER BY total_units_variance DESC;
```

---

## dw_82

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each organization whose organization level is 5 and is not 'ADMISSIONS',  
> show the organization name, description, the corresponding space unit name, and assign row numbers within a window of 2 preceding and 1 following rows ordered by the space unit name,  
> but exclude organizations with organization IDs '138' and '250'.  
> Then, from these results,  
> return only those organizations whose organization name starts with the letter 'C'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.ORGANIZATION_NAME, t0.DESCRIPTION, t1.SPACE_UNIT,
            ROW_NUMBER() OVER (
                               ORDER BY t1.SPACE_UNIT ROWS BETWEEN 2 PRECEDING AND 1 FOLLOWING) AS window_column
     FROM FCLT_ORGANIZATION t0
     JOIN SPACE_UNIT t1 ON t0.DLC_KEY = t1.DLC_KEY
     WHERE t0.ORGANIZATION_LEVEL = 5
         AND t0.ORGANIZATION_NAME <> 'ADMISSIONS'
         AND t0.ORGANIZATION_ID NOT IN ('138', '250'))
SELECT ORGANIZATION_NAME, DESCRIPTION, SPACE_UNIT, window_column
FROM inner_cte
WHERE ORGANIZATION_NAME LIKE 'C%';
```

### Tables

`FCLT_ORGANIZATION`, `SPACE_UNIT`

### Column mapping

| Phrase | Columns |
|---|---|
| organization name | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| description | `FCLT_ORGANIZATION.DESCRIPTION` |
| space unit name | `SPACE_UNIT.SPACE_UNIT` |
| organization level | `FCLT_ORGANIZATION.ORGANIZATION_LEVEL` |
| organization IDs | `FCLT_ORGANIZATION.ORGANIZATION_ID` |
| organization name starts with 'C' | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |

### Join keys

- `FCLT_ORGANIZATION.DLC_KEY` = `SPACE_UNIT.DLC_KEY`

### Domain knowledge

- "admissions" is predicated by "TABLE.ORGANIZATION_NAME = 'ADMISSIONS'"
- "exclude organizations '138' and '250'" is predicated by "TABLE.ORGANIZATION_ID NOT IN ('138', '250')"

### Sub-questions

#### 1.

> For each organization whose organization level is 5 and is not 'ADMISSIONS',  
> show the organization name, description, the corresponding space unit name, and assign row numbers within a window of 2 preceding and 1 following rows ordered by the space unit name,  
> but exclude organizations with organization IDs '138' and '250'.

```sql
SELECT t0.ORGANIZATION_NAME, t0.DESCRIPTION, t1.SPACE_UNIT,
       ROW_NUMBER() OVER (
                          ORDER BY t1.SPACE_UNIT ROWS BETWEEN 2 PRECEDING AND 1 FOLLOWING) AS window_column
FROM FCLT_ORGANIZATION t0
JOIN SPACE_UNIT t1 ON t0.DLC_KEY = t1.DLC_KEY
WHERE t0.ORGANIZATION_LEVEL = 5
    AND t0.ORGANIZATION_NAME <> 'ADMISSIONS'
    AND t0.ORGANIZATION_ID NOT IN ('138', '250')
```

---

## dw_83

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each course in the Mathematics department that is degree granting and has a course level of 'G',  
> show the course description, department name, school name, and the dense rank over the administrative department name ordered by the administrative department name.  
> Additionally,  
> for each administrative department name, include a grand total of the number of such courses in the format of (null, null, null, administrative department name, total courses).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT scd.COURSE_DESCRIPTION, sd.DEPARTMENT_NAME, sd.SCHOOL_NAME, sad.SIS_ADMIN_DEPARTMENT_NAME,
            DENSE_RANK() OVER (
                               ORDER BY sad.SIS_ADMIN_DEPARTMENT_NAME) AS admin_dept_dense_rank
     FROM SIS_COURSE_DESCRIPTION scd
     JOIN SIS_DEPARTMENT sd ON scd.DEPARTMENT = sd.DEPARTMENT_CODE
     JOIN SIS_ADMIN_DEPARTMENT sad ON sd.DEPARTMENT_CODE = sad.SIS_ADMIN_DEPARTMENT_CODE
     WHERE scd.IS_DEGREE_GRANTING = 'Y'
         AND scd.COURSE_LEVEL = 'G'
         AND sd.DEPARTMENT_NAME = 'Mathematics'
         AND sd.DEPARTMENT_CODE = '18'),
     CourseTotals AS
    (SELECT SIS_ADMIN_DEPARTMENT_NAME, COUNT(*) AS total_courses
     FROM inner_cte
     GROUP BY SIS_ADMIN_DEPARTMENT_NAME)
SELECT ic.COURSE_DESCRIPTION, ic.DEPARTMENT_NAME, ic.SCHOOL_NAME, ic.SIS_ADMIN_DEPARTMENT_NAME, ic.admin_dept_dense_rank,
       NULL AS total_courses
FROM inner_cte ic
UNION ALL
SELECT NULL, NULL, NULL, ct.SIS_ADMIN_DEPARTMENT_NAME, NULL, ct.total_courses
FROM CourseTotals ct
ORDER BY SIS_ADMIN_DEPARTMENT_NAME, COURSE_DESCRIPTION
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| course description | `SIS_COURSE_DESCRIPTION.COURSE_DESCRIPTION` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| administrative department name | `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_NAME` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |
| degree granting | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| course level 'G' | `SIS_COURSE_DESCRIPTION.COURSE_LEVEL` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> Show the course description, department name, and school name for each course in the Mathematics department,  
> along with dense ranks over the administrative department name ordered by the administrative department name, for courses that are degree granting, have a course level of 'G', and are offered by the Mathematics department (Course 18).

```sql
SELECT scd.COURSE_DESCRIPTION, sd.DEPARTMENT_NAME, sd.SCHOOL_NAME, sad.SIS_ADMIN_DEPARTMENT_NAME,
       DENSE_RANK() OVER (
                          ORDER BY sad.SIS_ADMIN_DEPARTMENT_NAME) AS admin_dept_dense_rank
FROM SIS_COURSE_DESCRIPTION scd
JOIN SIS_DEPARTMENT sd ON scd.DEPARTMENT = sd.DEPARTMENT_CODE
JOIN SIS_ADMIN_DEPARTMENT sad ON sd.DEPARTMENT_CODE = sad.SIS_ADMIN_DEPARTMENT_CODE
WHERE scd.IS_DEGREE_GRANTING = 'Y'
    AND scd.COURSE_LEVEL = 'G'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
    AND sd.DEPARTMENT_CODE = '18' ;
```

---

## dw_84

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each organization that has a non-null description, belongs to the 'Standard Hierarchy' type, is not the 'Cambridge-MIT Institute',  
> and where the department is 'Political Science' (Course 17),  
> show the organization name, department name, department code, department hierarchy level 2 name, and the total number of organizations in the same department,  
> along with dense ranks partitioned by department long name ordered by department long name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT f.ORGANIZATION_NAME, h.HR_DEPARTMENT_NAME, h.HR_DEPARTMENT_CODE, m.MASTER_DEPT_HIER_LEVEL_2_NAME,
            DENSE_RANK() OVER (PARTITION BY h.HR_DEPARTMENT_NAME_LONG
                               ORDER BY h.HR_DEPARTMENT_NAME_LONG) AS window_column
     FROM MASTER_DEPT_HIERARCHY m
     JOIN HR_ORG_UNIT h ON m.DLC_KEY = h.DLC_KEY
     JOIN FCLT_ORGANIZATION f ON h.DLC_KEY = f.DLC_KEY
     WHERE f.DESCRIPTION IS NOT NULL
         AND m.HIERARCHY_TYPE = 'Standard Hierarchy'
         AND f.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')
         AND h.HR_DEPARTMENT_NAME = 'Political Science')
SELECT inner_cte.ORGANIZATION_NAME, inner_cte.HR_DEPARTMENT_NAME, inner_cte.HR_DEPARTMENT_CODE,
       inner_cte.MASTER_DEPT_HIER_LEVEL_2_NAME, inner_cte.window_column,
       COUNT(*) OVER (PARTITION BY inner_cte.HR_DEPARTMENT_NAME) AS total_orgs_in_department
FROM inner_cte;
```

### Tables

`MASTER_DEPT_HIERARCHY`, `HR_ORG_UNIT`, `FCLT_ORGANIZATION`

### Column mapping

| Phrase | Columns |
|---|---|
| organization name | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| description | `FCLT_ORGANIZATION.DESCRIPTION` |
| Standard Hierarchy | `MASTER_DEPT_HIERARCHY.HIERARCHY_TYPE` |
| Cambridge-MIT Institute | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| department | `HR_ORG_UNIT.HR_DEPARTMENT_NAME` |
| Political Science | `HR_ORG_UNIT.HR_DEPARTMENT_NAME` |
| department name | `HR_ORG_UNIT.HR_DEPARTMENT_NAME` |
| department code | `HR_ORG_UNIT.HR_DEPARTMENT_CODE` |
| department hierarchy level 2 name | `MASTER_DEPT_HIERARCHY.MASTER_DEPT_HIER_LEVEL_2_NAME` |
| total number of organizations in the same department | `HR_ORG_UNIT.HR_DEPARTMENT_NAME` |
| department long name | `HR_ORG_UNIT.HR_DEPARTMENT_NAME_LONG` |

### Join keys

- `HR_ORG_UNIT.DLC_KEY` = `MASTER_DEPT_HIERARCHY.DLC_KEY`
- `FCLT_ORGANIZATION.DLC_KEY` = `HR_ORG_UNIT.DLC_KEY`

### Domain knowledge

- "except Cambridge-MIT Institute" is predicated by "TABLE.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')"
- "Course 17" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"

### Sub-questions

#### 1.

> Show the organization name, department name, department code, and department hierarchy level 2 name for each organization,  
> along with dense ranks partitioned by department long name ordered by department long name, for organizations that have a non-null description, belong to the 'Standard Hierarchy' type, are not the 'Cambridge-MIT Institute',  
> and where the department is 'Political Science' (Course 17).

```sql
SELECT f.ORGANIZATION_NAME, h.HR_DEPARTMENT_NAME, h.HR_DEPARTMENT_CODE, m.MASTER_DEPT_HIER_LEVEL_2_NAME,
       DENSE_RANK() OVER (PARTITION BY h.HR_DEPARTMENT_NAME_LONG
                          ORDER BY h.HR_DEPARTMENT_NAME_LONG) AS window_column
FROM MASTER_DEPT_HIERARCHY m
JOIN HR_ORG_UNIT h ON m.DLC_KEY = h.DLC_KEY
JOIN FCLT_ORGANIZATION f ON h.DLC_KEY = f.DLC_KEY
WHERE f.DESCRIPTION IS NOT NULL
    AND m.HIERARCHY_TYPE = 'Standard Hierarchy'
    AND f.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')
    AND h.HR_DEPARTMENT_NAME = 'Political Science'
```

---

## dw_85

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each organization whose organization level is 5 and is not 'ADMISSIONS',  
> show the organization name, description, the corresponding space unit name, and the total number of space units per organization,  
> but exclude organizations with organization IDs '138' and '250'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.ORGANIZATION_NAME, t0.DESCRIPTION, t1.SPACE_UNIT
     FROM FCLT_ORGANIZATION t0
     JOIN SPACE_UNIT t1 ON t0.DLC_KEY = t1.DLC_KEY
     WHERE t0.ORGANIZATION_LEVEL = 5
         AND t0.ORGANIZATION_NAME <> 'ADMISSIONS'
         AND t0.ORGANIZATION_ID NOT IN ('138', '250'))
SELECT inner_cte.ORGANIZATION_NAME, inner_cte.DESCRIPTION, inner_cte.SPACE_UNIT, org_counts.Total_Space_Units
FROM inner_cte
JOIN
    (SELECT t0.ORGANIZATION_NAME, COUNT(DISTINCT t1.SPACE_UNIT) AS Total_Space_Units
     FROM FCLT_ORGANIZATION t0
     JOIN SPACE_UNIT t1 ON t0.DLC_KEY = t1.DLC_KEY
     WHERE t0.ORGANIZATION_LEVEL = 5
         AND t0.ORGANIZATION_NAME <> 'ADMISSIONS'
         AND t0.ORGANIZATION_ID NOT IN ('138', '250')
     GROUP BY t0.ORGANIZATION_NAME) AS org_counts ON inner_cte.ORGANIZATION_NAME = org_counts.ORGANIZATION_NAME
```

### Tables

`FCLT_ORGANIZATION`, `SPACE_UNIT`

### Column mapping

| Phrase | Columns |
|---|---|
| organization name | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| organization level | `FCLT_ORGANIZATION.ORGANIZATION_LEVEL` |
| organization description | `FCLT_ORGANIZATION.DESCRIPTION` |
| organization ID | `FCLT_ORGANIZATION.ORGANIZATION_ID` |
| space unit name | `SPACE_UNIT.SPACE_UNIT` |
| number of space units | `SPACE_UNIT.SPACE_UNIT` |

### Join keys

- `FCLT_ORGANIZATION.DLC_KEY` = `SPACE_UNIT.DLC_KEY`

### Domain knowledge

- "admissions" is predicated by "TABLE.ORGANIZATION_NAME = 'ADMISSIONS'"
- "exclude organizations '138' and '250'" is predicated by "TABLE.ORGANIZATION_ID NOT IN ('138', '250')"

### Sub-questions

#### 1.

> For each organization whose organization level is 5 and is not 'ADMISSIONS',  
> show the organization name, description, the corresponding space unit name, and assign row numbers within a window of 2 preceding and 1 following rows ordered by the space unit name,  
> but exclude organizations with organization IDs '138' and '250'.

```sql
SELECT t0.ORGANIZATION_NAME, t0.DESCRIPTION, t1.SPACE_UNIT,
       ROW_NUMBER() OVER (
                          ORDER BY t1.SPACE_UNIT ROWS BETWEEN 2 PRECEDING AND 1 FOLLOWING) AS window_column
FROM FCLT_ORGANIZATION t0
JOIN SPACE_UNIT t1 ON t0.DLC_KEY = t1.DLC_KEY
WHERE t0.ORGANIZATION_LEVEL = 5
    AND t0.ORGANIZATION_NAME <> 'ADMISSIONS'
    AND t0.ORGANIZATION_ID NOT IN ('138', '250')
```

---

## dw_86

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department,  
> what are the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered by that department (with more than 0 total units),  
> along with the department's full name and the number of such subjects per department?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, AVG(s.TOTAL_UNITS) AS avg_total_units, VARIANCE(s.TOTAL_UNITS) AS total_units_variance,
            STDDEV(s.TOTAL_UNITS) AS total_units_stddev
     FROM SIS_DEPARTMENT d
     JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND s.TOTAL_UNITS > 0
     GROUP BY d.DEPARTMENT_NAME)
SELECT ic.DEPARTMENT_NAME, d.DEPARTMENT_FULL_NAME, ic.avg_total_units, ic.total_units_variance, ic.total_units_stddev,
       subj_count.subject_count
FROM inner_cte ic
JOIN SIS_DEPARTMENT d ON ic.DEPARTMENT_NAME = d.DEPARTMENT_NAME
JOIN
    (SELECT d2.DEPARTMENT_NAME, COUNT(*) AS subject_count
     FROM SIS_DEPARTMENT d2
     JOIN SUBJECT_OFFERED_SUMMARY s2 ON d2.DEPARTMENT_CODE = s2.OFFER_DEPT_CODE
     WHERE d2.IS_DEGREE_GRANTING = 'Y'
         AND s2.TOTAL_UNITS > 0
     GROUP BY d2.DEPARTMENT_NAME) subj_count ON ic.DEPARTMENT_NAME = subj_count.DEPARTMENT_NAME
ORDER BY ic.total_units_variance DESC;
```

### Tables

`SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| average of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| variance of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| standard deviation of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| department's full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| number of such subjects per department | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> what are the average, variance, and standard deviation of the total units for subjects offered by that department,  
> considering only departments that grant degrees, subjects with more than 0 total units, and specifically for the Mathematics department (Course 18)?

```sql
SELECT d.DEPARTMENT_NAME, AVG(s.TOTAL_UNITS) AS avg_total_units, VARIANCE(s.TOTAL_UNITS) AS total_units_variance,
       STDDEV(s.TOTAL_UNITS) AS total_units_stddev
FROM SIS_DEPARTMENT d
JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND s.TOTAL_UNITS > 0
    AND d.DEPARTMENT_NAME = 'Mathematics'
GROUP BY d.DEPARTMENT_NAME
ORDER BY total_units_variance DESC;
```

---

## dw_87

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For students whose department is 'Electrical Eng & Computer Sci' (Course 6),  
> show their MIT ID, full name, employee type, email address, department name, student year, and assign row numbers within each employee type group ordered by MIT ID.  
> Additionally, only include those whose employee type is 'Student'.  
> For each such student, also show the total number of students in 'Electrical Eng & Computer Sci' (Course 6).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.MIT_ID, t0.FULL_NAME, t0.EMPLOYEE_TYPE, t1.EMAIL_ADDRESS, t1.DEPARTMENT_NAME, t1.STUDENT_YEAR,
            ROW_NUMBER() OVER (PARTITION BY t0.EMPLOYEE_TYPE
                               ORDER BY t0.MIT_ID) AS window_column
     FROM SE_PERSON t0
     JOIN MIT_STUDENT_DIRECTORY t1 ON t0.FULL_NAME = t1.FULL_NAME
     WHERE t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'
         AND t0.EMPLOYEE_TYPE = 'Student'
         AND t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci')
SELECT i.MIT_ID, i.FULL_NAME, i.EMPLOYEE_TYPE, i.EMAIL_ADDRESS, i.DEPARTMENT_NAME, i.STUDENT_YEAR, i.window_column,
       s.total_students
FROM inner_cte i
JOIN
    (SELECT COUNT(*) AS total_students
     FROM SE_PERSON t0
     JOIN MIT_STUDENT_DIRECTORY t1 ON t0.FULL_NAME = t1.FULL_NAME
     WHERE t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'
         AND t0.EMPLOYEE_TYPE = 'Student'
         AND t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci') s ON 1=1;
```

### Tables

`SE_PERSON`, `MIT_STUDENT_DIRECTORY`

### Column mapping

| Phrase | Columns |
|---|---|
| MIT ID | `SE_PERSON.MIT_ID` |
| full name | `SE_PERSON.FULL_NAME`<br>`MIT_STUDENT_DIRECTORY.FULL_NAME` |
| employee type | `SE_PERSON.EMPLOYEE_TYPE` |
| email address | `MIT_STUDENT_DIRECTORY.EMAIL_ADDRESS` |
| department name | `MIT_STUDENT_DIRECTORY.DEPARTMENT_NAME` |
| student year | `MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |
| Electrical Eng & Computer Sci | `MIT_STUDENT_DIRECTORY.DEPARTMENT_NAME` |
| Student | `SE_PERSON.EMPLOYEE_TYPE` |

### Join keys

- `MIT_STUDENT_DIRECTORY.FULL_NAME` = `SE_PERSON.FULL_NAME`

### Domain knowledge

- "student" is predicated by "TABLE.EMPLOYEE_TYPE = 'Student'"
- "Course 6" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"

### Sub-questions

#### 1.

> For students whose department is 'Electrical Eng & Computer Sci' (Course 6),  
> show their MIT ID, full name, employee type, email address, department name, student year, and assign row numbers within each employee type group ordered by MIT ID.  
> Additionally, only include those whose employee type is 'Student'.

```sql
SELECT t0.MIT_ID, t0.FULL_NAME, t0.EMPLOYEE_TYPE, t1.EMAIL_ADDRESS, t1.DEPARTMENT_NAME, t1.STUDENT_YEAR,
       ROW_NUMBER() OVER (PARTITION BY t0.EMPLOYEE_TYPE
                          ORDER BY t0.MIT_ID) AS window_column
FROM SE_PERSON t0
JOIN MIT_STUDENT_DIRECTORY t1 ON t0.FULL_NAME = t1.FULL_NAME
WHERE t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'
    AND t0.EMPLOYEE_TYPE = 'Student'
    AND t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci' -- Course 6
```

---

## dw_88

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For rooms with an area greater than 100 and an access level of 1, in the Stata building,  
> show the building room identifier, the room's area, the organization name, the building number, and the building's postal code, and assign row numbers within a window of 2 preceding and 1 following rows ordered by the building number from the building address,  
> excluding rooms belonging to the department of facilities.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fr.BUILDING_ROOM, fr.AREA, fr.ORGANIZATION_NAME, fba.BUILDING_NUMBER
     FROM FCLT_ROOMS fr
     JOIN FCLT_BUILDING_ADDRESS fba ON fr.FCLT_BUILDING_KEY = fba.FCLT_BUILDING_KEY
     WHERE fr.AREA > 100
         AND fr.ACCESS_LEVEL = 1
         AND fba.BUILDING_NUMBER = '32'
         AND fr.ORGANIZATION_NAME <> 'DP OF FACILITIES')
SELECT inner_cte.BUILDING_ROOM, inner_cte.AREA, inner_cte.ORGANIZATION_NAME, inner_cte.BUILDING_NUMBER, fba.POSTAL_CODE,
       ROW_NUMBER() OVER (
                          ORDER BY inner_cte.BUILDING_NUMBER ROWS BETWEEN 2 PRECEDING AND 1 FOLLOWING) AS row_num_window
FROM inner_cte
JOIN FCLT_BUILDING_ADDRESS fba ON inner_cte.BUILDING_NUMBER = fba.BUILDING_NUMBER
ORDER BY inner_cte.BUILDING_NUMBER;
```

### Tables

`FCLT_ROOMS`, `FCLT_BUILDING_ADDRESS`

### Column mapping

| Phrase | Columns |
|---|---|
| rooms with an area greater than 100 | `FCLT_ROOMS.AREA` |
| access level of 1 | `FCLT_ROOMS.ACCESS_LEVEL` |
| Stata building | `FCLT_BUILDING_ADDRESS.BUILDING_NUMBER` |
| building room identifier | `FCLT_ROOMS.BUILDING_ROOM` |
| room's area | `FCLT_ROOMS.AREA` |
| organization name | `FCLT_ROOMS.ORGANIZATION_NAME` |
| building number | `FCLT_BUILDING_ADDRESS.BUILDING_NUMBER` |
| building's postal code | `FCLT_BUILDING_ADDRESS.POSTAL_CODE` |
| excluding rooms belonging to the department of facilities | `FCLT_ROOMS.ORGANIZATION_NAME` |

### Join keys

- `FCLT_BUILDING_ADDRESS.FCLT_BUILDING_KEY` = `FCLT_ROOMS.FCLT_BUILDING_KEY`

### Domain knowledge

- "department of facilities" is predicated by "TABLE.ORGANIZATION_NAME = 'DP OF FACILITIES'"
- "Stata building" is predicated by "TABLE.BUILDING_KEY = '32'"

### Sub-questions

#### 1.

> For rooms with an area greater than 100 and an access level of 1, in the Stata building,  
> show the building room identifier, the room's area, the organization name, and assign row numbers within a window of 2 preceding and 1 following rows ordered by the building number from the building address,  
> excluding rooms belonging to the department of facilities.

```sql
SELECT fr.BUILDING_ROOM, fr.AREA, fr.ORGANIZATION_NAME,
       ROW_NUMBER() OVER (
                          ORDER BY fba.BUILDING_NUMBER ROWS BETWEEN 2 PRECEDING AND 1 FOLLOWING) AS row_num_window
FROM FCLT_ROOMS fr
JOIN FCLT_BUILDING_ADDRESS fba ON fr.FCLT_BUILDING_KEY = fba.FCLT_BUILDING_KEY
WHERE fr.AREA > 100
    AND fr.ACCESS_LEVEL = 1
    AND fba.BUILDING_NUMBER = '32'
    AND fr.ORGANIZATION_NAME <> 'DP OF FACILITIES'
```

---

## dw_89

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> List the department code, department name, school name, subject code, subject code description, and the total number of unique courses and total units for each degree-granting department with a department budget code above 100000,  
> excluding the Political Science department (Course 17).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, d.SCHOOL_NAME, COUNT(DISTINCT c.SUBJECT_CODE) AS num_unique_courses,
            SUM(c.TOTAL_UNITS) AS total_units
     FROM SIS_DEPARTMENT d
     JOIN CIS_COURSE_CATALOG c ON d.DEPARTMENT_CODE = c.DEPARTMENT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND d.DEPT_BUDGET_CODE > 100000
         AND d.DEPARTMENT_NAME <> 'Political Science'
         AND d.DEPARTMENT_CODE <> '17'
     GROUP BY d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, d.SCHOOL_NAME)
SELECT ic.DEPARTMENT_CODE, ic.DEPARTMENT_NAME, ic.SCHOOL_NAME, ssc.SUBJECT_CODE, ssc.SUBJECT_CODE_DESC,
       ic.num_unique_courses, ic.total_units
FROM inner_cte ic
JOIN SIS_SUBJECT_CODE ssc ON ic.DEPARTMENT_CODE = ssc.DEPARTMENT_CODE
ORDER BY ic.DEPARTMENT_CODE, ssc.SUBJECT_CODE;
```

### Tables

`SIS_DEPARTMENT`, `CIS_COURSE_CATALOG`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`SIS_SUBJECT_CODE.DEPARTMENT_CODE` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| subject code | `CIS_COURSE_CATALOG.SUBJECT_CODE`<br>`SIS_SUBJECT_CODE.SUBJECT_CODE` |
| subject code description | `SIS_SUBJECT_CODE.SUBJECT_CODE_DESC` |
| unique courses | `CIS_COURSE_CATALOG.SUBJECT_CODE` |
| total units | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| degree-granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department budget code | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| Political Science | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_CODE = '17'"

### Sub-questions

#### 1.

> For each department that is degree-granting, has a department budget code above 100000, and is not the Political Science department, give the department code, department name, school name, the number of unique courses offered by the department, and the total number of units for all those courses,  
> excluding the Political Science department (Course 17).

```sql
SELECT d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, d.SCHOOL_NAME, COUNT(DISTINCT c.SUBJECT_CODE) AS num_unique_courses,
       SUM(c.TOTAL_UNITS) AS total_units
FROM SIS_DEPARTMENT d
JOIN CIS_COURSE_CATALOG c ON d.DEPARTMENT_CODE = c.DEPARTMENT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND d.DEPT_BUDGET_CODE > 100000
    AND d.DEPARTMENT_NAME <> 'Political Science'
    AND d.DEPARTMENT_CODE <> '17'
GROUP BY d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, d.SCHOOL_NAME
ORDER BY d.DEPARTMENT_CODE ;
```

---

## dw_90

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each floor in the Fairchild Building,  
> provide the floor number, the building's long name, and calculate the range and variance of the area of rooms located on that floor,  
> considering only rooms with an access level of 1 or 2,  
> and only include floors in academic buildings.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fb.BUILDING_NAME_LONG, fr.FCLT_FLOOR_KEY, fr.AREA
     FROM FCLT_ROOMS fr
     JOIN FCLT_BUILDING fb ON fr.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
     WHERE fr.ACCESS_LEVEL IN (1, 2)
         AND fb.BUILDING_TYPE = 'ACADEMIC'
         AND fb.FCLT_BUILDING_KEY = '36')
SELECT f.FLOOR, i.BUILDING_NAME_LONG, MAX(i.AREA) - MIN(i.AREA) AS area_range,
       VARIANCE(i.AREA) AS area_variance
FROM inner_cte i
JOIN FCLT_FLOOR f ON i.FCLT_FLOOR_KEY = f.FCLT_FLOOR_KEY
GROUP BY f.FLOOR, i.BUILDING_NAME_LONG
```

### Tables

`FCLT_ROOMS`, `FCLT_FLOOR`, `FCLT_BUILDING`

### Column mapping

| Phrase | Columns |
|---|---|
| floor number | `FCLT_FLOOR.FLOOR` |
| building's long name | `FCLT_BUILDING.BUILDING_NAME_LONG` |
| area of rooms | `FCLT_ROOMS.AREA` |
| access level of 1 or 2 | `FCLT_ROOMS.ACCESS_LEVEL` |
| floors in academic buildings | `FCLT_BUILDING.BUILDING_TYPE` |
| Fairchild Building | `FCLT_BUILDING.FCLT_BUILDING_KEY` |

### Join keys

- `FCLT_FLOOR.FCLT_BUILDING_KEY` = `FCLT_ROOMS.FCLT_BUILDING_KEY`
- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_FLOOR.FCLT_BUILDING_KEY`

### Domain knowledge

- "academic building" is predicated by "TABLE.BUILDING_TYPE = 'ACADEMIC'"
- "Fairchild Building" is predicated by "TABLE.BUILDING_KEY = 36"

### Sub-questions

#### 1.

> For each building,  
> provide the building's long name and calculate the range and variance of the area of rooms located in that building,  
> considering only rooms with an access level of 1 or 2,  
> and only include buildings that are academic buildings and are the Fairchild Building.

```sql
SELECT fb.BUILDING_NAME_LONG, MAX(fr.AREA) - MIN(fr.AREA) AS area_range, VARIANCE(fr.AREA) AS area_variance
FROM FCLT_ROOMS fr
JOIN FCLT_BUILDING fb ON fr.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
WHERE fr.ACCESS_LEVEL IN (1, 2)
    AND fb.BUILDING_TYPE = 'ACADEMIC'
    AND fb.FCLT_BUILDING_KEY = '36'
GROUP BY fb.BUILDING_NAME_LONG
```

---

## dw_91

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department (excluding Political Science),  
> list the department name, the number of graduate students, and the number of unique graduate-level courses offered by that department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, COUNT(msd.FULL_NAME) AS graduate_student_count, sd.DEPARTMENT_CODE
     FROM MIT_STUDENT_DIRECTORY msd
     JOIN SIS_DEPARTMENT sd ON msd.DEPARTMENT = sd.DEPARTMENT_CODE
     WHERE msd.STUDENT_YEAR = 'G'
         AND sd.DEPARTMENT_CODE <> '17'
         AND sd.DEPARTMENT_NAME <> 'Political Science'
     GROUP BY sd.DEPARTMENT_NAME, sd.DEPARTMENT_CODE)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.graduate_student_count,
       COUNT(DISTINCT scd.SIS_COURSE_DESCRIPTION_KEY) AS num_graduate_courses
FROM inner_cte
LEFT JOIN SIS_COURSE_DESCRIPTION scd ON inner_cte.DEPARTMENT_CODE = scd.DEPARTMENT
AND scd.COURSE_LEVEL = 'G'
GROUP BY inner_cte.DEPARTMENT_NAME, inner_cte.graduate_student_count
ORDER BY inner_cte.graduate_student_count DESC
LIMIT 10;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `MIT_STUDENT_DIRECTORY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| graduate students | `MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |
| number of graduate students | `MIT_STUDENT_DIRECTORY.FULL_NAME` |
| graduate-level courses | `SIS_COURSE_DESCRIPTION.COURSE_LEVEL` |
| unique graduate-level courses | `SIS_COURSE_DESCRIPTION.SIS_COURSE_DESCRIPTION_KEY` |
| courses offered by that department | `SIS_COURSE_DESCRIPTION.DEPARTMENT` |
| excluding Political Science | `SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_CODE = '17'"

### Sub-questions

#### 1.

> List the top 10 departments by the number of graduate students, showing the department name and the count of graduate students in each department,  
> but exclude the Political Science department (Course 17) from the results.

```sql
SELECT sd.DEPARTMENT_NAME, COUNT(msd.FULL_NAME) AS graduate_student_count
FROM MIT_STUDENT_DIRECTORY msd
JOIN SIS_DEPARTMENT sd ON msd.DEPARTMENT = sd.DEPARTMENT_CODE
WHERE msd.STUDENT_YEAR = 'G'
    AND sd.DEPARTMENT_CODE <> '17'
    AND sd.DEPARTMENT_NAME <> 'Political Science'
GROUP BY sd.DEPARTMENT_NAME
ORDER BY graduate_student_count DESC
LIMIT 10;
```

---

## dw_92

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each subject offered by degree-granting departments with a non-null subject code description in the Mathematics department (Course 18),  
> list the subject title, total units, department name, and school name,  
> along with the dense rank over the department code ordered by department code.  
> Additionally, include the subject code and subject code description for each subject.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT s.SUBJECT_TITLE, s.TOTAL_UNITS, d.DEPARTMENT_NAME, d.SCHOOL_NAME,
            DENSE_RANK() OVER (PARTITION BY d.DEPARTMENT_CODE
                               ORDER BY d.DEPARTMENT_CODE) AS window_column
     FROM SUBJECT_OFFERED_SUMMARY s
     JOIN SIS_DEPARTMENT d ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
     JOIN SIS_SUBJECT_CODE sc ON sc.DEPARTMENT_CODE = d.DEPARTMENT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND sc.SUBJECT_CODE_DESC IS NOT NULL
         AND d.DEPARTMENT_NAME = 'Mathematics')
SELECT inner_cte.SUBJECT_TITLE, inner_cte.TOTAL_UNITS, inner_cte.DEPARTMENT_NAME, inner_cte.SCHOOL_NAME,
       inner_cte.window_column, sc.SUBJECT_CODE, sc.SUBJECT_CODE_DESC
FROM inner_cte
JOIN SIS_SUBJECT_CODE sc ON sc.DEPARTMENT_NAME = inner_cte.DEPARTMENT_NAME
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| subject title | `SUBJECT_OFFERED_SUMMARY.SUBJECT_TITLE` |
| total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| dense rank over the department code | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| subject code | `SIS_SUBJECT_CODE.SUBJECT_CODE` |
| subject code description | `SIS_SUBJECT_CODE.SUBJECT_CODE_DESC` |
| degree-granting departments | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Mathematics department (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| non-null subject code description | `SIS_SUBJECT_CODE.SUBJECT_CODE_DESC` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> List the subject title, total units, department name, and school name for each subject offered,  
> along with dense ranks over the department code ordered by department code, for subjects offered by departments that are degree granting, have a non-null subject code description, and are in the Mathematics department (Course 18).

```sql
SELECT s.SUBJECT_TITLE, s.TOTAL_UNITS, d.DEPARTMENT_NAME, d.SCHOOL_NAME,
       DENSE_RANK() OVER (PARTITION BY d.DEPARTMENT_CODE
                          ORDER BY d.DEPARTMENT_CODE) AS window_column
FROM SUBJECT_OFFERED_SUMMARY s
JOIN SIS_DEPARTMENT d ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
JOIN SIS_SUBJECT_CODE sc ON sc.DEPARTMENT_CODE = d.DEPARTMENT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND sc.SUBJECT_CODE_DESC IS NOT NULL
    AND d.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_93

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each subject offered by the Chemistry department (Course 5),  
> show the number of enrolled students, the subject title, the academic year, the term code, and the dense rank over the offering department code (ordered by the offering department code),  
> but only for terms where the number of enrolled students is greater than 0, the term status indicator is 'P', and the course has materials.  
> Additionally,  
> only include results for subjects where the number of enrolled students is above the average number of enrolled students for Chemistry subjects in the same academic year.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t1.NUM_ENROLLED_STUDENTS, t1.SUBJECT_TITLE, t0.ACADEMIC_YEAR, t0.TERM_CODE,
            DENSE_RANK() OVER (PARTITION BY t1.OFFER_DEPT_CODE
                               ORDER BY t1.OFFER_DEPT_CODE) AS window_column
     FROM ACADEMIC_TERMS_ALL t0
     JOIN TIP_SUBJECT_OFFERED t1 ON t0.TERM_CODE = t1.TERM_CODE
     WHERE t1.NUM_ENROLLED_STUDENTS > 0
         AND t0.TERM_STATUS_INDICATOR = 'P'
         AND t1.OFFER_DEPT_NAME = 'Chemistry'
         AND t1.IS_NO_COURSE_MATERIAL = 'N')
SELECT ic.NUM_ENROLLED_STUDENTS, ic.SUBJECT_TITLE, ic.ACADEMIC_YEAR, ic.TERM_CODE, ic.window_column
FROM inner_cte ic
JOIN
    (SELECT ACADEMIC_YEAR, AVG(NUM_ENROLLED_STUDENTS) AS avg_enrolled
     FROM inner_cte
     GROUP BY ACADEMIC_YEAR) avg_cte ON ic.ACADEMIC_YEAR = avg_cte.ACADEMIC_YEAR
WHERE ic.NUM_ENROLLED_STUDENTS > avg_cte.avg_enrolled
```

### Tables

`ACADEMIC_TERMS_ALL`, `TIP_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subject title | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| term code | `ACADEMIC_TERMS_ALL.TERM_CODE` |
| offering department code | `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE` |
| Chemistry department (Course 5) | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| term status indicator | `ACADEMIC_TERMS_ALL.TERM_STATUS_INDICATOR` |
| course has materials | `TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "courses with materials" is predicated by "TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL = 'N'"
- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> Show the number of enrolled students, the subject title, the academic year, and the term code for each subject offered by the Chemistry department (Course 5),  
> along with dense ranks over the offering department code ordered by the offering department code, for terms where the number of enrolled students is greater than 0, the term status indicator is 'P',  
> and only include courses with materials.

```sql
SELECT t1.NUM_ENROLLED_STUDENTS, t1.SUBJECT_TITLE, t0.ACADEMIC_YEAR, t0.TERM_CODE,
       DENSE_RANK() OVER (PARTITION BY t1.OFFER_DEPT_CODE
                          ORDER BY t1.OFFER_DEPT_CODE) AS window_column
FROM ACADEMIC_TERMS_ALL t0
JOIN TIP_SUBJECT_OFFERED t1 ON t0.TERM_CODE = t1.TERM_CODE
WHERE t1.NUM_ENROLLED_STUDENTS > 0
    AND t0.TERM_STATUS_INDICATOR = 'P'
    AND t1.OFFER_DEPT_NAME = 'Chemistry'
    AND t1.IS_NO_COURSE_MATERIAL = 'N'
```

---

## dw_94

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year and department,  
> what is the average, minimum, and maximum of the total units for subjects offered in that year and department,  
> considering only subjects that are offered in the current term, have more than 0 total units, and are in the Mathematics department (Course 18)?  
> Also,  
> for each such group,  
> what is the deviation of the average total units from the overall average total units for all such Mathematics subjects in the current term?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME, SUBJECT_SUMMARY.TOTAL_UNITS
     FROM COURSE_CATALOG_SUBJECT_OFFERED
     JOIN ACADEMIC_TERMS_ALL ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS_ALL.TERM_CODE
     JOIN SUBJECT_SUMMARY ON ACADEMIC_TERMS_ALL.TERM_CODE = SUBJECT_SUMMARY.TERM_CODE
     WHERE ACADEMIC_TERMS_ALL.IS_CURRENT_TERM = 'Y'
         AND SUBJECT_SUMMARY.TOTAL_UNITS > 0
         AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics')
SELECT ic.ACADEMIC_YEAR, ic.DEPARTMENT_NAME, AVG(ic.TOTAL_UNITS) AS avg_total_units,
       MIN(ic.TOTAL_UNITS) AS min_total_units, MAX(ic.TOTAL_UNITS) AS max_total_units,
       (AVG(ic.TOTAL_UNITS) - overall.avg_total_units) AS deviation_from_overall_avg
FROM inner_cte ic
CROSS JOIN
    (SELECT AVG(TOTAL_UNITS) AS avg_total_units
     FROM inner_cte) overall
GROUP BY ic.ACADEMIC_YEAR, ic.DEPARTMENT_NAME, overall.avg_total_units
ORDER BY deviation_from_overall_avg DESC;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS_ALL`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| average total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| minimum total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| maximum total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| subjects offered in that year and department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME`<br>`ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| current term | `ACADEMIC_TERMS_ALL.IS_CURRENT_TERM` |
| more than 0 total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| deviation of the average total units from the overall average | `SUBJECT_SUMMARY.TOTAL_UNITS` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year and department,  
> what is the variance and standard deviation of the total units for subjects offered in that year and department,  
> considering only subjects that are offered in the current term, have more than 0 total units, and are in the Mathematics department (Course 18)?

```sql
SELECT ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME,
       VARIANCE(SUBJECT_SUMMARY.TOTAL_UNITS) AS total_units_variance, STDDEV(SUBJECT_SUMMARY.TOTAL_UNITS) AS total_units_stddev
FROM COURSE_CATALOG_SUBJECT_OFFERED
JOIN ACADEMIC_TERMS_ALL ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS_ALL.TERM_CODE
JOIN SUBJECT_SUMMARY ON ACADEMIC_TERMS_ALL.TERM_CODE = SUBJECT_SUMMARY.TERM_CODE
WHERE ACADEMIC_TERMS_ALL.IS_CURRENT_TERM = 'Y'
    AND SUBJECT_SUMMARY.TOTAL_UNITS > 0
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME
ORDER BY total_units_variance DESC;
```

---

## dw_95

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For all subjects offered in the academic year 2024 by the Mathematics department,  
> show the subject code, subject title, term description, and the rank of each subject within its term description group ordered by subject code,  
> but only include those terms where at least 3 Mathematics subjects are offered in 2024.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.SUBJECT_CODE, t0.SUBJECT_TITLE, t1.TERM_DESCRIPTION,
            RANK() OVER (PARTITION BY t1.TERM_DESCRIPTION
                         ORDER BY t0.SUBJECT_CODE) AS window_column
     FROM COURSE_CATALOG_SUBJECT_OFFERED t0
     JOIN ACADEMIC_TERMS t1 ON t0.TERM_CODE = t1.TERM_CODE
     WHERE t0.ACADEMIC_YEAR = 2024
         AND t0.DEPARTMENT_NAME = 'Mathematics'),
     TermCounts AS
    (SELECT TERM_DESCRIPTION, COUNT(*) AS subject_count
     FROM inner_cte
     GROUP BY TERM_DESCRIPTION
     HAVING COUNT(*) >= 3)
SELECT ic.SUBJECT_CODE, ic.SUBJECT_TITLE, ic.TERM_DESCRIPTION, ic.window_column
FROM inner_cte ic
JOIN TermCounts tc ON ic.TERM_DESCRIPTION = tc.TERM_DESCRIPTION;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE`<br>`COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| subject code | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| term description | `ACADEMIC_TERMS.TERM_DESCRIPTION` |
| rank |  |
| academic year 2024 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For all subjects offered in the academic year 2024 by the Mathematics department,  
> show the subject code, subject title, term description, and the rank of each subject within its term description group ordered by subject code.

```sql
SELECT t0.SUBJECT_CODE, t0.SUBJECT_TITLE, t1.TERM_DESCRIPTION,
       RANK() OVER (PARTITION BY t1.TERM_DESCRIPTION
                    ORDER BY t0.SUBJECT_CODE) AS window_column
FROM COURSE_CATALOG_SUBJECT_OFFERED t0
JOIN ACADEMIC_TERMS t1 ON t0.TERM_CODE = t1.TERM_CODE
WHERE t0.ACADEMIC_YEAR = 2024
    AND t0.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_96

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the average and variance of the total units for all degree-granting courses with non-null total units, and also show the difference between each course's total units and the department's average total units.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT scd.DEPARTMENT_NAME, ccc.TOTAL_UNITS
     FROM SIS_COURSE_DESCRIPTION scd
     JOIN SIS_SUBJECT_CODE ssc ON scd.COURSE = ssc.SUBJECT_CODE
     JOIN CIS_COURSE_CATALOG ccc ON ssc.SUBJECT_CODE = ccc.SUBJECT_CODE
     WHERE scd.IS_DEGREE_GRANTING = 'Y'
         AND ccc.TOTAL_UNITS IS NOT NULL),
     dept_stats AS
    (SELECT DEPARTMENT_NAME, AVG(TOTAL_UNITS) AS avg_total_units, VARIANCE(TOTAL_UNITS) AS total_units_variance
     FROM inner_cte
     GROUP BY DEPARTMENT_NAME)
SELECT ic.DEPARTMENT_NAME, ic.TOTAL_UNITS, ds.avg_total_units, ds.total_units_variance,
       (ic.TOTAL_UNITS - ds.avg_total_units) AS deviation_from_avg
FROM inner_cte ic
JOIN dept_stats ds ON ic.DEPARTMENT_NAME = ds.DEPARTMENT_NAME
ORDER BY ic.DEPARTMENT_NAME, deviation_from_avg DESC;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_SUBJECT_CODE`, `CIS_COURSE_CATALOG`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| department name | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| total units | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| degree-granting courses | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| non-null total units | `CIS_COURSE_CATALOG.TOTAL_UNITS` |

### Join keys

- `SIS_COURSE_DESCRIPTION.COURSE` = `SIS_SUBJECT_CODE.SUBJECT_CODE`
- `CIS_COURSE_CATALOG.SUBJECT_CODE` = `SIS_SUBJECT_CODE.SUBJECT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT = '18'"

### Sub-questions

#### 1.

> For each department,  
> provide the department name and calculate the average and variance of the total units for all courses offered by that department,  
> considering only courses that are degree granting, have a non-null total units value, and are in the Mathematics department (Course 18).

```sql
SELECT scd.DEPARTMENT_NAME, AVG(ccc.TOTAL_UNITS) AS avg_total_units, VARIANCE(ccc.TOTAL_UNITS) AS total_units_variance
FROM SIS_COURSE_DESCRIPTION scd
JOIN SIS_SUBJECT_CODE ssc ON scd.COURSE = ssc.SUBJECT_CODE
JOIN CIS_COURSE_CATALOG ccc ON ssc.SUBJECT_CODE = ccc.SUBJECT_CODE
WHERE scd.IS_DEGREE_GRANTING = 'Y'
    AND ccc.TOTAL_UNITS IS NOT NULL
    AND scd.DEPARTMENT_NAME = 'Mathematics'
    AND scd.DEPARTMENT = '18'
GROUP BY scd.DEPARTMENT_NAME
ORDER BY total_units_variance DESC;
```

---

## dw_97

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year after 2015,  
> how many subject materials with status 'EO' were offered for subjects with more than 5 total units by the Mathematics department (Course 18)?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT COUNT(*) AS eo_materials_after_2015_with_high_units_math, at.ACADEMIC_YEAR
     FROM TIP_DETAIL td
     JOIN ACADEMIC_TERMS AT ON td.TERM_CODE = at.TERM_CODE
     JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
     AND td.SUBJECT_ID = ss.SUBJECT_ID
     WHERE td.TIP_MATERIAL_STATUS_KEY = 'EO'
         AND at.ACADEMIC_YEAR > 2015
         AND ss.TOTAL_UNITS > 5
         AND ss.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY at.ACADEMIC_YEAR)
SELECT ACADEMIC_YEAR, eo_materials_after_2015_with_high_units_math
FROM inner_cte;
```

### Tables

`TIP_DETAIL`, `ACADEMIC_TERMS`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year after 2015 | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| subject materials | `TIP_DETAIL.TIP_MATERIAL_STATUS_KEY` |
| status 'EO' | `TIP_DETAIL.TIP_MATERIAL_STATUS_KEY` |
| subjects with more than 5 total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| Mathematics department (Course 18) | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `TIP_DETAIL.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> Count how many subject materials with status 'EO' were offered in academic years after 2015, for which the corresponding subject had more than 5 total units,  
> and which were offered by the Mathematics department (Course 18).

```sql
SELECT COUNT(*) AS eo_materials_after_2015_with_high_units_math
FROM TIP_DETAIL td
JOIN ACADEMIC_TERMS AT ON td.TERM_CODE = at.TERM_CODE
JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
AND td.SUBJECT_ID = ss.SUBJECT_ID
WHERE td.TIP_MATERIAL_STATUS_KEY = 'EO'
    AND at.ACADEMIC_YEAR > 2015
    AND ss.TOTAL_UNITS > 5
    AND ss.DEPARTMENT_NAME = 'Mathematics';
```

---

## dw_98

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the variance and standard deviation (using STDDEV only and never STDDEV_POP) of the total units of subjects offered by that department (considering only subjects that are offered this year, are letter graded, and are in the Mathematics department),  
> as well as the school name and the department phone number.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT scd.DEPARTMENT_NAME, VARIANCE(ccso.TOTAL_UNITS) AS total_units_variance,
            STDDEV(ccso.TOTAL_UNITS) AS total_units_stddev
     FROM SIS_COURSE_DESCRIPTION scd
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON scd.COURSE = ccso.SUBJECT_CODE
     WHERE ccso.IS_OFFERED_THIS_YEAR = 'Y'
         AND ccso.GRADE_TYPE = 'L'
         AND scd.DEPARTMENT_NAME = 'Mathematics'
         AND scd.DEPARTMENT = '18'
     GROUP BY scd.DEPARTMENT_NAME)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.total_units_variance, inner_cte.total_units_stddev, sd.SCHOOL_NAME,
       ad.DEPARTMENT_PHONE_NUMBER
FROM inner_cte
LEFT JOIN SIS_DEPARTMENT sd ON inner_cte.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
LEFT JOIN SIS_ADMIN_DEPARTMENT ad ON sd.DEPARTMENT_CODE = ad.SIS_ADMIN_DEPARTMENT_CODE
ORDER BY inner_cte.total_units_variance DESC;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| department name | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| variance of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| standard deviation of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects offered | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| offered this year | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_THIS_YEAR` |
| letter graded | `COURSE_CATALOG_SUBJECT_OFFERED.GRADE_TYPE` |
| Mathematics department | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME`<br>`SIS_COURSE_DESCRIPTION.DEPARTMENT` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| department phone number | `SIS_ADMIN_DEPARTMENT.DEPARTMENT_PHONE_NUMBER` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` = `SIS_COURSE_DESCRIPTION.COURSE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT = '18'"

### Sub-questions

#### 1.

> For each department, give the department name and provide both the variance and standard deviation of the total units of subjects offered by that department,  
> considering only subjects that are offered this year, are letter graded, and are in the Mathematics department (Course 18).

```sql
SELECT scd.DEPARTMENT_NAME, VARIANCE(ccso.TOTAL_UNITS) AS total_units_variance,
       STDDEV(ccso.TOTAL_UNITS) AS total_units_stddev
FROM SIS_COURSE_DESCRIPTION scd
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON scd.COURSE = ccso.SUBJECT_CODE
WHERE ccso.IS_OFFERED_THIS_YEAR = 'Y'
    AND ccso.GRADE_TYPE = 'L'
    AND scd.DEPARTMENT_NAME = 'Mathematics'
    AND scd.DEPARTMENT = '18'
GROUP BY scd.DEPARTMENT_NAME
ORDER BY total_units_variance DESC;
```

---

## dw_99

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each organization,  
> provide the organization name, the average number of supervisees per supervisor for all supervisors in that organization who have at least one supervisee, and the deviation of this average from the overall average number of supervisees per supervisor across all organizations (excluding organizations named 'ADMISSIONS' and 'CAMBRIDGE-MIT INST').  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fo.ORGANIZATION_NAME, AVG(ssu.NUM_OF_SUPERVISEES) AS avg_supervisees
     FROM FCLT_ORGANIZATION fo
     JOIN SPACE_UNIT su ON fo.DLC_KEY = su.DLC_KEY
     JOIN SPACE_SUPERVISOR_USAGE ssu ON su.DLC_KEY = ssu.DEPT_NAMES
     WHERE fo.ORGANIZATION_NAME <> 'ADMISSIONS'
         AND fo.ORGANIZATION_NAME <> 'CAMBRIDGE-MIT INST'
         AND ssu.NUM_OF_SUPERVISEES >= 1
     GROUP BY fo.ORGANIZATION_NAME
     HAVING COUNT(ssu.NUM_OF_SUPERVISEES) > 0)
SELECT inner_cte.ORGANIZATION_NAME, inner_cte.avg_supervisees,
       (inner_cte.avg_supervisees - overall.avg_all_supervisees) AS deviation_from_overall_avg
FROM inner_cte
CROSS JOIN
    (SELECT AVG(ssu.NUM_OF_SUPERVISEES) AS avg_all_supervisees
     FROM FCLT_ORGANIZATION fo
     JOIN SPACE_UNIT su ON fo.DLC_KEY = su.DLC_KEY
     JOIN SPACE_SUPERVISOR_USAGE ssu ON su.DLC_KEY = ssu.DEPT_NAMES
     WHERE fo.ORGANIZATION_NAME <> 'ADMISSIONS'
         AND fo.ORGANIZATION_NAME <> 'CAMBRIDGE-MIT INST'
         AND ssu.NUM_OF_SUPERVISEES >= 1) overall;
```

### Tables

`FCLT_ORGANIZATION`, `SPACE_UNIT`, `SPACE_SUPERVISOR_USAGE`

### Column mapping

| Phrase | Columns |
|---|---|
| organization | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| organization name | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| average number of supervisees per supervisor | `SPACE_SUPERVISOR_USAGE.NUM_OF_SUPERVISEES` |
| supervisor | `SPACE_SUPERVISOR_USAGE.NUM_OF_SUPERVISEES` |
| supervisee | `SPACE_SUPERVISOR_USAGE.NUM_OF_SUPERVISEES` |
| overall average number of supervisees per supervisor | `SPACE_SUPERVISOR_USAGE.NUM_OF_SUPERVISEES` |
| excluding organizations named 'ADMISSIONS' and 'CAMBRIDGE-MIT INST' | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |

### Join keys

- `FCLT_ORGANIZATION.DLC_KEY` = `SPACE_UNIT.DLC_KEY`
- `SPACE_SUPERVISOR_USAGE.DEPT_NAMES` = `SPACE_UNIT.DLC_KEY`

### Domain knowledge

- "admissions" is predicated by "TABLE.ORGANIZATION_NAME = 'ADMISSIONS'"
- "except Cambridge-MIT Institute" is predicated by "TABLE.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')"
- "except Cambridge-MIT Institute" is predicated by "TABLE.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')"

### Sub-questions

#### 1.

> For each organization, give the organization name and the coefficient of variation of the number of supervisees per supervisor for all supervisors in that organization who have at least one supervisee,  
> but only include organizations that are not 'ADMISSIONS'.  
> Also, only include organizations whose name is not 'CAMBRIDGE-MIT INST'.

```sql
SELECT fo.ORGANIZATION_NAME, (STDDEV_SAMP(ssu.NUM_OF_SUPERVISEES) / AVG(ssu.NUM_OF_SUPERVISEES)) AS coeff_of_variation
FROM FCLT_ORGANIZATION fo
JOIN SPACE_UNIT su ON fo.DLC_KEY = su.DLC_KEY
JOIN SPACE_SUPERVISOR_USAGE ssu ON su.DLC_KEY = ssu.DEPT_NAMES
WHERE fo.ORGANIZATION_NAME <> 'ADMISSIONS'
    AND fo.ORGANIZATION_NAME <> 'CAMBRIDGE-MIT INST'
    AND ssu.NUM_OF_SUPERVISEES >= 1
GROUP BY fo.ORGANIZATION_NAME
HAVING COUNT(ssu.NUM_OF_SUPERVISEES) > 0
```

---

## dw_100

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> Among all departments,  
> which are the top 5 departments with the highest average office phone number among graduate students (student year 'G') who have a non-null office phone number?  
> For each of these departments,  
> show the department name, the average and standard deviation (using STDDEV only and never STDDEV_POP) of office phone numbers, and the full name and office phone number of the graduate student in that department with the highest office phone number.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, msd.DEPARTMENT, AVG(msd.OFFICE_PHONE) AS avg_office_phone,
            STDDEV(msd.OFFICE_PHONE) AS stddev_office_phone
     FROM SIS_DEPARTMENT sd
     JOIN MIT_STUDENT_DIRECTORY msd ON sd.DEPARTMENT_CODE = msd.DEPARTMENT
     JOIN SIS_ADMIN_DEPARTMENT sad ON msd.DEPARTMENT = sad.SIS_ADMIN_DEPARTMENT_CODE
     WHERE msd.STUDENT_YEAR = 'G'
         AND msd.OFFICE_PHONE IS NOT NULL
     GROUP BY sd.DEPARTMENT_NAME, msd.DEPARTMENT)
SELECT icte.DEPARTMENT_NAME, icte.avg_office_phone, icte.stddev_office_phone, msd.FULL_NAME AS Top_Student,
       msd.OFFICE_PHONE AS Top_Office_Phone
FROM inner_cte icte
JOIN
    (SELECT msd.DEPARTMENT, msd.FULL_NAME, msd.OFFICE_PHONE
     FROM MIT_STUDENT_DIRECTORY msd
     WHERE msd.STUDENT_YEAR = 'G'
         AND msd.OFFICE_PHONE IS NOT NULL) msd ON icte.DEPARTMENT = msd.DEPARTMENT
AND msd.OFFICE_PHONE =
    (SELECT MAX(msd2.OFFICE_PHONE)
     FROM MIT_STUDENT_DIRECTORY msd2
     WHERE msd2.DEPARTMENT = msd.DEPARTMENT
         AND msd2.STUDENT_YEAR = 'G'
         AND msd2.OFFICE_PHONE IS NOT NULL)
ORDER BY icte.avg_office_phone DESC
LIMIT 5;
```

### Tables

`SIS_DEPARTMENT`, `MIT_STUDENT_DIRECTORY`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| departments | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`MIT_STUDENT_DIRECTORY.DEPARTMENT` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| average office phone number | `MIT_STUDENT_DIRECTORY.OFFICE_PHONE` |
| standard deviation of office phone numbers | `MIT_STUDENT_DIRECTORY.OFFICE_PHONE` |
| graduate students | `MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |
| office phone number | `MIT_STUDENT_DIRECTORY.OFFICE_PHONE` |
| full name | `MIT_STUDENT_DIRECTORY.FULL_NAME` |

### Join keys

- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Mathematics" is predicated by "TABLE.DEPARTMENT = '18'"

### Sub-questions

#### 1.

> For each department,  
> what is the department name,  
> and what are the average and standard deviation of the office phone numbers of students in that department,  
> considering only students whose student year is 'G', who have a non-null office phone number, and who are in the Mathematics department (Course 18)?

```sql
SELECT sd.DEPARTMENT_NAME, AVG(msd.OFFICE_PHONE) AS avg_office_phone, STDDEV(msd.OFFICE_PHONE) AS stddev_office_phone
FROM SIS_DEPARTMENT sd
JOIN MIT_STUDENT_DIRECTORY msd ON sd.DEPARTMENT_CODE = msd.DEPARTMENT
JOIN SIS_ADMIN_DEPARTMENT sad ON msd.DEPARTMENT = sad.SIS_ADMIN_DEPARTMENT_CODE
WHERE msd.STUDENT_YEAR = 'G'
    AND msd.OFFICE_PHONE IS NOT NULL
    AND sd.DEPARTMENT_NAME = 'Mathematics'
    AND msd.DEPARTMENT = '18'
GROUP BY sd.DEPARTMENT_NAME
ORDER BY stddev_office_phone DESC;
```

---

## dw_101

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For subjects in the current academic term that are in the Political Science department (Course 17),  
> show the subject ID, subject title, department name, and the maximum total units within each school,  
> ordered by subject ID.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t2.SUBJECT_ID, t2.SUBJECT_TITLE, t2.DEPARTMENT_NAME, t2.SCHOOL_CODE, t2.TOTAL_UNITS
     FROM ACADEMIC_TERM_PARAMETER t0
     JOIN ACADEMIC_TERMS_ALL t1 ON t0.TERM_CODE = t1.TERM_CODE
     JOIN SUBJECT_SUMMARY t2 ON t1.TERM_CODE = t2.TERM_CODE
     WHERE t0.IS_CURRENT_TERM = 'Y'
         AND t2.DEPARTMENT_NAME = 'Political Science')
SELECT SUBJECT_ID, SUBJECT_TITLE, DEPARTMENT_NAME,
       MAX(TOTAL_UNITS) OVER (PARTITION BY SCHOOL_CODE) AS max_total_units
FROM inner_cte
ORDER BY SUBJECT_ID;
```

### Tables

`ACADEMIC_TERM_PARAMETER`, `ACADEMIC_TERMS_ALL`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects | `SUBJECT_SUMMARY.SUBJECT_ID`<br>`SUBJECT_SUMMARY.SUBJECT_TITLE` |
| current academic term | `ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM`<br>`ACADEMIC_TERMS_ALL.TERM_CODE`<br>`SUBJECT_SUMMARY.TERM_CODE` |
| Political Science department (Course 17) | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| subject ID | `SUBJECT_SUMMARY.SUBJECT_ID` |
| subject title | `SUBJECT_SUMMARY.SUBJECT_TITLE` |
| department name | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| maximum total units within each school | `SUBJECT_SUMMARY.TOTAL_UNITS`<br>`SUBJECT_SUMMARY.SCHOOL_CODE` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `ACADEMIC_TERM_PARAMETER.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Course 17" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"

### Sub-questions

#### 1.

> For subjects in the current academic term that are in the Political Science department (Course 17),  
> show the subject ID, subject title, department name, and the running sum of total units within each school,  
> ordered by subject ID.

```sql
SELECT t2.SUBJECT_ID, t2.SUBJECT_TITLE, t2.DEPARTMENT_NAME,
       SUM(t2.TOTAL_UNITS) OVER (PARTITION BY t2.SCHOOL_CODE
                                 ORDER BY t2.SUBJECT_ID) AS window_column
FROM ACADEMIC_TERM_PARAMETER t0
JOIN ACADEMIC_TERMS_ALL t1 ON t0.TERM_CODE = t1.TERM_CODE
JOIN SUBJECT_SUMMARY t2 ON t1.TERM_CODE = t2.TERM_CODE
WHERE t0.IS_CURRENT_TERM = 'Y'
    AND t2.DEPARTMENT_NAME = 'Political Science'
```

---

## dw_102

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For organizations whose organization name contains 'Facilities', and that are not organizations '138' or '250',  
> show their organization IDs, the dense rank of their HR department names (considering the current and 2 preceding rows ordered by HR department code),  
> and for each, also show the corresponding HR department name long and the HR org unit title.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t1.ORGANIZATION_ID,
            dense_rank() OVER (
                               ORDER BY t2.HR_DEPARTMENT_CODE ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS window_column, t2.HR_ORG_UNIT_ID
     FROM FCLT_ORG_DLC_KEY t0
     JOIN FCLT_ORGANIZATION t1 ON t0.DLC_KEY = t1.DLC_KEY
     JOIN HR_ORG_UNIT t2 ON t1.DLC_KEY = t2.DLC_KEY
     WHERE t1.ORGANIZATION_NAME LIKE '%Facilities%'
         AND t1.ORGANIZATION_ID NOT IN ('138', '250'))
SELECT inner_cte.ORGANIZATION_ID, inner_cte.window_column, t3.HR_DEPARTMENT_NAME_LONG, t3.HR_ORG_UNIT_TITLE
FROM inner_cte
JOIN HR_ORG_UNIT t3 ON inner_cte.HR_ORG_UNIT_ID = t3.HR_ORG_UNIT_ID;
```

### Tables

`FCLT_ORG_DLC_KEY`, `FCLT_ORGANIZATION`, `HR_ORG_UNIT`

### Column mapping

| Phrase | Columns |
|---|---|
| organization name | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| organization IDs | `FCLT_ORGANIZATION.ORGANIZATION_ID` |
| HR department code | `HR_ORG_UNIT.HR_DEPARTMENT_CODE` |
| HR department name long | `HR_ORG_UNIT.HR_DEPARTMENT_NAME_LONG` |
| HR org unit title | `HR_ORG_UNIT.HR_ORG_UNIT_TITLE` |

### Join keys

- `FCLT_ORGANIZATION.DLC_KEY` = `FCLT_ORG_DLC_KEY.DLC_KEY`
- `FCLT_ORGANIZATION.DLC_KEY` = `HR_ORG_UNIT.DLC_KEY`

### Domain knowledge

- "exclude organizations '138' and '250'" is predicated by "TABLE.ORGANIZATION_ID NOT IN ('138', '250')"
- "Departments, Laboratories, and Centers" are abbreviated by "DLCs"

### Sub-questions

#### 1.

> For organizations whose organization name contains 'Facilities', and that are not organizations '138' or '250',  
> show their organization IDs and the dense rank of their HR department names,  
> considering the current and 2 preceding rows ordered by HR department code.

```sql
SELECT t1.ORGANIZATION_ID,
       dense_rank() OVER (
                          ORDER BY t2.HR_DEPARTMENT_CODE ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS window_column
FROM FCLT_ORG_DLC_KEY t0
JOIN FCLT_ORGANIZATION t1 ON t0.DLC_KEY = t1.DLC_KEY
JOIN HR_ORG_UNIT t2 ON t1.DLC_KEY = t2.DLC_KEY
WHERE t1.ORGANIZATION_NAME LIKE '%Facilities%'
    AND t1.ORGANIZATION_ID NOT IN ('138', '250')
```

---

## dw_103

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For subjects offered in the term '2019FA' by the Chemistry department,  
> show the subject title, the dense rank of each subject considering the current and 2 preceding rows ordered by the number of enrolled students descending, the full name of the offering department, and the school name of the department,  
> but only include courses that have course materials.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT tso.SUBJECT_TITLE,
            DENSE_RANK() OVER (
                               ORDER BY tso.NUM_ENROLLED_STUDENTS DESC ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS dense_rank_num_enrolled, sd.DEPARTMENT_FULL_NAME, tso.OFFER_DEPT_CODE
     FROM TIP_SUBJECT_OFFERED tso
     JOIN STUDENT_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
     WHERE tso.TERM_CODE = '2019FA'
         AND tso.OFFER_DEPT_NAME = 'Chemistry'
         AND tso.IS_NO_COURSE_MATERIAL = 'N')
SELECT inner_cte.SUBJECT_TITLE, inner_cte.dense_rank_num_enrolled, inner_cte.DEPARTMENT_FULL_NAME, sd.SCHOOL_NAME
FROM inner_cte
JOIN STUDENT_DEPARTMENT sd ON inner_cte.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE;
```

### Tables

`TIP_SUBJECT_OFFERED`, `STUDENT_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| subject title | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| dense rank | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| offering department full name | `STUDENT_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| department full name | `STUDENT_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| school name | `STUDENT_DEPARTMENT.SCHOOL_NAME` |
| term '2019FA' | `TIP_SUBJECT_OFFERED.TERM_CODE` |
| Chemistry department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| courses that have course materials | `TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL` |

### Join keys

- `STUDENT_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`

### Domain knowledge

- "courses with materials" is predicated by "TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL = 'N'"
- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For subjects offered in the term '2019FA' by the Chemistry department,  
> show the subject title and the dense rank of each subject considering the current and 2 preceding rows ordered by the number of enrolled students descending,  
> along with the full name of the offering department,  
> but only include courses that have course materials.

```sql
SELECT tso.SUBJECT_TITLE,
       DENSE_RANK() OVER (
                          ORDER BY tso.NUM_ENROLLED_STUDENTS DESC ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS dense_rank_num_enrolled, sd.DEPARTMENT_FULL_NAME
FROM TIP_SUBJECT_OFFERED tso
JOIN STUDENT_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
WHERE tso.TERM_CODE = '2019FA'
    AND tso.OFFER_DEPT_NAME = 'Chemistry'
    AND tso.IS_NO_COURSE_MATERIAL = 'N';
```

---

## dw_104

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For subjects offered in the academic year 2022 that are printed in the bulletin and belong to the Mathematics department (Course 18),  
> show the subject title, department name, total units, and the difference between the total units of each subject and the average total units for Mathematics subjects in 2022.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT c.SUBJECT_TITLE, d.DEPARTMENT_NAME, c.TOTAL_UNITS
     FROM COURSE_CATALOG_SUBJECT_OFFERED c
     JOIN SIS_DEPARTMENT d ON c.DEPARTMENT_CODE = d.DEPARTMENT_CODE
     WHERE c.ACADEMIC_YEAR = 2022
         AND c.IS_PRINTED_IN_BULLETIN = 'Y'
         AND c.DEPARTMENT_CODE = '18'
         AND d.DEPARTMENT_NAME = 'Mathematics'), avg_units AS
    (SELECT AVG(TOTAL_UNITS) AS avg_total_units
     FROM inner_cte)
SELECT i.SUBJECT_TITLE, i.DEPARTMENT_NAME, i.TOTAL_UNITS,
       (i.TOTAL_UNITS - a.avg_total_units) AS deviation_from_avg_units
FROM inner_cte i
CROSS JOIN avg_units a;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `CIS_COURSE_CATALOG`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Course 18 | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` |
| academic year 2022 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| printed in the bulletin | `COURSE_CATALOG_SUBJECT_OFFERED.IS_PRINTED_IN_BULLETIN` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For subjects offered in the academic year 2022 that are printed in the bulletin and belong to the Mathematics department (Course 18),  
> show the subject title, department name, total units, and assign row numbers within a window of 2 preceding and 1 following rows ordered by subject title.

```sql
SELECT c.SUBJECT_TITLE, d.DEPARTMENT_NAME, c.TOTAL_UNITS,
       ROW_NUMBER() OVER (
                          ORDER BY c.SUBJECT_TITLE ROWS BETWEEN 2 PRECEDING AND 1 FOLLOWING) AS row_num_window
FROM COURSE_CATALOG_SUBJECT_OFFERED c
JOIN SIS_DEPARTMENT d ON c.DEPARTMENT_CODE = d.DEPARTMENT_CODE
WHERE c.ACADEMIC_YEAR = 2022
    AND c.IS_PRINTED_IN_BULLETIN = 'Y'
    AND c.DEPARTMENT_CODE = '18'
    AND d.DEPARTMENT_NAME = 'Mathematics'
ORDER BY c.SUBJECT_TITLE;
```

---

## dw_105

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each subject offered by the library in the term "2014FA" with more than 5 enrolled students and offered by the Mathematics department,  
> show the subject ID, subject title, the term description, the department name from the course catalog, and the running sum of enrolled students within each offer department code group ordered by subject ID,  
> but only include those subjects where the total units for the subject (from the course catalog) is at least 9.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT lso.SUBJECT_ID, lso.SUBJECT_TITLE, at.TERM_DESCRIPTION, cso.DEPARTMENT_NAME,
            SUM(lso.NUM_ENROLLED_STUDENTS) OVER (PARTITION BY lso.OFFER_DEPT_CODE
                                                 ORDER BY lso.SUBJECT_ID) AS running_sum_enrolled_students
     FROM LIBRARY_SUBJECT_OFFERED lso
     JOIN ACADEMIC_TERMS AT ON lso.TERM_CODE = at.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED cso ON lso.SUBJECT_ID = cso.SUBJECT_ID
     AND lso.TERM_CODE = cso.EFFECTIVE_TERM_CODE
     WHERE lso.TERM_CODE = '2014FA'
         AND lso.NUM_ENROLLED_STUDENTS > 5
         AND cso.DEPARTMENT_NAME = 'Mathematics'
     ORDER BY lso.OFFER_DEPT_CODE, lso.SUBJECT_ID)
SELECT inner_cte.SUBJECT_ID, inner_cte.SUBJECT_TITLE, inner_cte.TERM_DESCRIPTION, inner_cte.DEPARTMENT_NAME,
       inner_cte.running_sum_enrolled_students
FROM inner_cte
JOIN COURSE_CATALOG_SUBJECT_OFFERED cso2 ON inner_cte.SUBJECT_ID = cso2.SUBJECT_ID
WHERE cso2.TOTAL_UNITS >= 9;
```

### Tables

`LIBRARY_SUBJECT_OFFERED`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| subject offered by the library | `LIBRARY_SUBJECT_OFFERED.SUBJECT_ID`<br>`LIBRARY_SUBJECT_OFFERED.SUBJECT_TITLE` |
| term "2014FA" | `LIBRARY_SUBJECT_OFFERED.TERM_CODE`<br>`ACADEMIC_TERMS.TERM_DESCRIPTION` |
| more than 5 enrolled students | `LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| subject ID | `LIBRARY_SUBJECT_OFFERED.SUBJECT_ID` |
| subject title | `LIBRARY_SUBJECT_OFFERED.SUBJECT_TITLE` |
| term description | `ACADEMIC_TERMS.TERM_DESCRIPTION` |
| department name from the course catalog | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| enrolled students | `LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| offer department code group | `LIBRARY_SUBJECT_OFFERED.OFFER_DEPT_CODE` |
| total units for the subject | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `LIBRARY_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each subject offered by the library in the term "2014FA" with more than 5 enrolled students and offered by the Mathematics department,  
> show the subject ID, subject title, the term description, the department name from the course catalog, and the running sum of enrolled students within each offer department code group ordered by subject ID.

```sql
SELECT lso.SUBJECT_ID, lso.SUBJECT_TITLE, at.TERM_DESCRIPTION, cso.DEPARTMENT_NAME,
       SUM(lso.NUM_ENROLLED_STUDENTS) OVER (PARTITION BY lso.OFFER_DEPT_CODE
                                            ORDER BY lso.SUBJECT_ID) AS running_sum_enrolled_students
FROM LIBRARY_SUBJECT_OFFERED lso
JOIN ACADEMIC_TERMS AT ON lso.TERM_CODE = at.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED cso ON lso.SUBJECT_ID = cso.SUBJECT_ID
AND lso.TERM_CODE = cso.EFFECTIVE_TERM_CODE
WHERE lso.TERM_CODE = '2014FA'
    AND lso.NUM_ENROLLED_STUDENTS > 5
    AND cso.DEPARTMENT_NAME = 'Mathematics'
ORDER BY lso.OFFER_DEPT_CODE, lso.SUBJECT_ID;
```

---

## dw_106

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the academic year description, the minimum, maximum, and average number of TIP materials per subject offered in that year (for subjects offered in the fall term, with at least one TIP material, and in the Mathematics department),  
> and what is the deviation of each year's average from the overall average number of TIP materials per subject across all such years?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (WITH tip_counts AS
         (SELECT cca.ACADEMIC_YEAR, cca.TERM_CODE, cca.SUBJECT_ID, COUNT(td.TIP_MATERIAL_KEY) AS num_tip_materials
          FROM COURSE_CATALOG_SUBJECT_OFFERED cca
          JOIN TIP_DETAIL td ON cca.TERM_CODE = td.TERM_CODE
          AND cca.SUBJECT_ID = td.SUBJECT_ID
          WHERE cca.IS_OFFERED_FALL_TERM = 'Y'
              AND cca.DEPARTMENT_NAME = 'Mathematics'
          GROUP BY cca.ACADEMIC_YEAR, cca.TERM_CODE, cca.SUBJECT_ID),
          per_year_stats AS
         (SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, MIN(tc.num_tip_materials) AS min_tip_materials,
                 MAX(tc.num_tip_materials) AS max_tip_materials, AVG(tc.num_tip_materials) AS avg_tip_materials
          FROM tip_counts tc
          JOIN ACADEMIC_TERMS_ALL ata ON tc.TERM_CODE = ata.TERM_CODE
          AND tc.ACADEMIC_YEAR = ata.ACADEMIC_YEAR
          GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC) SELECT ACADEMIC_YEAR, ACADEMIC_YEAR_DESC,
                                                                     min_tip_materials, max_tip_materials,
                                                                     avg_tip_materials
     FROM per_year_stats)
SELECT i.ACADEMIC_YEAR, i.ACADEMIC_YEAR_DESC, i.min_tip_materials, i.max_tip_materials, i.avg_tip_materials,
       (i.avg_tip_materials -
            (SELECT AVG(avg_tip_materials)
             FROM inner_cte)) AS deviation_from_overall_avg
FROM inner_cte i
ORDER BY i.ACADEMIC_YEAR;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS_ALL`, `TIP_DETAIL`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| minimum number of TIP materials per subject | `TIP_DETAIL.TIP_MATERIAL_KEY` |
| maximum number of TIP materials per subject | `TIP_DETAIL.TIP_MATERIAL_KEY` |
| average number of TIP materials per subject | `TIP_DETAIL.TIP_MATERIAL_KEY` |
| TIP materials | `TIP_DETAIL.TIP_MATERIAL_KEY` |
| subject | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| fall term | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `TIP_DETAIL.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the academic year description,  
> and what are the range, variance, and standard deviation of the number of TIP materials per subject offered in that year,  
> considering only subjects that are offered in the fall term, have at least one TIP material, and are in the Mathematics department (Course 18)?

```sql
WITH tip_counts AS
    (SELECT cca.ACADEMIC_YEAR, cca.TERM_CODE, cca.SUBJECT_ID, COUNT(td.TIP_MATERIAL_KEY) AS num_tip_materials
     FROM COURSE_CATALOG_SUBJECT_OFFERED cca
     JOIN TIP_DETAIL td ON cca.TERM_CODE = td.TERM_CODE
     AND cca.SUBJECT_ID = td.SUBJECT_ID
     WHERE cca.IS_OFFERED_FALL_TERM = 'Y'
         AND cca.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY cca.ACADEMIC_YEAR, cca.TERM_CODE, cca.SUBJECT_ID),
     per_year_stats AS
    (SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, MIN(tc.num_tip_materials) AS min_tip_materials,
            MAX(tc.num_tip_materials) AS max_tip_materials, MAX(tc.num_tip_materials) - MIN(tc.num_tip_materials) AS range_tip_materials,
            VARIANCE(tc.num_tip_materials) AS var_tip_materials, STDDEV(tc.num_tip_materials) AS stddev_tip_materials
     FROM tip_counts tc
     JOIN ACADEMIC_TERMS_ALL ata ON tc.TERM_CODE = ata.TERM_CODE
     AND tc.ACADEMIC_YEAR = ata.ACADEMIC_YEAR
     GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC)
SELECT ACADEMIC_YEAR, ACADEMIC_YEAR_DESC, range_tip_materials, var_tip_materials, stddev_tip_materials
FROM per_year_stats
ORDER BY ACADEMIC_YEAR;
```

---

## dw_107

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For the top 5 departments with the highest average total units per subject (considering only departments that grant degrees and subjects with more than zero total units), display each department's name, the variance and standard deviation (using STDDEV only and never STDDEV_POP) of the total units of subjects offered by that department, and the subject with the highest total units in that department along with its total units.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT SIS_DEPARTMENT.DEPARTMENT_CODE, SIS_DEPARTMENT.DEPARTMENT_NAME, SUBJECT_OFFERED_SUMMARY.SUBJECT_ID,
            SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS
     FROM SIS_DEPARTMENT
     JOIN SUBJECT_OFFERED_SUMMARY ON SIS_DEPARTMENT.DEPARTMENT_CODE = SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE
     WHERE SIS_DEPARTMENT.IS_DEGREE_GRANTING = 'Y'
         AND SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS > 0),
     dept_avg_units AS
    (SELECT DEPARTMENT_CODE, DEPARTMENT_NAME, AVG(TOTAL_UNITS) AS avg_total_units
     FROM inner_cte
     GROUP BY DEPARTMENT_CODE, DEPARTMENT_NAME),
     top5_depts AS
    (SELECT DEPARTMENT_CODE, DEPARTMENT_NAME
     FROM dept_avg_units
     ORDER BY avg_total_units DESC
     LIMIT 5),
     dept_stats AS
    (SELECT ic.DEPT_CODE, ic.DEPARTMENT_NAME, VARIANCE(ic.TOTAL_UNITS) AS total_units_variance,
            STDDEV(ic.TOTAL_UNITS) AS total_units_stddev
     FROM
         (SELECT inner_cte.DEPARTMENT_CODE AS DEPT_CODE, inner_cte.DEPARTMENT_NAME, inner_cte.TOTAL_UNITS
          FROM inner_cte
          JOIN top5_depts t5 ON inner_cte.DEPARTMENT_CODE = t5.DEPARTMENT_CODE) ic
     GROUP BY ic.DEPT_CODE, ic.DEPARTMENT_NAME),
     max_subjects AS
    (SELECT ic.DEPARTMENT_CODE, ic.DEPARTMENT_NAME, ic.SUBJECT_ID, ic.TOTAL_UNITS
     FROM
         (SELECT inner_cte.DEPARTMENT_CODE, inner_cte.DEPARTMENT_NAME, inner_cte.SUBJECT_ID, inner_cte.TOTAL_UNITS,
                 ROW_NUMBER() OVER (PARTITION BY inner_cte.DEPARTMENT_CODE
                                    ORDER BY inner_cte.TOTAL_UNITS DESC) AS rn
          FROM inner_cte
          JOIN top5_depts t5 ON inner_cte.DEPARTMENT_CODE = t5.DEPARTMENT_CODE) ic
     WHERE ic.rn = 1)
SELECT ds.DEPARTMENT_NAME, ds.total_units_variance, ds.total_units_stddev, ms.SUBJECT_ID AS subject_with_max_units,
       ms.TOTAL_UNITS AS max_total_units
FROM dept_stats ds
JOIN max_subjects ms ON ds.DEPT_CODE = ms.DEPARTMENT_CODE
ORDER BY ds.total_units_variance DESC;
```

### Tables

`SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| departments | `SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department's name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| average total units per subject | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| departments that grant degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| subjects | `SUBJECT_OFFERED_SUMMARY.SUBJECT_ID` |
| subjects with more than zero total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| variance of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| standard deviation of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| subject with the highest total units | `SUBJECT_OFFERED_SUMMARY.SUBJECT_ID`<br>`SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Mathematics" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For each department, give the department name and both the variance and standard deviation of the total units of subjects offered by that department,  
> considering only departments that grant degrees, subjects with more than zero total units,  
> and restrict the results to the Mathematics department (Course 18).

```sql
SELECT SIS_DEPARTMENT.DEPARTMENT_NAME, VARIANCE(SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS) AS total_units_variance,
       STDDEV(SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS) AS total_units_stddev
FROM SIS_DEPARTMENT
JOIN SUBJECT_OFFERED_SUMMARY ON SIS_DEPARTMENT.DEPARTMENT_CODE = SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE
WHERE SIS_DEPARTMENT.IS_DEGREE_GRANTING = 'Y'
    AND SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS > 0
    AND SIS_DEPARTMENT.DEPARTMENT_NAME = 'Mathematics'
    AND SIS_DEPARTMENT.DEPARTMENT_CODE = '18'
GROUP BY SIS_DEPARTMENT.DEPARTMENT_NAME
ORDER BY total_units_variance DESC;
```

---

## dw_108

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For the Mathematics department (Course 18),  
> show the department name, each subject ID, subject title, and the total number of subject enrollments for subjects offered in the current term,  
> only including those subjects where the total number of enrollments is greater than 10.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT s.DEPARTMENT_NAME, SUM(s.SUBJECT_ENROLLMENT_NUMBER) AS total_enrollments
     FROM ACADEMIC_TERM_PARAMETER p
     JOIN ACADEMIC_TERMS t ON p.TERM_CODE = t.TERM_CODE
     JOIN SUBJECT_SUMMARY s ON t.TERM_CODE = s.TERM_CODE
     WHERE p.IS_CURRENT_TERM = 'Y'
         AND s.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY s.DEPARTMENT_NAME
     HAVING SUM(s.SUBJECT_ENROLLMENT_NUMBER) > 10)
SELECT s.DEPARTMENT_NAME, s.SUBJECT_ID, s.SUBJECT_TITLE, s.SUBJECT_ENROLLMENT_NUMBER
FROM SUBJECT_SUMMARY s
JOIN ACADEMIC_TERMS t ON s.TERM_CODE = t.TERM_CODE
JOIN ACADEMIC_TERM_PARAMETER p ON t.TERM_CODE = p.TERM_CODE
JOIN inner_cte ic ON s.DEPARTMENT_NAME = ic.DEPARTMENT_NAME
WHERE p.IS_CURRENT_TERM = 'Y'
    AND s.DEPARTMENT_NAME = 'Mathematics'
    AND s.SUBJECT_ENROLLMENT_NUMBER > 10;
```

### Tables

`ACADEMIC_TERM_PARAMETER`, `ACADEMIC_TERMS`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| Mathematics department | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| department name | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| subject ID | `SUBJECT_SUMMARY.SUBJECT_ID` |
| subject title | `SUBJECT_SUMMARY.SUBJECT_TITLE` |
| total number of subject enrollments | `SUBJECT_SUMMARY.SUBJECT_ENROLLMENT_NUMBER` |
| current term | `ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM` |
| enrollments greater than 10 | `SUBJECT_SUMMARY.SUBJECT_ENROLLMENT_NUMBER` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `ACADEMIC_TERM_PARAMETER.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> provide the department name and calculate the total number of subject enrollments for subjects offered in the current term,  
> where the total number of subject enrollments is greater than 10,  
> only for the Mathematics department (Course 18).

```sql
SELECT s.DEPARTMENT_NAME, SUM(s.SUBJECT_ENROLLMENT_NUMBER) AS total_enrollments
FROM ACADEMIC_TERM_PARAMETER p
JOIN ACADEMIC_TERMS t ON p.TERM_CODE = t.TERM_CODE
JOIN SUBJECT_SUMMARY s ON t.TERM_CODE = s.TERM_CODE
WHERE p.IS_CURRENT_TERM = 'Y'
    AND s.DEPARTMENT_NAME = 'Mathematics'
GROUP BY s.DEPARTMENT_NAME
HAVING SUM(s.SUBJECT_ENROLLMENT_NUMBER) > 10;
```

---

## dw_109

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> Show the building name, building key, and the total area of all rooms in the Stata building (building 32),  
> but only if the total area of rooms is more than one standard deviation (using STDDEV only and never STDDEV_POP) above the mean total room area across all MIT buildings, and also include the total assignable area from all floors in that building.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (WITH building_room_areas AS
         (SELECT fr.FCLT_BUILDING_KEY, SUM(fr.AREA) AS total_room_area
          FROM FCLT_ROOMS fr
          JOIN FCLT_BUILDING fb ON fr.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
          WHERE fb.SITE = 'MIT'
          GROUP BY fr.FCLT_BUILDING_KEY),
          stats AS
         (SELECT AVG(total_room_area) AS mean_area, STDDEV(total_room_area) AS stddev_area
          FROM building_room_areas) SELECT bra.FCLT_BUILDING_KEY, bra.total_room_area
     FROM building_room_areas bra
     JOIN FCLT_BUILDING fb ON bra.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
     CROSS JOIN stats
     WHERE bra.FCLT_BUILDING_KEY = '32'
         AND fb.SITE = 'MIT'
         AND bra.total_room_area > stats.mean_area + stats.stddev_area)
SELECT fb.BUILDING_NAME, fb.FCLT_BUILDING_KEY, inner_cte.total_room_area,
       COALESCE(SUM(ff.ASSIGNABLE_AREA), 0) AS total_assignable_area
FROM inner_cte
JOIN FCLT_BUILDING fb ON inner_cte.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
LEFT JOIN FCLT_FLOOR ff ON fb.FCLT_BUILDING_KEY = ff.FCLT_BUILDING_KEY
GROUP BY fb.BUILDING_NAME, fb.FCLT_BUILDING_KEY, inner_cte.total_room_area
```

### Tables

`FCLT_ROOMS`, `FCLT_FLOOR`, `FCLT_BUILDING`

### Column mapping

| Phrase | Columns |
|---|---|
| building name | `FCLT_BUILDING.BUILDING_NAME` |
| building key | `FCLT_BUILDING.FCLT_BUILDING_KEY` |
| total area of all rooms | `FCLT_ROOMS.AREA` |
| Stata building | `FCLT_BUILDING.FCLT_BUILDING_KEY` |
| building 32 | `FCLT_BUILDING.FCLT_BUILDING_KEY` |
| total assignable area | `FCLT_FLOOR.ASSIGNABLE_AREA` |
| MIT buildings | `FCLT_BUILDING.SITE` |

### Join keys

- `FCLT_FLOOR.FCLT_BUILDING_KEY` = `FCLT_ROOMS.FCLT_BUILDING_KEY`
- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_FLOOR.FCLT_BUILDING_KEY`

### Domain knowledge

- "buildings at MIT" is predicated by "TABLE.SITE = 'MIT'"
- "Stata building" is predicated by "TABLE.BUILDING_KEY = '32'"

### Sub-questions

#### 1.

> For the Stata building (building 32), give the building key and the total area of all rooms in that building,  
> considering only if the total area of rooms is more than one standard deviation above the mean total room area across all buildings,  
> and only include buildings at MIT.

```sql
WITH building_room_areas AS
    (SELECT fr.FCLT_BUILDING_KEY, SUM(fr.AREA) AS total_room_area
     FROM FCLT_ROOMS fr
     JOIN FCLT_BUILDING fb ON fr.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
     WHERE fb.SITE = 'MIT'
     GROUP BY fr.FCLT_BUILDING_KEY),
     stats AS
    (SELECT AVG(total_room_area) AS mean_area, STDDEV(total_room_area) AS stddev_area
     FROM building_room_areas)
SELECT bra.FCLT_BUILDING_KEY, bra.total_room_area
FROM building_room_areas bra
JOIN FCLT_BUILDING fb ON bra.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
CROSS JOIN stats
WHERE bra.FCLT_BUILDING_KEY = '32'
    AND fb.SITE = 'MIT'
    AND bra.total_room_area > stats.mean_area + stats.stddev_area ;
```

---

## dw_110

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the range, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the number of enrolled students per subject offered by that department (considering only subjects with at least one enrolled student and departments that grant degrees), and also include the full department name from the SIS_DEPARTMENT table,  
> but only for the Mathematics department (Course 18).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, MAX(tso.NUM_ENROLLED_STUDENTS) - MIN(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_range,
            VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_variance, STDDEV(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_stddev
     FROM TIP_SUBJECT_OFFERED tso
     JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
     WHERE tso.NUM_ENROLLED_STUDENTS >= 1
         AND sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT ic.DEPARTMENT_NAME, ic.enrolled_students_range, ic.enrolled_students_variance, ic.enrolled_students_stddev,
       sd.DEPARTMENT_FULL_NAME
FROM inner_cte ic
JOIN SIS_DEPARTMENT sd ON ic.DEPARTMENT_NAME = sd.DEPARTMENT_NAME;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_COURSE_DESCRIPTION`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subjects offered | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subjects with at least one enrolled student | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| departments that grant degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| full department name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| Mathematics department (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department, give the department name and provide the range, variance, and standard deviation of the number of enrolled students per subject offered by that department,  
> considering only subjects with at least one enrolled student and departments that grant degrees,  
> but only include the Mathematics department (Course 18).

```sql
SELECT sd.DEPARTMENT_NAME, MAX(tso.NUM_ENROLLED_STUDENTS) - MIN(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_range,
       VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_variance, STDDEV(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_stddev
FROM TIP_SUBJECT_OFFERED tso
JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
WHERE tso.NUM_ENROLLED_STUDENTS >= 1
    AND sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
GROUP BY sd.DEPARTMENT_NAME ;
```

---

## dw_111

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the standard deviation (using STDDEV only and never STDDEV_POP) of the maximum enrollment for IAP activities offered by the Mathematics department (Course 18),  
> considering only years with more than five activities,  
> and what is the corresponding academic year description,  
> along with the department phone number and the school name?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, STDDEV_SAMP(isd.MAX_ENROLLMENT) AS stddev_max_enrollment
     FROM IAP_SUBJECT_DETAIL isd
     JOIN ACADEMIC_TERMS_ALL ata ON isd.TERM_CODE = ata.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON isd.TERM_CODE = ccso.TERM_CODE
     WHERE ccso.DEPARTMENT_NAME = 'Mathematics'
         AND isd.MAX_ENROLLMENT IS NOT NULL
     GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC
     HAVING COUNT(isd.MAX_ENROLLMENT) > 5)
SELECT inner_cte.ACADEMIC_YEAR, inner_cte.ACADEMIC_YEAR_DESC, inner_cte.stddev_max_enrollment,
       ad.DEPARTMENT_PHONE_NUMBER AS department_phone, sd.SCHOOL_NAME AS school_name
FROM inner_cte
LEFT JOIN SIS_DEPARTMENT sd ON sd.DEPARTMENT_NAME = 'Mathematics'
LEFT JOIN SIS_ADMIN_DEPARTMENT ad ON sd.DEPARTMENT_CODE = ad.SIS_ADMIN_DEPARTMENT_CODE
ORDER BY inner_cte.ACADEMIC_YEAR;
```

### Tables

`IAP_SUBJECT_DETAIL`, `ACADEMIC_TERMS_ALL`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| standard deviation of the maximum enrollment | `IAP_SUBJECT_DETAIL.MAX_ENROLLMENT` |
| IAP activities | `IAP_SUBJECT_DETAIL.MAX_ENROLLMENT` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| academic year description | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| department phone number | `SIS_ADMIN_DEPARTMENT.DEPARTMENT_PHONE_NUMBER` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `IAP_SUBJECT_DETAIL.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the standard deviation of the maximum enrollment for IAP activities offered by the Mathematics department (Course 18),  
> considering only years with more than five activities,  
> and what is the corresponding academic year description?

```sql
SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, STDDEV_SAMP(isd.MAX_ENROLLMENT) AS stddev_max_enrollment
FROM IAP_SUBJECT_DETAIL isd
JOIN ACADEMIC_TERMS_ALL ata ON isd.TERM_CODE = ata.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON isd.TERM_CODE = ccso.TERM_CODE
WHERE ccso.DEPARTMENT_NAME = 'Mathematics'
    AND isd.MAX_ENROLLMENT IS NOT NULL
GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC
HAVING COUNT(isd.MAX_ENROLLMENT) > 5
ORDER BY ata.ACADEMIC_YEAR;
```

---

## dw_112

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> Show the department names, their corresponding SIS admin department names, the department budget code, and the total clearing cost collector for departments that are degree granting, have a department budget code greater than 100000, are not the Mathematics department, and are not the Physics department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, SUM(sad.CLEARING_COST_COLLECTOR) AS total_clearing_cost_collector
     FROM SIS_DEPARTMENT sd
     JOIN SIS_ADMIN_DEPARTMENT sad ON sd.DEPARTMENT_CODE = sad.SIS_ADMIN_DEPARTMENT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPT_BUDGET_CODE > 100000
         AND sd.DEPARTMENT_NAME <> 'Mathematics'
         AND sd.DEPARTMENT_CODE <> '8'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT sd.DEPARTMENT_NAME, sad.SIS_ADMIN_DEPARTMENT_NAME, sd.DEPT_BUDGET_CODE, inner_cte.total_clearing_cost_collector
FROM SIS_DEPARTMENT sd
JOIN SIS_ADMIN_DEPARTMENT sad ON sd.DEPARTMENT_CODE = sad.SIS_ADMIN_DEPARTMENT_CODE
JOIN inner_cte ON sd.DEPARTMENT_NAME = inner_cte.DEPARTMENT_NAME;
```

### Tables

`SIS_DEPARTMENT`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| department names | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| SIS admin department names | `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_NAME` |
| department budget code | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| total clearing cost collector | `SIS_ADMIN_DEPARTMENT.CLEARING_COST_COLLECTOR` |
| degree granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Physics department | `SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Physics" is predicated by "TABLE.DEPARTMENT_CODE = '8'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the total clearing cost collector for departments that are degree granting, have a department budget code greater than 100000, are not the Mathematics department, and are not the Physics department.

```sql
SELECT sd.DEPARTMENT_NAME, SUM(sad.CLEARING_COST_COLLECTOR) AS total_clearing_cost_collector
FROM SIS_DEPARTMENT sd
JOIN SIS_ADMIN_DEPARTMENT sad ON sd.DEPARTMENT_CODE = sad.SIS_ADMIN_DEPARTMENT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPT_BUDGET_CODE > 100000
    AND sd.DEPARTMENT_NAME <> 'Mathematics'
    AND sd.DEPARTMENT_CODE <> '8'
GROUP BY sd.DEPARTMENT_NAME ;
```

---

## dw_113

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> which subject from the Mathematics department offered in the fall term had the highest number of enrolled students, and by how much did this enrollment exceed the average enrollment for Mathematics fall subjects that year?  
> Please show the academic year, subject id, subject title, the number of enrolled students, and the deviation from the average.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID, COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE,
            TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS
     FROM COURSE_CATALOG_SUBJECT_OFFERED
     JOIN ACADEMIC_TERMS ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
     JOIN TIP_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = TIP_SUBJECT_OFFERED.TERM_CODE
     AND COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID = TIP_SUBJECT_OFFERED.SUBJECT_ID
     WHERE COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM = 'Y'
         AND TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS > 0
         AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'),
     avg_enrollment_per_year AS
    (SELECT ACADEMIC_YEAR, AVG(NUM_ENROLLED_STUDENTS) AS avg_enrollment
     FROM inner_cte
     GROUP BY ACADEMIC_YEAR),
     max_enrollment_per_year AS
    (SELECT ACADEMIC_YEAR, MAX(NUM_ENROLLED_STUDENTS) AS max_enrollment
     FROM inner_cte
     GROUP BY ACADEMIC_YEAR)
SELECT i.ACADEMIC_YEAR, i.SUBJECT_ID, i.SUBJECT_TITLE, i.NUM_ENROLLED_STUDENTS,
       (i.NUM_ENROLLED_STUDENTS - a.avg_enrollment) AS deviation_from_avg
FROM inner_cte i
JOIN max_enrollment_per_year m ON i.ACADEMIC_YEAR = m.ACADEMIC_YEAR
AND i.NUM_ENROLLED_STUDENTS = m.max_enrollment
JOIN avg_enrollment_per_year a ON i.ACADEMIC_YEAR = a.ACADEMIC_YEAR
ORDER BY i.ACADEMIC_YEAR;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS`, `TIP_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| subject id | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| fall term | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the average and variance of the number of enrolled students in subjects from the Mathematics department,  
> considering only subjects that are offered in the fall term and have more than 0 enrolled students?  
> Please show the academic year and the calculated statistics.

```sql
SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, AVG(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS avg_enrollment,
       VARIANCE(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrollment_variance
FROM COURSE_CATALOG_SUBJECT_OFFERED
JOIN ACADEMIC_TERMS ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
JOIN TIP_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = TIP_SUBJECT_OFFERED.TERM_CODE
WHERE COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM = 'Y'
    AND TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS > 0
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ACADEMIC_TERMS.ACADEMIC_YEAR
ORDER BY enrollment_variance DESC;
```

---

## dw_114

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each undergraduate course in the Mathematics department,  
> what is the course name, the number of students enrolled,  
> and how much this number deviates from the average number of students per undergraduate Mathematics course,  
> considering only departments that grant degrees?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, scd.COURSE, COUNT(msd.FULL_NAME) AS course_student_count
     FROM SIS_DEPARTMENT sd
     JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
     JOIN MIT_STUDENT_DIRECTORY msd ON scd.DEPARTMENT = msd.DEPARTMENT
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND scd.COURSE_LEVEL = 'U'
         AND sd.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY sd.DEPARTMENT_NAME, scd.COURSE)
SELECT ic.COURSE, ic.course_student_count,
       (ic.course_student_count - avg_stats.avg_course_student_count) AS deviation_from_avg
FROM inner_cte ic
JOIN
    (SELECT DEPARTMENT_NAME, AVG(course_student_count) AS avg_course_student_count
     FROM inner_cte
     GROUP BY DEPARTMENT_NAME) avg_stats ON ic.DEPARTMENT_NAME = avg_stats.DEPARTMENT_NAME
ORDER BY deviation_from_avg DESC;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `MIT_STUDENT_DIRECTORY`

### Column mapping

| Phrase | Columns |
|---|---|
| undergraduate course | `SIS_COURSE_DESCRIPTION.COURSE_LEVEL`<br>`SIS_COURSE_DESCRIPTION.COURSE` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| course name | `SIS_COURSE_DESCRIPTION.COURSE` |
| number of students enrolled | `MIT_STUDENT_DIRECTORY.FULL_NAME` |
| average number of students per undergraduate Mathematics course | `SIS_COURSE_DESCRIPTION.COURSE_LEVEL`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`MIT_STUDENT_DIRECTORY.FULL_NAME` |
| departments that grant degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department, give the department name and provide the range, variance, and standard deviation of the number of students per course in that department,  
> considering only departments that grant degrees and courses that are undergraduate level,  
> but only include the Mathematics department (Course 18).

```sql
SELECT sd.DEPARTMENT_NAME, MAX(course_student_count) - MIN(course_student_count) AS student_count_range,
       VARIANCE(course_student_count) AS student_count_variance, STDDEV(course_student_count) AS student_count_stddev
FROM SIS_DEPARTMENT sd
JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
JOIN
    (SELECT scd2.COURSE, scd2.DEPARTMENT, COUNT(msd.FULL_NAME) AS course_student_count
     FROM SIS_COURSE_DESCRIPTION scd2
     JOIN MIT_STUDENT_DIRECTORY msd ON scd2.DEPARTMENT = msd.DEPARTMENT
     WHERE scd2.COURSE_LEVEL = 'U'
     GROUP BY scd2.COURSE, scd2.DEPARTMENT) course_stats ON scd.DEPARTMENT = course_stats.DEPARTMENT
AND scd.COURSE = course_stats.COURSE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND scd.COURSE_LEVEL = 'U'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
GROUP BY sd.DEPARTMENT_NAME
ORDER BY student_count_range DESC;
```

---

## dw_115

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> provide the school name and the average, range, and variance of the department budget codes for departments in that school that are degree-granting and have at least one subject code associated with them,  
> excluding the 'Political Science' department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT SCHOOL_NAME, DEPARTMENT_CODE, AVG(DEPT_BUDGET_CODE) AS avg_dept_budget_code,
            MAX(DEPT_BUDGET_CODE) - MIN(DEPT_BUDGET_CODE) AS range_dept_budget_code, VARIANCE(DEPT_BUDGET_CODE) AS var_dept_budget_code
     FROM SIS_DEPARTMENT
     WHERE IS_DEGREE_GRANTING = 'Y'
         AND DEPARTMENT_NAME <> 'Political Science'
         AND DEPT_BUDGET_CODE IS NOT NULL
     GROUP BY SCHOOL_NAME, DEPARTMENT_CODE)
SELECT ic.SCHOOL_NAME, AVG(ic.avg_dept_budget_code) AS avg_dept_budget_code,
       MAX(ic.range_dept_budget_code) AS max_range_dept_budget_code, AVG(ic.var_dept_budget_code) AS avg_var_dept_budget_code
FROM inner_cte ic
JOIN SIS_SUBJECT_CODE ssc ON ic.DEPARTMENT_CODE = ssc.DEPARTMENT_CODE
GROUP BY ic.SCHOOL_NAME
```

### Tables

`SIS_DEPARTMENT`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `SIS_DEPARTMENT.SCHOOL_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| department budget codes | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| average | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| range | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| variance | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| departments | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| degree-granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| subject code | `SIS_SUBJECT_CODE.DEPARTMENT_CODE` |
| Political Science | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.SCHOOL_CODE` = `SIS_SUBJECT_CODE.SCHOOL_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"

### Sub-questions

#### 1.

> For each school,  
> provide the school name and calculate the average, range, and variance of the department budget codes for departments in that school,  
> but only include departments that are degree-granting and exclude the 'Political Science' department.

```sql
SELECT SCHOOL_NAME, AVG(DEPT_BUDGET_CODE) AS avg_dept_budget_code,
       MAX(DEPT_BUDGET_CODE) - MIN(DEPT_BUDGET_CODE) AS range_dept_budget_code, VARIANCE(DEPT_BUDGET_CODE) AS var_dept_budget_code
FROM SIS_DEPARTMENT
WHERE IS_DEGREE_GRANTING = 'Y'
    AND DEPARTMENT_NAME <> 'Political Science'
    AND DEPT_BUDGET_CODE IS NOT NULL
GROUP BY SCHOOL_NAME
```

---

## dw_116

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> Show the department names, school names, the number of unique courses, the minimum CIP program code, and the total number of unique courses per department, for all degree-granting departments where the department is Mathematics (Course 18).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, d.SCHOOL_NAME, COUNT(DISTINCT c.COURSE) AS course_count,
            MIN(c.CIP_PROGRAM_CODE) AS min_cip_code
     FROM SIS_DEPARTMENT d
     JOIN SIS_COURSE_DESCRIPTION c ON d.DEPARTMENT_CODE = c.DEPARTMENT
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND d.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY d.DEPARTMENT_NAME, d.SCHOOL_NAME)
SELECT ic.DEPARTMENT_NAME, ic.SCHOOL_NAME, ic.course_count, ic.min_cip_code, tc.Total_Courses
FROM inner_cte ic
JOIN
    (SELECT d.DEPARTMENT_NAME, COUNT(DISTINCT c.COURSE) AS Total_Courses
     FROM SIS_DEPARTMENT d
     JOIN SIS_COURSE_DESCRIPTION c ON d.DEPARTMENT_CODE = c.DEPARTMENT
     WHERE d.IS_DEGREE_GRANTING = 'Y'
     GROUP BY d.DEPARTMENT_NAME) tc ON ic.DEPARTMENT_NAME = tc.DEPARTMENT_NAME;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| department names | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| school names | `SIS_DEPARTMENT.SCHOOL_NAME` |
| number of unique courses | `SIS_COURSE_DESCRIPTION.COURSE` |
| minimum CIP program code | `SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE` |
| total number of unique courses per department | `SIS_COURSE_DESCRIPTION.COURSE` |
| degree-granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Mathematics (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department name and school name,  
> where the department is degree granting and the department is Mathematics (Course 18),  
> provide the number of unique courses and the minimum CIP program code from the course descriptions.

```sql
SELECT d.DEPARTMENT_NAME, d.SCHOOL_NAME, COUNT(DISTINCT c.COURSE) AS course_count,
       MIN(c.CIP_PROGRAM_CODE) AS min_cip_code
FROM SIS_DEPARTMENT d
JOIN SIS_COURSE_DESCRIPTION c ON d.DEPARTMENT_CODE = c.DEPARTMENT
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND d.DEPARTMENT_NAME = 'Mathematics'
GROUP BY d.DEPARTMENT_NAME, d.SCHOOL_NAME;
```

---

## dw_117

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For subjects offered in the academic year 2024 with a total of 12 units in the Mathematics department (Course 18),  
> show the subject code, subject title, department name, school name, and,  
> for each school, the number of such subjects offered in that school.  
> Only include schools where at least 2 such subjects are offered.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t1.SUBJECT_CODE, t1.SUBJECT_TITLE, t1.DEPARTMENT_NAME, t0.SCHOOL_NAME
     FROM SIS_DEPARTMENT t0
     JOIN COURSE_CATALOG_SUBJECT_OFFERED t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT_CODE
     WHERE t1.ACADEMIC_YEAR = 2024
         AND t1.TOTAL_UNITS = 12
         AND t1.DEPARTMENT_NAME = 'Mathematics')
SELECT ic.SUBJECT_CODE, ic.SUBJECT_TITLE, ic.DEPARTMENT_NAME, ic.SCHOOL_NAME, sc.subject_count
FROM inner_cte ic
JOIN
    (SELECT SCHOOL_NAME, COUNT(*) AS subject_count
     FROM inner_cte
     GROUP BY SCHOOL_NAME
     HAVING COUNT(*) >= 2) sc ON ic.SCHOOL_NAME = sc.SCHOOL_NAME
ORDER BY ic.SCHOOL_NAME, ic.SUBJECT_CODE;
```

### Tables

`SIS_DEPARTMENT`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects offered in the academic year 2024 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| total of 12 units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| subject code | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| department name | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| number of such subjects offered in that school | `SIS_DEPARTMENT.SCHOOL_NAME` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For subjects offered in the academic year 2024 with a total of 12 units in the Mathematics department (Course 18),  
> show the subject code, subject title, department name, school name, and rank within each school name group ordered by subject code.

```sql
SELECT t1.SUBJECT_CODE, t1.SUBJECT_TITLE, t1.DEPARTMENT_NAME, t0.SCHOOL_NAME,
       RANK() OVER (PARTITION BY t0.SCHOOL_NAME
                    ORDER BY t1.SUBJECT_CODE) AS window_column
FROM SIS_DEPARTMENT t0
JOIN COURSE_CATALOG_SUBJECT_OFFERED t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT_CODE
WHERE t1.ACADEMIC_YEAR = 2024
    AND t1.TOTAL_UNITS = 12
    AND t1.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_118

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For rooms in the Stata building (building 32) in buildings with an access level of 2,  
> show the room key, building key, floor, major use description, area, and the difference between the room's area and the average area of all rooms on the same floor,  
> but exclude rooms whose major use description includes 'STORAGE'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fr.FCLT_ROOM_KEY, fr.FCLT_BUILDING_KEY, fr.FLOOR, fr.MAJOR_USE_DESC, fr.AREA
     FROM FCLT_ROOMS fr
     JOIN FCLT_FLOOR ff ON fr.FCLT_BUILDING_KEY = ff.FCLT_BUILDING_KEY
     AND fr.FLOOR = ff.FLOOR
     WHERE fr.FCLT_BUILDING_KEY = '32'
         AND ff.ACCESS_LEVEL = 2
         AND fr.MAJOR_USE_DESC NOT LIKE '%STORAGE%')
SELECT ic.FCLT_ROOM_KEY, ic.FCLT_BUILDING_KEY, ic.FLOOR, ic.MAJOR_USE_DESC, ic.AREA,
       (ic.AREA - avg_floor_area.avg_area) AS area_deviation_from_floor_avg
FROM inner_cte ic
JOIN
    (SELECT
     FLOOR, AVG(AREA) AS avg_area
     FROM inner_cte
     GROUP BY
     FLOOR) avg_floor_area ON ic.FLOOR = avg_floor_area.FLOOR
ORDER BY ic.FLOOR, ic.AREA;
```

### Tables

`FCLT_ROOMS`, `FCLT_FLOOR`

### Column mapping

| Phrase | Columns |
|---|---|
| rooms | `FCLT_ROOMS.FCLT_ROOM_KEY` |
| Stata building | `FCLT_ROOMS.FCLT_BUILDING_KEY` |
| building 32 | `FCLT_ROOMS.FCLT_BUILDING_KEY` |
| access level of 2 | `FCLT_FLOOR.ACCESS_LEVEL` |
| room key | `FCLT_ROOMS.FCLT_ROOM_KEY` |
| building key | `FCLT_ROOMS.FCLT_BUILDING_KEY` |
| floor | `FCLT_ROOMS.FLOOR`<br>`FCLT_FLOOR.FLOOR` |
| major use description | `FCLT_ROOMS.MAJOR_USE_DESC` |
| area | `FCLT_ROOMS.AREA` |
| exclude rooms whose major use description includes 'STORAGE' | `FCLT_ROOMS.MAJOR_USE_DESC` |

### Join keys

- `FCLT_FLOOR.FCLT_BUILDING_KEY` = `FCLT_ROOMS.FCLT_BUILDING_KEY`

### Domain knowledge

- "exclude usage types that include 'STORAGE'" is predicated by "TABLE.SPACE_USAGE NOT LIKE '%STORAGE%'"
- "Stata building" is predicated by "TABLE.BUILDING_KEY = '32'

### Sub-questions

#### 1.

> For rooms in the Stata building (building 32) in buildings with an access level of 2,  
> show the room key, building key, floor, major use description, area, and the average area over a window of 2 preceding and 2 following rows grouped by the floor's sort sequence and ordered by the room's area,  
> but exclude rooms whose major use description includes 'STORAGE'.

```sql
SELECT fr.FCLT_ROOM_KEY, fr.FCLT_BUILDING_KEY, fr.FLOOR, fr.MAJOR_USE_DESC, fr.AREA,
       AVG(fr.AREA) OVER (PARTITION BY ff.FLOOR_SORT_SEQUENCE
                          ORDER BY fr.AREA ROWS BETWEEN 2 PRECEDING AND 2 FOLLOWING) AS avg_area_window
FROM FCLT_ROOMS fr
JOIN FCLT_FLOOR ff ON fr.FCLT_BUILDING_KEY = ff.FCLT_BUILDING_KEY
AND fr.FLOOR = ff.FLOOR
WHERE fr.FCLT_BUILDING_KEY = '32'
    AND ff.ACCESS_LEVEL = 2
    AND fr.MAJOR_USE_DESC NOT LIKE '%STORAGE%'
ORDER BY ff.FLOOR_SORT_SEQUENCE, fr.AREA;
```

---

## dw_119

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each building in the city of CAMBRIDGE that is used as a residence,  
> what is the maximum assignable area among its floors, the building's name, and the total number of rooms in the building?  
> Exclude the Stata building from the results.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fb.BUILDING_NAME, MAX(ff.ASSIGNABLE_AREA) AS MAX_ASSIGNABLE_AREA, fb.FCLT_BUILDING_KEY
     FROM FCLT_BUILDING_ADDRESS fba
     JOIN FCLT_FLOOR ff ON fba.FCLT_BUILDING_KEY = ff.FCLT_BUILDING_KEY
     JOIN FCLT_BUILDING fb ON ff.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
     WHERE fba.CITY = 'CAMBRIDGE'
         AND fb.BUILDING_TYPE = 'RESIDENT'
         AND fb.BUILDING_NAME <> 'Ray and Maria Stata Center'
     GROUP BY fb.BUILDING_NAME, fb.FCLT_BUILDING_KEY)
SELECT ic.BUILDING_NAME, ic.MAX_ASSIGNABLE_AREA, fb.NUM_OF_ROOMS
FROM inner_cte ic
JOIN FCLT_BUILDING fb ON ic.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY;
```

### Tables

`FCLT_BUILDING_ADDRESS`, `FCLT_FLOOR`, `FCLT_BUILDING`

### Column mapping

| Phrase | Columns |
|---|---|
| building | `FCLT_BUILDING.BUILDING_NAME` |
| city of CAMBRIDGE | `FCLT_BUILDING_ADDRESS.CITY` |
| residence | `FCLT_BUILDING.BUILDING_TYPE` |
| maximum assignable area among its floors | `FCLT_FLOOR.ASSIGNABLE_AREA` |
| total number of rooms | `FCLT_BUILDING.NUM_OF_ROOMS` |
| Stata building | `FCLT_BUILDING.BUILDING_NAME` |

### Join keys

- `FCLT_BUILDING_ADDRESS.FCLT_BUILDING_KEY` = `FCLT_FLOOR.FCLT_BUILDING_KEY`
- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_FLOOR.FCLT_BUILDING_KEY`

### Domain knowledge

- "used as a residence" is predicated by "TABLE.BUILDING_TYPE = 'RESIDENT'"
- "Stata building" is predicated by "TABLE.BUILDING_NAME = 'Ray and Maria Stata Center'"

### Sub-questions

#### 1.

> For each building in the city of CAMBRIDGE that is used as a residence,  
> what is the maximum assignable area among its floors,  
> and what is the building's name?  
> Exclude the Stata building from the results.

```sql
SELECT fb.BUILDING_NAME, MAX(ff.ASSIGNABLE_AREA) AS MAX_ASSIGNABLE_AREA
FROM FCLT_BUILDING_ADDRESS fba
JOIN FCLT_FLOOR ff ON fba.FCLT_BUILDING_KEY = ff.FCLT_BUILDING_KEY
JOIN FCLT_BUILDING fb ON ff.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
WHERE fba.CITY = 'CAMBRIDGE'
    AND fb.BUILDING_TYPE = 'RESIDENT'
    AND fb.BUILDING_NAME <> 'Ray and Maria Stata Center'
GROUP BY fb.BUILDING_NAME
```

---

## dw_120

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic term in 2022,  
> list the term code, term description, the number of Mathematics subjects offered in the fall term with at least 3 lecture units, the total lecture units for those subjects, and the instructor who teaches the most such subjects in that term,  
> along with the count of subjects they teach.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ata.TERM_CODE, ata.TERM_DESCRIPTION, COUNT(DISTINCT cso.SUBJECT_ID) AS num_subjects_offered,
            SUM(cso.LECTURE_UNITS) AS total_lecture_units
     FROM ACADEMIC_TERMS_ALL ata
     JOIN COURSE_CATALOG_SUBJECT_OFFERED cso ON ata.TERM_CODE = cso.TERM_CODE
     WHERE ata.ACADEMIC_YEAR = 2022
         AND cso.IS_OFFERED_FALL_TERM = 'Y'
         AND cso.LECTURE_UNITS >= 3
         AND cso.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY ata.TERM_CODE, ata.TERM_DESCRIPTION)
SELECT icte.TERM_CODE, icte.TERM_DESCRIPTION, icte.num_subjects_offered, icte.total_lecture_units,
       t1.RESPONSIBLE_FACULTY_NAME AS Top_Instructor, t1.Subject_Count
FROM inner_cte icte
LEFT JOIN
    (SELECT ata.TERM_CODE, cso.RESPONSIBLE_FACULTY_NAME, COUNT(DISTINCT cso.SUBJECT_ID) AS Subject_Count
     FROM ACADEMIC_TERMS_ALL ata
     JOIN COURSE_CATALOG_SUBJECT_OFFERED cso ON ata.TERM_CODE = cso.TERM_CODE
     WHERE ata.ACADEMIC_YEAR = 2022
         AND cso.IS_OFFERED_FALL_TERM = 'Y'
         AND cso.LECTURE_UNITS >= 3
         AND cso.DEPARTMENT_NAME = 'Mathematics'
         AND cso.RESPONSIBLE_FACULTY_NAME IS NOT NULL
     GROUP BY ata.TERM_CODE, cso.RESPONSIBLE_FACULTY_NAME) t1 ON icte.TERM_CODE = t1.TERM_CODE
AND t1.Subject_Count =
    (SELECT MAX(t2.Subject_Count)
     FROM
         (SELECT ata2.TERM_CODE, cso2.RESPONSIBLE_FACULTY_NAME, COUNT(DISTINCT cso2.SUBJECT_ID) AS Subject_Count
          FROM ACADEMIC_TERMS_ALL ata2
          JOIN COURSE_CATALOG_SUBJECT_OFFERED cso2 ON ata2.TERM_CODE = cso2.TERM_CODE
          WHERE ata2.ACADEMIC_YEAR = 2022
              AND cso2.IS_OFFERED_FALL_TERM = 'Y'
              AND cso2.LECTURE_UNITS >= 3
              AND cso2.DEPARTMENT_NAME = 'Mathematics'
              AND cso2.RESPONSIBLE_FACULTY_NAME IS NOT NULL
          GROUP BY ata2.TERM_CODE, cso2.RESPONSIBLE_FACULTY_NAME) t2
     WHERE t2.TERM_CODE = t1.TERM_CODE)
ORDER BY icte.TERM_CODE;
```

### Tables

`ACADEMIC_TERMS_ALL`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic term | `ACADEMIC_TERMS_ALL.TERM_CODE`<br>`ACADEMIC_TERMS_ALL.TERM_DESCRIPTION` |
| term code | `ACADEMIC_TERMS_ALL.TERM_CODE` |
| term description | `ACADEMIC_TERMS_ALL.TERM_DESCRIPTION` |
| 2022 | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| Mathematics | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| fall term | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM` |
| lecture units | `COURSE_CATALOG_SUBJECT_OFFERED.LECTURE_UNITS` |
| number of Mathematics subjects offered | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| total lecture units | `COURSE_CATALOG_SUBJECT_OFFERED.LECTURE_UNITS` |
| instructor | `COURSE_CATALOG_SUBJECT_OFFERED.RESPONSIBLE_FACULTY_NAME` |
| count of subjects they teach | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic term in 2022,  
> list the term code, term description, and the number of subjects offered along with the total lecture units for subjects that are offered in the fall term, have at least 3 lecture units, and are in the Mathematics department (Course 18).

```sql
SELECT ata.TERM_CODE, ata.TERM_DESCRIPTION, COUNT(DISTINCT cso.SUBJECT_ID) AS num_subjects_offered,
       SUM(cso.LECTURE_UNITS) AS total_lecture_units
FROM ACADEMIC_TERMS_ALL ata
JOIN COURSE_CATALOG_SUBJECT_OFFERED cso ON ata.TERM_CODE = cso.TERM_CODE
WHERE ata.ACADEMIC_YEAR = 2022
    AND cso.IS_OFFERED_FALL_TERM = 'Y'
    AND cso.LECTURE_UNITS >= 3
    AND cso.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ata.TERM_CODE, ata.TERM_DESCRIPTION
ORDER BY ata.TERM_CODE ;
```

---

## dw_121

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> what is the department name, the variance of the number of enrolled students in courses that have at least one enrolled student, have course materials with a material status of 'RQ', and are offered by either the Chemistry or Biology department?  
> Additionally, provide a grand total variance for all such courses across these departments.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT tso.OFFER_DEPT_NAME, VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrolled_variance
     FROM TIP_DETAIL td
     JOIN TIP_SUBJECT_OFFERED tso ON td.TIP_SUBJECT_OFFERED_KEY = tso.TIP_SUBJECT_OFFERED_KEY
     WHERE tso.NUM_ENROLLED_STUDENTS > 0
         AND td.TIP_MATERIAL_STATUS_KEY = 'RQ'
         AND tso.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')
     GROUP BY tso.OFFER_DEPT_NAME)
SELECT OFFER_DEPT_NAME, enrolled_variance
FROM inner_cte
UNION ALL
SELECT NULL AS OFFER_DEPT_NAME, VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrolled_variance
FROM TIP_DETAIL td
JOIN TIP_SUBJECT_OFFERED tso ON td.TIP_SUBJECT_OFFERED_KEY = tso.TIP_SUBJECT_OFFERED_KEY
WHERE tso.NUM_ENROLLED_STUDENTS > 0
    AND td.TIP_MATERIAL_STATUS_KEY = 'RQ'
    AND tso.OFFER_DEPT_NAME IN ('Chemistry', 'Biology');
```

### Tables

`TIP_DETAIL`, `TIP_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| department name | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| variance of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| courses | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| course materials | `TIP_DETAIL.TIP_MATERIAL_STATUS_KEY` |
| material status of 'RQ' | `TIP_DETAIL.TIP_MATERIAL_STATUS_KEY` |
| Chemistry | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| Biology | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |

### Join keys

- `TIP_DETAIL.TIP_SUBJECT_OFFERED_KEY` = `TIP_SUBJECT_OFFERED.TIP_SUBJECT_OFFERED_KEY`

### Domain knowledge

- "biology and chemistry department" is predicated by "TABLE.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 7" is predicated by "TABLE.OFFER_DEPT_NAME = 'Biology'"

### Sub-questions

#### 1.

> For each department,  
> what is the department name and the variance of the number of enrolled students in courses that have at least one enrolled student, have course materials with a material status of 'RQ', and are offered by either the Chemistry or Biology department?

```sql
SELECT tso.OFFER_DEPT_NAME, VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrolled_variance
FROM TIP_DETAIL td
JOIN TIP_SUBJECT_OFFERED tso ON td.TIP_SUBJECT_OFFERED_KEY = tso.TIP_SUBJECT_OFFERED_KEY
WHERE tso.NUM_ENROLLED_STUDENTS > 0
    AND td.TIP_MATERIAL_STATUS_KEY = 'RQ'
    AND tso.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')
GROUP BY tso.OFFER_DEPT_NAME
ORDER BY enrolled_variance DESC;
```

---

## dw_122

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department hierarchy level 2 that is not "Political Science",  
> what is the coefficient of variation (using STDDEV only and never STDDEV_POP) of the organization numbers for organizations in that hierarchy level,  
> excluding organizations with organization IDs '138' and '250'?  
> Additionally,  
> for each department hierarchy level 3 within those level 2s,  
> show the department hierarchy level 2 name, department hierarchy level 3 name, and the coefficient of variation (using STDDEV only and never STDDEV_POP),  
> only for hierarchy levels where the average organization number is greater than zero.  
> Also,  
> for each department hierarchy level 2, include a grand total for all its organizations in the format of (department hierarchy level 2, null, total coefficient of variation (using STDDEV only and never STDDEV_POP)).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT mdh.MASTER_DEPT_HIER_LEVEL_2_NAME AS department_hierarchy_level_2, mdh.MASTER_DEPT_HIER_LEVEL_3_NAME AS department_hierarchy_level_3, fo.ORGANIZATION_NUMBER
     FROM MASTER_DEPT_HIERARCHY mdh
     JOIN HR_ORG_UNIT hou ON mdh.DLC_KEY = hou.DLC_KEY
     JOIN FCLT_ORGANIZATION fo ON hou.DLC_KEY = fo.DLC_KEY
     WHERE fo.ORGANIZATION_ID NOT IN ('138', '250')
         AND mdh.MASTER_DEPT_HIER_LEVEL_2_NAME <> 'Political Science'),
     CoeffVarByLevel AS
    (SELECT department_hierarchy_level_2, department_hierarchy_level_3,
            STDDEV_SAMP(ORGANIZATION_NUMBER) / NULLIF(AVG(ORGANIZATION_NUMBER),
                                                   0) AS coefficient_of_variation, AVG(ORGANIZATION_NUMBER) AS avg_org_number
     FROM inner_cte
     GROUP BY department_hierarchy_level_2, department_hierarchy_level_3 WITH ROLLUP
     HAVING AVG(ORGANIZATION_NUMBER) > 0)
SELECT department_hierarchy_level_2, department_hierarchy_level_3, coefficient_of_variation
FROM CoeffVarByLevel
ORDER BY department_hierarchy_level_2, department_hierarchy_level_3
```

### Tables

`MASTER_DEPT_HIERARCHY`, `HR_ORG_UNIT`, `FCLT_ORGANIZATION`

### Column mapping

| Phrase | Columns |
|---|---|
| department hierarchy level 2 | `MASTER_DEPT_HIERARCHY.MASTER_DEPT_HIER_LEVEL_2_NAME` |
| department hierarchy level 3 | `MASTER_DEPT_HIERARCHY.MASTER_DEPT_HIER_LEVEL_3_NAME` |
| organization numbers | `FCLT_ORGANIZATION.ORGANIZATION_NUMBER` |
| organization IDs | `FCLT_ORGANIZATION.ORGANIZATION_ID` |
| coefficient of variation | `FCLT_ORGANIZATION.ORGANIZATION_NUMBER` |
| average organization number | `FCLT_ORGANIZATION.ORGANIZATION_NUMBER` |
| Political Science | `MASTER_DEPT_HIERARCHY.MASTER_DEPT_HIER_LEVEL_2_NAME` |

### Join keys

- `HR_ORG_UNIT.DLC_KEY` = `MASTER_DEPT_HIERARCHY.DLC_KEY`
- `FCLT_ORGANIZATION.DLC_KEY` = `HR_ORG_UNIT.DLC_KEY`

### Domain knowledge

- "exclude organizations '138' and '250'" is predicated by "TABLE.ORGANIZATION_ID NOT IN ('138', '250')"
- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"

### Sub-questions

#### 1.

> For each department hierarchy level 2 that is not "Political Science",  
> what is the coefficient of variation of the organization numbers for organizations in that hierarchy level,  
> excluding organizations with organization IDs '138' and '250'?  
> Show the department hierarchy level 2 name and the coefficient of variation,  
> only for hierarchy levels where the average organization number is greater than zero.

```sql
SELECT mdh.MASTER_DEPT_HIER_LEVEL_2_NAME AS department_hierarchy_level_2,
       STDDEV_SAMP(fo.ORGANIZATION_NUMBER) / AVG(fo.ORGANIZATION_NUMBER) AS coefficient_of_variation
FROM MASTER_DEPT_HIERARCHY mdh
JOIN HR_ORG_UNIT hou ON mdh.DLC_KEY = hou.DLC_KEY
JOIN FCLT_ORGANIZATION fo ON hou.DLC_KEY = fo.DLC_KEY
WHERE fo.ORGANIZATION_ID NOT IN ('138', '250')
    AND mdh.MASTER_DEPT_HIER_LEVEL_2_NAME <> 'Political Science'
GROUP BY mdh.MASTER_DEPT_HIER_LEVEL_2_NAME
HAVING AVG(fo.ORGANIZATION_NUMBER) > 0
```

---

## dw_123

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department that grants degrees,  
> provide the department name and the range, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the total units offered per subject in that department (considering only subjects with more than 0 total units),  
> but only include departments where the average total units per subject is greater than the overall average total units per subject across all degree-granting departments.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, sos.TOTAL_UNITS
     FROM SIS_DEPARTMENT d
     JOIN SUBJECT_OFFERED_SUMMARY sos ON d.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND sos.TOTAL_UNITS > 0),
     dept_stats AS
    (SELECT DEPARTMENT_NAME, MAX(TOTAL_UNITS) - MIN(TOTAL_UNITS) AS total_units_range,
            VARIANCE(TOTAL_UNITS) AS total_units_variance, STDDEV(TOTAL_UNITS) AS total_units_stddev, AVG(TOTAL_UNITS) AS avg_total_units
     FROM inner_cte
     GROUP BY DEPARTMENT_NAME)
SELECT DEPARTMENT_NAME, total_units_range, total_units_variance, total_units_stddev
FROM dept_stats
WHERE avg_total_units >
        (SELECT AVG(TOTAL_UNITS)
         FROM inner_cte) ;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| departments that grant degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| total units offered per subject | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| subjects with more than 0 total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| range of total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| variance of total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| standard deviation of total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| average total units per subject | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| overall average total units per subject across all degree-granting departments | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> provide the department name and the range, variance, and standard deviation of the total units offered per subject in that department,  
> considering only subjects with more than 0 total units and departments that grant degrees,  
> but only include the Mathematics department (Course 18).

```sql
SELECT d.DEPARTMENT_NAME, MAX(sos.TOTAL_UNITS) - MIN(sos.TOTAL_UNITS) AS total_units_range,
       VARIANCE(sos.TOTAL_UNITS) AS total_units_variance, STDDEV(sos.TOTAL_UNITS) AS total_units_stddev
FROM SIS_DEPARTMENT d
JOIN SUBJECT_OFFERED_SUMMARY sos ON d.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
WHERE d.DEPARTMENT_NAME = 'Mathematics'
    AND d.IS_DEGREE_GRANTING = 'Y'
    AND sos.TOTAL_UNITS > 0
GROUP BY d.DEPARTMENT_NAME;
```

---

## dw_124

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department (excluding Chemistry),  
> what is the department name, the variance of the number of enrolled students in degree-granting courses offered by that department during the term '2014FA', and the total number of such courses per department?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT SCD.DEPARTMENT_NAME, VARIANCE(LSO.NUM_ENROLLED_STUDENTS) AS enrolled_students_variance
     FROM SIS_COURSE_DESCRIPTION SCD
     JOIN SIS_SUBJECT_CODE SSC ON SCD.COURSE = SSC.COURSE_NUMBER
     JOIN LIBRARY_SUBJECT_OFFERED LSO ON SSC.COURSE_NUMBER = LSO.COURSE_NUMBER
     WHERE LSO.TERM_CODE = '2014FA'
         AND SCD.IS_DEGREE_GRANTING = 'Y'
         AND SCD.DEPARTMENT_NAME <> 'Chemistry'
     GROUP BY SCD.DEPARTMENT_NAME)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.enrolled_students_variance, course_counts.Total_Courses
FROM inner_cte
JOIN
    (SELECT SCD.DEPARTMENT_NAME, COUNT(DISTINCT LSO.COURSE_NUMBER) AS Total_Courses
     FROM SIS_COURSE_DESCRIPTION SCD
     JOIN SIS_SUBJECT_CODE SSC ON SCD.COURSE = SSC.COURSE_NUMBER
     JOIN LIBRARY_SUBJECT_OFFERED LSO ON SSC.COURSE_NUMBER = LSO.COURSE_NUMBER
     WHERE LSO.TERM_CODE = '2014FA'
         AND SCD.IS_DEGREE_GRANTING = 'Y'
         AND SCD.DEPARTMENT_NAME <> 'Chemistry'
     GROUP BY SCD.DEPARTMENT_NAME) AS course_counts ON inner_cte.DEPARTMENT_NAME = course_counts.DEPARTMENT_NAME
ORDER BY inner_cte.enrolled_students_variance DESC;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_SUBJECT_CODE`, `LIBRARY_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| department name | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| variance of the number of enrolled students | `LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| degree-granting courses | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| term '2014FA' | `LIBRARY_SUBJECT_OFFERED.TERM_CODE` |
| total number of such courses | `LIBRARY_SUBJECT_OFFERED.COURSE_NUMBER` |
| excluding Chemistry | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |

### Join keys

- `SIS_COURSE_DESCRIPTION.COURSE` = `SIS_SUBJECT_CODE.COURSE_NUMBER`
- `LIBRARY_SUBJECT_OFFERED.COURSE_NUMBER` = `SIS_SUBJECT_CODE.COURSE_NUMBER`

### Domain knowledge

- "degree-granting courses" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Chemistry" is predicated by "TABLE.DEPARTMENT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For each department,  
> what is the department name and the variance of the number of enrolled students in courses offered by that department during the term '2014FA',  
> considering only degree-granting courses and excluding the Chemistry department?

```sql
SELECT SCD.DEPARTMENT_NAME, VARIANCE(LSO.NUM_ENROLLED_STUDENTS) AS enrolled_students_variance
FROM SIS_COURSE_DESCRIPTION SCD
JOIN SIS_SUBJECT_CODE SSC ON SCD.COURSE = SSC.COURSE_NUMBER
JOIN LIBRARY_SUBJECT_OFFERED LSO ON SSC.COURSE_NUMBER = LSO.COURSE_NUMBER
WHERE LSO.TERM_CODE = '2014FA'
    AND SCD.IS_DEGREE_GRANTING = 'Y'
    AND SCD.DEPARTMENT_NAME <> 'Chemistry'
GROUP BY SCD.DEPARTMENT_NAME
ORDER BY enrolled_students_variance DESC;
```

---

## dw_125

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department that grants degrees,  
> provide the department name, the range, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the number of enrolled students per subject offered by that department (considering only subjects with at least one enrolled student),  
> but only include departments whose name contains the word "Science".  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, MAX(tso.NUM_ENROLLED_STUDENTS) - MIN(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_range,
            VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_variance, STDDEV(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_stddev
     FROM TIP_SUBJECT_OFFERED tso
     JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
     WHERE tso.NUM_ENROLLED_STUDENTS >= 1
         AND sd.IS_DEGREE_GRANTING = 'Y'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT *
FROM inner_cte
WHERE inner_cte.DEPARTMENT_NAME LIKE '%Science%';
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_COURSE_DESCRIPTION`

### Column mapping

| Phrase | Columns |
|---|---|
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| grants degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subject offered | `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE` |
| departments whose name contains the word "Science" | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department, give the department name and provide the range, variance, and standard deviation of the number of enrolled students per subject offered by that department,  
> considering only subjects with at least one enrolled student and departments that grant degrees,  
> but only include the Mathematics department (Course 18).

```sql
SELECT sd.DEPARTMENT_NAME, MAX(tso.NUM_ENROLLED_STUDENTS) - MIN(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_range,
       VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_variance, STDDEV(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_stddev
FROM TIP_SUBJECT_OFFERED tso
JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
WHERE tso.NUM_ENROLLED_STUDENTS >= 1
    AND sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
GROUP BY sd.DEPARTMENT_NAME ;
```

---

## dw_126

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For building addresses in the city of CAMBRIDGE that are used as a residence,  
> show the building number from the address, the address purpose, the city, the postal code, the building name, the building type, the building use, the building's gross area, the fiscal period from the building history, the number of rooms from the building history, and the minimum assignable area from the building history over each building key group,  
> but only for those buildings whose gross area is greater than the average gross area of all resident buildings in CAMBRIDGE (excluding buildings named "Ashdown"),  
> ordered by building key.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fba.BUILDING_NUMBER, fba.ADDRESS_PURPOSE, fba.CITY, fba.POSTAL_CODE, fb.BUILDING_NAME, fb.BUILDING_TYPE,
            fb.BUILDING_USE, fb.EXT_GROSS_AREA, fbh.FISCAL_PERIOD, fbh.NUM_OF_ROOMS,
            MIN(fbh.ASSIGNABLE_AREA) OVER (PARTITION BY fb.FCLT_BUILDING_KEY) AS MIN_ASSIGNABLE_AREA, fb.FCLT_BUILDING_KEY
     FROM FCLT_BUILDING_ADDRESS fba
     JOIN FCLT_BUILDING fb ON fba.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
     JOIN FCLT_BUILDING_HIST fbh ON fb.FCLT_BUILDING_KEY = fbh.FCLT_BUILDING_KEY
     WHERE fba.CITY = 'CAMBRIDGE'
         AND fb.BUILDING_TYPE = 'RESIDENT'
         AND fb.BUILDING_NAME <> 'ASHDOWN HOUSE'),
     avg_area_cte AS
    (SELECT AVG(EXT_GROSS_AREA) AS avg_gross_area
     FROM FCLT_BUILDING fb
     JOIN FCLT_BUILDING_ADDRESS fba ON fb.FCLT_BUILDING_KEY = fba.FCLT_BUILDING_KEY
     WHERE fba.CITY = 'CAMBRIDGE'
         AND fb.BUILDING_TYPE = 'RESIDENT'
         AND fb.BUILDING_NAME <> 'ASHDOWN HOUSE')
SELECT i.BUILDING_NUMBER, i.ADDRESS_PURPOSE, i.CITY, i.POSTAL_CODE, i.BUILDING_NAME, i.BUILDING_TYPE, i.BUILDING_USE,
       i.EXT_GROSS_AREA, i.FISCAL_PERIOD, i.NUM_OF_ROOMS, i.MIN_ASSIGNABLE_AREA
FROM inner_cte i
CROSS JOIN avg_area_cte a
WHERE i.EXT_GROSS_AREA > a.avg_gross_area
ORDER BY i.FCLT_BUILDING_KEY;
```

### Tables

`FCLT_BUILDING_ADDRESS`, `FCLT_BUILDING`, `FCLT_BUILDING_HIST`

### Column mapping

| Phrase | Columns |
|---|---|
| building addresses | `FCLT_BUILDING_ADDRESS.BUILDING_NUMBER`<br>`FCLT_BUILDING_ADDRESS.ADDRESS_PURPOSE`<br>`FCLT_BUILDING_ADDRESS.CITY`<br>`FCLT_BUILDING_ADDRESS.POSTAL_CODE` |
| city of CAMBRIDGE | `FCLT_BUILDING_ADDRESS.CITY` |
| residence | `FCLT_BUILDING.BUILDING_TYPE` |
| building number | `FCLT_BUILDING_ADDRESS.BUILDING_NUMBER` |
| address purpose | `FCLT_BUILDING_ADDRESS.ADDRESS_PURPOSE` |
| city | `FCLT_BUILDING_ADDRESS.CITY` |
| postal code | `FCLT_BUILDING_ADDRESS.POSTAL_CODE` |
| building name | `FCLT_BUILDING.BUILDING_NAME` |
| building type | `FCLT_BUILDING.BUILDING_TYPE` |
| building use | `FCLT_BUILDING.BUILDING_USE` |
| gross area | `FCLT_BUILDING.EXT_GROSS_AREA` |
| fiscal period | `FCLT_BUILDING_HIST.FISCAL_PERIOD` |
| number of rooms | `FCLT_BUILDING_HIST.NUM_OF_ROOMS` |
| minimum assignable area | `FCLT_BUILDING_HIST.ASSIGNABLE_AREA` |
| building key | `FCLT_BUILDING.FCLT_BUILDING_KEY` |
| average gross area | `FCLT_BUILDING.EXT_GROSS_AREA` |
| buildings named "Ashdown" | `FCLT_BUILDING.BUILDING_NAME` |

### Join keys

- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_BUILDING_ADDRESS.FCLT_BUILDING_KEY`
- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_BUILDING_HIST.FCLT_BUILDING_KEY`

### Domain knowledge

- "used as a residence" is predicated by "TABLE.BUILDING_TYPE = 'RESIDENT'"
- "Ashdown" is predicated by "TABLE.BUILDING_NAME = 'ASHDOWN HOUSE'"

### Sub-questions

#### 1.

> For building addresses in the city of CAMBRIDGE, that are used as a residence,  
> show the building number from the address, the address purpose, the city, the postal code, the building name, the building type, the building use, the building's gross area, the fiscal period from the building history, the number of rooms from the building history, and the minimum assignable area from the building history over each building key group,  
> ordered by building key, and exclude buildings named "Ashdown".

```sql
SELECT fba.BUILDING_NUMBER, fba.ADDRESS_PURPOSE, fba.CITY, fba.POSTAL_CODE, fb.BUILDING_NAME, fb.BUILDING_TYPE,
       fb.BUILDING_USE, fb.EXT_GROSS_AREA, fbh.FISCAL_PERIOD, fbh.NUM_OF_ROOMS,
       MIN(fbh.ASSIGNABLE_AREA) OVER (PARTITION BY fb.FCLT_BUILDING_KEY) AS MIN_ASSIGNABLE_AREA
FROM FCLT_BUILDING_ADDRESS fba
JOIN FCLT_BUILDING fb ON fba.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
JOIN FCLT_BUILDING_HIST fbh ON fb.FCLT_BUILDING_KEY = fbh.FCLT_BUILDING_KEY
WHERE fba.CITY = 'CAMBRIDGE'
    AND fb.BUILDING_TYPE = 'RESIDENT'
    AND fb.BUILDING_NAME <> 'ASHDOWN HOUSE'
ORDER BY fb.FCLT_BUILDING_KEY;
```

---

## dw_127

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each building type at MIT (excluding buildings named "Ashdown House"),  
> what is the building type name,  
> and for each building of that type,  
> what is the building name and the number of rooms, for buildings whose number of rooms exceeds the average number of rooms for their building type?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fb.BUILDING_TYPE AS building_type_name, VARIANCE(fbh.NUM_OF_ROOMS) AS num_of_rooms_variance,
            STDDEV(fbh.NUM_OF_ROOMS) AS num_of_rooms_stddev
     FROM FCLT_BUILDING fb
     JOIN FCLT_BUILDING_HIST fbh ON fb.ACCESS_LEVEL_CODE = fbh.ACCESS_LEVEL_CODE
     WHERE fb.SITE = 'MIT'
         AND (fb.BUILDING_NAME IS NULL
              OR fb.BUILDING_NAME <> 'ASHDOWN HOUSE')
     GROUP BY fb.BUILDING_TYPE
     ORDER BY fb.BUILDING_TYPE),
     avg_rooms_per_type AS
    (SELECT fb.BUILDING_TYPE, AVG(fbh.NUM_OF_ROOMS) AS avg_num_of_rooms
     FROM FCLT_BUILDING fb
     JOIN FCLT_BUILDING_HIST fbh ON fb.ACCESS_LEVEL_CODE = fbh.ACCESS_LEVEL_CODE
     WHERE fb.SITE = 'MIT'
         AND (fb.BUILDING_NAME IS NULL
              OR fb.BUILDING_NAME <> 'ASHDOWN HOUSE')
     GROUP BY fb.BUILDING_TYPE)
SELECT fb.BUILDING_TYPE AS building_type_name, fb.BUILDING_NAME AS building_name, fbh.NUM_OF_ROOMS
FROM FCLT_BUILDING fb
JOIN FCLT_BUILDING_HIST fbh ON fb.ACCESS_LEVEL_CODE = fbh.ACCESS_LEVEL_CODE
JOIN avg_rooms_per_type art ON fb.BUILDING_TYPE = art.BUILDING_TYPE
WHERE fb.SITE = 'MIT'
    AND (fb.BUILDING_NAME IS NULL
         OR fb.BUILDING_NAME <> 'ASHDOWN HOUSE')
    AND fbh.NUM_OF_ROOMS > art.avg_num_of_rooms
ORDER BY fb.BUILDING_TYPE, fb.BUILDING_NAME
```

### Tables

`FCLT_BUILDING`, `FCLT_BUILDING_HIST`

### Column mapping

| Phrase | Columns |
|---|---|
| building type | `FCLT_BUILDING.BUILDING_TYPE` |
| building type name | `FCLT_BUILDING.BUILDING_TYPE` |
| building name | `FCLT_BUILDING.BUILDING_NAME` |
| number of rooms | `FCLT_BUILDING_HIST.NUM_OF_ROOMS` |
| buildings named "Ashdown House" | `FCLT_BUILDING.BUILDING_NAME` |
| MIT | `FCLT_BUILDING.SITE` |

### Join keys

- `FCLT_BUILDING.ACCESS_LEVEL_CODE` = `FCLT_BUILDING_HIST.ACCESS_LEVEL_CODE`

### Domain knowledge

- "buildings at MIT" is predicated by "TABLE.SITE = 'MIT'"
- "Ashdown" is predicated by "TABLE.BUILDING_NAME = 'ASHDOWN HOUSE'"
- "Ashdown" is predicated by "TABLE.BUILDING_KEY = NW35"

### Sub-questions

#### 1.

> For each building type,  
> what is the building type name,  
> and what are the variance and standard deviation of the number of rooms in building history records for buildings of that type,  
> considering only buildings at MIT and excluding buildings named "Ashdown House"?

```sql
SELECT fb.BUILDING_TYPE AS building_type_name, VARIANCE(fbh.NUM_OF_ROOMS) AS num_of_rooms_variance,
       STDDEV(fbh.NUM_OF_ROOMS) AS num_of_rooms_stddev
FROM FCLT_BUILDING fb
JOIN FCLT_BUILDING_HIST fbh ON fb.ACCESS_LEVEL_CODE = fbh.ACCESS_LEVEL_CODE
WHERE fb.SITE = 'MIT'
    AND (fb.BUILDING_NAME IS NULL
         OR fb.BUILDING_NAME <> 'ASHDOWN HOUSE')
GROUP BY fb.BUILDING_TYPE
ORDER BY fb.BUILDING_TYPE;
```

---

## dw_128

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the academic year description and the geometric mean of the total units for subjects in that year (considering only subjects with more than zero total units,  
> where the term status indicator is 'P', and the subject is offered by the Mathematics department),  
> and for each academic year,  
> what is the geometric mean of the total units for subjects in that year that have at least one associated textbook (i.e., at least one record in TIP_DETAIL for that subject and term)?  
> For each academic year, include a grand total for all subjects (regardless of textbook association) in the format of (academic year, academic year description, null, geometric mean).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, ss.TERM_CODE, ss.SUBJECT_ID,
            EXP(AVG(LOG(ss.TOTAL_UNITS))) AS geometric_mean_total_units
     FROM SUBJECT_SUMMARY ss
     JOIN ACADEMIC_TERMS_ALL ata ON ss.TERM_CODE = ata.TERM_CODE
     WHERE ss.DEPARTMENT_NAME = 'Mathematics'
         AND ss.TOTAL_UNITS > 0
         AND ata.TERM_STATUS_INDICATOR = 'P'
     GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, ss.TERM_CODE, ss.SUBJECT_ID), SubjectTextbook AS
    (SELECT DISTINCT td.TERM_CODE, td.SUBJECT_ID
     FROM TIP_DETAIL td),
     SubjectWithTextbook AS
    (SELECT ic.ACADEMIC_YEAR, ic.ACADEMIC_YEAR_DESC, 'Has Textbook' AS subject_textbook_status,
            ic.geometric_mean_total_units
     FROM inner_cte ic
     JOIN SubjectTextbook st ON ic.TERM_CODE = st.TERM_CODE
     AND ic.SUBJECT_ID = st.SUBJECT_ID),
     SubjectWithoutTextbook AS
    (SELECT ic.ACADEMIC_YEAR, ic.ACADEMIC_YEAR_DESC, 'No Textbook' AS subject_textbook_status,
            ic.geometric_mean_total_units
     FROM inner_cte ic
     LEFT JOIN SubjectTextbook st ON ic.TERM_CODE = st.TERM_CODE
     AND ic.SUBJECT_ID = st.SUBJECT_ID
     WHERE st.TERM_CODE IS NULL),
     AllSubjects AS
    (SELECT ic.ACADEMIC_YEAR, ic.ACADEMIC_YEAR_DESC, NULL AS subject_textbook_status, ic.geometric_mean_total_units
     FROM inner_cte ic)
SELECT ACADEMIC_YEAR, ACADEMIC_YEAR_DESC, subject_textbook_status,
       EXP(AVG(LOG(geometric_mean_total_units))) AS geometric_mean_total_units
FROM
    (SELECT *
     FROM SubjectWithTextbook
     UNION ALL SELECT *
     FROM SubjectWithoutTextbook
     UNION ALL SELECT *
     FROM AllSubjects) t
GROUP BY ACADEMIC_YEAR, ACADEMIC_YEAR_DESC, subject_textbook_status WITH ROLLUP
HAVING ACADEMIC_YEAR IS NOT NULL
AND ACADEMIC_YEAR_DESC IS NOT NULL
ORDER BY ACADEMIC_YEAR, subject_textbook_status
```

### Tables

`TIP_DETAIL`, `ACADEMIC_TERMS_ALL`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| geometric mean of the total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| subjects | `SUBJECT_SUMMARY.SUBJECT_ID` |
| total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| subjects with more than zero total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| term status indicator | `ACADEMIC_TERMS_ALL.TERM_STATUS_INDICATOR` |
| Mathematics department | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| associated textbook | `TIP_DETAIL.SUBJECT_ID`<br>`TIP_DETAIL.TERM_CODE` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `TIP_DETAIL.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the academic year description and the geometric mean of the total units for subjects in that year,  
> considering only subjects with more than zero total units,  
> where the term status indicator is 'P', and the subject is offered by the Mathematics department (Course 18)?

```sql
SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, EXP(AVG(LOG(ss.TOTAL_UNITS))) AS geometric_mean_total_units
FROM SUBJECT_SUMMARY ss
JOIN ACADEMIC_TERMS_ALL ata ON ss.TERM_CODE = ata.TERM_CODE
WHERE ss.DEPARTMENT_NAME = 'Mathematics'
    AND ss.TOTAL_UNITS > 0
    AND ata.TERM_STATUS_INDICATOR = 'P'
GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC
ORDER BY ata.ACADEMIC_YEAR;
```

---

## dw_129

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> provide the academic year description, the coefficient of variation (using STDDEV only and never STDDEV_POP) of the number of enrolled students in subjects that have at least one associated course material and are offered by the Biology department (Course 7), and also include the total number of such subjects offered in that year.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at.ACADEMIC_YEAR_DESC,
            STDDEV_SAMP(tso.NUM_ENROLLED_STUDENTS) / NULLIF(AVG(tso.NUM_ENROLLED_STUDENTS),
                                                         0) AS coefficient_of_variation
     FROM TIP_SUBJECT_OFFERED tso
     JOIN ACADEMIC_TERMS AT ON tso.TERM_CODE = at.TERM_CODE
     JOIN TIP_DETAIL td ON tso.TERM_CODE = td.TERM_CODE
     WHERE tso.IS_NO_COURSE_MATERIAL = 'N'
         AND tso.OFFER_DEPT_NAME = 'Biology'
     GROUP BY at.ACADEMIC_YEAR_DESC)
SELECT inner_cte.ACADEMIC_YEAR_DESC, inner_cte.coefficient_of_variation,
       COUNT(DISTINCT tso.TIP_SUBJECT_OFFERED_KEY) AS total_subjects_offered
FROM inner_cte
JOIN ACADEMIC_TERMS AT ON inner_cte.ACADEMIC_YEAR_DESC = at.ACADEMIC_YEAR_DESC
JOIN TIP_SUBJECT_OFFERED tso ON tso.TERM_CODE = at.TERM_CODE
JOIN TIP_DETAIL td ON tso.TERM_CODE = td.TERM_CODE
WHERE tso.IS_NO_COURSE_MATERIAL = 'N'
    AND tso.OFFER_DEPT_NAME = 'Biology'
GROUP BY inner_cte.ACADEMIC_YEAR_DESC, inner_cte.coefficient_of_variation
ORDER BY inner_cte.ACADEMIC_YEAR_DESC;
```

### Tables

`TIP_SUBJECT_OFFERED`, `ACADEMIC_TERMS`, `TIP_DETAIL`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| academic year description | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| coefficient of variation | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subjects | `TIP_SUBJECT_OFFERED.TIP_SUBJECT_OFFERED_KEY` |
| course material | `TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL` |
| Biology department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `TIP_DETAIL.TERM_CODE`

### Domain knowledge

- "courses with materials" is predicated by "TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL = 'N'"
- "Course 7" is predicated by "TABLE.OFFER_DEPT_NAME = 'Biology'"

### Sub-questions

#### 1.

> For each academic year, give the academic year description and the coefficient of variation of the number of enrolled students in subjects that have at least one associated course material and are offered by the Biology department (Course 7).

```sql
SELECT at.ACADEMIC_YEAR_DESC,
       STDDEV_SAMP(tso.NUM_ENROLLED_STUDENTS) / NULLIF(AVG(tso.NUM_ENROLLED_STUDENTS),
                                                    0) AS coefficient_of_variation
FROM TIP_SUBJECT_OFFERED tso
JOIN ACADEMIC_TERMS AT ON tso.TERM_CODE = at.TERM_CODE
JOIN TIP_DETAIL td ON tso.TERM_CODE = td.TERM_CODE
WHERE tso.IS_NO_COURSE_MATERIAL = 'N'
    AND tso.OFFER_DEPT_NAME = 'Biology'
GROUP BY at.ACADEMIC_YEAR_DESC
ORDER BY at.ACADEMIC_YEAR_DESC;
```

---

## dw_130

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department, give the department name and the total number of enrolled students in courses that have at least one reserved library material and are offered in the term '2009SP',  
> but only include departments where the total number of enrolled students is greater than the average total enrolled students across all departments in such courses,  
> and restrict the results to the Chemistry and Biology departments.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t.OFFER_DEPT_NAME, SUM(t.NUM_ENROLLED_STUDENTS) AS total_enrolled
     FROM LIBRARY_RESERVE_MATRL_DETAIL l
     JOIN TIP_SUBJECT_OFFERED t ON l.SUBJECT_ID = t.SUBJECT_ID
     WHERE l.TERM_CODE = '2009SP'
         AND t.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')
     GROUP BY t.OFFER_DEPT_NAME
     HAVING SUM(t.NUM_ENROLLED_STUDENTS) > 10)
SELECT i.OFFER_DEPT_NAME, i.total_enrolled
FROM inner_cte i
JOIN
    (SELECT AVG(total_enrolled) AS avg_enrolled
     FROM
         (SELECT t.OFFER_DEPT_NAME, SUM(t.NUM_ENROLLED_STUDENTS) AS total_enrolled
          FROM LIBRARY_RESERVE_MATRL_DETAIL l
          JOIN TIP_SUBJECT_OFFERED t ON l.SUBJECT_ID = t.SUBJECT_ID
          WHERE l.TERM_CODE = '2009SP'
              AND t.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')
          GROUP BY t.OFFER_DEPT_NAME
          HAVING SUM(t.NUM_ENROLLED_STUDENTS) > 10) x) a ON i.total_enrolled > a.avg_enrolled;
```

### Tables

`LIBRARY_RESERVE_MATRL_DETAIL`, `TIP_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| department name | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| total number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| reserved library material | `LIBRARY_RESERVE_MATRL_DETAIL.SUBJECT_ID` |
| term '2009SP' | `LIBRARY_RESERVE_MATRL_DETAIL.TERM_CODE` |
| Chemistry | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| Biology | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |

### Join keys

- `LIBRARY_RESERVE_MATRL_DETAIL.SUBJECT_ID` = `TIP_SUBJECT_OFFERED.SUBJECT_ID`

### Domain knowledge

- "biology and chemistry department" is predicated by "TABLE.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')"
- "Course 7" is predicated by "TABLE.OFFER_DEPT_NAME = 'Biology'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the total number of enrolled students in courses that have at least one reserved library material and are offered in the term '2009SP',  
> considering only departments where the total number of enrolled students is greater than 10,  
> and restrict the results to the Chemistry and Biology departments (i.e.,  
> only include departments 'Chemistry' and 'Biology').

```sql
SELECT t.OFFER_DEPT_NAME, SUM(t.NUM_ENROLLED_STUDENTS) AS total_enrolled
FROM LIBRARY_RESERVE_MATRL_DETAIL l
JOIN TIP_SUBJECT_OFFERED t ON l.SUBJECT_ID = t.SUBJECT_ID
WHERE l.TERM_CODE = '2009SP'
    AND t.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')
GROUP BY t.OFFER_DEPT_NAME
HAVING SUM(t.NUM_ENROLLED_STUDENTS) > 10;
```

---

## dw_131

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the academic year description,  
> and what are the range and variance of the total units for all subjects offered in terms that are marked as the current term and are offered by the Mathematics department (Course 18)?  
> Additionally,  
> for each academic year,  
> show the total number of Mathematics subjects offered in current terms.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC,
            MAX(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) - MIN(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS units_range, VARIANCE(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS units_variance
     FROM COURSE_CATALOG_SUBJECT_OFFERED
     JOIN ACADEMIC_TERMS_ALL ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS_ALL.TERM_CODE
     JOIN ACADEMIC_TERM_PARAMETER ON ACADEMIC_TERMS_ALL.TERM_CODE = ACADEMIC_TERM_PARAMETER.TERM_CODE
     WHERE ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM = 'Y'
         AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC)
SELECT inner_cte.ACADEMIC_YEAR, inner_cte.ACADEMIC_YEAR_DESC, inner_cte.units_range, inner_cte.units_variance,
       COUNT(COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID) AS total_math_subjects
FROM inner_cte
JOIN ACADEMIC_TERMS_ALL ON inner_cte.ACADEMIC_YEAR = ACADEMIC_TERMS_ALL.ACADEMIC_YEAR
JOIN COURSE_CATALOG_SUBJECT_OFFERED ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS_ALL.TERM_CODE
AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
JOIN ACADEMIC_TERM_PARAMETER ON ACADEMIC_TERMS_ALL.TERM_CODE = ACADEMIC_TERM_PARAMETER.TERM_CODE
AND ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM = 'Y'
GROUP BY inner_cte.ACADEMIC_YEAR, inner_cte.ACADEMIC_YEAR_DESC, inner_cte.units_range, inner_cte.units_variance
ORDER BY inner_cte.units_range DESC;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS_ALL`, `ACADEMIC_TERM_PARAMETER`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| range of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| variance of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects offered | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| current term | `ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `ACADEMIC_TERM_PARAMETER.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the academic year description,  
> and what are the range and variance of the total units for all subjects offered in terms that are marked as the current term and are offered by the Mathematics department (Course 18)?

```sql
SELECT ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC,
       MAX(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) - MIN(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS units_range, VARIANCE(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS units_variance
FROM COURSE_CATALOG_SUBJECT_OFFERED
JOIN ACADEMIC_TERMS_ALL ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS_ALL.TERM_CODE
JOIN ACADEMIC_TERM_PARAMETER ON ACADEMIC_TERMS_ALL.TERM_CODE = ACADEMIC_TERM_PARAMETER.TERM_CODE
WHERE ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM = 'Y'
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC
ORDER BY units_range DESC;
```

---

## dw_132

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> provide the academic year description, the number of Mathematics (Course 18) subjects offered that year, and the deviation of this count from the average number of Mathematics subjects offered per academic year.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ata.ACADEMIC_YEAR_DESC, COUNT(ccso.SUBJECT_ID) AS num_subjects
     FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
     JOIN ACADEMIC_TERMS_ALL ata ON ccso.TERM_CODE = ata.TERM_CODE
     WHERE ccso.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY ata.ACADEMIC_YEAR_DESC)
SELECT inner_cte.ACADEMIC_YEAR_DESC, inner_cte.num_subjects,
       (inner_cte.num_subjects - avg_counts.avg_num_subjects) AS deviation_from_avg
FROM inner_cte
CROSS JOIN
    (SELECT AVG(num_subjects) AS avg_num_subjects
     FROM inner_cte) avg_counts
ORDER BY inner_cte.ACADEMIC_YEAR_DESC;
```

### Tables

`ACADEMIC_TERMS_ALL`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| academic year description | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| number of Mathematics (Course 18) subjects offered | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID`<br>`COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| Mathematics (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year, give the academic year description and the coefficient of variation of the total units for subjects offered in terms within that year,  
> but only include subjects offered by the Mathematics department (Course 18).

```sql
SELECT ata.ACADEMIC_YEAR_DESC,
       (STDDEV_SAMP(ccso.TOTAL_UNITS) / NULLIF(AVG(ccso.TOTAL_UNITS), 0)) AS coefficient_of_variation
FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
JOIN ACADEMIC_TERMS_ALL ata ON ccso.TERM_CODE = ata.TERM_CODE
WHERE ccso.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ata.ACADEMIC_YEAR_DESC
ORDER BY ata.ACADEMIC_YEAR_DESC;
```

---

## dw_133

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each subject offered in the term '2019FA' by the Chemistry department (Course 5),  
> show the subject title, the number of enrolled students, the offering department name, the full department name, the average number of enrolled students within each subject title group, and the total number of units for each subject,  
> ordered by the offering department name,  
> and only include courses with materials.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.SUBJECT_TITLE, t0.NUM_ENROLLED_STUDENTS, t0.OFFER_DEPT_NAME, t1.DEPARTMENT_FULL_NAME,
            AVG(t0.NUM_ENROLLED_STUDENTS) OVER (PARTITION BY t0.SUBJECT_TITLE
                                                ORDER BY t0.OFFER_DEPT_NAME) AS window_column, t0.SUBJECT_ID
     FROM TIP_SUBJECT_OFFERED t0
     JOIN SIS_DEPARTMENT t1 ON t0.OFFER_DEPT_CODE = t1.DEPARTMENT_CODE
     JOIN CIS_COURSE_CATALOG t2 ON t1.DEPARTMENT_CODE = t2.DEPARTMENT_CODE
     WHERE t0.TERM_CODE = '2019FA'
         AND t0.OFFER_DEPT_NAME = 'Chemistry'
         AND t0.IS_NO_COURSE_MATERIAL = 'N')
SELECT inner_cte.SUBJECT_TITLE, inner_cte.NUM_ENROLLED_STUDENTS, inner_cte.OFFER_DEPT_NAME, inner_cte.DEPARTMENT_FULL_NAME,
       inner_cte.window_column, t3.TOTAL_UNITS
FROM inner_cte
JOIN CIS_COURSE_CATALOG t3 ON inner_cte.SUBJECT_ID = t3.SUBJECT_ID
ORDER BY inner_cte.OFFER_DEPT_NAME;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `CIS_COURSE_CATALOG`

### Column mapping

| Phrase | Columns |
|---|---|
| subject offered | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| term '2019FA' | `TIP_SUBJECT_OFFERED.TERM_CODE` |
| Chemistry department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| Course 5 | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| subject title | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| offering department name | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| full department name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| average number of enrolled students within each subject title group | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS`<br>`TIP_SUBJECT_OFFERED.SUBJECT_TITLE`<br>`TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| total number of units | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| courses with materials | `TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "courses with materials" is predicated by "TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL = 'N'"
- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For each subject offered in the term '2019FA' by the Chemistry department (Course 5),  
> show the subject title, the number of enrolled students, the offering department name, the full department name, and the average number of enrolled students within each subject title group,  
> ordered by the offering department name,  
> and only include courses with materials.

```sql
SELECT t0.SUBJECT_TITLE, t0.NUM_ENROLLED_STUDENTS, t0.OFFER_DEPT_NAME, t1.DEPARTMENT_FULL_NAME,
       AVG(t0.NUM_ENROLLED_STUDENTS) OVER (PARTITION BY t0.SUBJECT_TITLE
                                           ORDER BY t0.OFFER_DEPT_NAME) AS window_column
FROM TIP_SUBJECT_OFFERED t0
JOIN SIS_DEPARTMENT t1 ON t0.OFFER_DEPT_CODE = t1.DEPARTMENT_CODE
JOIN CIS_COURSE_CATALOG t2 ON t1.DEPARTMENT_CODE = t2.DEPARTMENT_CODE
WHERE t0.TERM_CODE = '2019FA'
    AND t0.OFFER_DEPT_NAME = 'Chemistry'
    AND t0.IS_NO_COURSE_MATERIAL = 'N'
```

---

## dw_134

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the total number of enrolled students in subjects offered by that department in the 2021FA or 2022FA term, and the corresponding school name.  
> Only include departments where the total number of enrolled students is greater than 100,  
> and restrict the results to the Mathematics department (Course 18).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, SUM(s.NUM_ENROLLED_STUDENTS) AS total_enrolled
     FROM COURSE_CATALOG_SUBJECT_OFFERED c
     JOIN SIS_DEPARTMENT d ON c.DEPARTMENT_CODE = d.DEPARTMENT_CODE
     JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
     WHERE s.TERM_CODE IN ('2021FA', '2022FA')
         AND d.DEPARTMENT_NAME = 'Mathematics'
         AND d.DEPARTMENT_CODE = '18'
     GROUP BY d.DEPARTMENT_NAME
     HAVING SUM(s.NUM_ENROLLED_STUDENTS) > 100)
SELECT i.DEPARTMENT_NAME, i.total_enrolled, d.SCHOOL_NAME
FROM inner_cte i
JOIN SIS_DEPARTMENT d ON i.DEPARTMENT_NAME = d.DEPARTMENT_NAME;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| total number of enrolled students | `SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |
| subjects offered by that department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` |
| 2021FA or 2022FA term | `SUBJECT_OFFERED_SUMMARY.TERM_CODE` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |
| Course 18 | `SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the total number of enrolled students in subjects offered by that department in the 2021FA or 2022FA term,  
> where the total number of enrolled students is greater than 100,  
> and restrict the results to the Mathematics department (Course 18).

```sql
SELECT d.DEPARTMENT_NAME, SUM(s.NUM_ENROLLED_STUDENTS) AS total_enrolled
FROM COURSE_CATALOG_SUBJECT_OFFERED c
JOIN SIS_DEPARTMENT d ON c.DEPARTMENT_CODE = d.DEPARTMENT_CODE
JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
WHERE s.TERM_CODE IN ('2021FA', '2022FA')
    AND d.DEPARTMENT_NAME = 'Mathematics'
    AND d.DEPARTMENT_CODE = '18'
GROUP BY d.DEPARTMENT_NAME
HAVING SUM(s.NUM_ENROLLED_STUDENTS) > 100;
```

---

## dw_135

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For students whose employee type is 'Student', who are in department 6 (Electrical Engineering and Computer Science), and whose department name is 'Electrical Eng & Computer Sci',  
> show their MIT ID, full name, department name, student year, and whether their MIT ID is above the average MIT ID for their student year group ('ABOVE_AVERAGE'), below it ('BELOW_AVERAGE'), or average (otherwise).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sp.MIT_ID, sp.FULL_NAME, msd.DEPARTMENT_NAME, msd.STUDENT_YEAR
     FROM SE_PERSON sp
     JOIN MIT_STUDENT_DIRECTORY msd ON sp.FULL_NAME = msd.FULL_NAME
     WHERE sp.EMPLOYEE_TYPE = 'Student'
         AND msd.DEPARTMENT = 6
         AND msd.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'),
     avg_mit_id_per_year AS
    (SELECT STUDENT_YEAR, AVG(MIT_ID) AS avg_mit_id
     FROM inner_cte
     GROUP BY STUDENT_YEAR)
SELECT i.MIT_ID, i.FULL_NAME, i.DEPARTMENT_NAME, i.STUDENT_YEAR,
       CASE WHEN i.MIT_ID > a.avg_mit_id THEN 'ABOVE_AVERAGE' WHEN i.MIT_ID < a.avg_mit_id THEN 'BELOW_AVERAGE' ELSE 'AVERAGE'
       END AS mit_id_category
FROM inner_cte i
JOIN avg_mit_id_per_year a ON i.STUDENT_YEAR = a.STUDENT_YEAR
ORDER BY i.STUDENT_YEAR, i.MIT_ID;
```

### Tables

`SE_PERSON`, `MIT_STUDENT_DIRECTORY`

### Column mapping

| Phrase | Columns |
|---|---|
| employee type | `SE_PERSON.EMPLOYEE_TYPE` |
| Student | `SE_PERSON.EMPLOYEE_TYPE` |
| department 6 | `MIT_STUDENT_DIRECTORY.DEPARTMENT` |
| department name | `MIT_STUDENT_DIRECTORY.DEPARTMENT_NAME` |
| Electrical Eng & Computer Sci | `MIT_STUDENT_DIRECTORY.DEPARTMENT_NAME` |
| MIT ID | `SE_PERSON.MIT_ID` |
| full name | `SE_PERSON.FULL_NAME` |
| student year | `MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |

### Join keys

- `MIT_STUDENT_DIRECTORY.FULL_NAME` = `SE_PERSON.FULL_NAME`

### Domain knowledge

- "Computer Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"
- "Course 6" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"

### Sub-questions

#### 1.

> For students whose employee type is 'Student', who are in department 6 (Electrical Engineering and Computer Science), and whose department name is 'Electrical Eng & Computer Sci',  
> show their MIT ID, full name, department name, and the running sum of MIT IDs within each student year group ordered by MIT ID.

```sql
SELECT sp.MIT_ID, sp.FULL_NAME, msd.DEPARTMENT_NAME, msd.STUDENT_YEAR,
       SUM(sp.MIT_ID) OVER (PARTITION BY msd.STUDENT_YEAR
                            ORDER BY sp.MIT_ID) AS running_sum_mit_id
FROM SE_PERSON sp
JOIN MIT_STUDENT_DIRECTORY msd ON sp.FULL_NAME = msd.FULL_NAME
WHERE sp.EMPLOYEE_TYPE = 'Student'
    AND msd.DEPARTMENT = 6
    AND msd.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'
ORDER BY msd.STUDENT_YEAR, sp.MIT_ID;
```

---

## dw_136

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the minimum academic year, the average total units for Political Science courses, and whether the average total units is 'HIGH_LOAD' (at least 8), 'LOW_LOAD' (at most 3), or 'MEDIUM_LOAD' (otherwise),  
> considering only academic years between 2000 and 2020 or total units at least 6, and total units between 1 and 12, and the department is Political Science?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ata.ACADEMIC_YEAR, MIN(ata.ACADEMIC_YEAR) AS min_academic_year, AVG(ss.TOTAL_UNITS) AS avg_total_units
     FROM SUBJECT_SUMMARY ss
     JOIN ACADEMIC_TERMS_ALL ata ON ss.TERM_CODE = ata.TERM_CODE
     WHERE ss.DEPARTMENT_NAME = 'Political Science'
         AND ss.TOTAL_UNITS BETWEEN 1 AND 12
         AND (ata.ACADEMIC_YEAR BETWEEN 2000 AND 2020
              OR ss.TOTAL_UNITS >= 6)
     GROUP BY ata.ACADEMIC_YEAR)
SELECT inner_cte.ACADEMIC_YEAR, inner_cte.min_academic_year, inner_cte.avg_total_units,
       CASE WHEN inner_cte.avg_total_units >= 8 THEN 'HIGH_LOAD' WHEN inner_cte.avg_total_units <= 3 THEN 'LOW_LOAD' ELSE 'MEDIUM_LOAD'
       END AS load_category
FROM inner_cte
ORDER BY inner_cte.ACADEMIC_YEAR;
```

### Tables

`ACADEMIC_TERMS_ALL`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| minimum academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| average total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| Political Science | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| department | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Course 17" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"

### Sub-questions

#### 1.

> What are the minimum academic year and average total units for each academic year, for Political Science courses,  
> where academic years are between 2000 and 2020 or total units are at least 6, and total units are between 1 and 12, and the department is Political Science?

```sql
SELECT ata.ACADEMIC_YEAR, MIN(ata.ACADEMIC_YEAR) AS min_academic_year, AVG(ss.TOTAL_UNITS) AS avg_total_units
FROM SUBJECT_SUMMARY ss
JOIN ACADEMIC_TERMS_ALL ata ON ss.TERM_CODE = ata.TERM_CODE
WHERE ss.DEPARTMENT_NAME = 'Political Science'
    AND ss.TOTAL_UNITS BETWEEN 1 AND 12
    AND (ata.ACADEMIC_YEAR BETWEEN 2000 AND 2020
         OR ss.TOTAL_UNITS >= 6)
GROUP BY ata.ACADEMIC_YEAR
ORDER BY ata.ACADEMIC_YEAR;
```

---

## dw_137

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For all subjects offered in the academic year 2022 by the Mathematics department that have at least one associated TIP material,  
> show the subject ID, subject title, term code, term description, and the highest rank that any subject achieved within its term (ordered by subject ID).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT c.SUBJECT_ID, c.SUBJECT_TITLE, c.TERM_CODE, a.TERM_DESCRIPTION,
            RANK() OVER (PARTITION BY c.TERM_CODE
                         ORDER BY c.SUBJECT_ID) AS window_column
     FROM COURSE_CATALOG_SUBJECT_OFFERED c
     INNER JOIN ACADEMIC_TERMS_ALL a ON c.TERM_CODE = a.TERM_CODE
     INNER JOIN TIP_DETAIL t ON a.TERM_CODE = t.TERM_CODE
     AND c.SUBJECT_ID = t.SUBJECT_ID
     WHERE c.ACADEMIC_YEAR = 2022
         AND c.DEPARTMENT_NAME = 'Mathematics')
SELECT TERM_CODE, TERM_DESCRIPTION, MAX(window_column) AS highest_rank_in_term
FROM inner_cte
GROUP BY TERM_CODE, TERM_DESCRIPTION;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS_ALL`, `TIP_DETAIL`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID`<br>`COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| academic year 2022 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| TIP material | `TIP_DETAIL.SUBJECT_ID` |
| subject ID | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| term code | `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`<br>`ACADEMIC_TERMS_ALL.TERM_CODE`<br>`TIP_DETAIL.TERM_CODE` |
| term description | `ACADEMIC_TERMS_ALL.TERM_DESCRIPTION` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `TIP_DETAIL.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For all subjects offered in the academic year 2022 by the Mathematics department that have at least one associated TIP material,  
> show the subject ID, subject title, term code, term description, and the rank of each subject within its term (ordered by subject ID).

```sql
SELECT c.SUBJECT_ID, c.SUBJECT_TITLE, c.TERM_CODE, a.TERM_DESCRIPTION,
       RANK() OVER (PARTITION BY c.TERM_CODE
                    ORDER BY c.SUBJECT_ID) AS window_column
FROM COURSE_CATALOG_SUBJECT_OFFERED c
INNER JOIN ACADEMIC_TERMS_ALL a ON c.TERM_CODE = a.TERM_CODE
INNER JOIN TIP_DETAIL t ON a.TERM_CODE = t.TERM_CODE
AND c.SUBJECT_ID = t.SUBJECT_ID
WHERE c.ACADEMIC_YEAR = 2022
    AND c.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_138

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each building at MIT that is used as a residence,  
> list the building key, the total assignable area from building history records, and the number of history records for that building,  
> but only include buildings whose total assignable area in history is more than one standard deviation (using STDDEV only and never STDDEV_POP) above the mean total assignable area across all buildings.  
> For each building, also include a grand total row for the total assignable area and total number of history records across all such buildings.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (WITH stats AS
         (SELECT AVG(ASSIGNABLE_AREA) AS mean_area, STDDEV(ASSIGNABLE_AREA) AS stddev_area
          FROM FCLT_BUILDING_HIST),
          res_buildings AS
         (SELECT fbh.FCLT_BUILDING_KEY, SUM(fbh.ASSIGNABLE_AREA) AS total_assignable_area, COUNT(*) AS num_history_records
          FROM FCLT_BUILDING_HIST fbh
          JOIN FCLT_BUILDING fb ON fbh.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
          WHERE fb.BUILDING_TYPE = 'RESIDENT'
              AND fb.SITE = 'MIT'
          GROUP BY fbh.FCLT_BUILDING_KEY) SELECT rb.FCLT_BUILDING_KEY, rb.total_assignable_area, rb.num_history_records
     FROM res_buildings rb
     CROSS JOIN stats s
     WHERE rb.total_assignable_area > s.mean_area + s.stddev_area)
SELECT FCLT_BUILDING_KEY, total_assignable_area, num_history_records
FROM inner_cte
UNION ALL
SELECT NULL AS FCLT_BUILDING_KEY, SUM(total_assignable_area) AS total_assignable_area,
       SUM(num_history_records) AS num_history_records
FROM inner_cte ;
```

### Tables

`FCLT_BUILDING`, `FCLT_BUILDING_HIST`

### Column mapping

| Phrase | Columns |
|---|---|
| building at MIT | `FCLT_BUILDING.FCLT_BUILDING_KEY`<br>`FCLT_BUILDING.BUILDING_TYPE`<br>`FCLT_BUILDING.SITE` |
| building key | `FCLT_BUILDING_HIST.FCLT_BUILDING_KEY` |
| total assignable area from building history records | `FCLT_BUILDING_HIST.ASSIGNABLE_AREA` |
| number of history records | `FCLT_BUILDING_HIST.FCLT_BUILDING_KEY` |
| residence | `FCLT_BUILDING.BUILDING_TYPE` |
| MIT | `FCLT_BUILDING.SITE` |

### Join keys

- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_BUILDING_HIST.FCLT_BUILDING_KEY`

### Domain knowledge

- "residential" is predicated by "TABLE.BUILDING_TYPE = 'RESIDENT'"
- "buildings at MIT" is predicated by "TABLE.SITE = 'MIT'"

### Sub-questions

#### 1.

> For each building that is used as a residence, give the building key and the total assignable area from building history records, for buildings whose total assignable area in history is more than one standard deviation above the mean total assignable area across all buildings,  
> and restrict the results to buildings at MIT.

```sql
WITH stats AS
    (SELECT AVG(ASSIGNABLE_AREA) AS mean_area, STDDEV(ASSIGNABLE_AREA) AS stddev_area
     FROM FCLT_BUILDING_HIST),
     res_buildings AS
    (SELECT fbh.FCLT_BUILDING_KEY, SUM(fbh.ASSIGNABLE_AREA) AS total_assignable_area
     FROM FCLT_BUILDING_HIST fbh
     JOIN FCLT_BUILDING fb ON fbh.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
     WHERE fb.BUILDING_TYPE = 'RESIDENT'
         AND fb.SITE = 'MIT'
     GROUP BY fbh.FCLT_BUILDING_KEY)
SELECT rb.FCLT_BUILDING_KEY, rb.total_assignable_area
FROM res_buildings rb
CROSS JOIN stats s
WHERE rb.total_assignable_area > s.mean_area + s.stddev_area ;
```

---

## dw_139

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department and academic year where the number of enrolled students in a subject is greater than 0, and the department is either Chemistry or Biology,  
> provide the count of subjects, the minimum start date of the term, and indicate whether the subject count is above, below, or within 10% of the average subject count for that department across all academic years.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT tso.OFFER_DEPT_NAME AS department, ata.ACADEMIC_YEAR AS academic_year, COUNT(DISTINCT tso.SUBJECT_ID) AS subject_count,
            MIN(ata.TERM_START_DATE) AS min_term_start_date
     FROM TIP_SUBJECT_OFFERED tso
     JOIN ACADEMIC_TERMS_ALL ata ON tso.TERM_CODE = ata.TERM_CODE
     WHERE tso.NUM_ENROLLED_STUDENTS > 0
         AND tso.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')
     GROUP BY tso.OFFER_DEPT_NAME, ata.ACADEMIC_YEAR),
     dept_avg AS
    (SELECT department, AVG(subject_count) AS avg_subject_count
     FROM inner_cte
     GROUP BY department)
SELECT i.department, i.academic_year, i.subject_count, i.min_term_start_date, d.avg_subject_count,
       CASE WHEN i.subject_count > d.avg_subject_count * 1.1 THEN 'ABOVE_AVERAGE' WHEN i.subject_count < d.avg_subject_count * 0.9 THEN 'BELOW_AVERAGE' ELSE 'WITHIN_10_PERCENT'
       END AS subject_count_category
FROM inner_cte i
JOIN dept_avg d ON i.department = d.department
ORDER BY i.department, i.academic_year;
```

### Tables

`TIP_SUBJECT_OFFERED`, `ACADEMIC_TERMS_ALL`, `ACADEMIC_TERM_PARAMETER`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subject | `TIP_SUBJECT_OFFERED.SUBJECT_ID` |
| Chemistry | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| Biology | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| count of subjects | `TIP_SUBJECT_OFFERED.SUBJECT_ID` |
| minimum start date of the term | `ACADEMIC_TERMS_ALL.TERM_START_DATE` |
| average subject count for that department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME`<br>`TIP_SUBJECT_OFFERED.SUBJECT_ID` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `ACADEMIC_TERM_PARAMETER.TERM_CODE`

### Domain knowledge

- "biology and chemistry department" is predicated by "TABLE.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 7" is predicated by "TABLE.OFFER_DEPT_NAME = 'Biology'"

### Sub-questions

#### 1.

> For each department and academic year where the number of enrolled students in a subject is greater than 0, and the department is either Chemistry or Biology,  
> provide the count of subjects and the minimum start date of the term.

```sql
SELECT tso.OFFER_DEPT_NAME AS department, ata.ACADEMIC_YEAR AS academic_year, COUNT(DISTINCT tso.SUBJECT_ID) AS subject_count,
       MIN(ata.TERM_START_DATE) AS min_term_start_date
FROM TIP_SUBJECT_OFFERED tso
JOIN ACADEMIC_TERMS_ALL ata ON tso.TERM_CODE = ata.TERM_CODE
WHERE tso.NUM_ENROLLED_STUDENTS > 0
    AND tso.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')
GROUP BY tso.OFFER_DEPT_NAME, ata.ACADEMIC_YEAR
ORDER BY tso.OFFER_DEPT_NAME, ata.ACADEMIC_YEAR;
```

---

## dw_140

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department and academic year where the subject enrollment number is greater than 10 and the department is Mathematics,  
> provide the number of unique subjects, the minimum total units offered, and the latest term end date for those subjects.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT cso.DEPARTMENT_NAME, at.ACADEMIC_YEAR, COUNT(DISTINCT ss.SUBJECT_ID) AS num_unique_subjects,
            MIN(ss.TOTAL_UNITS) AS min_total_units, at.TERM_CODE
     FROM COURSE_CATALOG_SUBJECT_OFFERED cso
     JOIN ACADEMIC_TERMS AT ON cso.EFFECTIVE_TERM_CODE = at.TERM_CODE
     JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
     AND cso.DEPARTMENT_NAME = ss.DEPARTMENT_NAME
     WHERE cso.DEPARTMENT_NAME = 'Mathematics'
         AND ss.SUBJECT_ENROLLMENT_NUMBER > 10
     GROUP BY cso.DEPARTMENT_NAME, at.ACADEMIC_YEAR, at.TERM_CODE)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.ACADEMIC_YEAR, inner_cte.num_unique_subjects, inner_cte.min_total_units,
       MAX(at.TERM_END_DATE) AS latest_term_end_date
FROM inner_cte
JOIN ACADEMIC_TERMS AT ON inner_cte.TERM_CODE = at.TERM_CODE
GROUP BY inner_cte.DEPARTMENT_NAME, inner_cte.ACADEMIC_YEAR, inner_cte.num_unique_subjects, inner_cte.min_total_units
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME`<br>`SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| subject enrollment number | `SUBJECT_SUMMARY.SUBJECT_ENROLLMENT_NUMBER` |
| Mathematics | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| number of unique subjects | `SUBJECT_SUMMARY.SUBJECT_ID` |
| minimum total units offered | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| latest term end date | `ACADEMIC_TERMS.TERM_END_DATE` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department and academic year where the subject enrollment number is greater than 10 and the department is Mathematics,  
> provide the number of unique subjects and the minimum total units offered.

```sql
SELECT cso.DEPARTMENT_NAME, at.ACADEMIC_YEAR, COUNT(DISTINCT ss.SUBJECT_ID) AS num_unique_subjects,
       MIN(ss.TOTAL_UNITS) AS min_total_units
FROM COURSE_CATALOG_SUBJECT_OFFERED cso
JOIN ACADEMIC_TERMS AT ON cso.EFFECTIVE_TERM_CODE = at.TERM_CODE
JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
AND cso.DEPARTMENT_NAME = ss.DEPARTMENT_NAME
WHERE cso.DEPARTMENT_NAME = 'Mathematics'
    AND ss.SUBJECT_ENROLLMENT_NUMBER > 10
GROUP BY cso.DEPARTMENT_NAME, at.ACADEMIC_YEAR
```

---

## dw_141

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> what is the department name, the standard deviation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered by that department, and the school name,  
> considering only departments that offer more than five subjects, are degree granting, and specifically include the Mathematics department (Course 18)?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, STDDEV(ccso.TOTAL_UNITS) AS stddev_total_units
     FROM SIS_DEPARTMENT sd
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON sd.DEPARTMENT_CODE = ccso.DEPARTMENT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
     GROUP BY sd.DEPARTMENT_NAME
     HAVING COUNT(ccso.SUBJECT_ID) > 5
     OR sd.DEPARTMENT_NAME = 'Mathematics')
SELECT ic.DEPARTMENT_NAME, ic.stddev_total_units, sd.SCHOOL_NAME
FROM inner_cte ic
LEFT JOIN SIS_DEPARTMENT sd ON ic.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
ORDER BY ic.DEPARTMENT_NAME;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| standard deviation of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| departments that offer more than five subjects | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| degree granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Mathematics department (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> what is the department name and the standard deviation of the total units for subjects offered by that department,  
> considering only departments that offer more than five subjects, are degree granting, and specifically include the Mathematics department (Course 18)?

```sql
SELECT sd.DEPARTMENT_NAME, STDDEV(ccso.TOTAL_UNITS) AS stddev_total_units
FROM SIS_DEPARTMENT sd
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON sd.DEPARTMENT_CODE = ccso.DEPARTMENT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
GROUP BY sd.DEPARTMENT_NAME
HAVING COUNT(ccso.SUBJECT_ID) > 5
OR sd.DEPARTMENT_NAME = 'Mathematics'
ORDER BY sd.DEPARTMENT_NAME;
```

---

## dw_142

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each course offered by a degree-granting department in the School of Engineering (excluding the Electrical Engineering and Computer Science department),  
> what is the course key, course name, department name, the number of catalog subjects, the total units for those subjects,  
> and only include those courses where the total units for those subjects is greater than the average total units for all such courses in the 2007 academic year?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT scd.SIS_COURSE_DESCRIPTION_KEY, scd.COURSE, sd.DEPARTMENT_NAME, COUNT(ccc.SUBJECT_ID) AS subject_count,
            SUM(ccc.TOTAL_UNITS) AS total_units
     FROM SIS_COURSE_DESCRIPTION scd
     JOIN SIS_DEPARTMENT sd ON scd.DEPARTMENT = sd.DEPARTMENT_CODE
     JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.SCHOOL_NAME = 'Engineering'
         AND ccc.ACADEMIC_YEAR = '2007'
         AND sd.DEPARTMENT_NAME != 'Electrical Eng & Computer Sci'
     GROUP BY scd.SIS_COURSE_DESCRIPTION_KEY, scd.COURSE, sd.DEPARTMENT_NAME)
SELECT SIS_COURSE_DESCRIPTION_KEY, COURSE, DEPARTMENT_NAME, subject_count, total_units
FROM inner_cte
WHERE total_units >
        (SELECT AVG(total_units)
         FROM inner_cte);
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `CIS_COURSE_CATALOG`

### Column mapping

| Phrase | Columns |
|---|---|
| course key | `SIS_COURSE_DESCRIPTION.SIS_COURSE_DESCRIPTION_KEY` |
| course name | `SIS_COURSE_DESCRIPTION.COURSE` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| number of catalog subjects | `CIS_COURSE_CATALOG.SUBJECT_ID` |
| total units | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| degree-granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| School of Engineering | `SIS_DEPARTMENT.SCHOOL_NAME` |
| Electrical Engineering and Computer Science department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| 2007 academic year | `CIS_COURSE_CATALOG.ACADEMIC_YEAR` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "Computer Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"
- "except Cambridge-MIT Institute" is predicated by "TABLE.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')"
- "Electrical Engineering and Computer Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"

### Sub-questions

#### 1.

> For each course offered by a degree-granting department in the School of Engineering, except for the Electrical Engineering and Computer Science department,  
> what is the course key, course name, department name, and the number of catalog subjects and the total units for those subjects in the 2007 academic year?

```sql
SELECT scd.SIS_COURSE_DESCRIPTION_KEY, scd.COURSE, sd.DEPARTMENT_NAME, COUNT(ccc.SUBJECT_ID) AS subject_count,
       SUM(ccc.TOTAL_UNITS) AS total_units
FROM SIS_COURSE_DESCRIPTION scd
JOIN SIS_DEPARTMENT sd ON scd.DEPARTMENT = sd.DEPARTMENT_CODE
JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.SCHOOL_NAME = 'Engineering'
    AND ccc.ACADEMIC_YEAR = '2007'
    AND sd.DEPARTMENT_NAME != 'Electrical Eng & Computer Sci'
GROUP BY scd.SIS_COURSE_DESCRIPTION_KEY, scd.COURSE, sd.DEPARTMENT_NAME;
```

---

## dw_143

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department in the School of Engineering (excluding the Political Science department),  
> provide the department code, department name, department full name, the number of subjects offered, the total number of enrolled students in those subjects during the 2019FA term, and the subject with the highest enrollment in each department,  
> along with its subject title and enrollment count.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME, sd.DEPARTMENT_FULL_NAME,
            COUNT(tso.TIP_SUBJECT_OFFERED_KEY) AS subject_count, SUM(tso.NUM_ENROLLED_STUDENTS) AS total_enrollment
     FROM SIS_DEPARTMENT sd
     JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
     JOIN STUDENT_DEPARTMENT std ON tso.OFFER_DEPT_CODE = std.DEPARTMENT_CODE
     WHERE tso.TERM_CODE = '2019FA'
         AND tso.OFFER_SCHOOL_NAME = 'Engineering'
         AND sd.DEPARTMENT_CODE <> '17'
     GROUP BY sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME, sd.DEPARTMENT_FULL_NAME)
SELECT ic.DEPARTMENT_CODE, ic.DEPARTMENT_NAME, ic.DEPARTMENT_FULL_NAME, ic.subject_count, ic.total_enrollment,
       tso.SUBJECT_ID AS highest_enrolled_subject_id, tso.SUBJECT_TITLE AS highest_enrolled_subject_title,
       tso.NUM_ENROLLED_STUDENTS AS highest_enrollment
FROM inner_cte ic
LEFT JOIN
    (SELECT tso.OFFER_DEPT_CODE, tso.SUBJECT_ID, tso.SUBJECT_TITLE, tso.NUM_ENROLLED_STUDENTS,
            ROW_NUMBER() OVER (PARTITION BY tso.OFFER_DEPT_CODE
                               ORDER BY tso.NUM_ENROLLED_STUDENTS DESC) AS rn
     FROM TIP_SUBJECT_OFFERED tso
     WHERE tso.TERM_CODE = '2019FA'
         AND tso.OFFER_SCHOOL_NAME = 'Engineering'
         AND tso.OFFER_DEPT_CODE <> '17') tso ON ic.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
AND tso.rn = 1
ORDER BY ic.total_enrollment DESC;
```

### Tables

`SIS_DEPARTMENT`, `TIP_SUBJECT_OFFERED`, `STUDENT_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| School of Engineering | `TIP_SUBJECT_OFFERED.OFFER_SCHOOL_NAME` |
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| subjects offered | `TIP_SUBJECT_OFFERED.TIP_SUBJECT_OFFERED_KEY` |
| number of subjects offered | `TIP_SUBJECT_OFFERED.TIP_SUBJECT_OFFERED_KEY` |
| enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| total number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| 2019FA term | `TIP_SUBJECT_OFFERED.TERM_CODE` |
| subject with the highest enrollment | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subject title | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| subject id | `TIP_SUBJECT_OFFERED.SUBJECT_ID` |
| Political Science department | `SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `STUDENT_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_CODE = '17'"

### Sub-questions

#### 1.

> For each department,  
> provide the department code, department name, department full name, the number of subjects offered, and the total number of enrolled students in subjects offered by that department in the School of Engineering during the 2019FA term,  
> but exclude the Political Science department (department code '17').

```sql
SELECT sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME, sd.DEPARTMENT_FULL_NAME,
       COUNT(tso.TIP_SUBJECT_OFFERED_KEY) AS subject_count, SUM(tso.NUM_ENROLLED_STUDENTS) AS total_enrollment
FROM SIS_DEPARTMENT sd
JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
JOIN STUDENT_DEPARTMENT std ON tso.OFFER_DEPT_CODE = std.DEPARTMENT_CODE
WHERE tso.TERM_CODE = '2019FA'
    AND tso.OFFER_SCHOOL_NAME = 'Engineering'
    AND sd.DEPARTMENT_CODE <> '17'
GROUP BY sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME, sd.DEPARTMENT_FULL_NAME;
```

---

## dw_144

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For buildings in the WEST campus sector with an access level code of 2 that are academic buildings (excluding those used as a residence),  
> what is the minimum area of any room and the total number of rooms in those buildings,  
> along with the full building name and the city where each building is located?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT MIN(fr.AREA) AS min_room_area, SUM(fb.NUM_OF_ROOMS) AS total_num_of_rooms, fb.FCLT_BUILDING_KEY
     FROM FCLT_BUILDING fb
     JOIN FCLT_ROOMS fr ON fb.FCLT_BUILDING_KEY = fr.FCLT_BUILDING_KEY
     WHERE fb.CAMPUS_SECTOR = 'WEST'
         AND fb.ACCESS_LEVEL_CODE = 2
         AND fb.BUILDING_TYPE = 'ACADEMIC'
         AND fb.BUILDING_TYPE <> 'RESIDENT'
     GROUP BY fb.FCLT_BUILDING_KEY)
SELECT i.min_room_area, i.total_num_of_rooms, fb.BUILDING_NAME_LONG, fba.CITY
FROM inner_cte i
JOIN FCLT_BUILDING fb ON i.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
LEFT JOIN FCLT_BUILDING_ADDRESS fba ON fb.FCLT_BUILDING_KEY = fba.FCLT_BUILDING_KEY
```

### Tables

`FCLT_ROOMS`, `FCLT_BUILDING`, `FCLT_BUILDING_ADDRESS`

### Column mapping

| Phrase | Columns |
|---|---|
| buildings | `FCLT_BUILDING.FCLT_BUILDING_KEY` |
| WEST campus sector | `FCLT_BUILDING.CAMPUS_SECTOR` |
| access level code of 2 | `FCLT_BUILDING.ACCESS_LEVEL_CODE` |
| academic buildings | `FCLT_BUILDING.BUILDING_TYPE` |
| excluding those used as a residence | `FCLT_BUILDING.BUILDING_TYPE` |
| minimum area of any room | `FCLT_ROOMS.AREA` |
| total number of rooms | `FCLT_BUILDING.NUM_OF_ROOMS` |
| full building name | `FCLT_BUILDING.BUILDING_NAME_LONG` |
| city | `FCLT_BUILDING_ADDRESS.CITY` |

### Join keys

- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_ROOMS.FCLT_BUILDING_KEY`
- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_BUILDING_ADDRESS.FCLT_BUILDING_KEY`

### Domain knowledge

- "academic building" is predicated by "TABLE.BUILDING_TYPE = 'ACADEMIC'"
- "used as a residence" is predicated by "TABLE.BUILDING_TYPE = 'RESIDENT'"
- "academic building" is predicated by "TABLE.BUILDING_TYPE = 'ACADEMIC'"
- "housing" is predicated by "TABLE.BUILDING_TYPE = 'RESIDENT'"

### Sub-questions

#### 1.

> What is the minimum area of any room and the total number of rooms in buildings located in the WEST campus sector, with an access level code of 2, and that are academic buildings,  
> excluding buildings used as a residence?

```sql
SELECT MIN(fr.AREA) AS min_room_area, SUM(fb.NUM_OF_ROOMS) AS total_num_of_rooms
FROM FCLT_BUILDING fb
JOIN FCLT_ROOMS fr ON fb.FCLT_BUILDING_KEY = fr.FCLT_BUILDING_KEY
WHERE fb.CAMPUS_SECTOR = 'WEST'
    AND fb.ACCESS_LEVEL_CODE = 2
    AND fb.BUILDING_TYPE = 'ACADEMIC'
    AND fb.BUILDING_TYPE <> 'RESIDENT' ;
```

---

## dw_145

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding Political Science, Course 17) that offers at least one subject with more than 0 enrolled students,  
> show the department name, the number of unique students named "Zoe" enrolled in their offered subjects, the average number of unique students named "Zoe" per department as a benchmark, and categorize each department as 'HIGH_ENROLLMENT' (at least 10% more than the average), 'LOW_ENROLLMENT' (at least 10% less than the average), or 'AVERAGE'.  
> List the top 10 departments by the number of unique students named "Zoe".  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, COUNT(DISTINCT msd.FULL_NAME) AS unique_students
     FROM MIT_STUDENT_DIRECTORY msd
     JOIN SIS_DEPARTMENT sd ON msd.DEPARTMENT = sd.DEPARTMENT_CODE
     JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sos.NUM_ENROLLED_STUDENTS > 0
         AND msd.FIRST_NAME = 'Zoe'
         AND sd.DEPARTMENT_CODE <> '17'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.unique_students, avg_stats.avg_unique_students AS benchmark,
       CASE
           WHEN inner_cte.unique_students > avg_stats.avg_unique_students * 1.1 THEN 'HIGH_ENROLLMENT'
           WHEN inner_cte.unique_students < avg_stats.avg_unique_students * 0.9 THEN 'LOW_ENROLLMENT' ELSE 'AVERAGE'
       END AS enrollment_category
FROM inner_cte
CROSS JOIN
    (SELECT AVG(unique_students) AS avg_unique_students
     FROM inner_cte) avg_stats
ORDER BY inner_cte.unique_students DESC
LIMIT 10;
```

### Tables

`MIT_STUDENT_DIRECTORY`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| excluding Political Science, Course 17 | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| subject with more than 0 enrolled students | `SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| unique students named "Zoe" | `MIT_STUDENT_DIRECTORY.FIRST_NAME`<br>`MIT_STUDENT_DIRECTORY.FULL_NAME` |
| offered subjects | `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE` |
| number of unique students named "Zoe" | `MIT_STUDENT_DIRECTORY.FULL_NAME` |
| average number of unique students named "Zoe" per department | `MIT_STUDENT_DIRECTORY.FULL_NAME` |
| enrollment category | `MIT_STUDENT_DIRECTORY.FULL_NAME` |
| top 10 departments by the number of unique students named "Zoe" | `MIT_STUDENT_DIRECTORY.FULL_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "Zoe" is predicated by "TABLE.FIRST_NAME = 'Zoe'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_CODE = '17'"

### Sub-questions

#### 1.

> List the top 10 degree-granting departments by the number of unique students named "Zoe" enrolled in their offered subjects, showing the department name and the count of unique student full names, for departments that have at least one subject with more than 0 enrolled students and are not the Political Science department (Course 17).

```sql
SELECT sd.DEPARTMENT_NAME, COUNT(DISTINCT msd.FULL_NAME) AS unique_students
FROM MIT_STUDENT_DIRECTORY msd
JOIN SIS_DEPARTMENT sd ON msd.DEPARTMENT = sd.DEPARTMENT_CODE
JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND sos.NUM_ENROLLED_STUDENTS > 0
    AND msd.FIRST_NAME = 'Zoe'
    AND sd.DEPARTMENT_CODE <> '17'
GROUP BY sd.DEPARTMENT_NAME
ORDER BY unique_students DESC
LIMIT 10;
```

---

## dw_146

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the academic year description, the standard deviation (using STDDEV only and never STDDEV_POP) of the total units of all subjects offered in that year by the Mathematics department (considering only years with more than 10 subjects), and the number of Mathematics subjects in the library reserve for that year?  
> Also, include the term description for each academic year.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, STDDEV(ccso.TOTAL_UNITS) AS stddev_total_units
     FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
     JOIN ACADEMIC_TERMS_ALL ata ON ccso.TERM_CODE = ata.TERM_CODE
     WHERE ccso.DEPARTMENT_NAME = 'Mathematics'
         AND ccso.TOTAL_UNITS IS NOT NULL
     GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC
     HAVING COUNT(ccso.SUBJECT_ID) > 10)
SELECT icte.ACADEMIC_YEAR, icte.ACADEMIC_YEAR_DESC, icte.stddev_total_units, ata.TERM_DESCRIPTION,
       COUNT(DISTINCT lrm.SUBJECT_ID) AS num_math_subjects_in_library_reserve
FROM inner_cte icte
JOIN ACADEMIC_TERMS_ALL ata ON icte.ACADEMIC_YEAR = ata.ACADEMIC_YEAR
LEFT JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON ccso.TERM_CODE = ata.TERM_CODE
AND ccso.DEPARTMENT_NAME = 'Mathematics'
LEFT JOIN LIBRARY_RESERVE_MATRL_DETAIL lrm ON lrm.TERM_CODE = ccso.TERM_CODE
AND lrm.SUBJECT_ID = ccso.SUBJECT_ID
GROUP BY icte.ACADEMIC_YEAR, icte.ACADEMIC_YEAR_DESC, ata.TERM_DESCRIPTION, icte.stddev_total_units
ORDER BY icte.ACADEMIC_YEAR, ata.TERM_DESCRIPTION
```

### Tables

`LIBRARY_RESERVE_MATRL_DETAIL`, `ACADEMIC_TERMS_ALL`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| standard deviation of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects offered | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| term description | `ACADEMIC_TERMS_ALL.TERM_DESCRIPTION` |
| number of Mathematics subjects in the library reserve | `LIBRARY_RESERVE_MATRL_DETAIL.SUBJECT_ID`<br>`COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `LIBRARY_RESERVE_MATRL_DETAIL.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the academic year description and the standard deviation of the total units of all subjects offered in that year by the Mathematics department,  
> considering only years with more than 10 subjects?

```sql
SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, STDDEV(ccso.TOTAL_UNITS) AS stddev_total_units
FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
JOIN ACADEMIC_TERMS_ALL ata ON ccso.TERM_CODE = ata.TERM_CODE
WHERE ccso.DEPARTMENT_NAME = 'Mathematics'
    AND ccso.TOTAL_UNITS IS NOT NULL
GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC
HAVING COUNT(ccso.SUBJECT_ID) > 10
ORDER BY ata.ACADEMIC_YEAR;
```

---

## dw_147

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department in the 'Engineering' school,  
> what is the department name, the standard deviation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered by that department, and the average number of enrolled students for those subjects,  
> considering only departments with more than 5 subjects,  
> and only for the department 'Electrical Eng & Computer Sci' (Course 6)?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT DEPARTMENT_NAME, STDDEV(TOTAL_UNITS) AS stddev_total_units
     FROM SUBJECT_SUMMARY
     WHERE SCHOOL_NAME = 'Engineering'
         AND DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'
     GROUP BY DEPARTMENT_NAME
     HAVING COUNT(*) > 5)
SELECT ic.DEPARTMENT_NAME, ic.stddev_total_units, AVG(ss.SUBJECT_ENROLLMENT_NUMBER) AS avg_enrollment
FROM inner_cte ic
JOIN SUBJECT_SUMMARY ss ON ic.DEPARTMENT_NAME = ss.DEPARTMENT_NAME
WHERE ss.SCHOOL_NAME = 'Engineering'
    AND ss.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'
GROUP BY ic.DEPARTMENT_NAME, ic.stddev_total_units
```

### Tables

`LIBRARY_SUBJECT_OFFERED`, `SUBJECT_OFFERED`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| department name | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| standard deviation of the total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| subjects offered | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| average number of enrolled students | `SUBJECT_SUMMARY.SUBJECT_ENROLLMENT_NUMBER` |
| subjects | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| departments with more than 5 subjects | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| Engineering school | `SUBJECT_SUMMARY.SCHOOL_NAME` |
| Electrical Eng & Computer Sci | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |

### Join keys

- `LIBRARY_SUBJECT_OFFERED.TERM_CODE` = `SUBJECT_OFFERED.TERM_CODE`
- `SUBJECT_OFFERED.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "Computer Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"
- "Course 6" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"

### Sub-questions

#### 1.

> For each department,  
> what is the department name and the standard deviation of the total units for subjects offered by that department,  
> considering only departments with more than 5 subjects,  
> where the school name is 'Engineering', and the department is 'Electrical Eng & Computer Sci' (Course 6)?

```sql
SELECT DEPARTMENT_NAME, STDDEV(TOTAL_UNITS) AS stddev_total_units
FROM SUBJECT_SUMMARY
WHERE SCHOOL_NAME = 'Engineering'
    AND DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'
GROUP BY DEPARTMENT_NAME
HAVING COUNT(*) > 5 ;
```

---

## dw_148

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> list the department name, the range and variance of the total units for subjects offered by that department in the academic year 2022 (excluding Political Science and only including degree-granting departments),  
> and for each department,  
> show only those subjects whose total units are above the average total units for that department in 2022.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT SCD.DEPARTMENT_NAME, CCSO.SUBJECT_CODE, CCSO.TOTAL_UNITS
     FROM SIS_COURSE_DESCRIPTION SCD
     JOIN COURSE_CATALOG_SUBJECT_OFFERED CCSO ON SCD.COURSE = CCSO.SUBJECT_CODE
     WHERE CCSO.ACADEMIC_YEAR = 2022
         AND SCD.IS_DEGREE_GRANTING = 'Y'
         AND SCD.DEPARTMENT_NAME != 'Political Science'),
     dept_avg AS
    (SELECT DEPARTMENT_NAME, AVG(TOTAL_UNITS) AS avg_units
     FROM inner_cte
     GROUP BY DEPARTMENT_NAME)
SELECT i.DEPARTMENT_NAME, MAX(i.TOTAL_UNITS) - MIN(i.TOTAL_UNITS) AS units_range,
       VARIANCE(i.TOTAL_UNITS) AS units_variance, i.SUBJECT_CODE, i.TOTAL_UNITS
FROM inner_cte i
JOIN dept_avg d ON i.DEPARTMENT_NAME = d.DEPARTMENT_NAME
WHERE i.TOTAL_UNITS > d.avg_units
GROUP BY i.DEPARTMENT_NAME, i.SUBJECT_CODE, i.TOTAL_UNITS
ORDER BY i.DEPARTMENT_NAME, units_range DESC;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| department name | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| subjects | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| academic year 2022 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| degree-granting departments | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| Political Science | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` = `SIS_COURSE_DESCRIPTION.COURSE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the range and variance of the total units for subjects offered by that department in the academic year 2022,  
> but only include departments that are degree-granting and exclude the Political Science department.

```sql
SELECT SCD.DEPARTMENT_NAME, MAX(CCSO.TOTAL_UNITS) - MIN(CCSO.TOTAL_UNITS) AS units_range,
       VARIANCE(CCSO.TOTAL_UNITS) AS units_variance
FROM SIS_COURSE_DESCRIPTION SCD
JOIN COURSE_CATALOG_SUBJECT_OFFERED CCSO ON SCD.COURSE = CCSO.SUBJECT_CODE
WHERE CCSO.ACADEMIC_YEAR = 2022
    AND SCD.IS_DEGREE_GRANTING = 'Y'
    AND SCD.DEPARTMENT_NAME != 'Political Science'
GROUP BY SCD.DEPARTMENT_NAME
ORDER BY units_range DESC;
```

---

## dw_149

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For subjects offered in the academic year 2024 with total units equal to 12 in the Mathematics department,  
> show the department code, department name, subject code, subject number, subject title, total units, and the name of the responsible faculty member.  
> Assign row numbers within each department ordered by subject code.  
> Only include subjects from the Mathematics department,  
> and only include those where the responsible faculty member's name starts with 'H' (case insensitive).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.DEPARTMENT_CODE, t0.DEPARTMENT_NAME, t1.SUBJECT_CODE, t1.SUBJECT_NUMBER, t1.SUBJECT_TITLE, t1.TOTAL_UNITS,
            ROW_NUMBER() OVER (PARTITION BY t0.DEPARTMENT_CODE
                               ORDER BY t1.SUBJECT_CODE) AS window_column, t1.RESPONSIBLE_FACULTY_NAME
     FROM SIS_DEPARTMENT t0
     JOIN COURSE_CATALOG_SUBJECT_OFFERED t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT_CODE
     WHERE t1.ACADEMIC_YEAR = 2024
         AND t1.TOTAL_UNITS = 12
         AND t0.DEPARTMENT_NAME = 'Mathematics')
SELECT inner_cte.DEPARTMENT_CODE, inner_cte.DEPARTMENT_NAME, inner_cte.SUBJECT_CODE, inner_cte.SUBJECT_NUMBER,
       inner_cte.SUBJECT_TITLE, inner_cte.TOTAL_UNITS, inner_cte.RESPONSIBLE_FACULTY_NAME, inner_cte.window_column
FROM inner_cte
WHERE UPPER(inner_cte.RESPONSIBLE_FACULTY_NAME) LIKE 'H%';
```

### Tables

`SIS_DEPARTMENT`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year 2024 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| total units equal to 12 | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| subject code | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` |
| subject number | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_NUMBER` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| responsible faculty member name | `COURSE_CATALOG_SUBJECT_OFFERED.RESPONSIBLE_FACULTY_NAME` |
| faculty member's name starts with 'H' | `COURSE_CATALOG_SUBJECT_OFFERED.RESPONSIBLE_FACULTY_NAME` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For subjects offered in the academic year 2024 with total units equal to 12 in the Mathematics department,  
> show the department code, department name, subject code, subject number, subject title, total units, and assign row numbers within each department ordered by subject code.  
> Only include subjects from the Mathematics department.

```sql
SELECT t0.DEPARTMENT_CODE, t0.DEPARTMENT_NAME, t1.SUBJECT_CODE, t1.SUBJECT_NUMBER, t1.SUBJECT_TITLE, t1.TOTAL_UNITS,
       ROW_NUMBER() OVER (PARTITION BY t0.DEPARTMENT_CODE
                          ORDER BY t1.SUBJECT_CODE) AS window_column
FROM SIS_DEPARTMENT t0
JOIN COURSE_CATALOG_SUBJECT_OFFERED t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT_CODE
WHERE t1.ACADEMIC_YEAR = 2024
    AND t1.TOTAL_UNITS = 12
    AND t0.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_150

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For students whose department is '6' and whose department name is 'Electrical Eng & Computer Sci',  
> show their first name, last name, department name, student year, the corresponding department's full name, the administrative department name, and,  
> for each school, the total number of such students in a window of 2 preceding and 2 following rows grouped by the school name and ordered by the student's first name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t1.FIRST_NAME, t1.LAST_NAME, t1.DEPARTMENT_NAME, t1.STUDENT_YEAR, t0.DEPARTMENT_FULL_NAME,
            t2.SIS_ADMIN_DEPARTMENT_NAME
     FROM SIS_DEPARTMENT t0
     JOIN MIT_STUDENT_DIRECTORY t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT
     JOIN SIS_ADMIN_DEPARTMENT t2 ON t1.DEPARTMENT = t2.SIS_ADMIN_DEPARTMENT_CODE
     WHERE t1.DEPARTMENT = '6'
         AND t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci')
SELECT icte.FIRST_NAME, icte.LAST_NAME, icte.DEPARTMENT_NAME, icte.STUDENT_YEAR, icte.DEPARTMENT_FULL_NAME,
       icte.SIS_ADMIN_DEPARTMENT_NAME, t0.SCHOOL_NAME,
       COUNT(*) OVER (PARTITION BY t0.SCHOOL_NAME
                      ORDER BY icte.FIRST_NAME ROWS BETWEEN 2 PRECEDING AND 2 FOLLOWING) AS window_student_count
FROM inner_cte icte
JOIN SIS_DEPARTMENT t0 ON icte.DEPARTMENT_FULL_NAME = t0.DEPARTMENT_FULL_NAME
ORDER BY icte.FIRST_NAME;
```

### Tables

`SIS_DEPARTMENT`, `MIT_STUDENT_DIRECTORY`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| students | `MIT_STUDENT_DIRECTORY.FIRST_NAME`<br>`MIT_STUDENT_DIRECTORY.LAST_NAME`<br>`MIT_STUDENT_DIRECTORY.DEPARTMENT_NAME`<br>`MIT_STUDENT_DIRECTORY.STUDENT_YEAR`<br>`MIT_STUDENT_DIRECTORY.DEPARTMENT` |
| department is '6' | `MIT_STUDENT_DIRECTORY.DEPARTMENT` |
| department name is 'Electrical Eng & Computer Sci' | `MIT_STUDENT_DIRECTORY.DEPARTMENT_NAME` |
| first name | `MIT_STUDENT_DIRECTORY.FIRST_NAME` |
| last name | `MIT_STUDENT_DIRECTORY.LAST_NAME` |
| department name | `MIT_STUDENT_DIRECTORY.DEPARTMENT_NAME` |
| student year | `MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |
| department's full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| administrative department name | `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| total number of such students in a window | `MIT_STUDENT_DIRECTORY.FIRST_NAME`<br>`SIS_DEPARTMENT.SCHOOL_NAME` |

### Join keys

- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE`

### Domain knowledge

- "Computer Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"
- "Electrical Engineering and Computer Science" is predicated by "TABLE.DEPARTMENT = '6'"

### Sub-questions

#### 1.

> For students whose department is '6' and whose department name is 'Electrical Eng & Computer Sci',  
> show their first name, last name, department name, student year, the corresponding department's full name, the administrative department name, and the average department phone number in a window of 2 preceding and 2 following rows grouped by the administrative department name and ordered by the student's first name.

```sql
SELECT t1.FIRST_NAME, t1.LAST_NAME, t1.DEPARTMENT_NAME, t1.STUDENT_YEAR, t0.DEPARTMENT_FULL_NAME,
       t2.SIS_ADMIN_DEPARTMENT_NAME,
       AVG(t2.DEPARTMENT_PHONE_NUMBER) OVER (PARTITION BY t2.SIS_ADMIN_DEPARTMENT_NAME
                                             ORDER BY t1.FIRST_NAME ROWS BETWEEN 2 PRECEDING AND 2 FOLLOWING) AS window_column
FROM SIS_DEPARTMENT t0
JOIN MIT_STUDENT_DIRECTORY t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT
JOIN SIS_ADMIN_DEPARTMENT t2 ON t1.DEPARTMENT = t2.SIS_ADMIN_DEPARTMENT_CODE
WHERE t1.DEPARTMENT = '6'
    AND t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'
```

---

## dw_151

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For all subjects offered in the academic year 2024 by the Mathematics department,  
> show the subject code, subject title, term description, and the number of subjects offered in the same term as each subject.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.SUBJECT_CODE, t0.SUBJECT_TITLE, t1.TERM_DESCRIPTION, t0.TERM_CODE
     FROM COURSE_CATALOG_SUBJECT_OFFERED t0
     JOIN ACADEMIC_TERMS t1 ON t0.TERM_CODE = t1.TERM_CODE
     WHERE t0.ACADEMIC_YEAR = 2024
         AND t0.DEPARTMENT_NAME = 'Mathematics')
SELECT i.SUBJECT_CODE, i.SUBJECT_TITLE, i.TERM_DESCRIPTION,

    (SELECT COUNT(*)
     FROM inner_cte ic
     WHERE ic.TERM_CODE = i.TERM_CODE) AS subjects_in_same_term
FROM inner_cte i;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE`<br>`COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| academic year 2024 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| subject code | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| term description | `ACADEMIC_TERMS.TERM_DESCRIPTION` |
| number of subjects offered in the same term | `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For all subjects offered in the academic year 2024 by the Mathematics department,  
> show the subject code, subject title, term description, and the rank of each subject within its term description group ordered by subject code.

```sql
SELECT t0.SUBJECT_CODE, t0.SUBJECT_TITLE, t1.TERM_DESCRIPTION,
       RANK() OVER (PARTITION BY t1.TERM_DESCRIPTION
                    ORDER BY t0.SUBJECT_CODE) AS window_column
FROM COURSE_CATALOG_SUBJECT_OFFERED t0
JOIN ACADEMIC_TERMS t1 ON t0.TERM_CODE = t1.TERM_CODE
WHERE t0.ACADEMIC_YEAR = 2024
    AND t0.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_152

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the total number of lecture units for all subjects offered in regular terms by the Mathematics department (Course 18),  
> and how does this total compare to the average and standard deviation (using STDDEV only and never STDDEV_POP) across all years?  
> For each year, also indicate whether it is a 'HIGH_PERFORMER' (total lecture units at least one standard deviation (using STDDEV only and never STDDEV_POP) above the mean), 'LOW_PERFORMER' (at least one standard deviation (using STDDEV only and never STDDEV_POP) below the mean), or 'AVERAGE' (within one standard deviation (using STDDEV only and never STDDEV_POP) of the mean).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at_all.ACADEMIC_YEAR, SUM(ccso.LECTURE_UNITS) AS total_lecture_units
     FROM ACADEMIC_TERMS_ALL at_all
     JOIN ACADEMIC_TERMS AT ON at_all.TERM_CODE = at.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
     WHERE at.IS_REGULAR_TERM = 'Y'
         AND ccso.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY at_all.ACADEMIC_YEAR)
SELECT inner_cte.ACADEMIC_YEAR, inner_cte.total_lecture_units, stats.avg_lecture_units, stats.stddev_lecture_units,
       CASE
           WHEN inner_cte.total_lecture_units >= stats.avg_lecture_units + stats.stddev_lecture_units THEN 'HIGH_PERFORMER'
           WHEN inner_cte.total_lecture_units <= stats.avg_lecture_units - stats.stddev_lecture_units THEN 'LOW_PERFORMER' ELSE 'AVERAGE'
       END AS performance_category
FROM inner_cte
CROSS JOIN
    (SELECT AVG(total_lecture_units) AS avg_lecture_units, STDDEV(total_lecture_units) AS stddev_lecture_units
     FROM inner_cte) stats;
```

### Tables

`ACADEMIC_TERMS_ALL`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| total number of lecture units | `COURSE_CATALOG_SUBJECT_OFFERED.LECTURE_UNITS` |
| subjects offered | `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE` |
| regular terms | `ACADEMIC_TERMS.IS_REGULAR_TERM` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| average | `COURSE_CATALOG_SUBJECT_OFFERED.LECTURE_UNITS` |
| standard deviation | `COURSE_CATALOG_SUBJECT_OFFERED.LECTURE_UNITS` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `ACADEMIC_TERMS_ALL.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the total number of lecture units for all subjects offered in terms that are regular terms and are offered by the Mathematics department (Course 18),  
> considering only those academic years where the total lecture units are more than one standard deviation above the mean total lecture units across all academic years?

```sql
SELECT at_all.ACADEMIC_YEAR, SUM(ccso.LECTURE_UNITS) AS total_lecture_units
FROM ACADEMIC_TERMS_ALL at_all
JOIN ACADEMIC_TERMS AT ON at_all.TERM_CODE = at.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
WHERE at.IS_REGULAR_TERM = 'Y'
    AND ccso.DEPARTMENT_NAME = 'Mathematics'
GROUP BY at_all.ACADEMIC_YEAR
HAVING SUM(ccso.LECTURE_UNITS) >
    (SELECT AVG(total_lecture_units) + STDDEV(total_lecture_units)
     FROM
         (SELECT SUM(ccso2.LECTURE_UNITS) AS total_lecture_units
          FROM ACADEMIC_TERMS_ALL at_all2
          JOIN ACADEMIC_TERMS at2 ON at_all2.TERM_CODE = at2.TERM_CODE
          JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso2 ON at2.TERM_CODE = ccso2.EFFECTIVE_TERM_CODE
          WHERE at2.IS_REGULAR_TERM = 'Y'
              AND ccso2.DEPARTMENT_NAME = 'Mathematics'
          GROUP BY at_all2.ACADEMIC_YEAR) t);
```

---

## dw_153

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department and academic year where the subject enrollment number is greater than 10 and the department is Mathematics,  
> provide the number of unique subjects, the minimum total units offered, and indicate whether the minimum total units is above or below the average total units for that department and year ('ABOVE_AVERAGE' if above, 'BELOW_AVERAGE' if below, otherwise 'AVERAGE').  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT cso.DEPARTMENT_NAME, at.ACADEMIC_YEAR, COUNT(DISTINCT ss.SUBJECT_ID) AS num_unique_subjects,
            MIN(ss.TOTAL_UNITS) AS min_total_units
     FROM COURSE_CATALOG_SUBJECT_OFFERED cso
     JOIN ACADEMIC_TERMS AT ON cso.EFFECTIVE_TERM_CODE = at.TERM_CODE
     JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
     AND cso.DEPARTMENT_NAME = ss.DEPARTMENT_NAME
     WHERE cso.DEPARTMENT_NAME = 'Mathematics'
         AND ss.SUBJECT_ENROLLMENT_NUMBER > 10
     GROUP BY cso.DEPARTMENT_NAME, at.ACADEMIC_YEAR),
     avg_units_cte AS
    (SELECT cso.DEPARTMENT_NAME, at.ACADEMIC_YEAR, AVG(ss.TOTAL_UNITS) AS avg_total_units
     FROM COURSE_CATALOG_SUBJECT_OFFERED cso
     JOIN ACADEMIC_TERMS AT ON cso.EFFECTIVE_TERM_CODE = at.TERM_CODE
     JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
     AND cso.DEPARTMENT_NAME = ss.DEPARTMENT_NAME
     WHERE cso.DEPARTMENT_NAME = 'Mathematics'
         AND ss.SUBJECT_ENROLLMENT_NUMBER > 10
     GROUP BY cso.DEPARTMENT_NAME, at.ACADEMIC_YEAR)
SELECT i.DEPARTMENT_NAME, i.ACADEMIC_YEAR, i.num_unique_subjects, i.min_total_units, a.avg_total_units,
       CASE WHEN i.min_total_units > a.avg_total_units THEN 'ABOVE_AVERAGE' WHEN i.min_total_units < a.avg_total_units THEN 'BELOW_AVERAGE' ELSE 'AVERAGE'
       END AS min_units_category
FROM inner_cte i
JOIN avg_units_cte a ON i.DEPARTMENT_NAME = a.DEPARTMENT_NAME
AND i.ACADEMIC_YEAR = a.ACADEMIC_YEAR;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME`<br>`SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| subject enrollment number | `SUBJECT_SUMMARY.SUBJECT_ENROLLMENT_NUMBER` |
| Mathematics | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| unique subjects | `SUBJECT_SUMMARY.SUBJECT_ID` |
| total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| minimum total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| average total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department and academic year where the subject enrollment number is greater than 10 and the department is Mathematics,  
> provide the number of unique subjects and the minimum total units offered.

```sql
SELECT cso.DEPARTMENT_NAME, at.ACADEMIC_YEAR, COUNT(DISTINCT ss.SUBJECT_ID) AS num_unique_subjects,
       MIN(ss.TOTAL_UNITS) AS min_total_units
FROM COURSE_CATALOG_SUBJECT_OFFERED cso
JOIN ACADEMIC_TERMS AT ON cso.EFFECTIVE_TERM_CODE = at.TERM_CODE
JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
AND cso.DEPARTMENT_NAME = ss.DEPARTMENT_NAME
WHERE cso.DEPARTMENT_NAME = 'Mathematics'
    AND ss.SUBJECT_ENROLLMENT_NUMBER > 10
GROUP BY cso.DEPARTMENT_NAME, at.ACADEMIC_YEAR
```

---

## dw_154

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school and term,  
> provide the term code, school name, the average and standard deviation (using STDDEV only and never STDDEV_POP) of the number of students enrolled in subjects offered in regular terms by the Chemistry or Biology departments.  
> Include subtotals for each school (the corresponding school field is 'SUBTOTAL') and a grand total across all schools (the corresponding school field is 'TOTAL').  
> Do not repeat the term code if it is the same as the previous row.  
> Sort the table by term code and school name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT TIP_SUBJECT_OFFERED.OFFER_SCHOOL_NAME, TIP_SUBJECT_OFFERED.TERM_CODE, TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS
     FROM TIP_SUBJECT_OFFERED
     JOIN ACADEMIC_TERMS ON TIP_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
     WHERE ACADEMIC_TERMS.IS_REGULAR_TERM = 'Y'
         AND TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME IN ('Chemistry', 'Biology'))
SELECT CASE WHEN LAG(term_code) OVER (
                                      ORDER BY term_sort, school_sort) = term_code THEN NULL ELSE term_code
       END AS term_code, school, avg_enrollment, enrollment_stddev
FROM
    (SELECT CASE WHEN GROUPING(TERM_CODE) = 1
                     AND GROUPING(OFFER_SCHOOL_NAME) = 1 THEN 'zzz' ELSE TERM_CODE
            END AS term_sort,
            CASE WHEN GROUPING(TERM_CODE) = 0
                     AND GROUPING(OFFER_SCHOOL_NAME) = 1 THEN 'SUBTOTAL' WHEN GROUPING(TERM_CODE) = 1
                     AND GROUPING(OFFER_SCHOOL_NAME) = 1 THEN 'TOTAL' ELSE OFFER_SCHOOL_NAME
            END AS school,
            CASE WHEN GROUPING(OFFER_SCHOOL_NAME) = 0
                     AND GROUPING(TERM_CODE) = 1 THEN 'zzz' ELSE OFFER_SCHOOL_NAME
            END AS school_sort, TERM_CODE AS term_code, AVG(NUM_ENROLLED_STUDENTS) AS avg_enrollment,
            STDDEV(NUM_ENROLLED_STUDENTS) AS enrollment_stddev
     FROM inner_cte
     GROUP BY TERM_CODE, OFFER_SCHOOL_NAME WITH ROLLUP) tbl
ORDER BY term_sort, school_sort;
```

### Tables

`TIP_SUBJECT_OFFERED`, `ACADEMIC_TERMS`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `TIP_SUBJECT_OFFERED.OFFER_SCHOOL_NAME` |
| term | `TIP_SUBJECT_OFFERED.TERM_CODE` |
| term code | `TIP_SUBJECT_OFFERED.TERM_CODE` |
| school name | `TIP_SUBJECT_OFFERED.OFFER_SCHOOL_NAME` |
| average of the number of students enrolled | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| standard deviation of the number of students enrolled | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| students enrolled | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subjects offered | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| regular terms | `ACADEMIC_TERMS.IS_REGULAR_TERM` |
| Chemistry | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| Biology | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "biology and chemistry department" is predicated by "TABLE.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 7" is predicated by "TABLE.OFFER_DEPT_NAME = 'Biology'"

### Sub-questions

#### 1.

> For each school,  
> provide the school name and calculate the average and standard deviation of the number of students enrolled in its offered subjects,  
> considering only subjects offered in regular terms and only for subjects offered by the Chemistry or Biology departments.

```sql
SELECT OFFER_SCHOOL_NAME, AVG(NUM_ENROLLED_STUDENTS) AS avg_enrollment,
       STDDEV(NUM_ENROLLED_STUDENTS) AS enrollment_stddev
FROM TIP_SUBJECT_OFFERED
JOIN ACADEMIC_TERMS ON TIP_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
WHERE ACADEMIC_TERMS.IS_REGULAR_TERM = 'Y'
    AND TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')
GROUP BY OFFER_SCHOOL_NAME
ORDER BY enrollment_stddev DESC;
```

---

## dw_155

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> Among all degree-granting departments,  
> which department has the highest average number of unique subject codes per course,  
> and what is the department name, the average, and the total number of courses considered?  
> Show only the top department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, cd.DEPARTMENT, cd.COURSE, COUNT(DISTINCT sc.SUBJECT_CODE) AS subject_count
     FROM SIS_DEPARTMENT d
     JOIN SIS_COURSE_DESCRIPTION cd ON d.DEPARTMENT_CODE = cd.DEPARTMENT
     JOIN SIS_SUBJECT_CODE sc ON cd.DEPARTMENT = sc.DEPARTMENT_CODE
     WHERE cd.IS_DEGREE_GRANTING = 'Y'
         AND d.IS_DEGREE_GRANTING = 'Y'
     GROUP BY d.DEPARTMENT_NAME, cd.DEPARTMENT, cd.COURSE)
SELECT ic.DEPARTMENT_NAME, AVG(ic.subject_count) AS avg_subject_codes_per_course, COUNT(ic.COURSE) AS total_courses
FROM inner_cte ic
GROUP BY ic.DEPARTMENT_NAME
ORDER BY avg_subject_codes_per_course DESC
LIMIT 1;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting departments | `SIS_DEPARTMENT.IS_DEGREE_GRANTING`<br>`SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| unique subject codes | `SIS_SUBJECT_CODE.SUBJECT_CODE` |
| course | `SIS_COURSE_DESCRIPTION.COURSE` |
| average number of unique subject codes per course | `SIS_SUBJECT_CODE.SUBJECT_CODE`<br>`SIS_COURSE_DESCRIPTION.COURSE` |
| total number of courses | `SIS_COURSE_DESCRIPTION.COURSE` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`

### Domain knowledge

- "degree-granting courses" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Mathematics" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> what is the department name,  
> and what are the range, variance, and standard deviation of the number of unique subject codes per course offered by that department,  
> considering only degree-granting courses in the Mathematics department?

```sql
SELECT d.DEPARTMENT_NAME, MAX(subject_count) - MIN(subject_count) AS subject_count_range,
       VARIANCE(subject_count) AS subject_count_variance, STDDEV(subject_count) AS subject_count_stddev
FROM SIS_DEPARTMENT d
JOIN SIS_COURSE_DESCRIPTION cd ON d.DEPARTMENT_CODE = cd.DEPARTMENT
JOIN
    (SELECT cd.COURSE, cd.DEPARTMENT, COUNT(DISTINCT sc.SUBJECT_CODE) AS subject_count
     FROM SIS_COURSE_DESCRIPTION cd
     JOIN SIS_SUBJECT_CODE sc ON cd.DEPARTMENT = sc.DEPARTMENT_CODE
     WHERE cd.IS_DEGREE_GRANTING = 'Y'
     GROUP BY cd.COURSE, cd.DEPARTMENT) course_subject_stats ON d.DEPARTMENT_CODE = course_subject_stats.DEPARTMENT
WHERE d.DEPARTMENT_NAME = 'Mathematics'
GROUP BY d.DEPARTMENT_NAME
ORDER BY subject_count_range DESC;
```

---

## dw_156

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department with a non-null department budget code,  
> what is the highest number of associated administrative departments among all departments?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, COUNT(a.SIS_ADMIN_DEPARTMENT_NAME) AS admin_dept_count
     FROM SIS_DEPARTMENT d
     JOIN SIS_ADMIN_DEPARTMENT a ON d.DEPARTMENT_CODE = a.SIS_ADMIN_DEPARTMENT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND d.DEPT_BUDGET_CODE IS NOT NULL
     GROUP BY d.DEPARTMENT_NAME)
SELECT DEPARTMENT_NAME, MAX(admin_dept_count) AS max_admin_dept_count
FROM inner_cte
GROUP BY DEPARTMENT_NAME;
```

### Tables

`SIS_DEPARTMENT`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department budget code | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| administrative departments | `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_NAME`<br>`SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` |
| highest number | `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_NAME` |

### Join keys

- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Mathematics" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> List the top 10 department names along with the number of associated administrative departments,  
> considering only departments that are degree granting, have a non-null department budget code, and are in the Mathematics department (Course 18).

```sql
SELECT d.DEPARTMENT_NAME, COUNT(a.SIS_ADMIN_DEPARTMENT_NAME) AS admin_dept_count
FROM SIS_DEPARTMENT d
JOIN SIS_ADMIN_DEPARTMENT a ON d.DEPARTMENT_CODE = a.SIS_ADMIN_DEPARTMENT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND d.DEPT_BUDGET_CODE IS NOT NULL
    AND d.DEPARTMENT_NAME = 'Mathematics'
    AND d.DEPARTMENT_CODE = '18'
GROUP BY d.DEPARTMENT_NAME
ORDER BY admin_dept_count DESC
LIMIT 10;
```

---

## dw_157

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> what is the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the clearing cost collector values for all associated administrative departments,  
> considering only schools that have at least one degree granting department that is not the Mathematics department (Course 18)?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, d.SCHOOL_NAME, d.SCHOOL_CODE, AVG(a.CLEARING_COST_COLLECTOR) AS avg_clearing_cost_collector,
            VARIANCE(a.CLEARING_COST_COLLECTOR) AS clearing_cost_collector_variance, STDDEV(a.CLEARING_COST_COLLECTOR) AS clearing_cost_collector_stddev
     FROM SIS_DEPARTMENT d
     JOIN SIS_ADMIN_DEPARTMENT a ON d.DEPARTMENT_CODE = a.SIS_ADMIN_DEPARTMENT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND d.DEPARTMENT_NAME != 'Mathematics'
         AND d.DEPARTMENT_CODE != '18'
     GROUP BY d.DEPARTMENT_NAME, d.SCHOOL_NAME, d.SCHOOL_CODE)
SELECT SCHOOL_NAME, SCHOOL_CODE, AVG(avg_clearing_cost_collector) AS school_avg_clearing_cost_collector,
       VARIANCE(avg_clearing_cost_collector) AS school_clearing_cost_collector_variance, STDDEV(avg_clearing_cost_collector) AS school_clearing_cost_collector_stddev
FROM inner_cte
GROUP BY SCHOOL_NAME, SCHOOL_CODE
ORDER BY school_clearing_cost_collector_variance DESC;
```

### Tables

`SIS_DEPARTMENT`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `SIS_DEPARTMENT.SCHOOL_NAME`<br>`SIS_DEPARTMENT.SCHOOL_CODE` |
| average clearing cost collector | `SIS_ADMIN_DEPARTMENT.CLEARING_COST_COLLECTOR` |
| variance of clearing cost collector | `SIS_ADMIN_DEPARTMENT.CLEARING_COST_COLLECTOR` |
| standard deviation of clearing cost collector | `SIS_ADMIN_DEPARTMENT.CLEARING_COST_COLLECTOR` |
| administrative departments | `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` |
| degree granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'" and "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For each department,  
> what is the average, variance, and standard deviation of the clearing cost collector values for all associated administrative departments,  
> considering only departments that are degree granting and are not the Mathematics department (Course 18)?

```sql
SELECT d.DEPARTMENT_NAME, AVG(a.CLEARING_COST_COLLECTOR) AS avg_clearing_cost_collector,
       VARIANCE(a.CLEARING_COST_COLLECTOR) AS clearing_cost_collector_variance, STDDEV(a.CLEARING_COST_COLLECTOR) AS clearing_cost_collector_stddev
FROM SIS_DEPARTMENT d
JOIN SIS_ADMIN_DEPARTMENT a ON d.DEPARTMENT_CODE = a.SIS_ADMIN_DEPARTMENT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND d.DEPARTMENT_NAME != 'Mathematics'
    AND d.DEPARTMENT_CODE != '18'
GROUP BY d.DEPARTMENT_NAME
ORDER BY clearing_cost_collector_variance DESC;
```

---

## dw_158

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> provide the school name and,  
> for each department in that school that is degree-granting and not 'Political Science', display the average, range, and variance of the department budget codes,  
> along with the count of unique subject codes offered by that department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT SCHOOL_NAME, DEPARTMENT_CODE, AVG(DEPT_BUDGET_CODE) AS avg_dept_budget_code,
            MAX(DEPT_BUDGET_CODE) - MIN(DEPT_BUDGET_CODE) AS range_dept_budget_code, VARIANCE(DEPT_BUDGET_CODE) AS var_dept_budget_code
     FROM SIS_DEPARTMENT
     WHERE IS_DEGREE_GRANTING = 'Y'
         AND DEPARTMENT_NAME <> 'Political Science'
         AND DEPT_BUDGET_CODE IS NOT NULL
     GROUP BY SCHOOL_NAME, DEPARTMENT_CODE)
SELECT ic.SCHOOL_NAME, ic.DEPARTMENT_CODE, ic.avg_dept_budget_code, ic.range_dept_budget_code, ic.var_dept_budget_code,
       COUNT(DISTINCT ssc.SUBJECT_CODE) AS subject_code_count
FROM inner_cte ic
LEFT JOIN SIS_SUBJECT_CODE ssc ON ic.DEPARTMENT_CODE = ssc.DEPARTMENT_CODE
GROUP BY ic.SCHOOL_NAME, ic.DEPARTMENT_CODE, ic.avg_dept_budget_code, ic.range_dept_budget_code,
         ic.var_dept_budget_code
ORDER BY ic.SCHOOL_NAME, ic.DEPARTMENT_CODE
```

### Tables

`SIS_DEPARTMENT`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| department | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| degree-granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Political Science | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department budget codes | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| average | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| range | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| variance | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| subject codes | `SIS_SUBJECT_CODE.SUBJECT_CODE` |
| departments | `SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_DEPARTMENT.SCHOOL_CODE` = `SIS_SUBJECT_CODE.SCHOOL_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"

### Sub-questions

#### 1.

> For each school,  
> provide the school name and calculate the average, range, and variance of the department budget codes for departments in that school,  
> but only include departments that are degree-granting and exclude the 'Political Science' department.

```sql
SELECT SCHOOL_NAME, AVG(DEPT_BUDGET_CODE) AS avg_dept_budget_code,
       MAX(DEPT_BUDGET_CODE) - MIN(DEPT_BUDGET_CODE) AS range_dept_budget_code, VARIANCE(DEPT_BUDGET_CODE) AS var_dept_budget_code
FROM SIS_DEPARTMENT
WHERE IS_DEGREE_GRANTING = 'Y'
    AND DEPARTMENT_NAME <> 'Political Science'
    AND DEPT_BUDGET_CODE IS NOT NULL
GROUP BY SCHOOL_NAME
```

---

## dw_159

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> what is the highest number of times any course has been offered, and for that course,  
> provide the course number from SIS_SUBJECT_CODE, the course description from SIS_COURSE_DESCRIPTION, and the subject title from CIS_COURSE_CATALOG?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ssc.COURSE_NUMBER, scd.COURSE_DESCRIPTION, ccc.SUBJECT_TITLE, scd.DEPARTMENT_NAME, COUNT(*) AS offer_count
     FROM SIS_COURSE_DESCRIPTION scd
     JOIN SIS_SUBJECT_CODE ssc ON scd.COURSE = ssc.SUBJECT_CODE
     JOIN CIS_COURSE_CATALOG ccc ON ssc.SUBJECT_CODE = ccc.SUBJECT_CODE
     GROUP BY ssc.COURSE_NUMBER, scd.COURSE_DESCRIPTION, ccc.SUBJECT_TITLE, scd.DEPARTMENT_NAME)
SELECT DEPARTMENT_NAME, COURSE_NUMBER, COURSE_DESCRIPTION, SUBJECT_TITLE, MAX(offer_count) AS max_offer_count
FROM inner_cte
GROUP BY DEPARTMENT_NAME, COURSE_NUMBER, COURSE_DESCRIPTION, SUBJECT_TITLE;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_SUBJECT_CODE`, `CIS_COURSE_CATALOG`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| highest number of times any course has been offered | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME`<br>`SIS_SUBJECT_CODE.COURSE_NUMBER` |
| course number | `SIS_SUBJECT_CODE.COURSE_NUMBER` |
| course description | `SIS_COURSE_DESCRIPTION.COURSE_DESCRIPTION` |
| subject title | `CIS_COURSE_CATALOG.SUBJECT_TITLE` |

### Join keys

- `SIS_COURSE_DESCRIPTION.COURSE` = `SIS_SUBJECT_CODE.SUBJECT_CODE`
- `CIS_COURSE_CATALOG.SUBJECT_CODE` = `SIS_SUBJECT_CODE.SUBJECT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> What are the top 3 most frequently offered courses in the Mathematics department,  
> and for each,  
> provide the course number from SIS_SUBJECT_CODE, the course description from SIS_COURSE_DESCRIPTION, and the subject title from CIS_COURSE_CATALOG?

```sql
SELECT ssc.COURSE_NUMBER, scd.COURSE_DESCRIPTION, ccc.SUBJECT_TITLE, COUNT(*) AS offer_count
FROM SIS_COURSE_DESCRIPTION scd
JOIN SIS_SUBJECT_CODE ssc ON scd.COURSE = ssc.SUBJECT_CODE
JOIN CIS_COURSE_CATALOG ccc ON ssc.SUBJECT_CODE = ccc.SUBJECT_CODE
WHERE scd.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ssc.COURSE_NUMBER, scd.COURSE_DESCRIPTION, ccc.SUBJECT_TITLE
ORDER BY offer_count DESC
LIMIT 3;
```

---

## dw_160

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each building access level and campus sector,  
> what is the access level name, campus sector, and the standard deviation (using STDDEV only and never STDDEV_POP) of the number of rooms in building history records for academic buildings,  
> and only for access level and campus sector combinations with more than 5 records?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fbh.ACCESS_LEVEL_CODE, fb.ACCESS_LEVEL_NAME, STDDEV(fbh.NUM_OF_ROOMS) AS stddev_num_of_rooms
     FROM FCLT_BUILDING_HIST fbh
     JOIN FCLT_BUILDING fb ON fbh.ACCESS_LEVEL_CODE = fb.ACCESS_LEVEL_CODE
     WHERE fbh.BUILDING_TYPE = 'ACADEMIC'
     GROUP BY fbh.ACCESS_LEVEL_CODE, fb.ACCESS_LEVEL_NAME
     HAVING COUNT(*) > 5)
SELECT fbh.ACCESS_LEVEL_CODE, fb.ACCESS_LEVEL_NAME, fbh.CAMPUS_SECTOR, STDDEV(fbh.NUM_OF_ROOMS) AS stddev_num_of_rooms
FROM FCLT_BUILDING_HIST fbh
JOIN FCLT_BUILDING fb ON fbh.ACCESS_LEVEL_CODE = fb.ACCESS_LEVEL_CODE
WHERE fbh.BUILDING_TYPE = 'ACADEMIC'
GROUP BY fbh.ACCESS_LEVEL_CODE, fb.ACCESS_LEVEL_NAME, fbh.CAMPUS_SECTOR
HAVING COUNT(*) > 5
ORDER BY fbh.ACCESS_LEVEL_CODE, fbh.CAMPUS_SECTOR;
```

### Tables

`FCLT_BUILDING`, `FCLT_BUILDING_HIST`

### Column mapping

| Phrase | Columns |
|---|---|
| building access level | `FCLT_BUILDING_HIST.ACCESS_LEVEL_CODE`<br>`FCLT_BUILDING.ACCESS_LEVEL_NAME` |
| access level name | `FCLT_BUILDING.ACCESS_LEVEL_NAME` |
| campus sector | `FCLT_BUILDING_HIST.CAMPUS_SECTOR` |
| standard deviation of the number of rooms | `FCLT_BUILDING_HIST.NUM_OF_ROOMS` |
| building history records | `FCLT_BUILDING_HIST.NUM_OF_ROOMS` |
| academic buildings | `FCLT_BUILDING_HIST.BUILDING_TYPE` |

### Join keys

- `FCLT_BUILDING.ACCESS_LEVEL_CODE` = `FCLT_BUILDING_HIST.ACCESS_LEVEL_CODE`

### Domain knowledge

- "academic building" is predicated by "TABLE.BUILDING_TYPE = 'ACADEMIC'"

### Sub-questions

#### 1.

> For each building access level,  
> what is the access level name and the standard deviation of the number of rooms in building history records for academic buildings,  
> and only for access levels with more than 5 records?

```sql
SELECT fbh.ACCESS_LEVEL_CODE, fb.ACCESS_LEVEL_NAME, STDDEV(fbh.NUM_OF_ROOMS) AS stddev_num_of_rooms
FROM FCLT_BUILDING_HIST fbh
JOIN FCLT_BUILDING fb ON fbh.ACCESS_LEVEL_CODE = fb.ACCESS_LEVEL_CODE
WHERE fbh.BUILDING_TYPE = 'ACADEMIC'
GROUP BY fbh.ACCESS_LEVEL_CODE, fb.ACCESS_LEVEL_NAME
HAVING COUNT(*) > 5 ;
```

---

## dw_161

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year, give the academic year description and find the average and standard deviation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered in regular terms by the Mathematics department,  
> but only include those academic years where the average total units for Mathematics subjects is greater than the overall average total units for all subjects offered in regular terms.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC,
            AVG(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS avg_total_units, STDDEV(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS stddev_total_units
     FROM ACADEMIC_TERMS
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE
     WHERE ACADEMIC_TERMS.IS_REGULAR_TERM = 'Y'
         AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC)
SELECT ACADEMIC_YEAR, ACADEMIC_YEAR_DESC, avg_total_units, stddev_total_units
FROM inner_cte
WHERE avg_total_units >
        (SELECT AVG(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS)
         FROM ACADEMIC_TERMS
         JOIN COURSE_CATALOG_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE
         WHERE ACADEMIC_TERMS.IS_REGULAR_TERM = 'Y')
ORDER BY stddev_total_units DESC;
```

### Tables

`ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| average of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| standard deviation of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects offered in regular terms | `ACADEMIC_TERMS.IS_REGULAR_TERM` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year, give the academic year description and find the average and standard deviation of the total units for subjects offered in terms that are regular terms and are offered by the Mathematics department (Course 18).

```sql
SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC,
       AVG(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS avg_total_units, STDDEV(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS stddev_total_units
FROM ACADEMIC_TERMS
JOIN COURSE_CATALOG_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE
WHERE ACADEMIC_TERMS.IS_REGULAR_TERM = 'Y'
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC
ORDER BY stddev_total_units DESC;
```

---

## dw_162

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> what are the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered in the current academic term, specifically for the Political Science department (Course 17)?  
> Additionally,  
> for each academic year,  
> show these statistics per school, and include a grand total for each school across all academic years in the format of (school name, null, statistics).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ss.SCHOOL_NAME, AVG(ss.TOTAL_UNITS) AS avg_total_units, VARIANCE(ss.TOTAL_UNITS) AS total_units_variance,
            STDDEV(ss.TOTAL_UNITS) AS total_units_stddev
     FROM ACADEMIC_TERM_PARAMETER atp
     JOIN ACADEMIC_TERMS AT ON atp.TERM_CODE = at.TERM_CODE
     JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
     WHERE atp.IS_CURRENT_TERM = 'Y'
         AND ss.DEPARTMENT_NAME = 'Political Science'
     GROUP BY ss.SCHOOL_NAME
     ORDER BY total_units_variance DESC),
     SchoolYearStats AS
    (SELECT ss.SCHOOL_NAME, at.ACADEMIC_YEAR, AVG(ss.TOTAL_UNITS) AS avg_total_units,
            VARIANCE(ss.TOTAL_UNITS) AS total_units_variance, STDDEV(ss.TOTAL_UNITS) AS total_units_stddev
     FROM ACADEMIC_TERM_PARAMETER atp
     JOIN ACADEMIC_TERMS AT ON atp.TERM_CODE = at.TERM_CODE
     JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
     WHERE atp.IS_CURRENT_TERM = 'Y'
         AND ss.DEPARTMENT_NAME = 'Political Science'
     GROUP BY ss.SCHOOL_NAME, at.ACADEMIC_YEAR)
SELECT sys.SCHOOL_NAME, sys.ACADEMIC_YEAR, sys.avg_total_units, sys.total_units_variance, sys.total_units_stddev
FROM SchoolYearStats sys
UNION ALL
SELECT sys.SCHOOL_NAME, NULL AS ACADEMIC_YEAR, AVG(sys.avg_total_units) AS avg_total_units,
       VARIANCE(sys.avg_total_units) AS total_units_variance, STDDEV(sys.avg_total_units) AS total_units_stddev
FROM SchoolYearStats sys
GROUP BY sys.SCHOOL_NAME
ORDER BY SCHOOL_NAME, ACADEMIC_YEAR ;
```

### Tables

`ACADEMIC_TERM_PARAMETER`, `ACADEMIC_TERMS`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `SUBJECT_SUMMARY.SCHOOL_NAME` |
| average of total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| variance of total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| standard deviation of total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| subjects offered | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| current academic term | `ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM` |
| Political Science department (Course 17) | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `ACADEMIC_TERM_PARAMETER.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Course 17" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"

### Sub-questions

#### 1.

> For each school,  
> what are the average, variance, and standard deviation of the total units for subjects offered in the current academic term, specifically for the Political Science department (Course 17)?  
> Please show the school name along with these statistics.

```sql
SELECT ss.SCHOOL_NAME, AVG(ss.TOTAL_UNITS) AS avg_total_units, VARIANCE(ss.TOTAL_UNITS) AS total_units_variance,
       STDDEV(ss.TOTAL_UNITS) AS total_units_stddev
FROM ACADEMIC_TERM_PARAMETER atp
JOIN ACADEMIC_TERMS AT ON atp.TERM_CODE = at.TERM_CODE
JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
WHERE atp.IS_CURRENT_TERM = 'Y'
    AND ss.DEPARTMENT_NAME = 'Political Science'
GROUP BY ss.SCHOOL_NAME
ORDER BY total_units_variance DESC;
```

---

## dw_163

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding Biology),  
> what is the department name, the variance and standard deviation (using STDDEV only and never STDDEV_POP) of the number of students in each student year, and the total number of unique courses offered by that department?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, msd.STUDENT_YEAR, COUNT(*) AS num_students
     FROM SIS_DEPARTMENT d
     JOIN MIT_STUDENT_DIRECTORY msd ON d.DEPARTMENT_CODE = msd.DEPARTMENT
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND d.DEPARTMENT_NAME <> 'Biology'
     GROUP BY d.DEPARTMENT_NAME, msd.STUDENT_YEAR)
SELECT ic.DEPARTMENT_NAME, VARIANCE(ic.num_students) AS variance_num_students,
       STDDEV(ic.num_students) AS stddev_num_students, COUNT(DISTINCT ssc.COURSE_NUMBER) AS total_courses
FROM inner_cte ic
LEFT JOIN SIS_DEPARTMENT d ON ic.DEPARTMENT_NAME = d.DEPARTMENT_NAME
LEFT JOIN SIS_SUBJECT_CODE ssc ON d.DEPARTMENT_CODE = ssc.DEPARTMENT_CODE
GROUP BY ic.DEPARTMENT_NAME
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_DEPARTMENT`, `MIT_STUDENT_DIRECTORY`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| number of students in each student year | `MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |
| variance | `MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |
| standard deviation | `MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |
| unique courses offered | `SIS_SUBJECT_CODE.COURSE_NUMBER` |
| excluding Biology | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`
- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Biology" is predicated by "TABLE.DEPARTMENT_NAME = 'Biology'"

### Sub-questions

#### 1.

> For each department,  
> what is the department name and both the variance and standard deviation of the number of students in each student year for that department,  
> considering only departments that are degree granting and are not the Biology department?

```sql
WITH student_counts AS
    (SELECT d.DEPARTMENT_NAME, msd.STUDENT_YEAR, COUNT(*) AS num_students
     FROM SIS_DEPARTMENT d
     JOIN MIT_STUDENT_DIRECTORY msd ON d.DEPARTMENT_CODE = msd.DEPARTMENT
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND d.DEPARTMENT_NAME <> 'Biology'
     GROUP BY d.DEPARTMENT_NAME, msd.STUDENT_YEAR)
SELECT DEPARTMENT_NAME, VARIANCE(num_students) AS variance_num_students, STDDEV(num_students) AS stddev_num_students
FROM student_counts
GROUP BY DEPARTMENT_NAME;
```

---

## dw_164

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> show the department name, department code, school name, administrative department name, and the average department budget code within each school,  
> as well as the total number of departments per school, for departments that are degree granting, have a non-null department budget code, and are in the Mathematics department (Course 18).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, d.DEPARTMENT_CODE, d.SCHOOL_NAME, a.SIS_ADMIN_DEPARTMENT_NAME,
            AVG(d.DEPT_BUDGET_CODE) OVER (PARTITION BY d.SCHOOL_NAME
                                          ORDER BY d.DEPARTMENT_CODE) AS avg_dept_budget_code
     FROM SIS_DEPARTMENT d
     JOIN SIS_ADMIN_DEPARTMENT a ON d.DEPARTMENT_CODE = a.SIS_ADMIN_DEPARTMENT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND d.DEPT_BUDGET_CODE IS NOT NULL
         AND d.DEPARTMENT_NAME = 'Mathematics')
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.DEPARTMENT_CODE, inner_cte.SCHOOL_NAME, inner_cte.SIS_ADMIN_DEPARTMENT_NAME,
       inner_cte.avg_dept_budget_code, school_counts.total_departments
FROM inner_cte
JOIN
    (SELECT SCHOOL_NAME, COUNT(*) AS total_departments
     FROM SIS_DEPARTMENT
     WHERE IS_DEGREE_GRANTING = 'Y'
         AND DEPT_BUDGET_CODE IS NOT NULL
     GROUP BY SCHOOL_NAME) AS school_counts ON inner_cte.SCHOOL_NAME = school_counts.SCHOOL_NAME;
```

### Tables

`SIS_DEPARTMENT`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| administrative department name | `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_NAME` |
| average department budget code | `SIS_DEPARTMENT.DEPT_BUDGET_CODE`<br>`SIS_DEPARTMENT.SCHOOL_NAME` |
| total number of departments per school | `SIS_DEPARTMENT.SCHOOL_NAME` |
| degree granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| non-null department budget code | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| Mathematics department (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> show the department name, department code, school name, administrative department name, and the average department budget code within each school,  
> ordered by department code, for departments that are degree granting, have a non-null department budget code, and are in the Mathematics department (Course 18).

```sql
SELECT d.DEPARTMENT_NAME, d.DEPARTMENT_CODE, d.SCHOOL_NAME, a.SIS_ADMIN_DEPARTMENT_NAME,
       AVG(d.DEPT_BUDGET_CODE) OVER (PARTITION BY d.SCHOOL_NAME
                                     ORDER BY d.DEPARTMENT_CODE) AS avg_dept_budget_code
FROM SIS_DEPARTMENT d
JOIN SIS_ADMIN_DEPARTMENT a ON d.DEPARTMENT_CODE = a.SIS_ADMIN_DEPARTMENT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND d.DEPT_BUDGET_CODE IS NOT NULL
    AND d.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_165

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> show the school name, the number of degree-granting departments in the school that have a non-null department budget code and are in the Mathematics department (Course 18), and the average of their average department budget codes (partitioned by school),  
> ordered by school name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, d.DEPARTMENT_CODE, d.SCHOOL_NAME, a.SIS_ADMIN_DEPARTMENT_NAME,
            AVG(d.DEPT_BUDGET_CODE) OVER (PARTITION BY d.SCHOOL_NAME
                                          ORDER BY d.DEPARTMENT_CODE) AS avg_dept_budget_code
     FROM SIS_DEPARTMENT d
     JOIN SIS_ADMIN_DEPARTMENT a ON d.DEPARTMENT_CODE = a.SIS_ADMIN_DEPARTMENT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND d.DEPT_BUDGET_CODE IS NOT NULL
         AND d.DEPARTMENT_NAME = 'Mathematics')
SELECT SCHOOL_NAME, COUNT(DEPARTMENT_CODE) AS num_departments,
       AVG(avg_dept_budget_code) AS avg_of_avg_budget_code
FROM inner_cte
GROUP BY SCHOOL_NAME
ORDER BY SCHOOL_NAME;
```

### Tables

`SIS_DEPARTMENT`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| number of degree-granting departments | `SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| non-null department budget code | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| Mathematics department (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| average of their average department budget codes | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |

### Join keys

- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> show the department name, department code, school name, administrative department name, and the average department budget code within each school,  
> ordered by department code, for departments that are degree granting, have a non-null department budget code, and are in the Mathematics department (Course 18).

```sql
SELECT d.DEPARTMENT_NAME, d.DEPARTMENT_CODE, d.SCHOOL_NAME, a.SIS_ADMIN_DEPARTMENT_NAME,
       AVG(d.DEPT_BUDGET_CODE) OVER (PARTITION BY d.SCHOOL_NAME
                                     ORDER BY d.DEPARTMENT_CODE) AS avg_dept_budget_code
FROM SIS_DEPARTMENT d
JOIN SIS_ADMIN_DEPARTMENT a ON d.DEPARTMENT_CODE = a.SIS_ADMIN_DEPARTMENT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND d.DEPT_BUDGET_CODE IS NOT NULL
    AND d.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_166

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school and department,  
> what is the variance and standard deviation (using STDDEV only and never STDDEV_POP) of CIP program codes among all courses offered by departments in that school, restricted to degree-granting courses in the Mathematics department (Course 18)?  
> Also, include the department's full name and phone number in the results.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT SIS_DEPARTMENT.SCHOOL_NAME, SIS_DEPARTMENT.DEPARTMENT_CODE,
            VARIANCE(SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE) AS cip_program_code_variance, STDDEV(SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE) AS cip_program_code_stddev
     FROM SIS_COURSE_DESCRIPTION
     JOIN SIS_DEPARTMENT ON SIS_COURSE_DESCRIPTION.DEPARTMENT = SIS_DEPARTMENT.DEPARTMENT_CODE
     JOIN SIS_SUBJECT_CODE ON SIS_DEPARTMENT.DEPARTMENT_CODE = SIS_SUBJECT_CODE.DEPARTMENT_CODE
     WHERE SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE IS NOT NULL
         AND SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING = 'Y'
         AND SIS_DEPARTMENT.DEPARTMENT_CODE = '18'
     GROUP BY SIS_DEPARTMENT.SCHOOL_NAME, SIS_DEPARTMENT.DEPARTMENT_CODE)
SELECT inner_cte.SCHOOL_NAME, inner_cte.DEPARTMENT_CODE, sd.DEPARTMENT_FULL_NAME, ad.DEPARTMENT_PHONE_NUMBER,
       inner_cte.cip_program_code_variance, inner_cte.cip_program_code_stddev
FROM inner_cte
LEFT JOIN SIS_DEPARTMENT sd ON inner_cte.DEPARTMENT_CODE = sd.DEPARTMENT_CODE
LEFT JOIN SIS_ADMIN_DEPARTMENT ad ON sd.DEPARTMENT_CODE = ad.SIS_ADMIN_DEPARTMENT_CODE
ORDER BY inner_cte.cip_program_code_variance DESC;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `SIS_DEPARTMENT.SCHOOL_NAME` |
| department | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| variance of CIP program codes | `SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE` |
| standard deviation of CIP program codes | `SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE` |
| courses offered | `SIS_COURSE_DESCRIPTION.DEPARTMENT` |
| degree-granting courses | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| Mathematics department (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department's full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| department's phone number | `SIS_ADMIN_DEPARTMENT.DEPARTMENT_PHONE_NUMBER` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For each school,  
> what is the variance and standard deviation of CIP program codes among all courses offered by departments in that school, restricted to the Mathematics department (Course 18) and only for degree-granting courses?

```sql
SELECT SIS_DEPARTMENT.SCHOOL_NAME, VARIANCE(SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE) AS cip_program_code_variance,
       STDDEV(SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE) AS cip_program_code_stddev
FROM SIS_COURSE_DESCRIPTION
JOIN SIS_DEPARTMENT ON SIS_COURSE_DESCRIPTION.DEPARTMENT = SIS_DEPARTMENT.DEPARTMENT_CODE
JOIN SIS_SUBJECT_CODE ON SIS_DEPARTMENT.DEPARTMENT_CODE = SIS_SUBJECT_CODE.DEPARTMENT_CODE
WHERE SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE IS NOT NULL
    AND SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING = 'Y'
    AND SIS_DEPARTMENT.DEPARTMENT_CODE = '18'
GROUP BY SIS_DEPARTMENT.SCHOOL_NAME
ORDER BY cip_program_code_variance DESC;
```

---

## dw_167

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> List the subject titles, their corresponding department names, and the variance of the record count for tip details associated with each subject,  
> considering only subjects offered by the "Harvard Cross-Enrollment Prog" department, with a total number of units greater than 0,  
> and excluding subjects from the Chemistry department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ss.SUBJECT_TITLE, VARIANCE(td.RECORD_COUNT) AS record_count_variance
     FROM TIP_DETAIL td
     JOIN SUBJECT_OFFERED so ON td.TERM_CODE = so.TERM_CODE
     JOIN SUBJECT_SUMMARY ss ON so.TERM_CODE = ss.TERM_CODE
     WHERE so.OFFER_DEPT_NAME = 'Harvard Cross-Enrollment Prog'
         AND ss.TOTAL_UNITS > 0
         AND so.OFFER_DEPT_NAME != 'Chemistry'
     GROUP BY ss.SUBJECT_TITLE)
SELECT inner_cte.SUBJECT_TITLE, ss.DEPARTMENT_NAME, inner_cte.record_count_variance
FROM inner_cte
JOIN SUBJECT_SUMMARY ss ON inner_cte.SUBJECT_TITLE = ss.SUBJECT_TITLE
ORDER BY inner_cte.record_count_variance DESC;
```

### Tables

`TIP_DETAIL`, `SUBJECT_OFFERED`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| subject titles | `SUBJECT_SUMMARY.SUBJECT_TITLE` |
| department names | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| variance of the record count for tip details | `TIP_DETAIL.RECORD_COUNT` |
| Harvard Cross-Enrollment Prog | `SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| total number of units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| Chemistry | `SUBJECT_OFFERED.OFFER_DEPT_NAME` |

### Join keys

- `SUBJECT_OFFERED.TERM_CODE` = `TIP_DETAIL.TERM_CODE`
- `SUBJECT_OFFERED.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For each subject title,  
> what is the variance of the record count for tip details associated with that subject,  
> considering only subjects offered by the "Harvard Cross-Enrollment Prog" department, with a total number of units greater than 0,  
> and excluding subjects from the Chemistry department?

```sql
SELECT ss.SUBJECT_TITLE, VARIANCE(td.RECORD_COUNT) AS record_count_variance
FROM TIP_DETAIL td
JOIN SUBJECT_OFFERED so ON td.TERM_CODE = so.TERM_CODE
JOIN SUBJECT_SUMMARY ss ON so.TERM_CODE = ss.TERM_CODE
WHERE so.OFFER_DEPT_NAME = 'Harvard Cross-Enrollment Prog'
    AND ss.TOTAL_UNITS > 0
    AND so.OFFER_DEPT_NAME != 'Chemistry'
GROUP BY ss.SUBJECT_TITLE
ORDER BY record_count_variance DESC;
```

---

## dw_168

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department name and course level where the department is degree granting and the department is Mathematics,  
> provide the number of unique courses, the minimum CIP program code, and the number of unique subject codes associated with those courses.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, c.COURSE_LEVEL, COUNT(DISTINCT c.COURSE) AS course_count,
            MIN(c.CIP_PROGRAM_CODE) AS min_cip_code
     FROM SIS_COURSE_DESCRIPTION c
     JOIN SIS_DEPARTMENT d ON c.DEPARTMENT = d.DEPARTMENT_CODE
     JOIN SIS_SUBJECT_CODE s ON d.DEPARTMENT_CODE = s.DEPARTMENT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND d.DEPARTMENT_NAME = 'Mathematics'
         AND d.DEPARTMENT_CODE = '18'
     GROUP BY d.DEPARTMENT_NAME, c.COURSE_LEVEL)
SELECT ic.DEPARTMENT_NAME, ic.COURSE_LEVEL, ic.course_count, ic.min_cip_code,
       COUNT(DISTINCT s.SUBJECT_CODE) AS subject_code_count
FROM inner_cte ic
JOIN SIS_DEPARTMENT d ON ic.DEPARTMENT_NAME = d.DEPARTMENT_NAME
JOIN SIS_SUBJECT_CODE s ON d.DEPARTMENT_CODE = s.DEPARTMENT_CODE
GROUP BY ic.DEPARTMENT_NAME, ic.COURSE_LEVEL, ic.course_count, ic.min_cip_code;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| course level | `SIS_COURSE_DESCRIPTION.COURSE_LEVEL` |
| degree granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Mathematics | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |
| number of unique courses | `SIS_COURSE_DESCRIPTION.COURSE` |
| minimum CIP program code | `SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE` |
| number of unique subject codes | `SIS_SUBJECT_CODE.SUBJECT_CODE` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Mathematics" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For each department name and course level where the department is degree granting and the department is Mathematics,  
> provide the number of unique courses and the minimum CIP program code.

```sql
SELECT d.DEPARTMENT_NAME, c.COURSE_LEVEL, COUNT(DISTINCT c.COURSE) AS course_count,
       MIN(c.CIP_PROGRAM_CODE) AS min_cip_code
FROM SIS_COURSE_DESCRIPTION c
JOIN SIS_DEPARTMENT d ON c.DEPARTMENT = d.DEPARTMENT_CODE
JOIN SIS_SUBJECT_CODE s ON d.DEPARTMENT_CODE = s.DEPARTMENT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND d.DEPARTMENT_NAME = 'Mathematics'
    AND d.DEPARTMENT_CODE = '18'
GROUP BY d.DEPARTMENT_NAME, c.COURSE_LEVEL;
```

---

## dw_169

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> what are the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered by that school,  
> considering only subjects with more than 0 enrolled students and courses that are degree granting,  
> and only for the School of Science?  
> Additionally,  
> for each school, include a grand total for all departments in the format of (school, null, total units statistics).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT scd.DEPARTMENT_NAME, scd.SCHOOL_NAME, AVG(sos.TOTAL_UNITS) AS avg_total_units,
            VARIANCE(sos.TOTAL_UNITS) AS total_units_variance, STDDEV(sos.TOTAL_UNITS) AS total_units_stddev
     FROM SIS_COURSE_DESCRIPTION scd
     JOIN SUBJECT_OFFERED_SUMMARY sos ON scd.COURSE = sos.COURSE_NUMBER
     WHERE scd.IS_DEGREE_GRANTING = 'Y'
         AND sos.NUM_ENROLLED_STUDENTS > 0
         AND scd.SCHOOL_NAME = 'Science'
     GROUP BY scd.DEPARTMENT_NAME, scd.SCHOOL_NAME)
SELECT SCHOOL_NAME, DEPARTMENT_NAME, avg_total_units, total_units_variance, total_units_stddev
FROM
    (SELECT SCHOOL_NAME, DEPARTMENT_NAME, avg_total_units, total_units_variance, total_units_stddev
     FROM inner_cte
     UNION ALL SELECT SCHOOL_NAME, NULL AS DEPARTMENT_NAME, AVG(avg_total_units) AS avg_total_units,
                      AVG(total_units_variance) AS total_units_variance, AVG(total_units_stddev) AS total_units_stddev
     FROM inner_cte
     GROUP BY SCHOOL_NAME) t
ORDER BY SCHOOL_NAME, DEPARTMENT_NAME
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `SIS_COURSE_DESCRIPTION.SCHOOL_NAME` |
| average of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| variance of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| standard deviation of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| subjects offered by that school | `SIS_COURSE_DESCRIPTION.SCHOOL_NAME`<br>`SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| enrolled students | `SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |
| degree granting | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| School of Science | `SIS_COURSE_DESCRIPTION.SCHOOL_NAME` |

### Join keys

- `SIS_COURSE_DESCRIPTION.COURSE` = `SUBJECT_OFFERED_SUMMARY.COURSE_NUMBER`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT = '18'"

### Sub-questions

#### 1.

> For each department,  
> what are the average, variance, and standard deviation of the total units for subjects offered by that department,  
> considering only subjects with more than 0 enrolled students and courses that are degree granting,  
> and only for the Mathematics department (Course 18)?

```sql
SELECT scd.DEPARTMENT_NAME, AVG(sos.TOTAL_UNITS) AS avg_total_units, VARIANCE(sos.TOTAL_UNITS) AS total_units_variance,
       STDDEV(sos.TOTAL_UNITS) AS total_units_stddev
FROM SIS_COURSE_DESCRIPTION scd
JOIN SUBJECT_OFFERED_SUMMARY sos ON scd.COURSE = sos.COURSE_NUMBER
WHERE scd.IS_DEGREE_GRANTING = 'Y'
    AND sos.NUM_ENROLLED_STUDENTS > 0
    AND scd.DEPARTMENT_NAME = 'Mathematics'
    AND scd.DEPARTMENT = '18'
GROUP BY scd.DEPARTMENT_NAME
ORDER BY total_units_variance DESC;
```

---

## dw_170

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each Mathematics department subject,  
> list the subject ID, the minimum number of enrolled students, the average lecture units, and the total number of terms offered for each subject, for subjects where the number of enrolled students is between 2 and 10 or the academic year is at least 2020, and the term start date is between '01-JAN-20' and '31-DEC-22'.  
> Additionally,  
> for each subject, include a grand total row showing the overall minimum number of enrolled students, average lecture units, and total terms across all subjects.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT c.SUBJECT_ID, MIN(t.NUM_ENROLLED_STUDENTS) AS min_num_enrolled_students,
            AVG(c.LECTURE_UNITS) AS avg_lecture_units, COUNT(DISTINCT c.TERM_CODE) AS total_terms
     FROM COURSE_CATALOG_SUBJECT_OFFERED c
     JOIN ACADEMIC_TERMS_ALL a ON c.TERM_CODE = a.TERM_CODE
     JOIN TIP_SUBJECT_OFFERED t ON t.TERM_CODE = a.TERM_CODE
     AND t.SUBJECT_ID = c.SUBJECT_ID
     WHERE c.DEPARTMENT_NAME = 'Mathematics'
         AND ((t.NUM_ENROLLED_STUDENTS BETWEEN 2 AND 10)
              OR (a.ACADEMIC_YEAR >= 2020))
         AND a.TERM_START_DATE BETWEEN '01-JAN-20' AND '31-DEC-22'
     GROUP BY c.SUBJECT_ID)
SELECT SUBJECT_ID, min_num_enrolled_students, avg_lecture_units, total_terms
FROM inner_cte
UNION ALL
SELECT NULL AS SUBJECT_ID, MIN(min_num_enrolled_students) AS min_num_enrolled_students,
       AVG(avg_lecture_units) AS avg_lecture_units, SUM(total_terms) AS total_terms
FROM inner_cte
ORDER BY SUBJECT_ID
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS_ALL`, `TIP_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| subject ID | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID`<br>`TIP_SUBJECT_OFFERED.SUBJECT_ID` |
| minimum number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| average lecture units | `COURSE_CATALOG_SUBJECT_OFFERED.LECTURE_UNITS` |
| total number of terms offered | `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| term start date | `ACADEMIC_TERMS_ALL.TERM_START_DATE` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each subject, give the subject ID, the minimum number of enrolled students and the average lecture units for each subject in the Mathematics department, for subjects where the number of enrolled students is between 2 and 10 or the academic year is at least 2020, and the term start date is between '01-JAN-20' and '31-DEC-22'.

```sql
SELECT c.SUBJECT_ID, MIN(t.NUM_ENROLLED_STUDENTS) AS min_num_enrolled_students,
       AVG(c.LECTURE_UNITS) AS avg_lecture_units
FROM COURSE_CATALOG_SUBJECT_OFFERED c
JOIN ACADEMIC_TERMS_ALL a ON c.TERM_CODE = a.TERM_CODE
JOIN TIP_SUBJECT_OFFERED t ON t.TERM_CODE = a.TERM_CODE
AND t.SUBJECT_ID = c.SUBJECT_ID
WHERE c.DEPARTMENT_NAME = 'Mathematics'
    AND ((t.NUM_ENROLLED_STUDENTS BETWEEN 2 AND 10)
         OR (a.ACADEMIC_YEAR >= 2020))
    AND a.TERM_START_DATE BETWEEN '01-JAN-20' AND '31-DEC-22'
GROUP BY c.SUBJECT_ID;
```

---

## dw_171

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each term description in the academic year 2024,  
> show the term description and the highest rank achieved by any Mathematics subject (ordered by subject code) within that term.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.SUBJECT_CODE, t0.SUBJECT_TITLE, t1.TERM_DESCRIPTION,
            RANK() OVER (PARTITION BY t1.TERM_DESCRIPTION
                         ORDER BY t0.SUBJECT_CODE) AS window_column
     FROM COURSE_CATALOG_SUBJECT_OFFERED t0
     JOIN ACADEMIC_TERMS t1 ON t0.TERM_CODE = t1.TERM_CODE
     WHERE t0.ACADEMIC_YEAR = 2024
         AND t0.DEPARTMENT_NAME = 'Mathematics')
SELECT TERM_DESCRIPTION, MAX(window_column) AS highest_rank
FROM inner_cte
GROUP BY TERM_DESCRIPTION;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS`

### Column mapping

| Phrase | Columns |
|---|---|
| term description | `ACADEMIC_TERMS.TERM_DESCRIPTION` |
| academic year 2024 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| Mathematics subject | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| subject code | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For all subjects offered in the academic year 2024 by the Mathematics department,  
> show the subject code, subject title, term description, and the rank of each subject within its term description group ordered by subject code.

```sql
SELECT t0.SUBJECT_CODE, t0.SUBJECT_TITLE, t1.TERM_DESCRIPTION,
       RANK() OVER (PARTITION BY t1.TERM_DESCRIPTION
                    ORDER BY t0.SUBJECT_CODE) AS window_column
FROM COURSE_CATALOG_SUBJECT_OFFERED t0
JOIN ACADEMIC_TERMS t1 ON t0.TERM_CODE = t1.TERM_CODE
WHERE t0.ACADEMIC_YEAR = 2024
    AND t0.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_172

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year and school,  
> what is the range, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the total units offered per academic term in that year for the Mathematics department (Course 18),  
> along with the school name?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at.ACADEMIC_YEAR_DESC, at.TERM_CODE, SUM(ss.TOTAL_UNITS) AS total_units_per_term, ss.SCHOOL_NAME
     FROM ACADEMIC_TERMS AT
     JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
     WHERE ss.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY at.ACADEMIC_YEAR_DESC, at.TERM_CODE, ss.SCHOOL_NAME)
SELECT ACADEMIC_YEAR_DESC, SCHOOL_NAME, MAX(total_units_per_term) - MIN(total_units_per_term) AS units_range,
       VARIANCE(total_units_per_term) AS units_variance, STDDEV(total_units_per_term) AS units_stddev
FROM inner_cte
GROUP BY ACADEMIC_YEAR_DESC, SCHOOL_NAME
ORDER BY ACADEMIC_YEAR_DESC, SCHOOL_NAME;
```

### Tables

`ACADEMIC_TERMS`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| school | `SUBJECT_SUMMARY.SCHOOL_NAME` |
| range of total units offered per academic term | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| variance of total units offered per academic term | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| standard deviation of total units offered per academic term | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| Mathematics department (Course 18) | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| school name | `SUBJECT_SUMMARY.SCHOOL_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the range, variance, and standard deviation of the total units offered per academic term in that year for the Mathematics department (Course 18)?

```sql
WITH term_units AS
    (SELECT at.ACADEMIC_YEAR_DESC, at.TERM_CODE, SUM(ss.TOTAL_UNITS) AS total_units_per_term
     FROM ACADEMIC_TERMS AT
     JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
     WHERE ss.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY at.ACADEMIC_YEAR_DESC, at.TERM_CODE)
SELECT ACADEMIC_YEAR_DESC, MAX(total_units_per_term) - MIN(total_units_per_term) AS units_range,
       VARIANCE(total_units_per_term) AS units_variance, STDDEV(total_units_per_term) AS units_stddev
FROM term_units
GROUP BY ACADEMIC_YEAR_DESC
ORDER BY ACADEMIC_YEAR_DESC ;
```

---

## dw_173

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For students whose department is degree-granting, whose student year is 'G', and who are in the Political Science department,  
> show their full name, email address, department full name, and whether their email address contains 'mit.edu' (label as 'MIT_EMAIL') or not (label as 'NON_MIT_EMAIL').  
> Only include students whose first name is 'Zoe'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t1.FULL_NAME, t1.EMAIL_ADDRESS, t0.DEPARTMENT_FULL_NAME
     FROM SIS_DEPARTMENT t0
     JOIN MIT_STUDENT_DIRECTORY t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT
     WHERE t0.IS_DEGREE_GRANTING = 'Y'
         AND t1.STUDENT_YEAR = 'G'
         AND t1.FIRST_NAME = 'Zoe'
         AND t1.DEPARTMENT = '17')
SELECT inner_cte.FULL_NAME, inner_cte.EMAIL_ADDRESS, inner_cte.DEPARTMENT_FULL_NAME,
       CASE WHEN inner_cte.EMAIL_ADDRESS LIKE '%mit.edu%' THEN 'MIT_EMAIL' ELSE 'NON_MIT_EMAIL'
       END AS email_type
FROM inner_cte;
```

### Tables

`SIS_DEPARTMENT`, `MIT_STUDENT_DIRECTORY`

### Column mapping

| Phrase | Columns |
|---|---|
| full name | `MIT_STUDENT_DIRECTORY.FULL_NAME` |
| email address | `MIT_STUDENT_DIRECTORY.EMAIL_ADDRESS` |
| department full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| degree-granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| student year | `MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |
| Political Science department | `MIT_STUDENT_DIRECTORY.DEPARTMENT` |
| first name | `MIT_STUDENT_DIRECTORY.FIRST_NAME` |

### Join keys

- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "Zoe" is predicated by "TABLE.FIRST_NAME = 'Zoe'"
- "Political Science" is predicated by "TABLE.DEPARTMENT = '17'"

### Sub-questions

#### 1.

> For students whose department is degree-granting, whose student year is 'G', and who are in the Political Science department,  
> show their full name, email address, department full name, and assign row numbers within a window of 2 preceding and 1 following rows ordered by the student's full name.  
> Additionally, only include students whose first name is 'Zoe'.

```sql
SELECT t1.FULL_NAME, t1.EMAIL_ADDRESS, t0.DEPARTMENT_FULL_NAME,
       ROW_NUMBER() OVER (
                          ORDER BY t1.FULL_NAME ROWS BETWEEN 2 PRECEDING AND 1 FOLLOWING) AS window_column
FROM SIS_DEPARTMENT t0
JOIN MIT_STUDENT_DIRECTORY t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT
WHERE t0.IS_DEGREE_GRANTING = 'Y'
    AND t1.STUDENT_YEAR = 'G'
    AND t1.FIRST_NAME = 'Zoe'
    AND t1.DEPARTMENT = '17'
```

---

## dw_174

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the academic year description,  
> and for each Mathematics (Course 18) subject offered in that year,  
> what is the subject id, subject title, total units, and the deviation of its total units from the average total units of Mathematics subjects in that year,  
> considering only years with more than 5 Mathematics subjects?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC, COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID,
            COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE, COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS
     FROM SUBJECT_OFFERED
     JOIN ACADEMIC_TERMS ON SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE
     WHERE COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS > 0
         AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'),
     avg_units_per_year AS
    (SELECT ACADEMIC_YEAR, AVG(TOTAL_UNITS) AS avg_total_units, COUNT(*) AS subject_count
     FROM inner_cte
     GROUP BY ACADEMIC_YEAR
     HAVING COUNT(*) > 5)
SELECT i.ACADEMIC_YEAR, i.ACADEMIC_YEAR_DESC, i.SUBJECT_ID, i.SUBJECT_TITLE, i.TOTAL_UNITS,
       (i.TOTAL_UNITS - a.avg_total_units) AS deviation_from_avg
FROM inner_cte i
JOIN avg_units_per_year a ON i.ACADEMIC_YEAR = a.ACADEMIC_YEAR
ORDER BY i.ACADEMIC_YEAR DESC, deviation_from_avg DESC;
```

### Tables

`SUBJECT_OFFERED`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| Mathematics (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| subject id | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the academic year description and the standard deviation of the total units for subjects offered in terms within that year,  
> considering only years with more than 5 subjects,  
> and only including subjects from the Mathematics department (Course 18)?

```sql
SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC,
       STDDEV(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS total_units_stddev
FROM SUBJECT_OFFERED
JOIN ACADEMIC_TERMS ON SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE
WHERE COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS > 0
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC
HAVING COUNT(*) > 5
ORDER BY total_units_stddev DESC;
```

---

## dw_175

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> what is the geometric mean of the department budget codes for degree-granting departments in that school,  
> excluding the Political Science department (Course 17),  
> and what is the count of unique subject codes associated with those departments?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT SCHOOL_NAME, DEPARTMENT_CODE, EXP(AVG(LOG(DEPT_BUDGET_CODE))) AS geometric_mean_dept_budget_code
     FROM SIS_DEPARTMENT
     WHERE IS_DEGREE_GRANTING = 'Y'
         AND DEPARTMENT_NAME <> 'Political Science'
         AND DEPT_BUDGET_CODE IS NOT NULL
     GROUP BY SCHOOL_NAME, DEPARTMENT_CODE)
SELECT ic.SCHOOL_NAME, AVG(ic.geometric_mean_dept_budget_code) AS school_geometric_mean_dept_budget_code,
       COUNT(DISTINCT ssc.SUBJECT_CODE) AS unique_subject_code_count
FROM inner_cte ic
LEFT JOIN SIS_SUBJECT_CODE ssc ON ic.DEPARTMENT_CODE = ssc.DEPARTMENT_CODE
GROUP BY ic.SCHOOL_NAME
ORDER BY ic.SCHOOL_NAME;
```

### Tables

`SIS_DEPARTMENT`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `SIS_DEPARTMENT.SCHOOL_NAME` |
| geometric mean of the department budget codes | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| degree-granting departments | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Political Science department (Course 17) | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| subject codes | `SIS_SUBJECT_CODE.SUBJECT_CODE` |
| departments | `SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`SIS_SUBJECT_CODE.DEPARTMENT_CODE` |

### Join keys

- `SIS_DEPARTMENT.SCHOOL_CODE` = `SIS_SUBJECT_CODE.SCHOOL_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Course 17" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"

### Sub-questions

#### 1.

> For each school,  
> what is the geometric mean of the department budget codes for degree-granting departments in that school,  
> excluding the Political Science department (Course 17)?

```sql
SELECT SCHOOL_NAME, EXP(AVG(LOG(DEPT_BUDGET_CODE))) AS geometric_mean_dept_budget_code
FROM SIS_DEPARTMENT
WHERE IS_DEGREE_GRANTING = 'Y'
    AND DEPARTMENT_NAME <> 'Political Science'
    AND DEPT_BUDGET_CODE IS NOT NULL
GROUP BY SCHOOL_NAME
ORDER BY SCHOOL_NAME;
```

---

## dw_176

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department whose code is '18' (Mathematics), and for subjects offered by that department in the term 2019FA,  
> what is the department name, the variance of the number of enrolled students in those subjects, and the number of subjects offered, restricted to departments that offered at least 5 subjects in that term?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS variance_num_enrolled_students
     FROM SIS_DEPARTMENT sd
     JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND tso.TERM_CODE = '2019FA'
         AND sd.DEPARTMENT_CODE = '18'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT sd.DEPARTMENT_NAME, inner_cte.variance_num_enrolled_students, COUNT(tso.SUBJECT_ID) AS num_subjects_offered
FROM inner_cte
JOIN SIS_DEPARTMENT sd ON sd.DEPARTMENT_NAME = inner_cte.DEPARTMENT_NAME
JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND tso.TERM_CODE = '2019FA'
    AND sd.DEPARTMENT_CODE = '18'
GROUP BY sd.DEPARTMENT_NAME, inner_cte.variance_num_enrolled_students
HAVING COUNT(tso.SUBJECT_ID) >= 5;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| Mathematics | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| subjects offered | `TIP_SUBJECT_OFFERED.SUBJECT_ID` |
| term 2019FA | `TIP_SUBJECT_OFFERED.TERM_CODE` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| variance of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| number of subjects offered | `TIP_SUBJECT_OFFERED.SUBJECT_ID` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Mathematics" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For each department that grants degrees,  
> what is the department name and the variance of the number of enrolled students in subjects offered by that department in the term 2019FA, restricted to departments whose department code is '18' (Mathematics)?

```sql
SELECT sd.DEPARTMENT_NAME, VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS variance_num_enrolled_students
FROM SIS_DEPARTMENT sd
JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND tso.TERM_CODE = '2019FA'
    AND sd.DEPARTMENT_CODE = '18'
GROUP BY sd.DEPARTMENT_NAME;
```

---

## dw_177

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department that grants degrees,  
> what is the department's full name, the range and variance of the number of enrolled students in subjects offered by that department (considering only subjects with more than 0 enrolled students), and whether the department is a 'HIGH_VARIANCE' department (variance at least 50), 'LOW_VARIANCE' (variance less than 10), or 'MEDIUM_VARIANCE' otherwise?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_FULL_NAME, MAX(tso.NUM_ENROLLED_STUDENTS) - MIN(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_range,
            VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_variance
     FROM SIS_DEPARTMENT sd
     JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
     WHERE tso.NUM_ENROLLED_STUDENTS > 0
         AND sd.IS_DEGREE_GRANTING = 'Y'
     GROUP BY sd.DEPARTMENT_FULL_NAME)
SELECT inner_cte.DEPARTMENT_FULL_NAME, inner_cte.enrolled_students_range, inner_cte.enrolled_students_variance,
       CASE WHEN inner_cte.enrolled_students_variance >= 50 THEN 'HIGH_VARIANCE' WHEN inner_cte.enrolled_students_variance < 10 THEN 'LOW_VARIANCE' ELSE 'MEDIUM_VARIANCE'
       END AS variance_category
FROM inner_cte;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| department's full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| grants degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subjects offered by that department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> what is the department's full name,  
> and what are the range and variance of the number of enrolled students in subjects offered by that department,  
> considering only subjects with more than 0 enrolled students and departments that grant degrees,  
> but only for the Mathematics department (Course 18)?

```sql
SELECT sd.DEPARTMENT_FULL_NAME, MAX(tso.NUM_ENROLLED_STUDENTS) - MIN(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_range,
       VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_variance
FROM SIS_DEPARTMENT sd
JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
WHERE tso.NUM_ENROLLED_STUDENTS > 0
    AND sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
GROUP BY sd.DEPARTMENT_FULL_NAME;
```

---

## dw_178

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each room in the Stata building with area greater than 50 and access level equal to 1,  
> excluding rooms assigned to the department of facilities,  
> show the room key, area, organization name, building name, and the dense rank of each room within its building, and also include the building's total assignable area.  
> Order the results by building key and room key.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fr.FCLT_ROOM_KEY, fr.AREA, fr.ORGANIZATION_NAME, fb.BUILDING_NAME,
            DENSE_RANK() OVER (PARTITION BY fr.FCLT_BUILDING_KEY
                               ORDER BY fr.FCLT_ROOM_KEY) AS room_dense_rank, fr.FCLT_BUILDING_KEY
     FROM FCLT_ROOMS fr
     JOIN FCLT_BUILDING fb ON fr.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
     WHERE fr.FCLT_BUILDING_KEY = '32'
         AND fr.AREA > 50
         AND fr.ACCESS_LEVEL = 1
         AND fr.ORGANIZATION_NAME <> 'DP OF FACILITIES')
SELECT ic.FCLT_ROOM_KEY, ic.AREA, ic.ORGANIZATION_NAME, ic.BUILDING_NAME, ic.room_dense_rank, fb.ASSIGNABLE_AREA
FROM inner_cte ic
JOIN FCLT_BUILDING fb ON ic.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
ORDER BY ic.FCLT_BUILDING_KEY, ic.FCLT_ROOM_KEY;
```

### Tables

`FCLT_ROOMS`, `FCLT_BUILDING`

### Column mapping

| Phrase | Columns |
|---|---|
| room | `FCLT_ROOMS.FCLT_ROOM_KEY` |
| Stata building | `FCLT_ROOMS.FCLT_BUILDING_KEY` |
| area greater than 50 | `FCLT_ROOMS.AREA` |
| access level equal to 1 | `FCLT_ROOMS.ACCESS_LEVEL` |
| rooms assigned to the department of facilities | `FCLT_ROOMS.ORGANIZATION_NAME` |
| room key | `FCLT_ROOMS.FCLT_ROOM_KEY` |
| area | `FCLT_ROOMS.AREA` |
| organization name | `FCLT_ROOMS.ORGANIZATION_NAME` |
| building name | `FCLT_BUILDING.BUILDING_NAME` |
| dense rank of each room within its building | `FCLT_ROOMS.FCLT_BUILDING_KEY`<br>`FCLT_ROOMS.FCLT_ROOM_KEY` |
| building's total assignable area | `FCLT_BUILDING.ASSIGNABLE_AREA` |
| building key | `FCLT_ROOMS.FCLT_BUILDING_KEY` |

### Join keys

- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_ROOMS.FCLT_BUILDING_KEY`

### Domain knowledge

- "department of facilities" is predicated by "TABLE.ORGANIZATION_NAME = 'DP OF FACILITIES'"
- "Stata building" is predicated by "TABLE.BUILDING_KEY = '32'

### Sub-questions

#### 1.

> Show the room key, area, and organization name for each room in the Stata building,  
> along with the building name and the dense rank of each room within its building,  
> ordered by building key, for rooms with area greater than 50 and access level equal to 1,  
> excluding rooms assigned to the department of facilities.

```sql
SELECT fr.FCLT_ROOM_KEY, fr.AREA, fr.ORGANIZATION_NAME, fb.BUILDING_NAME,
       DENSE_RANK() OVER (PARTITION BY fr.FCLT_BUILDING_KEY
                          ORDER BY fr.FCLT_ROOM_KEY) AS room_dense_rank
FROM FCLT_ROOMS fr
JOIN FCLT_BUILDING fb ON fr.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
WHERE fr.FCLT_BUILDING_KEY = '32'
    AND fr.AREA > 50
    AND fr.ACCESS_LEVEL = 1
    AND fr.ORGANIZATION_NAME <> 'DP OF FACILITIES'
ORDER BY fr.FCLT_BUILDING_KEY, fr.FCLT_ROOM_KEY;
```

---

## dw_179

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding the Mathematics department),  
> provide the department name, the average and variance of the ASCII values of its subject codes' course numbers,  
> but only include those departments where the average ASCII value is greater than the overall average ASCII value across all degree-granting departments (excluding Mathematics).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, AVG(ASCII(s.COURSE_NUMBER)) AS avg_course_number_ascii,
            VARIANCE(ASCII(s.COURSE_NUMBER)) AS var_course_number_ascii
     FROM SIS_DEPARTMENT d
     JOIN SIS_SUBJECT_CODE s ON d.DEPARTMENT_CODE = s.DEPARTMENT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND d.DEPARTMENT_NAME != 'Mathematics'
     GROUP BY d.DEPARTMENT_NAME)
SELECT DEPARTMENT_NAME, avg_course_number_ascii, var_course_number_ascii
FROM inner_cte
WHERE avg_course_number_ascii >
        (SELECT AVG(avg_course_number_ascii)
         FROM inner_cte)
ORDER BY var_course_number_ascii DESC;
```

### Tables

`SIS_DEPARTMENT`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| subject codes | `SIS_SUBJECT_CODE.COURSE_NUMBER` |
| course numbers | `SIS_SUBJECT_CODE.COURSE_NUMBER` |
| average ASCII value | `SIS_SUBJECT_CODE.COURSE_NUMBER` |
| variance of ASCII values | `SIS_SUBJECT_CODE.COURSE_NUMBER` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> provide the department name and calculate the average and variance of the department's subject codes' course numbers (using their ASCII values),  
> considering only departments that are degree granting and excluding the Mathematics department (Course 18).

```sql
SELECT d.DEPARTMENT_NAME, AVG(ASCII(s.COURSE_NUMBER)) AS avg_course_number_ascii,
       VARIANCE(ASCII(s.COURSE_NUMBER)) AS var_course_number_ascii
FROM SIS_DEPARTMENT d
JOIN SIS_SUBJECT_CODE s ON d.DEPARTMENT_CODE = s.DEPARTMENT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND d.DEPARTMENT_NAME != 'Mathematics'
GROUP BY d.DEPARTMENT_NAME
ORDER BY var_course_number_ascii DESC;
```

---

## dw_180

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each IAP activity that is not cancelled and is offered in a non-summer term,  
> what is the highest number of distinct Mathematics subject titles offered in the same academic term as that activity?  
> Show the IAP activity title and the highest such count.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT iap.ACTIVITY_TITLE, ata.TERM_CODE, COUNT(DISTINCT ccs.SUBJECT_TITLE) AS subject_count
     FROM IAP_SUBJECT_DETAIL iap
     JOIN ACADEMIC_TERMS_ALL ata ON iap.TERM_CODE = ata.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccs ON ata.TERM_CODE = ccs.TERM_CODE
     WHERE iap.IS_CANCELLED = 'N'
         AND ata.TERM_DESCRIPTION NOT LIKE '%Summer%'
         AND ccs.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY iap.ACTIVITY_TITLE, ata.TERM_CODE)
SELECT ACTIVITY_TITLE, MAX(subject_count) AS highest_subject_count
FROM inner_cte
GROUP BY ACTIVITY_TITLE;
```

### Tables

`IAP_SUBJECT_DETAIL`, `ACADEMIC_TERMS_ALL`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| IAP activity | `IAP_SUBJECT_DETAIL.ACTIVITY_TITLE` |
| not cancelled | `IAP_SUBJECT_DETAIL.IS_CANCELLED` |
| non-summer term | `ACADEMIC_TERMS_ALL.TERM_DESCRIPTION` |
| Mathematics subject titles | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE`<br>`COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| academic term | `IAP_SUBJECT_DETAIL.TERM_CODE`<br>`ACADEMIC_TERMS_ALL.TERM_CODE`<br>`COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `IAP_SUBJECT_DETAIL.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> List the top 10 IAP activities by the number of subjects offered in the same academic term, showing the IAP activity title and the count of distinct subject titles offered in that term, for activities that are not cancelled, are offered in a term that is not the summer term,  
> and where the subjects are from the Mathematics department (Course 18).

```sql
SELECT iap.ACTIVITY_TITLE, COUNT(DISTINCT ccs.SUBJECT_TITLE) AS subject_count
FROM IAP_SUBJECT_DETAIL iap
JOIN ACADEMIC_TERMS_ALL ata ON iap.TERM_CODE = ata.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccs ON ata.TERM_CODE = ccs.TERM_CODE
WHERE iap.IS_CANCELLED = 'N'
    AND ata.TERM_DESCRIPTION NOT LIKE '%Summer%'
    AND ccs.DEPARTMENT_NAME = 'Mathematics'
GROUP BY iap.ACTIVITY_TITLE
ORDER BY subject_count DESC
LIMIT 10;
```

---

## dw_181

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> From the top 5 departments with the highest average total units for letter graded subjects offered this year, display each department's name, average total units, variance, standard deviation (using STDDEV only and never STDDEV_POP), and the subject with the highest total units in that department,  
> along with its subject title and total units.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ssc.DEPARTMENT_NAME, ccso.SUBJECT_CODE, ccso.SUBJECT_TITLE, ccso.TOTAL_UNITS
     FROM SIS_SUBJECT_CODE ssc
     JOIN SIS_COURSE_DESCRIPTION scd ON ssc.SUBJECT_CODE = scd.COURSE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON scd.COURSE = ccso.SUBJECT_CODE
     WHERE ccso.IS_OFFERED_THIS_YEAR = 'Y'
         AND ccso.GRADE_TYPE = 'L'),
     dept_stats AS
    (SELECT DEPARTMENT_NAME, AVG(TOTAL_UNITS) AS avg_total_units, VARIANCE(TOTAL_UNITS) AS total_units_variance,
            STDDEV(TOTAL_UNITS) AS total_units_stddev
     FROM inner_cte
     GROUP BY DEPARTMENT_NAME),
     subject_ranks AS
    (SELECT ic.DEPARTMENT_NAME, ic.SUBJECT_CODE, ic.SUBJECT_TITLE, ic.TOTAL_UNITS,
            ROW_NUMBER() OVER (PARTITION BY ic.DEPARTMENT_NAME
                               ORDER BY ic.TOTAL_UNITS DESC, ic.SUBJECT_CODE) AS rn
     FROM inner_cte ic)
SELECT ds.DEPARTMENT_NAME, ds.avg_total_units, ds.total_units_variance, ds.total_units_stddev,
       sr.SUBJECT_CODE AS top_subject_code, sr.SUBJECT_TITLE AS top_subject_title, sr.TOTAL_UNITS AS top_subject_total_units
FROM dept_stats ds
LEFT JOIN subject_ranks sr ON ds.DEPARTMENT_NAME = sr.DEPARTMENT_NAME
AND sr.rn = 1
ORDER BY ds.avg_total_units DESC
LIMIT 5;
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_COURSE_DESCRIPTION`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| departments | `SIS_SUBJECT_CODE.DEPARTMENT_NAME` |
| department's name | `SIS_SUBJECT_CODE.DEPARTMENT_NAME` |
| average total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| variance | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| standard deviation | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subject with the highest total units | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE`<br>`COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| letter graded | `COURSE_CATALOG_SUBJECT_OFFERED.GRADE_TYPE` |
| offered this year | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_THIS_YEAR` |

### Join keys

- `SIS_COURSE_DESCRIPTION.COURSE` = `SIS_SUBJECT_CODE.SUBJECT_CODE`
- `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` = `SIS_COURSE_DESCRIPTION.COURSE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> what is the average, variance, and standard deviation of the total units for subjects offered by that department,  
> considering only subjects that are offered this year, are letter graded, and are in the Mathematics department (Course 18)?

```sql
SELECT ssc.DEPARTMENT_NAME, AVG(ccso.TOTAL_UNITS) AS avg_total_units, VARIANCE(ccso.TOTAL_UNITS) AS total_units_variance,
       STDDEV(ccso.TOTAL_UNITS) AS total_units_stddev
FROM SIS_SUBJECT_CODE ssc
JOIN SIS_COURSE_DESCRIPTION scd ON ssc.SUBJECT_CODE = scd.COURSE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON scd.COURSE = ccso.SUBJECT_CODE
WHERE ccso.IS_OFFERED_THIS_YEAR = 'Y'
    AND ccso.GRADE_TYPE = 'L'
    AND ssc.DEPARTMENT_NAME = 'Mathematics'
    AND ssc.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ssc.DEPARTMENT_NAME
ORDER BY total_units_variance DESC;
```

---

## dw_182

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding Chemistry),  
> what is the average and standard deviation (using STDDEV only and never STDDEV_POP) of the number of enrolled students in subjects offered by that department,  
> and only include those departments where the average number of enrolled students is greater than the overall average across all subjects?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrolled_students,
            STDDEV(tso.NUM_ENROLLED_STUDENTS) AS stddev_enrolled_students
     FROM SIS_DEPARTMENT sd
     JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '5'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT DEPARTMENT_NAME, avg_enrolled_students, stddev_enrolled_students
FROM inner_cte
WHERE avg_enrolled_students >
        (SELECT AVG(NUM_ENROLLED_STUDENTS)
         FROM TIP_SUBJECT_OFFERED)
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Chemistry | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subjects offered by that department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |
| average | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| standard deviation | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 5" is predicated by "TABLE.DEPARTMENT_CODE = '5'"

### Sub-questions

#### 1.

> For each department, give the department name and find the average and standard deviation of the number of enrolled students in subjects offered by that department,  
> considering only departments that are degree granting and are not the Chemistry department (Course 5).

```sql
SELECT sd.DEPARTMENT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrolled_students,
       STDDEV(tso.NUM_ENROLLED_STUDENTS) AS stddev_enrolled_students
FROM SIS_DEPARTMENT sd
JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_CODE <> '5'
GROUP BY sd.DEPARTMENT_NAME
```

---

## dw_183

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> provide the academic year, the range and variance of the number of enrolled students in Mathematics (Course 18) courses that are offered in the current term, have more than zero enrolled students, and have available course materials.  
> Additionally,  
> for each academic year, indicate whether the enrolled_range is at least 50% greater than the enrolled_variance ('HIGH_SPREAD'), at least 50% less than the enrolled_variance ('LOW_SPREAD'), or otherwise 'AVERAGE_SPREAD'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS_ALL.ACADEMIC_YEAR,
            MAX(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) - MIN(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_range, VARIANCE(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_variance
     FROM COURSE_CATALOG_SUBJECT_OFFERED
     JOIN ACADEMIC_TERMS_ALL ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS_ALL.TERM_CODE
     JOIN TIP_SUBJECT_OFFERED ON ACADEMIC_TERMS_ALL.TERM_CODE = TIP_SUBJECT_OFFERED.TERM_CODE
     WHERE ACADEMIC_TERMS_ALL.IS_CURRENT_TERM = 'Y'
         AND TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS > 0
         AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
         AND TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL = 'N'
     GROUP BY ACADEMIC_TERMS_ALL.ACADEMIC_YEAR)
SELECT inner_cte.ACADEMIC_YEAR, inner_cte.enrolled_range, inner_cte.enrolled_variance,
       CASE WHEN inner_cte.enrolled_range > inner_cte.enrolled_variance * 1.5 THEN 'HIGH_SPREAD' WHEN inner_cte.enrolled_range < inner_cte.enrolled_variance * 0.5 THEN 'LOW_SPREAD' ELSE 'AVERAGE_SPREAD'
       END AS spread_category
FROM inner_cte
ORDER BY inner_cte.enrolled_range DESC;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS_ALL`, `TIP_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| range of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| variance of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| Mathematics (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| current term | `ACADEMIC_TERMS_ALL.IS_CURRENT_TERM` |
| more than zero enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| available course materials | `TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "courses with materials" is predicated by "TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL = 'N'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> provide the academic year, and calculate the range and variance of the number of enrolled students in courses,  
> considering only courses that are offered in the current term, have more than zero enrolled students, and are in the Mathematics department (Course 18) with available course materials.

```sql
SELECT ACADEMIC_TERMS_ALL.ACADEMIC_YEAR,
       MAX(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) - MIN(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_range, VARIANCE(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_variance
FROM COURSE_CATALOG_SUBJECT_OFFERED
JOIN ACADEMIC_TERMS_ALL ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS_ALL.TERM_CODE
JOIN TIP_SUBJECT_OFFERED ON ACADEMIC_TERMS_ALL.TERM_CODE = TIP_SUBJECT_OFFERED.TERM_CODE
WHERE ACADEMIC_TERMS_ALL.IS_CURRENT_TERM = 'Y'
    AND TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS > 0
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
    AND TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL = 'N'
GROUP BY ACADEMIC_TERMS_ALL.ACADEMIC_YEAR
ORDER BY enrolled_range DESC;
```

---

## dw_184

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department in the "Provost Area" at the "School of Science" level,  
> excluding the Biology department,  
> show the department name, department code, organization name, organization ID, and the maximum average organization number within each department code group,  
> ordered by organization sort, and exclude organizations with IDs '138' and '250'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.DLC_NAME, t0.DLC_CODE, t1.ORGANIZATION_NAME, t1.ORGANIZATION_ID,
            AVG(t1.ORGANIZATION_NUMBER) OVER (PARTITION BY t0.DLC_CODE
                                              ORDER BY t1.ORGANIZATION_SORT) AS avg_org_number
     FROM MASTER_DEPT_HIERARCHY t0
     JOIN FCLT_ORGANIZATION t1 ON t0.DLC_KEY = t1.DLC_KEY
     WHERE t0.MASTER_DEPT_HIER_LEVEL_2_NAME = 'Provost Area'
         AND t0.MASTER_DEPT_HIER_LEVEL_3_NAME = 'School of Science'
         AND LOWER(t0.DLC_NAME) <> LOWER('Biology')
         AND t1.ORGANIZATION_ID NOT IN ('138', '250'))
SELECT DLC_NAME, DLC_CODE, ORGANIZATION_NAME, ORGANIZATION_ID, MAX(avg_org_number) AS max_avg_org_number
FROM inner_cte
GROUP BY DLC_NAME, DLC_CODE, ORGANIZATION_NAME, ORGANIZATION_ID
```

### Tables

`MASTER_DEPT_HIERARCHY`, `FCLT_ORGANIZATION`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `MASTER_DEPT_HIERARCHY.DLC_NAME` |
| Provost Area | `MASTER_DEPT_HIERARCHY.MASTER_DEPT_HIER_LEVEL_2_NAME` |
| School of Science | `MASTER_DEPT_HIERARCHY.MASTER_DEPT_HIER_LEVEL_3_NAME` |
| Biology department | `MASTER_DEPT_HIERARCHY.DLC_NAME` |
| department name | `MASTER_DEPT_HIERARCHY.DLC_NAME` |
| department code | `MASTER_DEPT_HIERARCHY.DLC_CODE` |
| organization name | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| organization ID | `FCLT_ORGANIZATION.ORGANIZATION_ID` |
| maximum average organization number | `FCLT_ORGANIZATION.ORGANIZATION_NUMBER` |
| organization sort | `FCLT_ORGANIZATION.ORGANIZATION_SORT` |
| exclude organizations with IDs '138' and '250' | `FCLT_ORGANIZATION.ORGANIZATION_ID` |

### Join keys

- `FCLT_ORGANIZATION.DLC_KEY` = `MASTER_DEPT_HIERARCHY.DLC_KEY`

### Domain knowledge

- "biology department" is predicated by "LOWER(TABLE.DLC_NAME) = LOWER('Biology')"
- "exclude organizations '138' and '250'" is predicated by "TABLE.ORGANIZATION_ID NOT IN ('138', '250')"
- "Biology" is predicated by "TABLE.DEPARTMENT_CODE = '7'"

### Sub-questions

#### 1.

> For each department in the "Provost Area" at the "School of Science" level,  
> excluding the Biology department,  
> show the department name, department code, organization name, organization ID, and the average organization number within each department code group ordered by organization sort, and exclude organizations with IDs '138' and '250'.

```sql
SELECT t0.DLC_NAME, t0.DLC_CODE, t1.ORGANIZATION_NAME, t1.ORGANIZATION_ID,
       AVG(t1.ORGANIZATION_NUMBER) OVER (PARTITION BY t0.DLC_CODE
                                         ORDER BY t1.ORGANIZATION_SORT) AS avg_org_number
FROM MASTER_DEPT_HIERARCHY t0
JOIN FCLT_ORGANIZATION t1 ON t0.DLC_KEY = t1.DLC_KEY
WHERE t0.MASTER_DEPT_HIER_LEVEL_2_NAME = 'Provost Area'
    AND t0.MASTER_DEPT_HIER_LEVEL_3_NAME = 'School of Science'
    AND LOWER(t0.DLC_NAME) <> LOWER('Biology')
    AND t1.ORGANIZATION_ID NOT IN ('138', '250')
```

---

## dw_185

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the highest total number of lecture units in a single regular term for all subjects offered by the Mathematics department (Course 18)?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at_all.ACADEMIC_YEAR, at.TERM_CODE, SUM(ccso.LECTURE_UNITS) AS term_lecture_units
     FROM ACADEMIC_TERMS_ALL at_all
     JOIN ACADEMIC_TERMS AT ON at_all.TERM_CODE = at.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
     WHERE at.IS_REGULAR_TERM = 'Y'
         AND ccso.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY at_all.ACADEMIC_YEAR, at.TERM_CODE)
SELECT ACADEMIC_YEAR, MAX(term_lecture_units) AS highest_term_lecture_units
FROM inner_cte
GROUP BY ACADEMIC_YEAR;
```

### Tables

`ACADEMIC_TERMS_ALL`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| highest total number of lecture units in a single regular term | `COURSE_CATALOG_SUBJECT_OFFERED.LECTURE_UNITS` |
| regular term | `ACADEMIC_TERMS.IS_REGULAR_TERM` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `ACADEMIC_TERMS_ALL.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the total number of lecture units for all subjects offered in terms that are regular terms and are offered by the Mathematics department (Course 18),  
> considering only those academic years where the total lecture units are more than one standard deviation above the mean total lecture units across all academic years?

```sql
SELECT at_all.ACADEMIC_YEAR, SUM(ccso.LECTURE_UNITS) AS total_lecture_units
FROM ACADEMIC_TERMS_ALL at_all
JOIN ACADEMIC_TERMS AT ON at_all.TERM_CODE = at.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
WHERE at.IS_REGULAR_TERM = 'Y'
    AND ccso.DEPARTMENT_NAME = 'Mathematics'
GROUP BY at_all.ACADEMIC_YEAR
HAVING SUM(ccso.LECTURE_UNITS) >
    (SELECT AVG(total_lecture_units) + STDDEV(total_lecture_units)
     FROM
         (SELECT SUM(ccso2.LECTURE_UNITS) AS total_lecture_units
          FROM ACADEMIC_TERMS_ALL at_all2
          JOIN ACADEMIC_TERMS at2 ON at_all2.TERM_CODE = at2.TERM_CODE
          JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso2 ON at2.TERM_CODE = ccso2.EFFECTIVE_TERM_CODE
          WHERE at2.IS_REGULAR_TERM = 'Y'
              AND ccso2.DEPARTMENT_NAME = 'Mathematics'
          GROUP BY at_all2.ACADEMIC_YEAR) t);
```

---

## dw_186

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each DLC whose name contains 'Office' and is not the biology department,  
> what is the DLC key, DLC name, the number of unique organizations, the total number of assignable organizations, and whether the DLC is 'LARGE' (more than 5 assignable organizations), 'SMALL' (less than 3 assignable organizations), or 'MEDIUM' (otherwise)?  
> Only include DLCs with at least one assignable organization.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DLC_KEY, o.DLC_NAME, COUNT(DISTINCT o.FCLT_ORGANIZATION_KEY) AS organization_count,
            SUM(CASE WHEN o.ASSIGNABLE = 1 THEN 1 ELSE 0
                END) AS assignable_organization_count
     FROM FCLT_ORG_DLC_KEY d
     JOIN FCLT_ORGANIZATION o ON d.DLC_KEY = o.DLC_KEY
     WHERE o.ASSIGNABLE = 1
         AND o.DLC_NAME LIKE '%Office%'
         AND LOWER(o.DLC_NAME) != LOWER('Biology')
     GROUP BY d.DLC_KEY, o.DLC_NAME)
SELECT inner_cte.DLC_KEY, inner_cte.DLC_NAME, inner_cte.organization_count, inner_cte.assignable_organization_count,
       CASE WHEN inner_cte.assignable_organization_count > 5 THEN 'LARGE' WHEN inner_cte.assignable_organization_count < 3 THEN 'SMALL' ELSE 'MEDIUM'
       END AS dlc_size_category
FROM inner_cte
WHERE inner_cte.assignable_organization_count >= 1;
```

### Tables

`FCLT_ORG_DLC_KEY`, `FCLT_ORGANIZATION`

### Column mapping

| Phrase | Columns |
|---|---|
| DLC key | `FCLT_ORG_DLC_KEY.DLC_KEY` |
| DLC name | `FCLT_ORGANIZATION.DLC_NAME` |
| number of unique organizations | `FCLT_ORGANIZATION.FCLT_ORGANIZATION_KEY` |
| total number of assignable organizations | `FCLT_ORGANIZATION.ASSIGNABLE` |
| 'LARGE' (more than 5 assignable organizations) | `FCLT_ORGANIZATION.ASSIGNABLE` |
| 'SMALL' (less than 3 assignable organizations) | `FCLT_ORGANIZATION.ASSIGNABLE` |
| 'MEDIUM' (otherwise) | `FCLT_ORGANIZATION.ASSIGNABLE` |
| at least one assignable organization | `FCLT_ORGANIZATION.ASSIGNABLE` |
| name contains 'Office' | `FCLT_ORGANIZATION.DLC_NAME` |
| not the biology department | `FCLT_ORGANIZATION.DLC_NAME` |

### Join keys

- `FCLT_ORGANIZATION.DLC_KEY` = `FCLT_ORG_DLC_KEY.DLC_KEY`

### Domain knowledge

- "biology department" is predicated by "LOWER(TABLE.DLC_NAME) = LOWER('Biology')"
- "Departments, Laboratories, and Centers" are abbreviated by "DLCs"

### Sub-questions

#### 1.

> For each DLC,  
> what is the DLC key, DLC name, the number of unique organizations, and the total number of assignable organizations,  
> considering only DLCs that have at least one assignable organization, whose DLC name contains the word 'Office', and that are not the biology department?

```sql
SELECT d.DLC_KEY, o.DLC_NAME, COUNT(DISTINCT o.FCLT_ORGANIZATION_KEY) AS organization_count,
       SUM(CASE WHEN o.ASSIGNABLE = 1 THEN 1 ELSE 0
           END) AS assignable_organization_count
FROM FCLT_ORG_DLC_KEY d
JOIN FCLT_ORGANIZATION o ON d.DLC_KEY = o.DLC_KEY
WHERE o.ASSIGNABLE = 1
    AND o.DLC_NAME LIKE '%Office%'
    AND LOWER(o.DLC_NAME) != LOWER('Biology')
GROUP BY d.DLC_KEY, o.DLC_NAME;
```

---

## dw_187

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For subjects offered by departments in the School of Engineering that are degree-granting,  
> show the subject title, the total number of units, and the maximum number of units among all such subjects offered by the Department of Electrical Engineering and Computer Science (Course 6).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t2.SUBJECT_TITLE, t2.TOTAL_UNITS
     FROM SIS_SUBJECT_CODE t0
     JOIN SIS_DEPARTMENT t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT_CODE
     JOIN SUBJECT_OFFERED_SUMMARY t2 ON t1.DEPARTMENT_CODE = t2.OFFER_DEPT_CODE
     WHERE t1.SCHOOL_NAME = 'Engineering'
         AND t1.IS_DEGREE_GRANTING = 'Y'
         AND t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci')
SELECT SUBJECT_TITLE, TOTAL_UNITS, MAX(TOTAL_UNITS) OVER () AS max_total_units
FROM inner_cte;
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects | `SUBJECT_OFFERED_SUMMARY.SUBJECT_TITLE` |
| subject title | `SUBJECT_OFFERED_SUMMARY.SUBJECT_TITLE` |
| total number of units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| maximum number of units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| departments | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| School of Engineering | `SIS_DEPARTMENT.SCHOOL_NAME` |
| degree-granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Department of Electrical Engineering and Computer Science | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Computer Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"
- "Course 6" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"

### Sub-questions

#### 1.

> For subjects offered by departments in the School of Engineering, that are degree-granting,  
> show the subject title and the dense rank of each subject considering the current and 2 preceding rows ordered by the total number of units,  
> and restrict the results to subjects offered by the Department of Electrical Engineering and Computer Science (Course 6).

```sql
SELECT t2.SUBJECT_TITLE,
       dense_rank() OVER (
                          ORDER BY t2.TOTAL_UNITS ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS window_column
FROM SIS_SUBJECT_CODE t0
JOIN SIS_DEPARTMENT t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT_CODE
JOIN SUBJECT_OFFERED_SUMMARY t2 ON t1.DEPARTMENT_CODE = t2.OFFER_DEPT_CODE
WHERE t1.SCHOOL_NAME = 'Engineering'
    AND t1.IS_DEGREE_GRANTING = 'Y'
    AND t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'
```

---

## dw_188

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department in the School of Engineering (excluding the Department of Management, Course 15),  
> what is the maximum number of enrolled students in any subject offered by that department in the 2021FA term,  
> what is the title of the subject with that maximum enrollment,  
> and what is the full name of the department?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, MAX(sos.NUM_ENROLLED_STUDENTS) AS max_enrollment
     FROM SIS_DEPARTMENT sd
     JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
     WHERE sd.SCHOOL_NAME = 'Engineering'
         AND sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '15'
         AND sos.TERM_CODE = '2021FA'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT icte.DEPARTMENT_NAME, icte.max_enrollment, sos.SUBJECT_TITLE, sd.DEPARTMENT_FULL_NAME
FROM inner_cte icte
JOIN SIS_DEPARTMENT sd ON icte.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
AND sos.TERM_CODE = '2021FA'
AND sos.NUM_ENROLLED_STUDENTS = icte.max_enrollment
ORDER BY icte.DEPARTMENT_NAME;
```

### Tables

`SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| School of Engineering | `SIS_DEPARTMENT.SCHOOL_NAME` |
| Department of Management, Course 15 | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| maximum number of enrolled students | `SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |
| subject title | `SUBJECT_OFFERED_SUMMARY.SUBJECT_TITLE` |
| full name of the department | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| 2021FA term | `SUBJECT_OFFERED_SUMMARY.TERM_CODE` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Course 15" is predicated by "UPPER(TABLE.SIS_ADMIN_DEPARTMENT_NAME) = 'MANAGEMENT'"
- "Management" is predicated by "TABLE.DEPARTMENT_CODE = '15'"

### Sub-questions

#### 1.

> For each department in the School of Engineering,  
> what is the maximum number of enrolled students in any subject offered by that department in the 2021FA term,  
> what is the title of the subject with that maximum enrollment,  
> and restrict the results to only degree-granting departments and exclude the Department of Management (Course 15)?

```sql
WITH dept_max_enroll AS
    (SELECT sd.DEPARTMENT_NAME, MAX(sos.NUM_ENROLLED_STUDENTS) AS max_enrollment
     FROM SIS_DEPARTMENT sd
     JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
     WHERE sd.SCHOOL_NAME = 'Engineering'
         AND sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '15'
         AND sos.TERM_CODE = '2021FA'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT dme.DEPARTMENT_NAME, dme.max_enrollment, sos.SUBJECT_TITLE
FROM dept_max_enroll dme
JOIN SIS_DEPARTMENT sd ON dme.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
AND sos.TERM_CODE = '2021FA'
AND sos.NUM_ENROLLED_STUDENTS = dme.max_enrollment
ORDER BY dme.DEPARTMENT_NAME ;
```

---

## dw_189

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department and school,  
> provide the department name, school name, and calculate the average and variance of the number of enrolled students in courses that have at least one associated material record,  
> but only include courses from the Chemistry department (Course 5).  
> Also,  
> for each school, include a grand total for all departments in that school in the format of (null, school name, average, variance).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT tso.OFFER_DEPT_NAME, tso.OFFER_SCHOOL_NAME, tso.NUM_ENROLLED_STUDENTS
     FROM TIP_SUBJECT_OFFERED tso
     JOIN TIP_DETAIL td ON tso.TERM_CODE = td.TERM_CODE
     WHERE td.RECORD_COUNT > 0
         AND tso.OFFER_DEPT_NAME = 'Chemistry')
SELECT OFFER_DEPT_NAME, OFFER_SCHOOL_NAME, AVG(NUM_ENROLLED_STUDENTS) AS avg_enrollment,
       VARIANCE(NUM_ENROLLED_STUDENTS) AS enrollment_variance
FROM inner_cte
GROUP BY OFFER_SCHOOL_NAME, OFFER_DEPT_NAME WITH ROLLUP
HAVING OFFER_SCHOOL_NAME IS NOT NULL
ORDER BY OFFER_SCHOOL_NAME, OFFER_DEPT_NAME
```

### Tables

`TIP_SUBJECT_OFFERED`, `TIP_DETAIL`

### Column mapping

| Phrase | Columns |
|---|---|
| department name | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| school name | `TIP_SUBJECT_OFFERED.OFFER_SCHOOL_NAME` |
| average of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| variance of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| courses that have at least one associated material record | `TIP_DETAIL.RECORD_COUNT` |
| Chemistry department (Course 5) | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |

### Join keys

- `TIP_DETAIL.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For each department,  
> provide the department name and calculate the average and variance of the number of enrolled students in courses that have at least one associated material record,  
> but only include courses from the Chemistry department (Course 5).

```sql
SELECT tso.OFFER_DEPT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrollment,
       VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrollment_variance
FROM TIP_SUBJECT_OFFERED tso
JOIN TIP_DETAIL td ON tso.TERM_CODE = td.TERM_CODE
WHERE td.RECORD_COUNT > 0
    AND tso.OFFER_DEPT_NAME = 'Chemistry'
GROUP BY tso.OFFER_DEPT_NAME
ORDER BY enrollment_variance DESC;
```

---

## dw_190

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> list its name, the number of degree-granting departments (excluding the Biology department),  
> and for each department in the school,  
> provide the department name along with the average, range, and variance of the total units for letter graded subjects offered in the 2022 academic year.  
> For each school, include a grand total row for all its departments in the format of (school name, null, total departments, null, null, null).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, sd.SCHOOL_NAME, sd.DEPARTMENT_CODE, AVG(ccso.TOTAL_UNITS) AS avg_total_units,
            MAX(ccso.TOTAL_UNITS) - MIN(ccso.TOTAL_UNITS) AS range_total_units, VARIANCE(ccso.TOTAL_UNITS) AS var_total_units
     FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
     JOIN SIS_DEPARTMENT sd ON ccso.DEPARTMENT_CODE = sd.DEPARTMENT_CODE
     WHERE ccso.ACADEMIC_YEAR = 2022
         AND ccso.GRADE_TYPE = 'L'
         AND sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '7'
     GROUP BY sd.DEPARTMENT_NAME, sd.SCHOOL_NAME, sd.DEPARTMENT_CODE),
     DeptCounts AS
    (SELECT SCHOOL_NAME, COUNT(DISTINCT DEPARTMENT_CODE) AS num_departments
     FROM inner_cte
     GROUP BY SCHOOL_NAME),
     RollupResults AS
    (SELECT ic.SCHOOL_NAME, ic.DEPARTMENT_NAME, dc.num_departments, ic.avg_total_units, ic.range_total_units,
            ic.var_total_units
     FROM inner_cte ic
     JOIN DeptCounts dc ON ic.SCHOOL_NAME = dc.SCHOOL_NAME
     UNION ALL SELECT dc.SCHOOL_NAME, NULL, dc.num_departments, NULL, NULL, NULL
     FROM DeptCounts dc)
SELECT *
FROM RollupResults
ORDER BY SCHOOL_NAME, DEPARTMENT_NAME
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_DEPARTMENT`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `SIS_DEPARTMENT.SCHOOL_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| degree-granting departments | `SIS_DEPARTMENT.IS_DEGREE_GRANTING`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |
| Biology department | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| number of degree-granting departments | `SIS_DEPARTMENT.SCHOOL_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| letter graded subjects | `COURSE_CATALOG_SUBJECT_OFFERED.GRADE_TYPE` |
| 2022 academic year | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| average of total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| range of total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| variance of total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`
- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Biology" is predicated by "TABLE.DEPARTMENT_CODE = '7'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the average, range, and variance of the total units for subjects offered in the 2022 academic year that are letter graded,  
> but only include departments that are degree-granting and exclude the Biology department.

```sql
SELECT sd.DEPARTMENT_NAME, AVG(ccso.TOTAL_UNITS) AS avg_total_units,
       MAX(ccso.TOTAL_UNITS) - MIN(ccso.TOTAL_UNITS) AS range_total_units, VARIANCE(ccso.TOTAL_UNITS) AS var_total_units
FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
JOIN SIS_DEPARTMENT sd ON ccso.DEPARTMENT_CODE = sd.DEPARTMENT_CODE
WHERE ccso.ACADEMIC_YEAR = 2022
    AND ccso.GRADE_TYPE = 'L'
    AND sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_CODE <> '7'
GROUP BY sd.DEPARTMENT_NAME ;
```

---

## dw_191

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding Mathematics),  
> what is the department name, the variance and standard deviation (using STDDEV only and never STDDEV_POP) of the total units of courses offered by that department (considering only courses with total units greater than 0),  
> and what is the deviation of each course's total units from the department's average total units?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME, ccc.TOTAL_UNITS
     FROM SIS_ADMIN_DEPARTMENT sad
     JOIN SIS_DEPARTMENT sd ON sad.SIS_ADMIN_DEPARTMENT_CODE = sd.DEPARTMENT_CODE
     JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
     WHERE ccc.TOTAL_UNITS > 0
         AND sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '18'),
     dept_stats AS
    (SELECT DEPARTMENT_CODE, DEPARTMENT_NAME, VARIANCE(TOTAL_UNITS) AS total_units_variance,
            STDDEV(TOTAL_UNITS) AS total_units_stddev, AVG(TOTAL_UNITS) AS avg_total_units
     FROM inner_cte
     GROUP BY DEPARTMENT_CODE, DEPARTMENT_NAME)
SELECT ic.DEPARTMENT_NAME, ds.total_units_variance, ds.total_units_stddev, ic.TOTAL_UNITS,
       (ic.TOTAL_UNITS - ds.avg_total_units) AS deviation_from_avg
FROM inner_cte ic
JOIN dept_stats ds ON ic.DEPARTMENT_CODE = ds.DEPARTMENT_CODE
ORDER BY ds.total_units_variance DESC, ic.DEPARTMENT_NAME, ic.TOTAL_UNITS;
```

### Tables

`SIS_ADMIN_DEPARTMENT`, `SIS_DEPARTMENT`, `CIS_COURSE_CATALOG`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| variance of total units | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| standard deviation of total units | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| total units of courses | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| courses offered by that department | `CIS_COURSE_CATALOG.DEPARTMENT_CODE` |
| excluding Mathematics | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| deviation of each course's total units from the department's average | `CIS_COURSE_CATALOG.TOTAL_UNITS` |

### Join keys

- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Mathematics" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For each department,  
> what is the department name,  
> and what are the variance and standard deviation of the total units of courses offered by that department,  
> considering only courses with total units greater than 0, departments that are degree granting,  
> and excluding the Mathematics department (Course 18)?

```sql
SELECT sd.DEPARTMENT_NAME, VARIANCE(ccc.TOTAL_UNITS) AS total_units_variance,
       STDDEV(ccc.TOTAL_UNITS) AS total_units_stddev
FROM SIS_ADMIN_DEPARTMENT sad
JOIN SIS_DEPARTMENT sd ON sad.SIS_ADMIN_DEPARTMENT_CODE = sd.DEPARTMENT_CODE
JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
WHERE ccc.TOTAL_UNITS > 0
    AND sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_CODE <> '18'
GROUP BY sd.DEPARTMENT_NAME
ORDER BY total_units_variance DESC;
```

---

## dw_192

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the average and variance of the total units for subjects offered by that department, and the corresponding school name and department code,  
> considering only subjects with more than 0 enrolled students and that are degree granting,  
> but exclude the departments of Mathematics and Chemistry.  
> Sort the results by variance of total units in descending order.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ssc.DEPARTMENT_NAME, AVG(sos.TOTAL_UNITS) AS avg_total_units, VARIANCE(sos.TOTAL_UNITS) AS total_units_variance
     FROM SIS_SUBJECT_CODE ssc
     JOIN SIS_COURSE_DESCRIPTION scd ON ssc.SUBJECT_CODE = scd.COURSE
     JOIN SUBJECT_OFFERED_SUMMARY sos ON scd.COURSE = sos.COURSE_NUMBER
     WHERE sos.NUM_ENROLLED_STUDENTS > 0
         AND scd.IS_DEGREE_GRANTING = 'Y'
         AND ssc.DEPARTMENT_NAME NOT IN ('Mathematics', 'Chemistry')
     GROUP BY ssc.DEPARTMENT_NAME)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.avg_total_units, inner_cte.total_units_variance, sd.SCHOOL_NAME, sd.DEPARTMENT_CODE
FROM inner_cte
LEFT JOIN SIS_DEPARTMENT sd ON inner_cte.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
ORDER BY inner_cte.total_units_variance DESC;
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_COURSE_DESCRIPTION`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_SUBJECT_CODE.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_SUBJECT_CODE.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |
| average of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| variance of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| subjects offered | `SUBJECT_OFFERED_SUMMARY.COURSE_NUMBER`<br>`SIS_COURSE_DESCRIPTION.COURSE` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| enrolled students | `SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |
| degree granting | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| Mathematics | `SIS_SUBJECT_CODE.DEPARTMENT_NAME` |
| Chemistry | `SIS_SUBJECT_CODE.DEPARTMENT_NAME` |

### Join keys

- `SIS_COURSE_DESCRIPTION.COURSE` = `SIS_SUBJECT_CODE.SUBJECT_CODE`
- `SIS_COURSE_DESCRIPTION.COURSE` = `SUBJECT_OFFERED_SUMMARY.COURSE_NUMBER`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For each department,  
> provide the department name and calculate the average and variance of the total units for subjects offered by that department,  
> considering only subjects with more than 0 enrolled students and that are degree granting,  
> but exclude the departments of Mathematics and Chemistry.

```sql
SELECT ssc.DEPARTMENT_NAME, AVG(sos.TOTAL_UNITS) AS avg_total_units, VARIANCE(sos.TOTAL_UNITS) AS total_units_variance
FROM SIS_SUBJECT_CODE ssc
JOIN SIS_COURSE_DESCRIPTION scd ON ssc.SUBJECT_CODE = scd.COURSE
JOIN SUBJECT_OFFERED_SUMMARY sos ON scd.COURSE = sos.COURSE_NUMBER
WHERE sos.NUM_ENROLLED_STUDENTS > 0
    AND scd.IS_DEGREE_GRANTING = 'Y'
    AND ssc.DEPARTMENT_NAME NOT IN ('Mathematics', 'Chemistry')
GROUP BY ssc.DEPARTMENT_NAME
ORDER BY total_units_variance DESC;
```

---

## dw_193

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each organization and its corresponding HR department where the organization is assignable, the HR organization unit level is 'DEPARTMENTS', the organization is not 'Cambridge-MIT Institute', and the organization is in the 'Provost Area' top-level HR hierarchy,  
> provide the number of organizations and the minimum organization number,  
> but exclude organizations with IDs '138' and '250'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT f.ORGANIZATION, h.HR_DEPARTMENT_NAME, COUNT(f.FCLT_ORGANIZATION_KEY) AS organization_count,
            MIN(f.ORGANIZATION_NUMBER) AS min_organization_number
     FROM FCLT_ORGANIZATION f
     JOIN HR_ORG_UNIT h ON f.HR_DEPARTMENT_CODE_OLD = h.HR_DEPARTMENT_CODE_OLD
     WHERE f.ASSIGNABLE = 1
         AND h.HR_ORG_UNIT_LEVEL = 'DEPARTMENTS'
         AND f.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')
         AND f.ORGANIZATION_ID NOT IN ('138', '250')
     GROUP BY f.ORGANIZATION, h.HR_DEPARTMENT_NAME)
SELECT ic.ORGANIZATION, ic.HR_DEPARTMENT_NAME, ic.organization_count, ic.min_organization_number
FROM inner_cte ic
JOIN HR_ORG_UNIT h2 ON ic.HR_DEPARTMENT_NAME = h2.HR_DEPARTMENT_NAME
WHERE h2.ORG_HIER_TOP_LEVEL_NAME = 'Provost Area';
```

### Tables

`FCLT_ORGANIZATION`, `HR_ORG_UNIT`

### Column mapping

| Phrase | Columns |
|---|---|
| organization | `FCLT_ORGANIZATION.ORGANIZATION` |
| HR department | `HR_ORG_UNIT.HR_DEPARTMENT_NAME` |
| assignable | `FCLT_ORGANIZATION.ASSIGNABLE` |
| HR organization unit level | `HR_ORG_UNIT.HR_ORG_UNIT_LEVEL` |
| organization is not 'Cambridge-MIT Institute' | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| organization is in the 'Provost Area' top-level HR hierarchy | `HR_ORG_UNIT.ORG_HIER_TOP_LEVEL_NAME` |
| number of organizations | `FCLT_ORGANIZATION.FCLT_ORGANIZATION_KEY` |
| minimum organization number | `FCLT_ORGANIZATION.ORGANIZATION_NUMBER` |
| organization IDs | `FCLT_ORGANIZATION.ORGANIZATION_ID` |

### Join keys

- `FCLT_ORGANIZATION.HR_DEPARTMENT_CODE_OLD` = `HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD`

### Domain knowledge

- "except Cambridge-MIT Institute" is predicated by "TABLE.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')"
- "exclude organizations '138' and '250'" is predicated by "TABLE.ORGANIZATION_ID NOT IN ('138', '250')"
- "Cambridge-MIT Institute" is abbreviated as "CAMBRIDGE-MIT INST" in organization names

### Sub-questions

#### 1.

> For each organization and its corresponding HR department where the organization is assignable, the HR organization unit level is 'DEPARTMENTS', and the organization is not 'Cambridge-MIT Institute',  
> provide the number of organizations and the minimum organization number,  
> but exclude organizations with IDs '138' and '250'.

```sql
SELECT f.ORGANIZATION, h.HR_DEPARTMENT_NAME, COUNT(f.FCLT_ORGANIZATION_KEY) AS organization_count,
       MIN(f.ORGANIZATION_NUMBER) AS min_organization_number
FROM FCLT_ORGANIZATION f
JOIN HR_ORG_UNIT h ON f.HR_DEPARTMENT_CODE_OLD = h.HR_DEPARTMENT_CODE_OLD
WHERE f.ASSIGNABLE = 1
    AND h.HR_ORG_UNIT_LEVEL = 'DEPARTMENTS'
    AND f.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')
    AND f.ORGANIZATION_ID NOT IN ('138', '250')
GROUP BY f.ORGANIZATION, h.HR_DEPARTMENT_NAME;
```

---

## dw_194

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> provide the academic year description, the variance and standard deviation (using STDDEV only and never STDDEV_POP) of the total units of subjects offered in that year (considering only subjects with more than zero total units and offered by the Mathematics department), and also include the average number of enrolled students in those subjects for each year.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, VARIANCE(ss.TOTAL_UNITS) AS variance_total_units,
            STDDEV(ss.TOTAL_UNITS) AS stddev_total_units
     FROM SUBJECT_SUMMARY ss
     JOIN ACADEMIC_TERMS_ALL ata ON ss.TERM_CODE = ata.TERM_CODE
     WHERE ss.DEPARTMENT_NAME = 'Mathematics'
         AND ss.TOTAL_UNITS > 0
     GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC)
SELECT ic.ACADEMIC_YEAR, ic.ACADEMIC_YEAR_DESC, ic.variance_total_units, ic.stddev_total_units,
       AVG(ss.SUBJECT_ENROLLMENT_NUMBER) AS avg_enrollment
FROM inner_cte ic
JOIN ACADEMIC_TERMS_ALL ata ON ic.ACADEMIC_YEAR = ata.ACADEMIC_YEAR
JOIN SUBJECT_SUMMARY ss ON ss.TERM_CODE = ata.TERM_CODE
WHERE ss.DEPARTMENT_NAME = 'Mathematics'
    AND ss.TOTAL_UNITS > 0
GROUP BY ic.ACADEMIC_YEAR, ic.ACADEMIC_YEAR_DESC, ic.variance_total_units, ic.stddev_total_units
ORDER BY ic.ACADEMIC_YEAR;
```

### Tables

`TIP_SUBJECT_OFFERED`, `ACADEMIC_TERMS_ALL`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| variance of total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| standard deviation of total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| subjects offered | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| Mathematics department | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| average number of enrolled students | `SUBJECT_SUMMARY.SUBJECT_ENROLLMENT_NUMBER` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year, give the academic year description and both the variance and standard deviation of the total units of subjects offered in that year,  
> considering only subjects with more than zero total units and offered by the Mathematics department (Course 18).

```sql
SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, VARIANCE(ss.TOTAL_UNITS) AS variance_total_units,
       STDDEV(ss.TOTAL_UNITS) AS stddev_total_units
FROM SUBJECT_SUMMARY ss
JOIN ACADEMIC_TERMS_ALL ata ON ss.TERM_CODE = ata.TERM_CODE
WHERE ss.DEPARTMENT_NAME = 'Mathematics'
    AND ss.TOTAL_UNITS > 0
GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC
ORDER BY ata.ACADEMIC_YEAR ;
```

---

## dw_195

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each building,  
> what is the building name and the standard deviation (using STDDEV only and never STDDEV_POP) of the assignable area across its historical records,  
> considering only buildings with more than 3 historical records,  
> where the building type is 'ACADEMIC',  
> and excluding the Brown Building,  
> and only include those buildings where the standard deviation (using STDDEV only and never STDDEV_POP) of assignable area is greater than the average standard deviation (using STDDEV only and never STDDEV_POP) across all such buildings?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT FCLT_BUILDING.BUILDING_NAME, STDDEV(FCLT_BUILDING_HIST.ASSIGNABLE_AREA) AS assignable_area_stddev
     FROM FCLT_BUILDING
     JOIN FCLT_BUILDING_HIST ON FCLT_BUILDING.COST_CENTER_CODE = FCLT_BUILDING_HIST.COST_CENTER_CODE
     WHERE FCLT_BUILDING.BUILDING_TYPE = 'ACADEMIC'
         AND FCLT_BUILDING.BUILDING_NAME <> 'BROWN BUILDING'
     GROUP BY FCLT_BUILDING.BUILDING_NAME
     HAVING COUNT(*) > 3)
SELECT BUILDING_NAME, assignable_area_stddev
FROM inner_cte
WHERE assignable_area_stddev >
        (SELECT AVG(assignable_area_stddev)
         FROM inner_cte)
ORDER BY assignable_area_stddev DESC;
```

### Tables

`FCLT_BUILDING`, `FCLT_BUILDING_HIST`

### Column mapping

| Phrase | Columns |
|---|---|
| building name | `FCLT_BUILDING.BUILDING_NAME` |
| standard deviation of the assignable area | `FCLT_BUILDING_HIST.ASSIGNABLE_AREA` |
| historical records | `FCLT_BUILDING_HIST.ASSIGNABLE_AREA` |
| building type | `FCLT_BUILDING.BUILDING_TYPE` |
| Brown Building | `FCLT_BUILDING.BUILDING_NAME` |

### Join keys

- `FCLT_BUILDING.COST_CENTER_CODE` = `FCLT_BUILDING_HIST.COST_CENTER_CODE`

### Domain knowledge

- "Brown" is predicated by "TABLE.BUILDING_NAME = 'BROWN BUILDING'"
- "Brown Building" is predicated by "TABLE.BUILDING_KEY = 39"

### Sub-questions

#### 1.

> For each building,  
> what is the building name and the standard deviation of the assignable area across its historical records,  
> considering only buildings with more than 3 historical records,  
> where the building type is 'ACADEMIC',  
> and excluding the Brown Building?

```sql
SELECT FCLT_BUILDING.BUILDING_NAME, STDDEV(FCLT_BUILDING_HIST.ASSIGNABLE_AREA) AS assignable_area_stddev
FROM FCLT_BUILDING
JOIN FCLT_BUILDING_HIST ON FCLT_BUILDING.COST_CENTER_CODE = FCLT_BUILDING_HIST.COST_CENTER_CODE
WHERE FCLT_BUILDING.BUILDING_TYPE = 'ACADEMIC'
    AND FCLT_BUILDING.BUILDING_NAME <> 'BROWN BUILDING'
GROUP BY FCLT_BUILDING.BUILDING_NAME
HAVING COUNT(*) > 3
ORDER BY assignable_area_stddev DESC;
```

---

## dw_196

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each organization that belongs to departments under the 'Provost Area' in the department hierarchy (excluding organizations '138' and '250' and only including assignable organizations),  
> provide the organization ID, organization name, the minimum organization level among all such organizations, and the total number of assignable organizations in this group.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT MIN(f.ORGANIZATION_LEVEL) AS min_org_level, SUM(f.ASSIGNABLE) AS total_assignable
     FROM MASTER_DEPT_HIERARCHY m
     JOIN HR_ORG_UNIT h ON m.DLC_KEY = h.DLC_KEY
     JOIN FCLT_ORGANIZATION f ON h.DLC_KEY = f.DLC_KEY
     WHERE m.MASTER_DEPT_HIER_LEVEL_2_NAME = 'Provost Area'
         AND f.ASSIGNABLE = 1
         AND f.ORGANIZATION_ID NOT IN ('138', '250'))
SELECT f.ORGANIZATION_ID, f.ORGANIZATION_NAME, cte.min_org_level, cte.total_assignable
FROM MASTER_DEPT_HIERARCHY m
JOIN HR_ORG_UNIT h ON m.DLC_KEY = h.DLC_KEY
JOIN FCLT_ORGANIZATION f ON h.DLC_KEY = f.DLC_KEY
JOIN inner_cte cte ON 1=1
WHERE m.MASTER_DEPT_HIER_LEVEL_2_NAME = 'Provost Area'
    AND f.ASSIGNABLE = 1
    AND f.ORGANIZATION_ID NOT IN ('138', '250');
```

### Tables

`MASTER_DEPT_HIERARCHY`, `HR_ORG_UNIT`, `FCLT_ORGANIZATION`

### Column mapping

| Phrase | Columns |
|---|---|
| organization ID | `FCLT_ORGANIZATION.ORGANIZATION_ID` |
| organization name | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| minimum organization level | `FCLT_ORGANIZATION.ORGANIZATION_LEVEL` |
| total number of assignable organizations | `FCLT_ORGANIZATION.ASSIGNABLE` |
| departments under the 'Provost Area' | `MASTER_DEPT_HIERARCHY.MASTER_DEPT_HIER_LEVEL_2_NAME` |
| assignable organizations | `FCLT_ORGANIZATION.ASSIGNABLE` |
| excluding organizations '138' and '250' | `FCLT_ORGANIZATION.ORGANIZATION_ID` |

### Join keys

- `HR_ORG_UNIT.DLC_KEY` = `MASTER_DEPT_HIERARCHY.DLC_KEY`
- `FCLT_ORGANIZATION.DLC_KEY` = `HR_ORG_UNIT.DLC_KEY`

### Domain knowledge

- "assignable" is predicated by "TABLE.ASSIGNABLE = 1"
- "exclude organizations '138' and '250'" is predicated by "TABLE.ORGANIZATION_ID NOT IN ('138', '250')"

### Sub-questions

#### 1.

> What is the minimum organization level and the total number of assignable organizations for organizations that belong to departments under the 'Provost Area' in the department hierarchy,  
> excluding organizations '138' and '250',  
> and only including organizations that are assignable?

```sql
SELECT MIN(f.ORGANIZATION_LEVEL) AS min_org_level, SUM(f.ASSIGNABLE) AS total_assignable
FROM MASTER_DEPT_HIERARCHY m
JOIN HR_ORG_UNIT h ON m.DLC_KEY = h.DLC_KEY
JOIN FCLT_ORGANIZATION f ON h.DLC_KEY = f.DLC_KEY
WHERE m.MASTER_DEPT_HIER_LEVEL_2_NAME = 'Provost Area'
    AND f.ASSIGNABLE = 1
    AND f.ORGANIZATION_ID NOT IN ('138', '250')
```

---

## dw_197

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> list the top 5 degree-granting departments (excluding Political Science, Course 17) by the number of subjects they offered in the 2022 academic year, showing the school name, department name, and subject count.  
> Also,  
> for each school, include a grand total of subjects offered by all its degree-granting departments (excluding Political Science) in 2022, with the department name as null and the total subject count.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT SIS_DEPARTMENT.DEPARTMENT_NAME, SIS_DEPARTMENT.SCHOOL_NAME,
            COUNT(COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID) AS subject_count
     FROM SIS_DEPARTMENT
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ON SIS_DEPARTMENT.DEPARTMENT_CODE = COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE
     WHERE COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR = 2022
         AND SIS_DEPARTMENT.IS_DEGREE_GRANTING = 'Y'
         AND SIS_DEPARTMENT.DEPARTMENT_CODE <> '17'
     GROUP BY SIS_DEPARTMENT.DEPARTMENT_NAME, SIS_DEPARTMENT.SCHOOL_NAME)
SELECT SCHOOL_NAME, DEPARTMENT_NAME, subject_count
FROM
    (SELECT SCHOOL_NAME, DEPARTMENT_NAME, subject_count,
            ROW_NUMBER() OVER (PARTITION BY SCHOOL_NAME
                               ORDER BY subject_count DESC) AS rn
     FROM inner_cte) ranked
WHERE rn <= 5
UNION ALL
SELECT SCHOOL_NAME, NULL AS DEPARTMENT_NAME, SUM(subject_count) AS subject_count
FROM inner_cte
GROUP BY SCHOOL_NAME
ORDER BY SCHOOL_NAME, DEPARTMENT_NAME
```

### Tables

`SIS_DEPARTMENT`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `SIS_DEPARTMENT.SCHOOL_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| degree-granting departments | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| subjects offered | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| subject count | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| 2022 academic year | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| Political Science, Course 17 | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| top 5 | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| grand total | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_CODE = '17'"

### Sub-questions

#### 1.

> List the top 10 departments by the number of subjects offered in the 2022 academic year, showing each department's name and the count of subjects,  
> but exclude the Political Science department (Course 17) from the results and only include departments that grant degrees.

```sql
SELECT SIS_DEPARTMENT.DEPARTMENT_NAME, COUNT(COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID) AS subject_count
FROM SIS_DEPARTMENT
JOIN COURSE_CATALOG_SUBJECT_OFFERED ON SIS_DEPARTMENT.DEPARTMENT_CODE = COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE
WHERE COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR = 2022
    AND SIS_DEPARTMENT.IS_DEGREE_GRANTING = 'Y'
    AND SIS_DEPARTMENT.DEPARTMENT_CODE <> '17'
GROUP BY SIS_DEPARTMENT.DEPARTMENT_NAME
ORDER BY subject_count DESC
LIMIT 10;
```

---

## dw_198

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year after 2000,  
> what is the academic year description,  
> and what are the highest and lowest total units of subjects offered in that year by the Mathematics department (Course 18),  
> considering only subjects with more than 0 total units?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, ss.TOTAL_UNITS
     FROM SUBJECT_SUMMARY ss
     JOIN ACADEMIC_TERMS AT ON ss.TERM_CODE = at.TERM_CODE
     WHERE ss.DEPARTMENT_NAME = 'Mathematics'
         AND ss.TOTAL_UNITS > 0
         AND at.ACADEMIC_YEAR > 2000)
SELECT ACADEMIC_YEAR, ACADEMIC_YEAR_DESC, MAX(TOTAL_UNITS) AS max_total_units, MIN(TOTAL_UNITS) AS min_total_units
FROM inner_cte
GROUP BY ACADEMIC_YEAR, ACADEMIC_YEAR_DESC
ORDER BY ACADEMIC_YEAR;
```

### Tables

`TIP_SUBJECT_OFFERED`, `ACADEMIC_TERMS`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| highest total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| lowest total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| Mathematics department (Course 18) | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| subjects with more than 0 total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year after 2000,  
> what is the academic year description,  
> and what are the variance and standard deviation of the total units of subjects offered in that year,  
> considering only subjects with more than 0 total units, that are offered by the Mathematics department (Course 18)?

```sql
SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, VARIANCE(ss.TOTAL_UNITS) AS total_units_variance,
       STDDEV(ss.TOTAL_UNITS) AS total_units_stddev
FROM SUBJECT_SUMMARY ss
JOIN ACADEMIC_TERMS AT ON ss.TERM_CODE = at.TERM_CODE
WHERE ss.DEPARTMENT_NAME = 'Mathematics'
    AND ss.TOTAL_UNITS > 0
    AND at.ACADEMIC_YEAR > 2000
GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC
ORDER BY at.ACADEMIC_YEAR
```

---

## dw_199

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department offering a course,  
> what is the department name, the geometric mean of the total units for courses that have at least one enrolled student, a non-null ISBN in their course materials, and are offered by either the Chemistry or Biology department, and whether the geometric mean is at least 10% higher than the overall average geometric mean (label as 'HIGH_GEOMEAN'), at least 10% lower (label as 'LOW_GEOMEAN'), or otherwise 'AVERAGE'?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT tso.OFFER_DEPT_NAME, EXP(AVG(LN(sos.TOTAL_UNITS))) AS geometric_mean_total_units
     FROM TIP_SUBJECT_OFFERED tso
     JOIN TIP_DETAIL td ON tso.SUBJECT_ID = td.SUBJECT_ID
     JOIN SUBJECT_OFFERED_SUMMARY sos ON td.SUBJECT_ID = sos.SUBJECT_ID
     WHERE tso.NUM_ENROLLED_STUDENTS > 0
         AND td.ISBN IS NOT NULL
         AND tso.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')
     GROUP BY tso.OFFER_DEPT_NAME)
SELECT inner_cte.OFFER_DEPT_NAME, inner_cte.geometric_mean_total_units, overall.avg_geomean,
       CASE
           WHEN inner_cte.geometric_mean_total_units > overall.avg_geomean * 1.1 THEN 'HIGH_GEOMEAN'
           WHEN inner_cte.geometric_mean_total_units < overall.avg_geomean * 0.9 THEN 'LOW_GEOMEAN' ELSE 'AVERAGE'
       END AS geomean_category
FROM inner_cte
CROSS JOIN
    (SELECT AVG(geometric_mean_total_units) AS avg_geomean
     FROM inner_cte) overall
ORDER BY inner_cte.geometric_mean_total_units DESC;
```

### Tables

`TIP_SUBJECT_OFFERED`, `TIP_DETAIL`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department offering a course | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| department name | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| geometric mean of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| enrolled student | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| non-null ISBN in their course materials | `TIP_DETAIL.ISBN` |
| Chemistry or Biology department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |

### Join keys

- `TIP_DETAIL.SUBJECT_ID` = `TIP_SUBJECT_OFFERED.SUBJECT_ID`
- `SUBJECT_OFFERED_SUMMARY.SUBJECT_ID` = `TIP_DETAIL.SUBJECT_ID`

### Domain knowledge

- "biology and chemistry department" is predicated by "TABLE.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 7" is predicated by "TABLE.OFFER_DEPT_NAME = 'Biology'"

### Sub-questions

#### 1.

> For each department offering a course,  
> what is the department name and the geometric mean of the total units for courses that have at least one enrolled student, a non-null ISBN in their course materials, and are offered by either the Chemistry or Biology department?

```sql
SELECT tso.OFFER_DEPT_NAME, EXP(AVG(LN(sos.TOTAL_UNITS))) AS geometric_mean_total_units
FROM TIP_SUBJECT_OFFERED tso
JOIN TIP_DETAIL td ON tso.SUBJECT_ID = td.SUBJECT_ID
JOIN SUBJECT_OFFERED_SUMMARY sos ON td.SUBJECT_ID = sos.SUBJECT_ID
WHERE tso.NUM_ENROLLED_STUDENTS > 0
    AND td.ISBN IS NOT NULL
    AND tso.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')
GROUP BY tso.OFFER_DEPT_NAME
ORDER BY geometric_mean_total_units DESC;
```

---

## dw_200

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding the Biology department),  
> provide the department name, the average and variance of the number of enrolled students in the subjects offered by that department,  
> and only include those departments where the average number of enrolled students is greater than the overall average number of enrolled students across all subjects.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrolled_students,
            VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS var_enrolled_students
     FROM SIS_DEPARTMENT sd
     JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '7'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT DEPARTMENT_NAME, avg_enrolled_students, var_enrolled_students
FROM inner_cte
WHERE avg_enrolled_students >
        (SELECT AVG(NUM_ENROLLED_STUDENTS)
         FROM TIP_SUBJECT_OFFERED);
```

### Tables

`SIS_DEPARTMENT`, `TIP_SUBJECT_OFFERED`, `STUDENT_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Biology department | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subjects offered by that department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE` |
| average of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| variance of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `STUDENT_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Biology" is predicated by "TABLE.DEPARTMENT_CODE = '7'"

### Sub-questions

#### 1.

> For each department,  
> provide the department name and calculate the average and variance of the number of enrolled students in the subjects offered by that department,  
> but only include departments that are degree-granting and exclude the Biology department (Course 7).

```sql
SELECT sd.DEPARTMENT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrolled_students,
       VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS var_enrolled_students
FROM SIS_DEPARTMENT sd
JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_CODE <> '7'
GROUP BY sd.DEPARTMENT_NAME
```

---

## dw_201

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department and school,  
> provide the department name, school name, the range and variance of the total units for subjects offered by that department in the academic year 2022,  
> but only include departments that are degree-granting and exclude the Political Science department.  
> Also, include the department phone number.  
> Sort the results by school name and department name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT SCD.DEPARTMENT_NAME, MAX(CCSO.TOTAL_UNITS) - MIN(CCSO.TOTAL_UNITS) AS units_range,
            VARIANCE(CCSO.TOTAL_UNITS) AS units_variance
     FROM SIS_COURSE_DESCRIPTION SCD
     JOIN COURSE_CATALOG_SUBJECT_OFFERED CCSO ON SCD.COURSE = CCSO.SUBJECT_CODE
     WHERE CCSO.ACADEMIC_YEAR = 2022
         AND SCD.IS_DEGREE_GRANTING = 'Y'
         AND SCD.DEPARTMENT_NAME != 'Political Science'
     GROUP BY SCD.DEPARTMENT_NAME)
SELECT ic.DEPARTMENT_NAME, sd.SCHOOL_NAME, ic.units_range, ic.units_variance, ad.DEPARTMENT_PHONE_NUMBER
FROM inner_cte ic
LEFT JOIN SIS_COURSE_DESCRIPTION scd ON ic.DEPARTMENT_NAME = scd.DEPARTMENT_NAME
LEFT JOIN SIS_DEPARTMENT sd ON scd.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
LEFT JOIN SIS_ADMIN_DEPARTMENT ad ON sd.DEPARTMENT_CODE = ad.SIS_ADMIN_DEPARTMENT_CODE
GROUP BY ic.DEPARTMENT_NAME, sd.SCHOOL_NAME, ic.units_range, ic.units_variance, ad.DEPARTMENT_PHONE_NUMBER
ORDER BY sd.SCHOOL_NAME, ic.DEPARTMENT_NAME;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| department name | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| range of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| variance of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects offered | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` |
| academic year 2022 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| degree-granting | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| Political Science | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| department phone number | `SIS_ADMIN_DEPARTMENT.DEPARTMENT_PHONE_NUMBER` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` = `SIS_COURSE_DESCRIPTION.COURSE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the range and variance of the total units for subjects offered by that department in the academic year 2022,  
> but only include departments that are degree-granting and exclude the Political Science department.

```sql
SELECT SCD.DEPARTMENT_NAME, MAX(CCSO.TOTAL_UNITS) - MIN(CCSO.TOTAL_UNITS) AS units_range,
       VARIANCE(CCSO.TOTAL_UNITS) AS units_variance
FROM SIS_COURSE_DESCRIPTION SCD
JOIN COURSE_CATALOG_SUBJECT_OFFERED CCSO ON SCD.COURSE = CCSO.SUBJECT_CODE
WHERE CCSO.ACADEMIC_YEAR = 2022
    AND SCD.IS_DEGREE_GRANTING = 'Y'
    AND SCD.DEPARTMENT_NAME != 'Political Science'
GROUP BY SCD.DEPARTMENT_NAME
ORDER BY units_range DESC;
```

---

## dw_202

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department in the School of Engineering,  
> what is the highest student office phone number, the full name of the student with that phone number, and the department's full name and budget code,  
> considering only departments that grant degrees,  
> where the highest office phone number is greater than 1000000000,  
> and excluding the Political Science department (Course 17)?  
> Do not repeat the department name if it is the same as the previous row.  
> Sort the table by department name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, MAX(msd.OFFICE_PHONE) AS MAX_OFFICE_PHONE
     FROM SIS_DEPARTMENT sd
     JOIN MIT_STUDENT_DIRECTORY msd ON sd.DEPARTMENT_CODE = msd.DEPARTMENT
     WHERE sd.SCHOOL_NAME = 'Engineering'
         AND sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '17'
         AND msd.OFFICE_PHONE > 1000000000
     GROUP BY sd.DEPARTMENT_NAME)
SELECT CASE
           WHEN LAG(inner_cte.DEPARTMENT_NAME) OVER (
                                                     ORDER BY inner_cte.DEPARTMENT_NAME) = inner_cte.DEPARTMENT_NAME THEN NULL ELSE inner_cte.DEPARTMENT_NAME
       END AS department_name, inner_cte.MAX_OFFICE_PHONE, msd.FULL_NAME, sd.DEPARTMENT_FULL_NAME, sd.DEPT_BUDGET_CODE
FROM inner_cte
JOIN SIS_DEPARTMENT sd ON inner_cte.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
JOIN MIT_STUDENT_DIRECTORY msd ON sd.DEPARTMENT_CODE = msd.DEPARTMENT
AND msd.OFFICE_PHONE = inner_cte.MAX_OFFICE_PHONE
ORDER BY inner_cte.DEPARTMENT_NAME;
```

### Tables

`SIS_DEPARTMENT`, `MIT_STUDENT_DIRECTORY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| School of Engineering | `SIS_DEPARTMENT.SCHOOL_NAME` |
| highest student office phone number | `MIT_STUDENT_DIRECTORY.OFFICE_PHONE` |
| student full name | `MIT_STUDENT_DIRECTORY.FULL_NAME` |
| department full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| department budget code | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| departments that grant degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| excluding Political Science department (Course 17) | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| office phone number greater than 1000000000 | `MIT_STUDENT_DIRECTORY.OFFICE_PHONE` |

### Join keys

- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Course 17" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Political Science" is predicated by "TABLE.DEPARTMENT_CODE = '17'"

### Sub-questions

#### 1.

> For each department in the School of Engineering,  
> what is the highest student office phone number and the full name of the student with that phone number,  
> considering only departments that grant degrees,  
> where the highest office phone number is greater than 1000000000,  
> and excluding the Political Science department (Course 17)?

```sql
WITH MaxPhones AS
    (SELECT sd.DEPARTMENT_NAME, MAX(msd.OFFICE_PHONE) AS MAX_OFFICE_PHONE
     FROM SIS_DEPARTMENT sd
     JOIN MIT_STUDENT_DIRECTORY msd ON sd.DEPARTMENT_CODE = msd.DEPARTMENT
     WHERE sd.SCHOOL_NAME = 'Engineering'
         AND sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '17'
         AND msd.OFFICE_PHONE > 1000000000
     GROUP BY sd.DEPARTMENT_NAME)
SELECT mp.DEPARTMENT_NAME, mp.MAX_OFFICE_PHONE, msd.FULL_NAME
FROM MaxPhones mp
JOIN SIS_DEPARTMENT sd ON mp.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
JOIN MIT_STUDENT_DIRECTORY msd ON sd.DEPARTMENT_CODE = msd.DEPARTMENT
AND msd.OFFICE_PHONE = mp.MAX_OFFICE_PHONE
ORDER BY mp.DEPARTMENT_NAME;
```

---

## dw_203

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each building in Cambridge, MA,  
> show the building key, building name, building type, the number of historical records, the total assignable area across all historical records, and the average number of rooms per historical record,  
> considering only buildings with more than 1 room, with a non-null building name, and that are academic buildings.  
> Additionally, only include buildings that are not the Stata building (building key 32).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT b.FCLT_BUILDING_KEY, b.BUILDING_NAME, b.BUILDING_TYPE, COUNT(h.FCLT_BUILDING_HIST_KEY) AS hist_record_count,
            SUM(h.ASSIGNABLE_AREA) AS total_assignable_area
     FROM FCLT_BUILDING_ADDRESS a
     JOIN FCLT_BUILDING b ON a.FCLT_BUILDING_KEY = b.FCLT_BUILDING_KEY
     JOIN FCLT_BUILDING_HIST h ON b.FCLT_BUILDING_KEY = h.FCLT_BUILDING_KEY
     WHERE a.CITY = 'CAMBRIDGE'
         AND a.STATE = 'MA'
         AND b.NUM_OF_ROOMS > 1
         AND b.BUILDING_NAME IS NOT NULL
         AND b.BUILDING_TYPE = 'ACADEMIC'
         AND b.FCLT_BUILDING_KEY <> 32
     GROUP BY b.FCLT_BUILDING_KEY, b.BUILDING_NAME, b.BUILDING_TYPE)
SELECT ic.FCLT_BUILDING_KEY, ic.BUILDING_NAME, ic.BUILDING_TYPE, ic.hist_record_count, ic.total_assignable_area,
       AVG(h.NUM_OF_ROOMS) AS avg_hist_num_of_rooms
FROM inner_cte ic
JOIN FCLT_BUILDING_HIST h ON ic.FCLT_BUILDING_KEY = h.FCLT_BUILDING_KEY
GROUP BY ic.FCLT_BUILDING_KEY, ic.BUILDING_NAME, ic.BUILDING_TYPE, ic.hist_record_count, ic.total_assignable_area;
```

### Tables

`FCLT_BUILDING_ADDRESS`, `FCLT_BUILDING`, `FCLT_BUILDING_HIST`

### Column mapping

| Phrase | Columns |
|---|---|
| building in Cambridge, MA | `FCLT_BUILDING_ADDRESS.CITY`<br>`FCLT_BUILDING_ADDRESS.STATE` |
| building key | `FCLT_BUILDING.FCLT_BUILDING_KEY` |
| building name | `FCLT_BUILDING.BUILDING_NAME` |
| building type | `FCLT_BUILDING.BUILDING_TYPE` |
| number of historical records | `FCLT_BUILDING_HIST.FCLT_BUILDING_HIST_KEY` |
| total assignable area | `FCLT_BUILDING_HIST.ASSIGNABLE_AREA` |
| average number of rooms per historical record | `FCLT_BUILDING_HIST.NUM_OF_ROOMS` |
| more than 1 room | `FCLT_BUILDING.NUM_OF_ROOMS` |
| non-null building name | `FCLT_BUILDING.BUILDING_NAME` |
| academic buildings | `FCLT_BUILDING.BUILDING_TYPE` |
| not the Stata building (building key 32) | `FCLT_BUILDING.FCLT_BUILDING_KEY` |

### Join keys

- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_BUILDING_ADDRESS.FCLT_BUILDING_KEY`
- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_BUILDING_HIST.FCLT_BUILDING_KEY`

### Domain knowledge

- "academic building" is predicated by "TABLE.BUILDING_TYPE = 'ACADEMIC'"
- "Stata building" is predicated by "TABLE.BUILDING_KEY = '32'

### Sub-questions

#### 1.

> For each building in Cambridge, MA,  
> show the building key, building name, building type, the number of historical records, and the total assignable area across all historical records,  
> considering only buildings with more than 1 room, with a non-null building name, and that are academic buildings.  
> Additionally, only include buildings that are not the Stata building (building key 32).

```sql
SELECT b.FCLT_BUILDING_KEY, b.BUILDING_NAME, b.BUILDING_TYPE, COUNT(h.FCLT_BUILDING_HIST_KEY) AS hist_record_count,
       SUM(h.ASSIGNABLE_AREA) AS total_assignable_area
FROM FCLT_BUILDING_ADDRESS a
JOIN FCLT_BUILDING b ON a.FCLT_BUILDING_KEY = b.FCLT_BUILDING_KEY
JOIN FCLT_BUILDING_HIST h ON b.FCLT_BUILDING_KEY = h.FCLT_BUILDING_KEY
WHERE a.CITY = 'CAMBRIDGE'
    AND a.STATE = 'MA'
    AND b.NUM_OF_ROOMS > 1
    AND b.BUILDING_NAME IS NOT NULL
    AND b.BUILDING_TYPE = 'ACADEMIC'
    AND b.FCLT_BUILDING_KEY <> 32
GROUP BY b.FCLT_BUILDING_KEY, b.BUILDING_NAME, b.BUILDING_TYPE;
```

---

## dw_204

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each organization,  
> what is the geometric mean of the old department codes for all associated HR organization units where the old department code is greater than zero,  
> excluding organizations '138' and '250',  
> and only for organizations that are not 'CAMBRIDGE-MIT INST'?  
> Also, for each result, show the corresponding HR organization unit title.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT FCLT_ORGANIZATION.ORGANIZATION_NAME, EXP(AVG(LN(HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD))) AS geometric_mean,
            HR_ORG_UNIT.HR_ORG_UNIT_ID
     FROM FCLT_ORGANIZATION
     JOIN HR_ORG_UNIT ON FCLT_ORGANIZATION.HR_ORG_UNIT_ID = HR_ORG_UNIT.HR_ORG_UNIT_ID
     WHERE HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD > 0
         AND FCLT_ORGANIZATION.ORGANIZATION_ID NOT IN ('138', '250')
         AND FCLT_ORGANIZATION.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')
     GROUP BY FCLT_ORGANIZATION.ORGANIZATION_NAME, HR_ORG_UNIT.HR_ORG_UNIT_ID)
SELECT inner_cte.ORGANIZATION_NAME, inner_cte.geometric_mean, HR_ORG_UNIT.HR_ORG_UNIT_TITLE
FROM inner_cte
JOIN HR_ORG_UNIT ON inner_cte.HR_ORG_UNIT_ID = HR_ORG_UNIT.HR_ORG_UNIT_ID
ORDER BY inner_cte.geometric_mean DESC;
```

### Tables

`FCLT_ORGANIZATION`, `HR_ORG_UNIT`

### Column mapping

| Phrase | Columns |
|---|---|
| organization | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| geometric mean of the old department codes | `HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD` |
| old department code greater than zero | `HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD` |
| excluding organizations '138' and '250' | `FCLT_ORGANIZATION.ORGANIZATION_ID` |
| organizations that are not 'CAMBRIDGE-MIT INST' | `FCLT_ORGANIZATION.ORGANIZATION_NAME` |
| HR organization unit title | `HR_ORG_UNIT.HR_ORG_UNIT_TITLE` |

### Join keys

- `FCLT_ORGANIZATION.HR_ORG_UNIT_ID` = `HR_ORG_UNIT.HR_ORG_UNIT_ID`

### Domain knowledge

- "exclude organizations '138' and '250'" is predicated by "TABLE.ORGANIZATION_ID NOT IN ('138', '250')"
- "except Cambridge-MIT Institute" is predicated by "TABLE.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')"

### Sub-questions

#### 1.

> For each organization,  
> what is the geometric mean of the old department codes for all associated HR organization units where the old department code is greater than zero,  
> excluding organizations '138' and '250',  
> and only for organizations that are not 'CAMBRIDGE-MIT INST'?  
> Show the organization name and the geometric mean.

```sql
SELECT FCLT_ORGANIZATION.ORGANIZATION_NAME, EXP(AVG(LN(HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD))) AS geometric_mean
FROM FCLT_ORGANIZATION
JOIN HR_ORG_UNIT ON FCLT_ORGANIZATION.HR_ORG_UNIT_ID = HR_ORG_UNIT.HR_ORG_UNIT_ID
WHERE HR_ORG_UNIT.HR_DEPARTMENT_CODE_OLD > 0
    AND FCLT_ORGANIZATION.ORGANIZATION_ID NOT IN ('138', '250')
    AND FCLT_ORGANIZATION.ORGANIZATION_NAME NOT IN ('CAMBRIDGE-MIT INST')
GROUP BY FCLT_ORGANIZATION.ORGANIZATION_NAME
ORDER BY geometric_mean DESC;
```

---

## dw_205

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each subject code where the department is degree-granting and the department is Mathematics,  
> show the subject code, subject code description, department name, the running sum of department budget codes within each school (ordered by department code), and whether the department's budget code is above average, below average, or average compared to other Mathematics departments in the same school.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ssc.SUBJECT_CODE, ssc.SUBJECT_CODE_DESC, sd.DEPARTMENT_NAME, sd.DEPARTMENT_CODE, sd.SCHOOL_CODE,
            sd.DEPT_BUDGET_CODE,
            SUM(sd.DEPT_BUDGET_CODE) OVER (PARTITION BY sd.SCHOOL_CODE
                                           ORDER BY sd.DEPARTMENT_CODE ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_sum_dept_budget_code
     FROM SIS_SUBJECT_CODE ssc
     JOIN SIS_DEPARTMENT sd ON ssc.DEPARTMENT_CODE = sd.DEPARTMENT_CODE
     AND ssc.SCHOOL_CODE = sd.SCHOOL_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_NAME = 'Mathematics'),
     avg_budget AS
    (SELECT SCHOOL_CODE, AVG(DEPT_BUDGET_CODE) AS avg_budget_code
     FROM SIS_DEPARTMENT
     WHERE IS_DEGREE_GRANTING = 'Y'
         AND DEPARTMENT_NAME = 'Mathematics'
     GROUP BY SCHOOL_CODE)
SELECT i.SUBJECT_CODE, i.SUBJECT_CODE_DESC, i.DEPARTMENT_NAME, i.running_sum_dept_budget_code,
       CASE WHEN i.DEPT_BUDGET_CODE > a.avg_budget_code THEN 'ABOVE_AVERAGE' WHEN i.DEPT_BUDGET_CODE < a.avg_budget_code THEN 'BELOW_AVERAGE' ELSE 'AVERAGE'
       END AS budget_category
FROM inner_cte i
JOIN avg_budget a ON i.SCHOOL_CODE = a.SCHOOL_CODE
ORDER BY i.DEPARTMENT_CODE;
```

### Tables

`SIS_DEPARTMENT`, `SIS_SUBJECT_CODE`

### Column mapping

| Phrase | Columns |
|---|---|
| subject code | `SIS_SUBJECT_CODE.SUBJECT_CODE` |
| subject code description | `SIS_SUBJECT_CODE.SUBJECT_CODE_DESC` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| degree-granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Mathematics | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department budget codes | `SIS_DEPARTMENT.DEPT_BUDGET_CODE` |
| school | `SIS_DEPARTMENT.SCHOOL_CODE` |
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_DEPARTMENT.SCHOOL_CODE` = `SIS_SUBJECT_CODE.SCHOOL_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each subject code where the department is degree-granting and the department is Mathematics,  
> show the subject code, subject code description, department name, and the running sum of department budget codes within each school,  
> ordered by department code.

```sql
SELECT ssc.SUBJECT_CODE, ssc.SUBJECT_CODE_DESC, sd.DEPARTMENT_NAME,
       SUM(sd.DEPT_BUDGET_CODE) OVER (PARTITION BY sd.SCHOOL_CODE
                                      ORDER BY sd.DEPARTMENT_CODE ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_sum_dept_budget_code
FROM SIS_SUBJECT_CODE ssc
JOIN SIS_DEPARTMENT sd ON ssc.DEPARTMENT_CODE = sd.DEPARTMENT_CODE
AND ssc.SCHOOL_CODE = sd.SCHOOL_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
ORDER BY sd.DEPARTMENT_CODE;
```

---

## dw_206

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> provide the academic year description, the range and variance of the total units for subjects offered in terms that are marked as current in the term parameter table,  
> but only for subjects offered by the Mathematics department (Course 18).  
> Additionally,  
> for each academic year, indicate whether the maximum total units for a Mathematics subject in that year is at least 20% greater than the average total units for Mathematics subjects in that year ('HIGH_UNIT_YEAR'), at least 20% less than the average ('LOW_UNIT_YEAR'), or otherwise 'AVERAGE_UNIT_YEAR'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC,
            MAX(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) - MIN(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS units_range, VARIANCE(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS units_variance,
            MAX(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS max_units, AVG(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS avg_units
     FROM COURSE_CATALOG_SUBJECT_OFFERED
     JOIN ACADEMIC_TERMS ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
     JOIN ACADEMIC_TERM_PARAMETER ON ACADEMIC_TERMS.TERM_CODE = ACADEMIC_TERM_PARAMETER.TERM_CODE
     WHERE ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM = 'Y'
         AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC)
SELECT inner_cte.ACADEMIC_YEAR, inner_cte.ACADEMIC_YEAR_DESC, inner_cte.units_range, inner_cte.units_variance,
       CASE WHEN inner_cte.max_units > inner_cte.avg_units * 1.2 THEN 'HIGH_UNIT_YEAR' WHEN inner_cte.max_units < inner_cte.avg_units * 0.8 THEN 'LOW_UNIT_YEAR' ELSE 'AVERAGE_UNIT_YEAR'
       END AS unit_year_category
FROM inner_cte
ORDER BY inner_cte.units_range DESC;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS`, `ACADEMIC_TERM_PARAMETER`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| range of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| variance of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects offered in terms that are marked as current | `ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM`<br>`ACADEMIC_TERMS.TERM_CODE`<br>`COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| maximum total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| average total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `ACADEMIC_TERM_PARAMETER.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year, give the academic year description and calculate the range and variance of the total units for subjects offered in terms that are marked as current in the term parameter table,  
> but only for subjects offered by the Mathematics department (Course 18).

```sql
SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC,
       MAX(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) - MIN(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS units_range, VARIANCE(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS units_variance
FROM COURSE_CATALOG_SUBJECT_OFFERED
JOIN ACADEMIC_TERMS ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
JOIN ACADEMIC_TERM_PARAMETER ON ACADEMIC_TERMS.TERM_CODE = ACADEMIC_TERM_PARAMETER.TERM_CODE
WHERE ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM = 'Y'
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC
ORDER BY units_range DESC;
```

---

## dw_207

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> Among the top 5 subject titles with the highest variance in tip detail record counts (for subjects offered by the "Harvard Cross-Enrollment Prog" department, with total units greater than 0,  
> and excluding Chemistry),  
> show each subject's title, the variance of its tip detail record counts, the total number of units for the subject, and the department name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ss.SUBJECT_TITLE, VARIANCE(td.RECORD_COUNT) AS record_count_variance
     FROM TIP_DETAIL td
     JOIN SUBJECT_OFFERED so ON td.TERM_CODE = so.TERM_CODE
     JOIN SUBJECT_SUMMARY ss ON so.TERM_CODE = ss.TERM_CODE
     WHERE so.OFFER_DEPT_NAME = 'Harvard Cross-Enrollment Prog'
         AND ss.TOTAL_UNITS > 0
         AND so.OFFER_DEPT_NAME != 'Chemistry'
     GROUP BY ss.SUBJECT_TITLE
     ORDER BY record_count_variance DESC)
SELECT ic.SUBJECT_TITLE, ic.record_count_variance, ss.TOTAL_UNITS, ss.DEPARTMENT_NAME
FROM inner_cte ic
JOIN SUBJECT_SUMMARY ss ON ic.SUBJECT_TITLE = ss.SUBJECT_TITLE
ORDER BY ic.record_count_variance DESC
LIMIT 5;
```

### Tables

`TIP_DETAIL`, `SUBJECT_OFFERED`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| subject titles | `SUBJECT_SUMMARY.SUBJECT_TITLE` |
| variance of tip detail record counts | `TIP_DETAIL.RECORD_COUNT` |
| total number of units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| department name | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| Harvard Cross-Enrollment Prog | `SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| total units greater than 0 | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| excluding Chemistry | `SUBJECT_OFFERED.OFFER_DEPT_NAME` |

### Join keys

- `SUBJECT_OFFERED.TERM_CODE` = `TIP_DETAIL.TERM_CODE`
- `SUBJECT_OFFERED.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For each subject title,  
> what is the variance of the record count for tip details associated with that subject,  
> considering only subjects offered by the "Harvard Cross-Enrollment Prog" department, with a total number of units greater than 0,  
> and excluding subjects from the Chemistry department?

```sql
SELECT ss.SUBJECT_TITLE, VARIANCE(td.RECORD_COUNT) AS record_count_variance
FROM TIP_DETAIL td
JOIN SUBJECT_OFFERED so ON td.TERM_CODE = so.TERM_CODE
JOIN SUBJECT_SUMMARY ss ON so.TERM_CODE = ss.TERM_CODE
WHERE so.OFFER_DEPT_NAME = 'Harvard Cross-Enrollment Prog'
    AND ss.TOTAL_UNITS > 0
    AND so.OFFER_DEPT_NAME != 'Chemistry'
GROUP BY ss.SUBJECT_TITLE
ORDER BY record_count_variance DESC;
```

---

## dw_208

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> provide the academic year description, the range and variance of the total units for subjects offered in that year (considering only subjects that are offered in the fall term, are letter graded, and are in the Mathematics department), and include the department phone number for Mathematics.  
> Sort the results by units range in descending order.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC,
            MAX(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) - MIN(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS units_range, VARIANCE(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS units_variance
     FROM ACADEMIC_TERMS_ALL
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ON ACADEMIC_TERMS_ALL.TERM_CODE = COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE
     WHERE COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM = 'Y'
         AND COURSE_CATALOG_SUBJECT_OFFERED.GRADE_TYPE = 'L'
         AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC)
SELECT inner_cte.ACADEMIC_YEAR, inner_cte.ACADEMIC_YEAR_DESC, inner_cte.units_range, inner_cte.units_variance,
       ad.DEPARTMENT_PHONE_NUMBER AS department_phone
FROM inner_cte
LEFT JOIN SIS_DEPARTMENT sd ON sd.DEPARTMENT_NAME = 'Mathematics'
LEFT JOIN SIS_ADMIN_DEPARTMENT ad ON sd.DEPARTMENT_CODE = ad.SIS_ADMIN_DEPARTMENT_CODE
ORDER BY inner_cte.units_range DESC;
```

### Tables

`ACADEMIC_TERMS_ALL`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| range of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| variance of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects offered in that year | `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE` |
| offered in the fall term | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM` |
| letter graded | `COURSE_CATALOG_SUBJECT_OFFERED.GRADE_TYPE` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department phone number for Mathematics | `SIS_ADMIN_DEPARTMENT.DEPARTMENT_PHONE_NUMBER` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> provide the academic year description and calculate the range and variance of the total units for subjects offered in that year,  
> considering only subjects that are offered in the fall term, are letter graded, and are in the Mathematics department (Course 18).

```sql
SELECT ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC,
       MAX(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) - MIN(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS units_range, VARIANCE(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS units_variance
FROM ACADEMIC_TERMS_ALL
JOIN COURSE_CATALOG_SUBJECT_OFFERED ON ACADEMIC_TERMS_ALL.TERM_CODE = COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE
WHERE COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM = 'Y'
    AND COURSE_CATALOG_SUBJECT_OFFERED.GRADE_TYPE = 'L'
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ACADEMIC_TERMS_ALL.ACADEMIC_YEAR, ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC
ORDER BY units_range DESC;
```

---

## dw_209

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> Show the department names, subject codes, subject code descriptions, undergraduate level, the total number of undergraduate courses per department, and the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the number of enrolled students in undergraduate subjects,  
> considering only departments that are degree granting and only including the Mathematics department (Course 18).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrollment,
            VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrollment_variance, STDDEV(tso.NUM_ENROLLED_STUDENTS) AS enrollment_stddev
     FROM TIP_SUBJECT_OFFERED tso
     JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
     JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND scd.COURSE_LEVEL = 'U'
         AND sd.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT sd.DEPARTMENT_NAME, sc.SUBJECT_CODE, sc.SUBJECT_CODE_DESC, scd.COURSE_LEVEL AS undergraduate_level,
       Total_Courses.Total_Undergrad_Courses, inner_cte.avg_enrollment, inner_cte.enrollment_variance, inner_cte.enrollment_stddev
FROM SIS_DEPARTMENT sd
JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
JOIN SIS_SUBJECT_CODE sc ON scd.COURSE = sc.COURSE_NUMBER
JOIN
    (SELECT sd.DEPARTMENT_NAME, COUNT(DISTINCT scd.COURSE) AS Total_Undergrad_Courses
     FROM SIS_DEPARTMENT sd
     JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
     WHERE scd.COURSE_LEVEL = 'U'
         AND sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY sd.DEPARTMENT_NAME) AS Total_Courses ON sd.DEPARTMENT_NAME = Total_Courses.DEPARTMENT_NAME
JOIN inner_cte ON sd.DEPARTMENT_NAME = inner_cte.DEPARTMENT_NAME
WHERE scd.COURSE_LEVEL = 'U'
    AND sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
ORDER BY inner_cte.enrollment_variance DESC;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_COURSE_DESCRIPTION`

### Column mapping

| Phrase | Columns |
|---|---|
| department names | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| subject codes | `SIS_SUBJECT_CODE.SUBJECT_CODE` |
| subject code descriptions | `SIS_SUBJECT_CODE.SUBJECT_CODE_DESC` |
| undergraduate level | `SIS_COURSE_DESCRIPTION.COURSE_LEVEL` |
| total number of undergraduate courses per department | `SIS_COURSE_DESCRIPTION.COURSE_LEVEL`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING`<br>`SIS_COURSE_DESCRIPTION.COURSE` |
| average of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| variance of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| standard deviation of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| departments that are degree granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Mathematics department (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> what is the average, variance, and standard deviation of the number of enrolled students in undergraduate subjects offered by that department,  
> considering only departments that are degree granting and only including the Mathematics department (Course 18)?

```sql
SELECT sd.DEPARTMENT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrollment,
       VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrollment_variance, STDDEV(tso.NUM_ENROLLED_STUDENTS) AS enrollment_stddev
FROM TIP_SUBJECT_OFFERED tso
JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND scd.COURSE_LEVEL = 'U'
    AND sd.DEPARTMENT_NAME = 'Mathematics'
GROUP BY sd.DEPARTMENT_NAME
ORDER BY enrollment_variance DESC;
```

---

## dw_210

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For the top 3 degree-granting departments (excluding Management) that offer the most distinct courses,  
> what are their department codes, department names, and the corresponding administrative department names?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, ad.SIS_ADMIN_DEPARTMENT_NAME,
            COUNT(DISTINCT c.COURSE) AS num_distinct_courses
     FROM SIS_COURSE_DESCRIPTION c
     JOIN SIS_DEPARTMENT d ON c.DEPARTMENT = d.DEPARTMENT_CODE
     JOIN SIS_ADMIN_DEPARTMENT ad ON d.DEPARTMENT_CODE = ad.SIS_ADMIN_DEPARTMENT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND UPPER(ad.SIS_ADMIN_DEPARTMENT_NAME) <> 'MANAGEMENT'
     GROUP BY d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, ad.SIS_ADMIN_DEPARTMENT_NAME)
SELECT DEPARTMENT_CODE, DEPARTMENT_NAME, SIS_ADMIN_DEPARTMENT_NAME, num_distinct_courses
FROM inner_cte
ORDER BY num_distinct_courses DESC
LIMIT 3;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting departments | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department codes | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department names | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| administrative department names | `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_NAME` |
| distinct courses | `SIS_COURSE_DESCRIPTION.COURSE` |
| Management | `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_NAME` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Course 15" is predicated by "UPPER(TABLE.SIS_ADMIN_DEPARTMENT_NAME) = 'MANAGEMENT'"

### Sub-questions

#### 1.

> Which are the top 3 departments that offer the most distinct courses, are degree-granting, and have department codes, department names, and the corresponding administrative department names,  
> excluding the Management department?

```sql
SELECT d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, ad.SIS_ADMIN_DEPARTMENT_NAME,
       COUNT(DISTINCT c.COURSE) AS num_distinct_courses
FROM SIS_COURSE_DESCRIPTION c
JOIN SIS_DEPARTMENT d ON c.DEPARTMENT = d.DEPARTMENT_CODE
JOIN SIS_ADMIN_DEPARTMENT ad ON d.DEPARTMENT_CODE = ad.SIS_ADMIN_DEPARTMENT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND UPPER(ad.SIS_ADMIN_DEPARTMENT_NAME) <> 'MANAGEMENT'
GROUP BY d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, ad.SIS_ADMIN_DEPARTMENT_NAME
ORDER BY num_distinct_courses DESC
LIMIT 3;
```

---

## dw_211

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the average and standard deviation (using STDDEV only and never STDDEV_POP) of the number of enrolled students in courses,  
> considering only courses that are offered in the fall term, have more than zero enrolled students, and are offered by the Mathematics department (Course 18)?  
> Also,  
> for each academic year,  
> show the difference between the maximum number of enrolled students in a course and the average number of enrolled students for that year.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS
     FROM COURSE_CATALOG_SUBJECT_OFFERED
     JOIN ACADEMIC_TERMS ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
     JOIN TIP_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = TIP_SUBJECT_OFFERED.TERM_CODE
     WHERE COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM = 'Y'
         AND TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS > 0
         AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics')
SELECT inner_cte.ACADEMIC_YEAR, AVG(inner_cte.NUM_ENROLLED_STUDENTS) AS avg_enrolled,
       STDDEV(inner_cte.NUM_ENROLLED_STUDENTS) AS stddev_enrolled,
       (MAX(inner_cte.NUM_ENROLLED_STUDENTS) - AVG(inner_cte.NUM_ENROLLED_STUDENTS)) AS max_minus_avg
FROM inner_cte
GROUP BY inner_cte.ACADEMIC_YEAR
ORDER BY max_minus_avg DESC;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS`, `TIP_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| courses offered in the fall term | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM` |
| courses with more than zero enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the range and variance of the number of enrolled students in courses,  
> considering only courses that are offered in the fall term, have more than zero enrolled students, and are offered by the Mathematics department (Course 18)?  
> Show the academic year and these two statistics.

```sql
SELECT ACADEMIC_TERMS.ACADEMIC_YEAR,
       MAX(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) - MIN(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_range, VARIANCE(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_variance
FROM COURSE_CATALOG_SUBJECT_OFFERED
JOIN ACADEMIC_TERMS ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
JOIN TIP_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = TIP_SUBJECT_OFFERED.TERM_CODE
WHERE COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM = 'Y'
    AND TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS > 0
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ACADEMIC_TERMS.ACADEMIC_YEAR
ORDER BY enrolled_range DESC;
```

---

## dw_212

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department that grants degrees and whose name is 'Mathematics',  
> what is the highest coefficient of variation (using STDDEV only and never STDDEV_POP) of the number of enrolled students in the subjects it offers, across all academic terms,  
> considering only subjects with at least one enrolled student?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, sos.TERM_CODE,
            STDDEV_SAMP(sos.NUM_ENROLLED_STUDENTS) / AVG(sos.NUM_ENROLLED_STUDENTS) AS coefficient_of_variation
     FROM SIS_DEPARTMENT sd
     JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
     WHERE sd.DEPARTMENT_NAME = 'Mathematics'
         AND sd.IS_DEGREE_GRANTING = 'Y'
         AND sos.NUM_ENROLLED_STUDENTS >= 1
     GROUP BY sd.DEPARTMENT_NAME, sos.TERM_CODE)
SELECT DEPARTMENT_NAME, MAX(coefficient_of_variation) AS highest_coefficient_of_variation
FROM inner_cte
GROUP BY DEPARTMENT_NAME;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| grants degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Mathematics | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| number of enrolled students | `SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |
| subjects it offers | `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE` |
| academic terms | `SUBJECT_OFFERED_SUMMARY.TERM_CODE` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department, give the department name and the coefficient of variation of the number of enrolled students in the subjects offered by that department,  
> considering only subjects with at least one enrolled student and departments that grant degrees,  
> but only include departments whose name is 'Mathematics' (i.e., Course 18).

```sql
SELECT sd.DEPARTMENT_NAME,
       STDDEV_SAMP(sos.NUM_ENROLLED_STUDENTS) / AVG(sos.NUM_ENROLLED_STUDENTS) AS coefficient_of_variation
FROM SIS_DEPARTMENT sd
JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
WHERE sd.DEPARTMENT_NAME = 'Mathematics'
    AND sd.IS_DEGREE_GRANTING = 'Y'
    AND sos.NUM_ENROLLED_STUDENTS >= 1
GROUP BY sd.DEPARTMENT_NAME ;
```

---

## dw_213

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic term that is marked as the current term and is in the Mathematics department (Course 18),  
> list the term code, term description, academic year, the number of subjects offered, the total subject enrollment number for that term, and the deviation of the total subject enrollment from the average total subject enrollment for all current terms in the Mathematics department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT atp.TERM_CODE, atp.TERM_DESCRIPTION, at.ACADEMIC_YEAR, COUNT(ss.SUBJECT_ID) AS subject_count,
            SUM(ss.SUBJECT_ENROLLMENT_NUMBER) AS total_enrollment
     FROM ACADEMIC_TERM_PARAMETER atp
     JOIN ACADEMIC_TERMS AT ON atp.TERM_CODE = at.TERM_CODE
     JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
     WHERE atp.IS_CURRENT_TERM = 'Y'
         AND ss.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY atp.TERM_CODE, atp.TERM_DESCRIPTION, at.ACADEMIC_YEAR), avg_enrollment_cte AS
    (SELECT AVG(total_enrollment) AS avg_total_enrollment
     FROM inner_cte)
SELECT i.TERM_CODE, i.TERM_DESCRIPTION, i.ACADEMIC_YEAR, i.subject_count, i.total_enrollment,
       (i.total_enrollment - a.avg_total_enrollment) AS deviation_from_avg
FROM inner_cte i
CROSS JOIN avg_enrollment_cte a;
```

### Tables

`ACADEMIC_TERM_PARAMETER`, `ACADEMIC_TERMS`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| academic term | `ACADEMIC_TERM_PARAMETER.TERM_CODE`<br>`ACADEMIC_TERM_PARAMETER.TERM_DESCRIPTION` |
| current term | `ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM` |
| Mathematics department | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| Course 18 | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| term code | `ACADEMIC_TERM_PARAMETER.TERM_CODE` |
| term description | `ACADEMIC_TERM_PARAMETER.TERM_DESCRIPTION` |
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| number of subjects offered | `SUBJECT_SUMMARY.SUBJECT_ID` |
| total subject enrollment number | `SUBJECT_SUMMARY.SUBJECT_ENROLLMENT_NUMBER` |
| average total subject enrollment | `SUBJECT_SUMMARY.SUBJECT_ENROLLMENT_NUMBER` |
| deviation of the total subject enrollment from the average | `SUBJECT_SUMMARY.SUBJECT_ENROLLMENT_NUMBER` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `ACADEMIC_TERM_PARAMETER.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic term that is marked as the current term and is in the Mathematics department (Course 18),  
> list the term code, term description, academic year, and the number of subjects offered along with the total subject enrollment number for that term.

```sql
SELECT atp.TERM_CODE, atp.TERM_DESCRIPTION, at.ACADEMIC_YEAR, COUNT(ss.SUBJECT_ID) AS subject_count,
       SUM(ss.SUBJECT_ENROLLMENT_NUMBER) AS total_enrollment
FROM ACADEMIC_TERM_PARAMETER atp
JOIN ACADEMIC_TERMS AT ON atp.TERM_CODE = at.TERM_CODE
JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
WHERE atp.IS_CURRENT_TERM = 'Y'
    AND ss.DEPARTMENT_NAME = 'Mathematics'
GROUP BY atp.TERM_CODE, atp.TERM_DESCRIPTION, at.ACADEMIC_YEAR;
```

---

## dw_214

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic term parameter,  
> provide the term description and,  
> for each Mathematics subject offered this year in the corresponding effective term,  
> list the subject number, subject title, and total units.  
> Additionally,  
> for each term, include a grand total row showing the average and variance of total units for all such subjects in that term (with nulls for subject number and title).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT atp.TERM_CODE AS academic_term_parameter, atp.TERM_DESCRIPTION, ccso.SUBJECT_NUMBER, ccso.SUBJECT_TITLE, ccso.TOTAL_UNITS
     FROM ACADEMIC_TERM_PARAMETER atp
     JOIN ACADEMIC_TERMS AT ON atp.TERM_CODE = at.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
     WHERE ccso.IS_OFFERED_THIS_YEAR = 'Y'
         AND ccso.DEPARTMENT_NAME = 'Mathematics')
SELECT academic_term_parameter, TERM_DESCRIPTION, SUBJECT_NUMBER, SUBJECT_TITLE, AVG(TOTAL_UNITS) AS avg_total_units,
       VARIANCE(TOTAL_UNITS) AS var_total_units
FROM inner_cte
GROUP BY academic_term_parameter, TERM_DESCRIPTION, SUBJECT_NUMBER, SUBJECT_TITLE WITH ROLLUP
HAVING (SUBJECT_NUMBER IS NOT NULL
        AND SUBJECT_TITLE IS NOT NULL)
OR (SUBJECT_NUMBER IS NULL
    AND SUBJECT_TITLE IS NULL)
ORDER BY academic_term_parameter, SUBJECT_NUMBER
```

### Tables

`ACADEMIC_TERM_PARAMETER`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic term parameter | `ACADEMIC_TERM_PARAMETER.TERM_CODE` |
| term description | `ACADEMIC_TERM_PARAMETER.TERM_DESCRIPTION` |
| Mathematics subject | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| offered this year | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_THIS_YEAR` |
| effective term | `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE` |
| subject number | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_NUMBER` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `ACADEMIC_TERM_PARAMETER.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic term parameter,  
> provide the term description from ACADEMIC_TERM_PARAMETER and calculate the average and variance of the total units of all subjects offered in the corresponding effective term,  
> considering only subjects that are offered this year and are in the Mathematics department (Course 18).

```sql
SELECT atp.TERM_CODE AS academic_term_parameter, atp.TERM_DESCRIPTION, AVG(ccso.TOTAL_UNITS) AS avg_total_units,
       VARIANCE(ccso.TOTAL_UNITS) AS var_total_units
FROM ACADEMIC_TERM_PARAMETER atp
JOIN ACADEMIC_TERMS AT ON atp.TERM_CODE = at.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
WHERE ccso.IS_OFFERED_THIS_YEAR = 'Y'
    AND ccso.DEPARTMENT_NAME = 'Mathematics'
GROUP BY atp.TERM_CODE, atp.TERM_DESCRIPTION
ORDER BY atp.TERM_CODE;
```

---

## dw_215

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department in the academic term with the term code '2019FA',  
> list the department name, the total number of subjects in that department, and the average total units for its subjects.  
> For each department, also include a grand total for all departments in the format of (null, total subjects, average total units).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t1.SUBJECT_ID, t1.SUBJECT_TITLE, t1.DEPARTMENT_NAME, t1.TOTAL_UNITS,
            RANK() OVER (PARTITION BY t1.DEPARTMENT_NAME
                         ORDER BY t1.SUBJECT_ID) AS window_column
     FROM ACADEMIC_TERMS t0
     JOIN SUBJECT_SUMMARY t1 ON t0.TERM_CODE = t1.TERM_CODE
     WHERE t0.TERM_CODE = '2019FA'
         AND t1.DEPARTMENT_NAME = 'Mathematics'),
     DepartmentStats AS
    (SELECT t1.DEPARTMENT_NAME, COUNT(DISTINCT t1.SUBJECT_ID) AS total_subjects, AVG(t1.TOTAL_UNITS) AS avg_total_units
     FROM ACADEMIC_TERMS t0
     JOIN SUBJECT_SUMMARY t1 ON t0.TERM_CODE = t1.TERM_CODE
     WHERE t0.TERM_CODE = '2019FA'
     GROUP BY t1.DEPARTMENT_NAME)
SELECT ds.DEPARTMENT_NAME, ds.total_subjects, ds.avg_total_units
FROM DepartmentStats ds
UNION ALL
SELECT NULL AS DEPARTMENT_NAME, SUM(ds.total_subjects) AS total_subjects, AVG(ds.avg_total_units) AS avg_total_units
FROM DepartmentStats ds
ORDER BY DEPARTMENT_NAME
```

### Tables

`ACADEMIC_TERMS`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| department name | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| subjects | `SUBJECT_SUMMARY.SUBJECT_ID` |
| total number of subjects | `SUBJECT_SUMMARY.SUBJECT_ID` |
| average total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| term code | `ACADEMIC_TERMS.TERM_CODE` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For subjects in the academic term with the term code '2019FA' that are in the Mathematics department,  
> show the subject ID, subject title, department name, total units, and the rank of each subject within its department (ordered by subject ID).

```sql
SELECT t1.SUBJECT_ID, t1.SUBJECT_TITLE, t1.DEPARTMENT_NAME, t1.TOTAL_UNITS,
       RANK() OVER (PARTITION BY t1.DEPARTMENT_NAME
                    ORDER BY t1.SUBJECT_ID) AS window_column
FROM ACADEMIC_TERMS t0
JOIN SUBJECT_SUMMARY t1 ON t0.TERM_CODE = t1.TERM_CODE
WHERE t0.TERM_CODE = '2019FA'
    AND t1.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_216

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding Mathematics) that has a non-null department full name, and is associated with an administrative department,  
> show the department name, the average, range, and variance of the CIP program codes for all courses in that department,  
> along with the administrative department name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, AVG(scd.CIP_PROGRAM_CODE) AS avg_cip_program_code,
            MAX(scd.CIP_PROGRAM_CODE) - MIN(scd.CIP_PROGRAM_CODE) AS range_cip_program_code, VARIANCE(scd.CIP_PROGRAM_CODE) AS var_cip_program_code, sd.DEPARTMENT_CODE
     FROM SIS_DEPARTMENT sd
     JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_FULL_NAME IS NOT NULL
         AND sd.DEPARTMENT_NAME <> 'Mathematics'
     GROUP BY sd.DEPARTMENT_NAME, sd.DEPARTMENT_CODE)
SELECT ic.DEPARTMENT_NAME, ic.avg_cip_program_code, ic.range_cip_program_code, ic.var_cip_program_code,
       sad.SIS_ADMIN_DEPARTMENT_NAME
FROM inner_cte ic
JOIN SIS_ADMIN_DEPARTMENT sad ON ic.DEPARTMENT_NAME = sad.SIS_ADMIN_DEPARTMENT_NAME ;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| CIP program codes | `SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE` |
| courses | `SIS_COURSE_DESCRIPTION.DEPARTMENT` |
| administrative department name | `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_NAME` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Mathematics" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For each department,  
> show the department name, the average, range, and variance of the CIP program codes for all courses in that department,  
> but only include departments that are degree granting, have a non-null department full name, and exclude the Mathematics department (Course 18).

```sql
SELECT sd.DEPARTMENT_NAME, AVG(scd.CIP_PROGRAM_CODE) AS avg_cip_program_code,
       MAX(scd.CIP_PROGRAM_CODE) - MIN(scd.CIP_PROGRAM_CODE) AS range_cip_program_code, VARIANCE(scd.CIP_PROGRAM_CODE) AS var_cip_program_code
FROM SIS_DEPARTMENT sd
JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_FULL_NAME IS NOT NULL
    AND sd.DEPARTMENT_NAME <> 'Mathematics'
GROUP BY sd.DEPARTMENT_NAME ;
```

---

## dw_217

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For subjects offered in the term '2005FA' with more than 0 enrolled students,  
> show the subject title, the number of enrolled students, and the offering department name,  
> but only for subjects offered by the Mathematics department, and also display the maximum number of enrolled students among these subjects.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.SUBJECT_TITLE, t0.NUM_ENROLLED_STUDENTS, t1.DEPARTMENT_NAME,
            ROW_NUMBER() OVER (
                               ORDER BY t0.SUBJECT_TITLE ROWS BETWEEN 2 PRECEDING AND 1 FOLLOWING) AS window_column
     FROM TIP_SUBJECT_OFFERED t0
     JOIN STUDENT_DEPARTMENT t1 ON t0.OFFER_DEPT_CODE = t1.DEPARTMENT_CODE
     WHERE t0.TERM_CODE = '2005FA'
         AND t0.NUM_ENROLLED_STUDENTS > 0
         AND t1.DEPARTMENT_NAME = 'Mathematics')
SELECT SUBJECT_TITLE, NUM_ENROLLED_STUDENTS, DEPARTMENT_NAME, window_column,
       MAX(NUM_ENROLLED_STUDENTS) OVER () AS max_enrolled_students
FROM inner_cte;
```

### Tables

`TIP_SUBJECT_OFFERED`, `STUDENT_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| subject title | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| offering department name | `STUDENT_DEPARTMENT.DEPARTMENT_NAME` |
| Mathematics department | `STUDENT_DEPARTMENT.DEPARTMENT_NAME` |
| term '2005FA' | `TIP_SUBJECT_OFFERED.TERM_CODE` |
| maximum number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |

### Join keys

- `STUDENT_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For subjects offered in the term '2005FA' with more than 0 enrolled students,  
> show the subject title, the number of enrolled students, and the offering department name,  
> but only for subjects offered by the Mathematics department, and assign row numbers within a window of 2 preceding and 1 following rows ordered by the subject title.

```sql
SELECT t0.SUBJECT_TITLE, t0.NUM_ENROLLED_STUDENTS, t1.DEPARTMENT_NAME,
       ROW_NUMBER() OVER (
                          ORDER BY t0.SUBJECT_TITLE ROWS BETWEEN 2 PRECEDING AND 1 FOLLOWING) AS window_column
FROM TIP_SUBJECT_OFFERED t0
JOIN STUDENT_DEPARTMENT t1 ON t0.OFFER_DEPT_CODE = t1.DEPARTMENT_CODE
WHERE t0.TERM_CODE = '2005FA'
    AND t0.NUM_ENROLLED_STUDENTS > 0
    AND t1.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_218

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the average and standard deviation (using STDDEV only and never STDDEV_POP) of the number of enrolled students in courses that have at least one reserved library material with a material status of 'U', and are offered by either the Chemistry or Biology department.  
> Also, include the school name for each department by joining with the school information.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t.OFFER_DEPT_NAME, AVG(t.NUM_ENROLLED_STUDENTS) AS avg_enrollment,
            STDDEV(t.NUM_ENROLLED_STUDENTS) AS enrollment_stddev
     FROM LIBRARY_RESERVE_MATRL_DETAIL l
     JOIN TIP_SUBJECT_OFFERED t ON l.TERM_CODE = t.TERM_CODE
     WHERE l.LIBRARY_MATERIAL_STATUS_KEY = 'U'
         AND t.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')
     GROUP BY t.OFFER_DEPT_NAME)
SELECT i.OFFER_DEPT_NAME, i.avg_enrollment, i.enrollment_stddev, t.OFFER_SCHOOL_NAME AS school_name
FROM inner_cte i
LEFT JOIN TIP_SUBJECT_OFFERED t ON i.OFFER_DEPT_NAME = t.OFFER_DEPT_NAME
GROUP BY i.OFFER_DEPT_NAME, i.avg_enrollment, i.enrollment_stddev, t.OFFER_SCHOOL_NAME
ORDER BY i.enrollment_stddev DESC;
```

### Tables

`LIBRARY_RESERVE_MATRL_DETAIL`, `TIP_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| department name | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| average of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| standard deviation of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| reserved library material | `LIBRARY_RESERVE_MATRL_DETAIL.LIBRARY_MATERIAL_STATUS_KEY` |
| material status of 'U' | `LIBRARY_RESERVE_MATRL_DETAIL.LIBRARY_MATERIAL_STATUS_KEY` |
| Chemistry | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| Biology | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| school name | `TIP_SUBJECT_OFFERED.OFFER_SCHOOL_NAME` |

### Join keys

- `LIBRARY_RESERVE_MATRL_DETAIL.TERM_CODE` = `TIP_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "biology and chemistry department" is predicated by "TABLE.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 7" is predicated by "TABLE.OFFER_DEPT_NAME = 'Biology'"

### Sub-questions

#### 1.

> For each department,  
> provide the department name and calculate the average and standard deviation of the number of enrolled students in courses that have at least one reserved library material, a material status of 'U', and are offered by either the Chemistry or Biology department (i.e., Course 5 or Course 7).

```sql
SELECT t.OFFER_DEPT_NAME, AVG(t.NUM_ENROLLED_STUDENTS) AS avg_enrollment,
       STDDEV(t.NUM_ENROLLED_STUDENTS) AS enrollment_stddev
FROM LIBRARY_RESERVE_MATRL_DETAIL l
JOIN TIP_SUBJECT_OFFERED t ON l.TERM_CODE = t.TERM_CODE
WHERE l.LIBRARY_MATERIAL_STATUS_KEY = 'U'
    AND t.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')
GROUP BY t.OFFER_DEPT_NAME
ORDER BY enrollment_stddev DESC;
```

---

## dw_219

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each subject offered by the Mathematics department (Course 18) in the term '2019FA' that has course materials,  
> provide the subject title, number of enrolled students, responsible faculty name, the department name, and indicate whether the number of enrolled students is 'HIGH_ENROLLMENT' (at least 10% greater than the average for that department in that term), 'LOW_ENROLLMENT' (at least 10% less than the average), or 'AVERAGE'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.SUBJECT_TITLE, t0.NUM_ENROLLED_STUDENTS, t0.RESPONSIBLE_FACULTY_NAME,
            DENSE_RANK() OVER (PARTITION BY t1.DEPARTMENT_NAME
                               ORDER BY t1.DEPARTMENT_NAME) AS window_column, t1.DEPARTMENT_NAME, t0.OFFER_DEPT_CODE, t0.TERM_CODE
     FROM TIP_SUBJECT_OFFERED t0
     JOIN SIS_DEPARTMENT t1 ON t0.OFFER_DEPT_CODE = t1.DEPARTMENT_CODE
     JOIN SIS_COURSE_DESCRIPTION t2 ON t1.DEPARTMENT_CODE = t2.DEPARTMENT
     WHERE t0.TERM_CODE = '2019FA'
         AND t1.DEPARTMENT_NAME = 'Mathematics'
         AND t0.IS_NO_COURSE_MATERIAL = 'N'),
     dept_avg AS
    (SELECT OFFER_DEPT_CODE, TERM_CODE, AVG(NUM_ENROLLED_STUDENTS) AS avg_enrollment
     FROM TIP_SUBJECT_OFFERED
     WHERE TERM_CODE = '2019FA'
     GROUP BY OFFER_DEPT_CODE, TERM_CODE)
SELECT i.SUBJECT_TITLE, i.NUM_ENROLLED_STUDENTS, i.RESPONSIBLE_FACULTY_NAME, i.DEPARTMENT_NAME,
       CASE WHEN i.NUM_ENROLLED_STUDENTS > d.avg_enrollment * 1.1 THEN 'HIGH_ENROLLMENT' WHEN i.NUM_ENROLLED_STUDENTS < d.avg_enrollment * 0.9 THEN 'LOW_ENROLLMENT' ELSE 'AVERAGE'
       END AS enrollment_category
FROM inner_cte i
JOIN dept_avg d ON i.OFFER_DEPT_CODE = d.OFFER_DEPT_CODE
AND i.TERM_CODE = d.TERM_CODE;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_COURSE_DESCRIPTION`

### Column mapping

| Phrase | Columns |
|---|---|
| subject title | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| responsible faculty name | `TIP_SUBJECT_OFFERED.RESPONSIBLE_FACULTY_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Course 18 | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| term '2019FA' | `TIP_SUBJECT_OFFERED.TERM_CODE` |
| course materials | `TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL` |
| average for that department in that term | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS`<br>`TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`<br>`TIP_SUBJECT_OFFERED.TERM_CODE` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "courses with materials" is predicated by "TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL = 'N'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> List the subject title, number of enrolled students, and the responsible faculty name for each subject offered by the Mathematics department (Course 18) in the term '2019FA',  
> where the subject has course materials,  
> along with a dense rank over the department name,  
> ordered by department name.

```sql
SELECT t0.SUBJECT_TITLE, t0.NUM_ENROLLED_STUDENTS, t0.RESPONSIBLE_FACULTY_NAME,
       DENSE_RANK() OVER (PARTITION BY t1.DEPARTMENT_NAME
                          ORDER BY t1.DEPARTMENT_NAME) AS window_column
FROM TIP_SUBJECT_OFFERED t0
JOIN SIS_DEPARTMENT t1 ON t0.OFFER_DEPT_CODE = t1.DEPARTMENT_CODE
JOIN SIS_COURSE_DESCRIPTION t2 ON t1.DEPARTMENT_CODE = t2.DEPARTMENT
WHERE t0.TERM_CODE = '2019FA'
    AND t1.DEPARTMENT_NAME = 'Mathematics'
    AND t0.IS_NO_COURSE_MATERIAL = 'N'
```

---

## dw_220

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> From the top 10 degree-granting courses in the SIS_COURSE_DESCRIPTION table with a department code of 6 (Electrical Engineering and Computer Science), display each course's name, course description, department name, school name, the program code, program title, category code, category title, four digit code, four digit title, the minimum warehouse load date from the CIP table for each category code group, and the course with the highest minimum warehouse load date in each category code group.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT s.COURSE, s.COURSE_DESCRIPTION, s.DEPARTMENT_NAME, s.SCHOOL_NAME, c.PROGRAM_CODE, c.PROGRAM_TITLE,
            c.CATEGORY_CODE, c.CATEGORY_TITLE, c.FOUR_DIGIT_CODE, c.FOUR_DIGIT_TITLE,
            MIN(c.WAREHOUSE_LOAD_DATE) OVER (PARTITION BY c.CATEGORY_CODE
                                             ORDER BY c.CATEGORY_CODE) AS min_warehouse_load_date
     FROM SIS_COURSE_DESCRIPTION s
     JOIN CIP c ON c.PROGRAM_CODE = s.CIP_PROGRAM_CODE
     WHERE s.DEPARTMENT = 6
         AND s.IS_DEGREE_GRANTING = 'Y')
SELECT ic.COURSE, ic.COURSE_DESCRIPTION, ic.DEPARTMENT_NAME, ic.SCHOOL_NAME, ic.PROGRAM_CODE, ic.PROGRAM_TITLE,
       ic.CATEGORY_CODE, ic.CATEGORY_TITLE, ic.FOUR_DIGIT_CODE, ic.FOUR_DIGIT_TITLE, ic.min_warehouse_load_date
FROM
    (SELECT *, ROW_NUMBER() OVER (PARTITION BY CATEGORY_CODE
                                  ORDER BY min_warehouse_load_date DESC) AS rn
     FROM inner_cte) ic
WHERE ic.rn = 1
ORDER BY ic.CATEGORY_CODE
LIMIT 10;
```

### Tables

`CIP`, `SIS_COURSE_DESCRIPTION`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting courses | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| course's name | `SIS_COURSE_DESCRIPTION.COURSE` |
| course description | `SIS_COURSE_DESCRIPTION.COURSE_DESCRIPTION` |
| department name | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| school name | `SIS_COURSE_DESCRIPTION.SCHOOL_NAME` |
| department code of 6 | `SIS_COURSE_DESCRIPTION.DEPARTMENT` |
| program code | `CIP.PROGRAM_CODE` |
| program title | `CIP.PROGRAM_TITLE` |
| category code | `CIP.CATEGORY_CODE` |
| category title | `CIP.CATEGORY_TITLE` |
| four digit code | `CIP.FOUR_DIGIT_CODE` |
| four digit title | `CIP.FOUR_DIGIT_TITLE` |
| minimum warehouse load date | `CIP.WAREHOUSE_LOAD_DATE` |
| course with the highest minimum warehouse load date | `CIP.WAREHOUSE_LOAD_DATE` |

### Join keys

- `CIP.PROGRAM_CODE` = `SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Course 6" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"

### Sub-questions

#### 1.

> For courses in the SIS_COURSE_DESCRIPTION table with a department code of 6 (Electrical Engineering and Computer Science) that are degree-granting,  
> show the course, course description, department name, school name, program code, program title, category code, category title, four digit code, four digit title, and the minimum warehouse load date from the CIP table over each category code group,  
> ordered by category code.

```sql
SELECT s.COURSE, s.COURSE_DESCRIPTION, s.DEPARTMENT_NAME, s.SCHOOL_NAME, c.PROGRAM_CODE, c.PROGRAM_TITLE,
       c.CATEGORY_CODE, c.CATEGORY_TITLE, c.FOUR_DIGIT_CODE, c.FOUR_DIGIT_TITLE,
       MIN(c.WAREHOUSE_LOAD_DATE) OVER (PARTITION BY c.CATEGORY_CODE
                                        ORDER BY c.CATEGORY_CODE) AS min_warehouse_load_date
FROM SIS_COURSE_DESCRIPTION s
JOIN CIP c ON c.PROGRAM_CODE = s.CIP_PROGRAM_CODE
WHERE s.DEPARTMENT = 6
    AND s.IS_DEGREE_GRANTING = 'Y'
```

---

## dw_221

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each subject offered by the Mathematics department (Course 18) in the term '2019FA' that has course materials,  
> provide the subject title, number of enrolled students, responsible faculty name, and the department's full name,  
> along with a dense rank over the department name,  
> ordered by department name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.SUBJECT_TITLE, t0.NUM_ENROLLED_STUDENTS, t0.RESPONSIBLE_FACULTY_NAME,
            DENSE_RANK() OVER (PARTITION BY t1.DEPARTMENT_NAME
                               ORDER BY t1.DEPARTMENT_NAME) AS window_column, t0.OFFER_DEPT_CODE
     FROM TIP_SUBJECT_OFFERED t0
     JOIN SIS_DEPARTMENT t1 ON t0.OFFER_DEPT_CODE = t1.DEPARTMENT_CODE
     JOIN SIS_COURSE_DESCRIPTION t2 ON t1.DEPARTMENT_CODE = t2.DEPARTMENT
     WHERE t0.TERM_CODE = '2019FA'
         AND t1.DEPARTMENT_NAME = 'Mathematics'
         AND t0.IS_NO_COURSE_MATERIAL = 'N')
SELECT inner_cte.SUBJECT_TITLE, inner_cte.NUM_ENROLLED_STUDENTS, inner_cte.RESPONSIBLE_FACULTY_NAME, t1.DEPARTMENT_FULL_NAME,
       inner_cte.window_column
FROM inner_cte
JOIN SIS_DEPARTMENT t1 ON inner_cte.OFFER_DEPT_CODE = t1.DEPARTMENT_CODE;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_COURSE_DESCRIPTION`

### Column mapping

| Phrase | Columns |
|---|---|
| subject title | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| responsible faculty name | `TIP_SUBJECT_OFFERED.RESPONSIBLE_FACULTY_NAME` |
| department's full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Course 18 | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| term '2019FA' | `TIP_SUBJECT_OFFERED.TERM_CODE` |
| has course materials | `TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "courses with materials" is predicated by "TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL = 'N'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> List the subject title, number of enrolled students, and the responsible faculty name for each subject offered by the Mathematics department (Course 18) in the term '2019FA',  
> where the subject has course materials,  
> along with a dense rank over the department name,  
> ordered by department name.

```sql
SELECT t0.SUBJECT_TITLE, t0.NUM_ENROLLED_STUDENTS, t0.RESPONSIBLE_FACULTY_NAME,
       DENSE_RANK() OVER (PARTITION BY t1.DEPARTMENT_NAME
                          ORDER BY t1.DEPARTMENT_NAME) AS window_column
FROM TIP_SUBJECT_OFFERED t0
JOIN SIS_DEPARTMENT t1 ON t0.OFFER_DEPT_CODE = t1.DEPARTMENT_CODE
JOIN SIS_COURSE_DESCRIPTION t2 ON t1.DEPARTMENT_CODE = t2.DEPARTMENT
WHERE t0.TERM_CODE = '2019FA'
    AND t1.DEPARTMENT_NAME = 'Mathematics'
    AND t0.IS_NO_COURSE_MATERIAL = 'N'
```

---

## dw_222

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> what is the department name, the variance and standard deviation (using STDDEV only and never STDDEV_POP) of the number of enrolled students in subjects offered by that department (considering only departments that grant degrees, courses at the graduate level,  
> and excluding the Biology and Chemistry departments), and whether the department is a 'HIGH_VARIANCE' (variance at least 20% greater than the average variance across all such departments), 'LOW_VARIANCE' (variance at least 20% less than the average), or 'AVERAGE'?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT SIS_DEPARTMENT.DEPARTMENT_NAME, VARIANCE(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_students_variance,
            STDDEV(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_students_stddev
     FROM TIP_SUBJECT_OFFERED
     JOIN SIS_DEPARTMENT ON TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE = SIS_DEPARTMENT.DEPARTMENT_CODE
     JOIN SIS_COURSE_DESCRIPTION ON SIS_DEPARTMENT.DEPARTMENT_CODE = SIS_COURSE_DESCRIPTION.DEPARTMENT
     WHERE SIS_DEPARTMENT.IS_DEGREE_GRANTING = 'Y'
         AND SIS_COURSE_DESCRIPTION.COURSE_LEVEL = 'G'
         AND SIS_DEPARTMENT.DEPARTMENT_NAME NOT IN ('Chemistry', 'Biology')
     GROUP BY SIS_DEPARTMENT.DEPARTMENT_NAME)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.enrolled_students_variance, inner_cte.enrolled_students_stddev,
       CASE
           WHEN inner_cte.enrolled_students_variance > avg_stats.avg_variance * 1.2 THEN 'HIGH_VARIANCE'
           WHEN inner_cte.enrolled_students_variance < avg_stats.avg_variance * 0.8 THEN 'LOW_VARIANCE' ELSE 'AVERAGE'
       END AS variance_category
FROM inner_cte
CROSS JOIN
    (SELECT AVG(enrolled_students_variance) AS avg_variance
     FROM inner_cte) avg_stats
ORDER BY inner_cte.enrolled_students_variance DESC;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_COURSE_DESCRIPTION`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| variance of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| standard deviation of the number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| departments that grant degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| graduate level | `SIS_COURSE_DESCRIPTION.COURSE_LEVEL` |
| Biology | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| Chemistry | `SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "biology and chemistry department" is predicated by "TABLE.OFFER_DEPT_NAME IN ('Chemistry', 'Biology')"
- "Chemistry" is predicated by "TABLE.DEPARTMENT_NAME = 'Chemistry'"
- "Biology" is predicated by "TABLE.DEPARTMENT_NAME = 'Biology'"

### Sub-questions

#### 1.

> For each department,  
> what is the department name,  
> and what are the variance and standard deviation of the number of enrolled students in subjects offered by that department,  
> considering only departments that grant degrees, courses that are at the graduate level,  
> and excluding the Biology and Chemistry departments?

```sql
SELECT SIS_DEPARTMENT.DEPARTMENT_NAME, VARIANCE(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_students_variance,
       STDDEV(TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS) AS enrolled_students_stddev
FROM TIP_SUBJECT_OFFERED
JOIN SIS_DEPARTMENT ON TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE = SIS_DEPARTMENT.DEPARTMENT_CODE
JOIN SIS_COURSE_DESCRIPTION ON SIS_DEPARTMENT.DEPARTMENT_CODE = SIS_COURSE_DESCRIPTION.DEPARTMENT
WHERE SIS_DEPARTMENT.IS_DEGREE_GRANTING = 'Y'
    AND SIS_COURSE_DESCRIPTION.COURSE_LEVEL = 'G'
    AND SIS_DEPARTMENT.DEPARTMENT_NAME NOT IN ('Chemistry', 'Biology')
GROUP BY SIS_DEPARTMENT.DEPARTMENT_NAME
ORDER BY enrolled_students_variance DESC;
```

---

## dw_223

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For subjects offered in the term '2005FA' with more than 0 enrolled students,  
> show the subject title from the course catalog, the number of enrolled students, the offering department name, and the total units for the subject,  
> but only for subjects offered by the Mathematics department.  
> Also, assign row numbers within a window of 2 preceding and 1 following rows ordered by the subject title.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ccc.SUBJECT_TITLE, tso.NUM_ENROLLED_STUDENTS, sd.DEPARTMENT_NAME,
            ROW_NUMBER() OVER (
                               ORDER BY ccc.SUBJECT_TITLE ROWS BETWEEN 2 PRECEDING AND 1 FOLLOWING) AS window_column
     FROM TIP_SUBJECT_OFFERED tso
     JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
     JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
     WHERE tso.TERM_CODE = '2005FA'
         AND tso.NUM_ENROLLED_STUDENTS > 0
         AND sd.DEPARTMENT_NAME = 'Mathematics'
         AND sd.DEPARTMENT_CODE = '18')
SELECT inner_cte.SUBJECT_TITLE, inner_cte.NUM_ENROLLED_STUDENTS, inner_cte.DEPARTMENT_NAME, ccc.TOTAL_UNITS,
       inner_cte.window_column
FROM inner_cte
JOIN CIS_COURSE_CATALOG ccc ON inner_cte.SUBJECT_TITLE = ccc.SUBJECT_TITLE
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `CIS_COURSE_CATALOG`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects offered in the term '2005FA' | `TIP_SUBJECT_OFFERED.TERM_CODE` |
| enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subject title | `CIS_COURSE_CATALOG.SUBJECT_TITLE` |
| offering department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| total units | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For subjects offered in the term '2005FA' with more than 0 enrolled students,  
> show the subject title from the course catalog, the number of enrolled students, and the offering department name,  
> but only for subjects offered by the Mathematics department, and assign row numbers within a window of 2 preceding and 1 following rows ordered by the subject title.

```sql
SELECT ccc.SUBJECT_TITLE, tso.NUM_ENROLLED_STUDENTS, sd.DEPARTMENT_NAME,
       ROW_NUMBER() OVER (
                          ORDER BY ccc.SUBJECT_TITLE ROWS BETWEEN 2 PRECEDING AND 1 FOLLOWING) AS window_column
FROM TIP_SUBJECT_OFFERED tso
JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
WHERE tso.TERM_CODE = '2005FA'
    AND tso.NUM_ENROLLED_STUDENTS > 0
    AND sd.DEPARTMENT_NAME = 'Mathematics'
    AND sd.DEPARTMENT_CODE = '18'
```

---

## dw_224

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department, give the department name and calculate the average, range, and variance of the total units for subjects offered by that department,  
> considering only subjects with more than 0 enrolled students and that are degree granting,  
> but only include departments whose name is 'Political Science' (i.e., Course 17) and where the average total units is greater than 9.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT scd.DEPARTMENT_NAME, AVG(sos.TOTAL_UNITS) AS avg_total_units,
            MAX(sos.TOTAL_UNITS) - MIN(sos.TOTAL_UNITS) AS total_units_range, VARIANCE(sos.TOTAL_UNITS) AS total_units_variance
     FROM SIS_SUBJECT_CODE ssc
     JOIN SIS_COURSE_DESCRIPTION scd ON ssc.SUBJECT_CODE = scd.COURSE
     JOIN SUBJECT_OFFERED_SUMMARY sos ON scd.COURSE = sos.COURSE_NUMBER
     WHERE sos.NUM_ENROLLED_STUDENTS > 0
         AND scd.IS_DEGREE_GRANTING = 'Y'
         AND scd.DEPARTMENT_NAME = 'Political Science'
         AND scd.DEPARTMENT = '17'
     GROUP BY scd.DEPARTMENT_NAME)
SELECT *
FROM inner_cte
WHERE avg_total_units > 9
ORDER BY total_units_range DESC;
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_COURSE_DESCRIPTION`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| department name | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| average of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| range of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| variance of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| subjects offered by that department | `SIS_COURSE_DESCRIPTION.COURSE`<br>`SUBJECT_OFFERED_SUMMARY.COURSE_NUMBER` |
| enrolled students | `SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |
| degree granting | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| Political Science | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| Course 17 | `SIS_COURSE_DESCRIPTION.DEPARTMENT` |

### Join keys

- `SIS_COURSE_DESCRIPTION.COURSE` = `SIS_SUBJECT_CODE.SUBJECT_CODE`
- `SIS_COURSE_DESCRIPTION.COURSE` = `SUBJECT_OFFERED_SUMMARY.COURSE_NUMBER`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Course 17" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Political Science" is predicated by "TABLE.DEPARTMENT = '17'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the average, range, and variance of the total units for subjects offered by that department,  
> considering only subjects with more than 0 enrolled students and that are degree granting,  
> but only include departments whose name is 'Political Science' (i.e., Course 17).

```sql
SELECT scd.DEPARTMENT_NAME, AVG(sos.TOTAL_UNITS) AS avg_total_units,
       MAX(sos.TOTAL_UNITS) - MIN(sos.TOTAL_UNITS) AS total_units_range, VARIANCE(sos.TOTAL_UNITS) AS total_units_variance
FROM SIS_SUBJECT_CODE ssc
JOIN SIS_COURSE_DESCRIPTION scd ON ssc.SUBJECT_CODE = scd.COURSE
JOIN SUBJECT_OFFERED_SUMMARY sos ON scd.COURSE = sos.COURSE_NUMBER
WHERE sos.NUM_ENROLLED_STUDENTS > 0
    AND scd.IS_DEGREE_GRANTING = 'Y'
    AND scd.DEPARTMENT_NAME = 'Political Science'
    AND scd.DEPARTMENT = '17'
GROUP BY scd.DEPARTMENT_NAME
ORDER BY total_units_range DESC;
```

---

## dw_225

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the standard deviation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered by that department, and the average number of enrolled students in those subjects,  
> including only departments that have more than 5 subjects offered in the 2021FA term,  
> excluding the Chemistry and Biology departments.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, STDDEV(sos.TOTAL_UNITS) AS stddev_total_units
     FROM SIS_DEPARTMENT sd
     JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
     WHERE sos.TERM_CODE = '2021FA'
         AND sd.DEPARTMENT_CODE NOT IN ('5', '7')
     GROUP BY sd.DEPARTMENT_NAME
     HAVING COUNT(sos.SUBJECT_ID) > 5)
SELECT ic.DEPARTMENT_NAME, ic.stddev_total_units, AVG(sos.NUM_ENROLLED_STUDENTS) AS avg_enrolled_students
FROM inner_cte ic
JOIN SIS_DEPARTMENT sd ON ic.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
WHERE sos.TERM_CODE = '2021FA'
GROUP BY ic.DEPARTMENT_NAME, ic.stddev_total_units
ORDER BY ic.DEPARTMENT_NAME;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| standard deviation of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| subjects offered | `SUBJECT_OFFERED_SUMMARY.SUBJECT_ID` |
| average number of enrolled students | `SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |
| 2021FA term | `SUBJECT_OFFERED_SUMMARY.TERM_CODE` |
| Chemistry | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| Biology | `SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "biology department" is predicated by "LOWER(TABLE.DLC_NAME) = LOWER('Biology')"
- "Chemistry" is predicated by "TABLE.DEPARTMENT_CODE = '5'"
- "Biology" is predicated by "TABLE.DEPARTMENT_CODE = '7'"

### Sub-questions

#### 1.

> For each department,  
> provide the department name, the standard deviation of the total units for subjects offered by that department, and include only departments that have more than 5 subjects offered in the 2021FA term,  
> excluding the Chemistry and Biology departments.

```sql
SELECT sd.DEPARTMENT_NAME, STDDEV(sos.TOTAL_UNITS) AS stddev_total_units
FROM SIS_DEPARTMENT sd
JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
WHERE sos.TERM_CODE = '2021FA'
    AND sd.DEPARTMENT_CODE NOT IN ('5', '7')
GROUP BY sd.DEPARTMENT_NAME
HAVING COUNT(sos.SUBJECT_ID) > 5
ORDER BY sd.DEPARTMENT_NAME ;
```

---

## dw_226

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each subject offered in the Mathematics department (Course 18) with more than 0 enrolled students, in departments that grant degrees,  
> list the department name, subject title, number of enrolled students, school name, and the dense rank over the department code ordered by department code.  
> Then, from these results, select only those records where the number of enrolled students is greater than the average number of enrolled students for that department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.DEPARTMENT_NAME, t1.SUBJECT_TITLE, t1.NUM_ENROLLED_STUDENTS, t2.SCHOOL_NAME,
            DENSE_RANK() OVER (PARTITION BY t0.DEPARTMENT_CODE
                               ORDER BY t0.DEPARTMENT_CODE) AS window_column, t0.DEPARTMENT_CODE
     FROM SIS_DEPARTMENT t0
     JOIN TIP_SUBJECT_OFFERED t1 ON t0.DEPARTMENT_CODE = t1.OFFER_DEPT_CODE
     JOIN STUDENT_DEPARTMENT t2 ON t1.OFFER_DEPT_CODE = t2.DEPARTMENT_CODE
     WHERE t1.NUM_ENROLLED_STUDENTS > 0
         AND t0.IS_DEGREE_GRANTING = 'Y'
         AND t0.DEPARTMENT_NAME = 'Mathematics'
         AND t0.DEPARTMENT_CODE = '18'),
     dept_avg AS
    (SELECT DEPARTMENT_CODE, AVG(NUM_ENROLLED_STUDENTS) AS avg_enrolled
     FROM inner_cte
     GROUP BY DEPARTMENT_CODE)
SELECT i.DEPARTMENT_NAME, i.SUBJECT_TITLE, i.NUM_ENROLLED_STUDENTS, i.SCHOOL_NAME, i.window_column
FROM inner_cte i
JOIN dept_avg d ON i.DEPARTMENT_CODE = d.DEPARTMENT_CODE
WHERE i.NUM_ENROLLED_STUDENTS > d.avg_enrolled;
```

### Tables

`SIS_DEPARTMENT`, `TIP_SUBJECT_OFFERED`, `STUDENT_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| subject offered | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |
| Course 18 | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| departments that grant degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| subject title | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| school name | `STUDENT_DEPARTMENT.SCHOOL_NAME` |
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`<br>`STUDENT_DEPARTMENT.DEPARTMENT_CODE` |
| average number of enrolled students for that department | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `STUDENT_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Mathematics" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> List the department name, subject title, number of enrolled students, and school name for each subject offered,  
> along with dense ranks over the department code ordered by department code, for subjects with more than 0 enrolled students in departments that grant degrees, specifically for the Mathematics department (Course 18).

```sql
SELECT t0.DEPARTMENT_NAME, t1.SUBJECT_TITLE, t1.NUM_ENROLLED_STUDENTS, t2.SCHOOL_NAME,
       DENSE_RANK() OVER (PARTITION BY t0.DEPARTMENT_CODE
                          ORDER BY t0.DEPARTMENT_CODE) AS window_column
FROM SIS_DEPARTMENT t0
JOIN TIP_SUBJECT_OFFERED t1 ON t0.DEPARTMENT_CODE = t1.OFFER_DEPT_CODE
JOIN STUDENT_DEPARTMENT t2 ON t1.OFFER_DEPT_CODE = t2.DEPARTMENT_CODE
WHERE t1.NUM_ENROLLED_STUDENTS > 0
    AND t0.IS_DEGREE_GRANTING = 'Y'
    AND t0.DEPARTMENT_NAME = 'Mathematics'
    AND t0.DEPARTMENT_CODE = '18'
```

---

## dw_227

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding the Physics department, Course 8),  
> what is the highest number of students enrolled in any subject offered by that department in the 2022 academic year?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME,
            STDDEV_SAMP(ccso.TOTAL_UNITS) / NULLIF(AVG(ccso.TOTAL_UNITS), 0) AS coefficient_of_variation
     FROM SIS_DEPARTMENT sd
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON sd.DEPARTMENT_CODE = ccso.DEPARTMENT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND ccso.ACADEMIC_YEAR = 2022
         AND sd.DEPARTMENT_CODE <> '8'
     GROUP BY sd.DEPARTMENT_NAME
     HAVING COUNT(ccso.TOTAL_UNITS) > 1)
SELECT sd.DEPARTMENT_NAME, MAX(tso.NUM_ENROLLED_STUDENTS) AS highest_enrollment
FROM SIS_DEPARTMENT sd
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON sd.DEPARTMENT_CODE = ccso.DEPARTMENT_CODE
JOIN TIP_SUBJECT_OFFERED tso ON ccso.SUBJECT_ID = tso.SUBJECT_ID
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND ccso.ACADEMIC_YEAR = 2022
    AND sd.DEPARTMENT_CODE <> '8'
GROUP BY sd.DEPARTMENT_NAME
ORDER BY sd.DEPARTMENT_NAME;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Physics department, Course 8 | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| students enrolled | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subject offered | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID` |
| 2022 academic year | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Physics" is predicated by "TABLE.DEPARTMENT_CODE = '8'"

### Sub-questions

#### 1.

> For each department, give the department name and the coefficient of variation of the total units for subjects offered by that department in the 2022 academic year,  
> but only include departments that are degree-granting and exclude the Physics department (Course 8).

```sql
SELECT sd.DEPARTMENT_NAME, STDDEV_SAMP(ccso.TOTAL_UNITS) / NULLIF(AVG(ccso.TOTAL_UNITS),
                                                               0) AS coefficient_of_variation
FROM SIS_DEPARTMENT sd
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON sd.DEPARTMENT_CODE = ccso.DEPARTMENT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND ccso.ACADEMIC_YEAR = 2022
    AND sd.DEPARTMENT_CODE <> '8'
GROUP BY sd.DEPARTMENT_NAME
HAVING COUNT(ccso.TOTAL_UNITS) > 1
ORDER BY sd.DEPARTMENT_NAME;
```

---

## dw_228

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> what is the highest number of courses listed in the course catalog by any single degree-granting department (excluding the Electrical Engineering and Computer Science department),  
> and what are the school code, school name, and that highest course count?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME, sd.SCHOOL_CODE, sd.SCHOOL_NAME, COUNT(*) AS num_courses
     FROM SIS_DEPARTMENT sd
     JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '6'
     GROUP BY sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME, sd.SCHOOL_CODE, sd.SCHOOL_NAME)
SELECT SCHOOL_CODE, SCHOOL_NAME, MAX(num_courses) AS highest_num_courses
FROM inner_cte
GROUP BY SCHOOL_CODE, SCHOOL_NAME;
```

### Tables

`SIS_ADMIN_DEPARTMENT`, `SIS_DEPARTMENT`, `CIS_COURSE_CATALOG`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `SIS_DEPARTMENT.SCHOOL_CODE`<br>`SIS_DEPARTMENT.SCHOOL_NAME` |
| school code | `SIS_DEPARTMENT.SCHOOL_CODE` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| highest number of courses | `CIS_COURSE_CATALOG.DEPARTMENT_CODE` |
| course catalog | `CIS_COURSE_CATALOG.DEPARTMENT_CODE` |
| degree-granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Electrical Engineering and Computer Science department | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| course count | `CIS_COURSE_CATALOG.DEPARTMENT_CODE` |

### Join keys

- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Electrical Engineering and Computer Science" is predicated by "TABLE.DEPARTMENT_CODE = '6'"

### Sub-questions

#### 1.

> Which three departments that grant degrees have the highest number of courses listed in the course catalog,  
> and what are their department codes and department names?  
> Exclude the Electrical Engineering and Computer Science department (department code '6').

```sql
SELECT sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME, COUNT(*) AS num_courses
FROM SIS_DEPARTMENT sd
JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_CODE <> '6'
GROUP BY sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME
ORDER BY num_courses DESC
LIMIT 3;
```

---

## dw_229

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered in regular terms by the Mathematics department (Course 18),  
> and how does each subject's total units compare to the average for that year?  
> For each subject,  
> show the subject title, total units, the academic year, the average total units for that year, and whether the subject is a 'HIGH_UNIT' (at least 10% greater than average), 'LOW_UNIT' (at least 10% less than average), or 'AVERAGE'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE, COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS
     FROM ACADEMIC_TERMS_ALL
     JOIN ACADEMIC_TERMS ON ACADEMIC_TERMS_ALL.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE
     WHERE ACADEMIC_TERMS.IS_REGULAR_TERM = 'Y'
         AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'),
     year_stats AS
    (SELECT ACADEMIC_YEAR, AVG(TOTAL_UNITS) AS avg_total_units, VARIANCE(TOTAL_UNITS) AS total_units_variance,
            STDDEV(TOTAL_UNITS) AS total_units_stddev
     FROM inner_cte
     GROUP BY ACADEMIC_YEAR)
SELECT i.ACADEMIC_YEAR, i.SUBJECT_TITLE, i.TOTAL_UNITS, y.avg_total_units, y.total_units_variance, y.total_units_stddev,
       CASE WHEN i.TOTAL_UNITS > y.avg_total_units * 1.1 THEN 'HIGH_UNIT' WHEN i.TOTAL_UNITS < y.avg_total_units * 0.9 THEN 'LOW_UNIT' ELSE 'AVERAGE'
       END AS unit_category
FROM inner_cte i
JOIN year_stats y ON i.ACADEMIC_YEAR = y.ACADEMIC_YEAR
ORDER BY i.ACADEMIC_YEAR, i.SUBJECT_TITLE;
```

### Tables

`ACADEMIC_TERMS_ALL`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| average total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS`<br>`ACADEMIC_TERMS.ACADEMIC_YEAR` |
| variance | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS`<br>`ACADEMIC_TERMS.ACADEMIC_YEAR` |
| standard deviation | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS`<br>`ACADEMIC_TERMS.ACADEMIC_YEAR` |
| regular terms | `ACADEMIC_TERMS.IS_REGULAR_TERM` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `ACADEMIC_TERMS_ALL.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the average, variance, and standard deviation of the total units for subjects offered in regular terms by the Mathematics department (Course 18)?

```sql
SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, AVG(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS avg_total_units,
       VARIANCE(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS total_units_variance, STDDEV(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS total_units_stddev
FROM ACADEMIC_TERMS_ALL
JOIN ACADEMIC_TERMS ON ACADEMIC_TERMS_ALL.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE
WHERE ACADEMIC_TERMS.IS_REGULAR_TERM = 'Y'
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ACADEMIC_TERMS.ACADEMIC_YEAR
ORDER BY total_units_variance DESC;
```

---

## dw_230

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For subjects offered in the academic year 2022 that are letter graded and are in the Mathematics department,  
> show the subject title, department name, term description, and the total units, and assign row numbers within a window of 2 preceding and 1 following rows ordered by subject title.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.SUBJECT_TITLE, t0.DEPARTMENT_NAME, t1.TERM_DESCRIPTION,
            ROW_NUMBER() OVER (
                               ORDER BY t0.SUBJECT_TITLE ROWS BETWEEN 2 PRECEDING AND 1 FOLLOWING) AS window_column
     FROM COURSE_CATALOG_SUBJECT_OFFERED t0
     JOIN ACADEMIC_TERMS t1 ON t0.TERM_CODE = t1.TERM_CODE
     WHERE t0.ACADEMIC_YEAR = 2022
         AND t0.GRADE_TYPE = 'L'
         AND t0.DEPARTMENT_NAME = 'Mathematics')
SELECT inner_cte.SUBJECT_TITLE, inner_cte.DEPARTMENT_NAME, inner_cte.TERM_DESCRIPTION, t0.TOTAL_UNITS, inner_cte.window_column
FROM inner_cte
JOIN COURSE_CATALOG_SUBJECT_OFFERED t0 ON inner_cte.SUBJECT_TITLE = t0.SUBJECT_TITLE
AND inner_cte.DEPARTMENT_NAME = t0.DEPARTMENT_NAME
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| department name | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| term description | `ACADEMIC_TERMS.TERM_DESCRIPTION` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| academic year 2022 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| letter graded | `COURSE_CATALOG_SUBJECT_OFFERED.GRADE_TYPE` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For subjects offered in the academic year 2022 that are letter graded and are in the Mathematics department,  
> show the subject title, department name, term description, and assign row numbers within a window of 2 preceding and 1 following rows ordered by subject title.

```sql
SELECT t0.SUBJECT_TITLE, t0.DEPARTMENT_NAME, t1.TERM_DESCRIPTION,
       ROW_NUMBER() OVER (
                          ORDER BY t0.SUBJECT_TITLE ROWS BETWEEN 2 PRECEDING AND 1 FOLLOWING) AS window_column
FROM COURSE_CATALOG_SUBJECT_OFFERED t0
JOIN ACADEMIC_TERMS t1 ON t0.TERM_CODE = t1.TERM_CODE
WHERE t0.ACADEMIC_YEAR = 2022
    AND t0.GRADE_TYPE = 'L'
    AND t0.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_231

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the academic year, the academic year description, the standard deviation (using STDDEV only and never STDDEV_POP) of the total units of subjects offered in regular terms by the Mathematics department, and the school that offered the most such subjects in that year (with the count of subjects from that school),  
> considering only years with more than 5 subjects?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, ss.SCHOOL_NAME, STDDEV(ss.TOTAL_UNITS) AS stddev_total_units,
            COUNT(ss.SUBJECT_ID) AS subject_count
     FROM ACADEMIC_TERMS AT
     JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
     WHERE at.IS_REGULAR_TERM = 'Y'
         AND ss.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, ss.SCHOOL_NAME)
SELECT ic.ACADEMIC_YEAR, ic.ACADEMIC_YEAR_DESC, MAX(ic.stddev_total_units) AS stddev_total_units,
       ic.SCHOOL_NAME AS Most_Prominent_School, ic.subject_count AS School_Subject_Count
FROM inner_cte ic
JOIN
    (SELECT ACADEMIC_YEAR, MAX(subject_count) AS max_subject_count
     FROM inner_cte
     GROUP BY ACADEMIC_YEAR) ranked ON ic.ACADEMIC_YEAR = ranked.ACADEMIC_YEAR
AND ic.subject_count = ranked.max_subject_count
WHERE
        (SELECT SUM(subject_count)
         FROM inner_cte ic2
         WHERE ic2.ACADEMIC_YEAR = ic.ACADEMIC_YEAR) > 5
GROUP BY ic.ACADEMIC_YEAR, ic.ACADEMIC_YEAR_DESC, ic.SCHOOL_NAME, ic.subject_count
ORDER BY ic.ACADEMIC_YEAR;
```

### Tables

`ACADEMIC_TERMS`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| standard deviation of the total units | `SUBJECT_SUMMARY.TOTAL_UNITS` |
| subjects offered in regular terms | `ACADEMIC_TERMS.IS_REGULAR_TERM` |
| Mathematics department | `SUBJECT_SUMMARY.DEPARTMENT_NAME` |
| school that offered the most such subjects | `SUBJECT_SUMMARY.SCHOOL_NAME` |
| count of subjects from that school | `SUBJECT_SUMMARY.SUBJECT_ID` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the academic year, the academic year description and the standard deviation of the total units of subjects offered in regular terms by the Mathematics department,  
> considering only years with more than 5 subjects?

```sql
SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, STDDEV(ss.TOTAL_UNITS) AS stddev_total_units
FROM ACADEMIC_TERMS AT
JOIN SUBJECT_SUMMARY ss ON at.TERM_CODE = ss.TERM_CODE
WHERE at.IS_REGULAR_TERM = 'Y'
    AND ss.DEPARTMENT_NAME = 'Mathematics'
GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC
HAVING COUNT(ss.SUBJECT_ID) > 5;
```

---

## dw_232

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the average and standard deviation (using STDDEV only and never STDDEV_POP) of the number of enrolled students in courses that have at least one associated course material,  
> and for each department also include a grand total row for all departments in the format of (null, total average, total stddev).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT tso.OFFER_DEPT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrolled_students,
            STDDEV(tso.NUM_ENROLLED_STUDENTS) AS stddev_enrolled_students
     FROM TIP_SUBJECT_OFFERED tso
     JOIN TIP_DETAIL td ON tso.SUBJECT_ID = td.SUBJECT_ID
     WHERE td.TIP_MATERIAL_STATUS_KEY IS NOT NULL
     GROUP BY tso.OFFER_DEPT_NAME)
SELECT OFFER_DEPT_NAME, avg_enrolled_students, stddev_enrolled_students
FROM inner_cte
UNION ALL
SELECT NULL AS OFFER_DEPT_NAME, AVG(avg_enrolled_students) AS avg_enrolled_students,
       STDDEV(stddev_enrolled_students) AS stddev_enrolled_students
FROM inner_cte;
```

### Tables

`TIP_SUBJECT_OFFERED`, `TIP_DETAIL`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| department name | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| courses | `TIP_SUBJECT_OFFERED.SUBJECT_ID` |
| course material | `TIP_DETAIL.TIP_MATERIAL_STATUS_KEY` |

### Join keys

- `TIP_DETAIL.SUBJECT_ID` = `TIP_SUBJECT_OFFERED.SUBJECT_ID`

### Domain knowledge

- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For each department, give the department name and find the average and standard deviation of the number of enrolled students in courses that have at least one associated course material,  
> but only for the Chemistry department.

```sql
SELECT tso.OFFER_DEPT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrolled_students,
       STDDEV(tso.NUM_ENROLLED_STUDENTS) AS stddev_enrolled_students
FROM TIP_SUBJECT_OFFERED tso
JOIN TIP_DETAIL td ON tso.SUBJECT_ID = td.SUBJECT_ID
WHERE tso.OFFER_DEPT_NAME = 'Chemistry'
    AND td.TIP_MATERIAL_STATUS_KEY IS NOT NULL
GROUP BY tso.OFFER_DEPT_NAME;
```

---

## dw_233

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the average and standard deviation (using STDDEV only and never STDDEV_POP) of the number of enrolled students in degree-granting courses with more than zero enrolled students, and indicate whether the department is a 'HIGH_ENROLLMENT' department (average enrollment at least 10% greater than the overall average), 'LOW_ENROLLMENT' (at least 10% less than the overall average), or 'AVERAGE'.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrollment,
            STDDEV(tso.NUM_ENROLLED_STUDENTS) AS enrollment_stddev
     FROM TIP_SUBJECT_OFFERED tso
     JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
     JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
     WHERE scd.IS_DEGREE_GRANTING = 'Y'
         AND tso.NUM_ENROLLED_STUDENTS > 0
     GROUP BY sd.DEPARTMENT_NAME)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.avg_enrollment, inner_cte.enrollment_stddev,
       CASE WHEN inner_cte.avg_enrollment > overall.avg_all_enrollment * 1.1 THEN 'HIGH_ENROLLMENT' WHEN inner_cte.avg_enrollment < overall.avg_all_enrollment * 0.9 THEN 'LOW_ENROLLMENT' ELSE 'AVERAGE'
       END AS enrollment_category
FROM inner_cte
CROSS JOIN
    (SELECT AVG(avg_enrollment) AS avg_all_enrollment
     FROM
         (SELECT sd.DEPARTMENT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrollment
          FROM TIP_SUBJECT_OFFERED tso
          JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
          JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
          WHERE scd.IS_DEGREE_GRANTING = 'Y'
              AND tso.NUM_ENROLLED_STUDENTS > 0
          GROUP BY sd.DEPARTMENT_NAME) dept_avgs) overall
ORDER BY inner_cte.enrollment_stddev DESC;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_COURSE_DESCRIPTION`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| degree-granting courses | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| average | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| standard deviation | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| HIGH_ENROLLMENT | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| LOW_ENROLLMENT | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| AVERAGE | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department, give the department name and find the average and standard deviation of the number of enrolled students in courses offered by that department,  
> considering only courses that are degree-granting, have more than zero enrolled students, and are in the Mathematics department (Course 18).

```sql
SELECT sd.DEPARTMENT_NAME, AVG(tso.NUM_ENROLLED_STUDENTS) AS avg_enrollment,
       STDDEV(tso.NUM_ENROLLED_STUDENTS) AS enrollment_stddev
FROM TIP_SUBJECT_OFFERED tso
JOIN SIS_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
JOIN SIS_COURSE_DESCRIPTION scd ON sd.DEPARTMENT_CODE = scd.DEPARTMENT
WHERE scd.IS_DEGREE_GRANTING = 'Y'
    AND tso.NUM_ENROLLED_STUDENTS > 0
    AND sd.DEPARTMENT_NAME = 'Mathematics'
GROUP BY sd.DEPARTMENT_NAME
ORDER BY enrollment_stddev DESC;
```

---

## dw_234

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year and department,  
> provide the academic year, academic year description, department name, the range and variance of the total units for subjects offered in terms that are marked as current in the term parameter table.  
> Also, include subtotals for each academic year (with the department field as 'SUBTOTAL') and a grand total across all years (with the department field as 'TOTAL').  
> Do not repeat the academic year if it is the same as the previous row.  
> Sort the table by academic year and department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC, COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME,
            COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS
     FROM COURSE_CATALOG_SUBJECT_OFFERED
     JOIN ACADEMIC_TERMS ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
     JOIN ACADEMIC_TERM_PARAMETER ON ACADEMIC_TERMS.TERM_CODE = ACADEMIC_TERM_PARAMETER.TERM_CODE
     WHERE ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM = 'Y')
SELECT CASE
           WHEN LAG(academic_year) OVER (
                                         ORDER BY year_sort,
                                         academic_year, dept_sort) = academic_year THEN NULL ELSE academic_year
       END AS academic_year, academic_year_desc, dept, units_range, units_variance
FROM
    (SELECT CASE WHEN GROUPING(ACADEMIC_YEAR) = 1
                     AND GROUPING(DEPARTMENT_NAME) = 1 THEN 9999 ELSE ACADEMIC_YEAR
            END AS year_sort,
            CASE WHEN GROUPING(ACADEMIC_YEAR) = 0
                     AND GROUPING(DEPARTMENT_NAME) = 1 THEN 'SUBTOTAL' WHEN GROUPING(ACADEMIC_YEAR) = 1
                     AND GROUPING(DEPARTMENT_NAME) = 1 THEN 'TOTAL' ELSE DEPARTMENT_NAME
            END AS dept,
            CASE WHEN GROUPING(ACADEMIC_YEAR) = 0
                     AND GROUPING(DEPARTMENT_NAME) = 1 THEN 'zzz' ELSE DEPARTMENT_NAME
            END AS dept_sort, ACADEMIC_YEAR AS academic_year, MAX(TOTAL_UNITS) - MIN(TOTAL_UNITS) AS units_range,
            VARIANCE(TOTAL_UNITS) AS units_variance, MAX(ACADEMIC_YEAR_DESC) AS academic_year_desc
     FROM inner_cte
     GROUP BY ACADEMIC_YEAR, DEPARTMENT_NAME WITH ROLLUP) tbl
ORDER BY year_sort, dept_sort;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `ACADEMIC_TERMS`, `ACADEMIC_TERM_PARAMETER`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| academic year description | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| department name | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects offered | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| terms marked as current | `ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM` |
| term parameter table | `ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `ACADEMIC_TERM_PARAMETER.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year, give the academic year description and calculate the range and variance of the total units for subjects offered in terms that are marked as current in the term parameter table,  
> but only for subjects offered by the Mathematics department (Course 18).

```sql
SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC,
       MAX(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) - MIN(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS units_range, VARIANCE(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS units_variance
FROM COURSE_CATALOG_SUBJECT_OFFERED
JOIN ACADEMIC_TERMS ON COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
JOIN ACADEMIC_TERM_PARAMETER ON ACADEMIC_TERMS.TERM_CODE = ACADEMIC_TERM_PARAMETER.TERM_CODE
WHERE ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM = 'Y'
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC
ORDER BY units_range DESC;
```

---

## dw_235

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each building in the city of CAMBRIDGE that is used as a residence,  
> what is the maximum assignable area among its floors,  
> and what is the building's name?  
> Additionally, what is the total number of rooms in each building?  
> Exclude the Stata building from the results.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT fb.BUILDING_NAME, MAX(ff.ASSIGNABLE_AREA) AS MAX_ASSIGNABLE_AREA, fb.FCLT_BUILDING_KEY
     FROM FCLT_BUILDING_ADDRESS fba
     JOIN FCLT_FLOOR ff ON fba.FCLT_BUILDING_KEY = ff.FCLT_BUILDING_KEY
     JOIN FCLT_BUILDING fb ON ff.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
     WHERE fba.CITY = 'CAMBRIDGE'
         AND fb.BUILDING_TYPE = 'RESIDENT'
         AND fb.BUILDING_NAME <> 'Ray and Maria Stata Center'
     GROUP BY fb.BUILDING_NAME, fb.FCLT_BUILDING_KEY)
SELECT ic.BUILDING_NAME, ic.MAX_ASSIGNABLE_AREA, fb.NUM_OF_ROOMS
FROM inner_cte ic
JOIN FCLT_BUILDING fb ON ic.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY;
```

### Tables

`FCLT_BUILDING_ADDRESS`, `FCLT_FLOOR`, `FCLT_BUILDING`

### Column mapping

| Phrase | Columns |
|---|---|
| building | `FCLT_BUILDING.BUILDING_NAME` |
| city of CAMBRIDGE | `FCLT_BUILDING_ADDRESS.CITY` |
| residence | `FCLT_BUILDING.BUILDING_TYPE` |
| maximum assignable area among its floors | `FCLT_FLOOR.ASSIGNABLE_AREA` |
| building's name | `FCLT_BUILDING.BUILDING_NAME` |
| total number of rooms in each building | `FCLT_BUILDING.NUM_OF_ROOMS` |
| Stata building | `FCLT_BUILDING.BUILDING_NAME` |

### Join keys

- `FCLT_BUILDING_ADDRESS.FCLT_BUILDING_KEY` = `FCLT_FLOOR.FCLT_BUILDING_KEY`
- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_FLOOR.FCLT_BUILDING_KEY`

### Domain knowledge

- "used as a residence" is predicated by "TABLE.BUILDING_TYPE = 'RESIDENT'"
- "Stata building" is predicated by "TABLE.BUILDING_NAME = 'Ray and Maria Stata Center'"

### Sub-questions

#### 1.

> For each building in the city of CAMBRIDGE that is used as a residence,  
> what is the maximum assignable area among its floors,  
> and what is the building's name?  
> Exclude the Stata building from the results.

```sql
SELECT fb.BUILDING_NAME, MAX(ff.ASSIGNABLE_AREA) AS MAX_ASSIGNABLE_AREA
FROM FCLT_BUILDING_ADDRESS fba
JOIN FCLT_FLOOR ff ON fba.FCLT_BUILDING_KEY = ff.FCLT_BUILDING_KEY
JOIN FCLT_BUILDING fb ON ff.FCLT_BUILDING_KEY = fb.FCLT_BUILDING_KEY
WHERE fba.CITY = 'CAMBRIDGE'
    AND fb.BUILDING_TYPE = 'RESIDENT'
    AND fb.BUILDING_NAME <> 'Ray and Maria Stata Center'
GROUP BY fb.BUILDING_NAME
```

---

## dw_236

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For all rooms with an area greater than 400 in the Stata building,  
> show the room key, building room, area, the subject title of the course meeting in that room that is offered by the Computer Science department, the academic year, the rank of each room within its building (ordered by room key), and the number of distinct courses offered by the Computer Science department in each room.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.FCLT_ROOM_KEY, t0.BUILDING_ROOM, t0.AREA, t1.SUBJECT_TITLE, t1.ACADEMIC_YEAR,
            RANK() OVER (PARTITION BY t0.FCLT_BUILDING_KEY
                         ORDER BY t0.FCLT_ROOM_KEY) AS window_column
     FROM FCLT_ROOMS t0
     JOIN COURSE_CATALOG_SUBJECT_OFFERED t1 ON t0.FCLT_ROOM_KEY = t1.MEET_PLACE
     WHERE t0.AREA > 400
         AND t0.FCLT_BUILDING_KEY = 32
         AND t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci')
SELECT inner_cte.FCLT_ROOM_KEY, inner_cte.BUILDING_ROOM, inner_cte.AREA, inner_cte.SUBJECT_TITLE, inner_cte.ACADEMIC_YEAR,
       inner_cte.window_column, RoomCourseCounts.Total_Courses
FROM inner_cte
JOIN
    (SELECT t0.FCLT_ROOM_KEY, COUNT(DISTINCT t1.SUBJECT_NUMBER) AS Total_Courses
     FROM FCLT_ROOMS t0
     JOIN COURSE_CATALOG_SUBJECT_OFFERED t1 ON t0.FCLT_ROOM_KEY = t1.MEET_PLACE
     WHERE t0.AREA > 400
         AND t0.FCLT_BUILDING_KEY = 32
         AND t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'
     GROUP BY t0.FCLT_ROOM_KEY) AS RoomCourseCounts ON inner_cte.FCLT_ROOM_KEY = RoomCourseCounts.FCLT_ROOM_KEY;
```

### Tables

`FCLT_ROOMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| rooms with an area greater than 400 | `FCLT_ROOMS.AREA` |
| Stata building | `FCLT_ROOMS.FCLT_BUILDING_KEY` |
| room key | `FCLT_ROOMS.FCLT_ROOM_KEY` |
| building room | `FCLT_ROOMS.BUILDING_ROOM` |
| area | `FCLT_ROOMS.AREA` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| course meeting in that room | `COURSE_CATALOG_SUBJECT_OFFERED.MEET_PLACE` |
| Computer Science department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| academic year | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| rank of each room within its building (ordered by room key) | `FCLT_ROOMS.FCLT_BUILDING_KEY`<br>`FCLT_ROOMS.FCLT_ROOM_KEY` |
| number of distinct courses offered by the Computer Science department in each room | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_NUMBER`<br>`COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME`<br>`FCLT_ROOMS.FCLT_ROOM_KEY` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.MEET_PLACE` = `FCLT_ROOMS.FCLT_ROOM_KEY`

### Domain knowledge

- "Computer Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"
- "Stata building" is predicated by "TABLE.BUILDING_NAME = 'Ray and Maria Stata Center'"
- "Stata building" is predicated by "TABLE.BUILDING_KEY = '32'"
- "Course 6" is predicated by "TABLE.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'"

### Sub-questions

#### 1.

> For all rooms with an area greater than 400 in the Stata building,  
> show the room key, building room, area, the subject title of the course meeting in that room that is offered by the Computer Science department, the academic year, and the rank of each room within its building (ordered by room key).

```sql
SELECT t0.FCLT_ROOM_KEY, t0.BUILDING_ROOM, t0.AREA, t1.SUBJECT_TITLE, t1.ACADEMIC_YEAR,
       RANK() OVER (PARTITION BY t0.FCLT_BUILDING_KEY
                    ORDER BY t0.FCLT_ROOM_KEY) AS window_column
FROM FCLT_ROOMS t0
JOIN COURSE_CATALOG_SUBJECT_OFFERED t1 ON t0.FCLT_ROOM_KEY = t1.MEET_PLACE
WHERE t0.AREA > 400
    AND t0.FCLT_BUILDING_KEY = 32
    AND t1.DEPARTMENT_NAME = 'Electrical Eng & Computer Sci'
```

---

## dw_237

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> what is the average, range, and variance of the total units for subjects offered by that department,  
> considering only subjects with more than 0 enrolled students and total units greater than 0,  
> and what is the highest average total units among all departments?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT SIS_DEPARTMENT.DEPARTMENT_NAME, AVG(SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS) AS avg_total_units,
            MAX(SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS) - MIN(SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS) AS total_units_range, VARIANCE(SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS) AS total_units_variance
     FROM SIS_DEPARTMENT
     JOIN SUBJECT_OFFERED_SUMMARY ON SIS_DEPARTMENT.DEPARTMENT_CODE = SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE
     WHERE SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS > 0
         AND SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS > 0
     GROUP BY SIS_DEPARTMENT.DEPARTMENT_NAME)
SELECT *, MAX(avg_total_units) OVER () AS highest_avg_total_units
FROM inner_cte
ORDER BY total_units_range DESC;
```

### Tables

`SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| average of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| range of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| variance of the total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| subjects offered by that department | `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE` |
| enrolled students | `SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |
| total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| highest average total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the average, range, and variance of the total units for subjects offered by that department,  
> considering only subjects with more than 0 enrolled students and total units greater than 0,  
> and restrict the results to the Mathematics department (Course 18).

```sql
SELECT SIS_DEPARTMENT.DEPARTMENT_NAME, AVG(SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS) AS avg_total_units,
       MAX(SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS) - MIN(SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS) AS total_units_range, VARIANCE(SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS) AS total_units_variance
FROM SIS_DEPARTMENT
JOIN SUBJECT_OFFERED_SUMMARY ON SIS_DEPARTMENT.DEPARTMENT_CODE = SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE
WHERE SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS > 0
    AND SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS > 0
    AND SIS_DEPARTMENT.DEPARTMENT_NAME = 'Mathematics'
    AND SIS_DEPARTMENT.DEPARTMENT_CODE = '18'
GROUP BY SIS_DEPARTMENT.DEPARTMENT_NAME
ORDER BY total_units_range DESC;
```

---

## dw_238

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For buildings with a building number of 'W85' that are used as a residence,  
> show the floor keys, their dense rank considering the current and 2 preceding rows ordered by the assignable area,  
> and for each building, include a grand total of the number of floors in the format of (building number, null, total floors).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t1.FCLT_FLOOR_KEY, t2.BUILDING_NUMBER,
            dense_rank() OVER (
                               ORDER BY t1.ASSIGNABLE_AREA ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS window_column
     FROM FCLT_BUILDING_ADDRESS t0
     JOIN FCLT_FLOOR t1 ON t0.FCLT_BUILDING_KEY = t1.FCLT_BUILDING_KEY
     JOIN FCLT_BUILDING t2 ON t1.FCLT_BUILDING_KEY = t2.FCLT_BUILDING_KEY
     WHERE t2.BUILDING_NUMBER = 'W85'
         AND t2.BUILDING_TYPE = 'RESIDENT'),
     FloorCounts AS
    (SELECT BUILDING_NUMBER, COUNT(DISTINCT FCLT_FLOOR_KEY) AS total_floors
     FROM inner_cte
     GROUP BY BUILDING_NUMBER)
SELECT i.FCLT_FLOOR_KEY, i.BUILDING_NUMBER, i.window_column
FROM inner_cte i
UNION ALL
SELECT NULL AS FCLT_FLOOR_KEY, f.BUILDING_NUMBER, f.total_floors AS window_column
FROM FloorCounts f
ORDER BY BUILDING_NUMBER, FCLT_FLOOR_KEY
```

### Tables

`FCLT_BUILDING_ADDRESS`, `FCLT_FLOOR`, `FCLT_BUILDING`

### Column mapping

| Phrase | Columns |
|---|---|
| buildings | `FCLT_BUILDING.BUILDING_NUMBER` |
| building number | `FCLT_BUILDING.BUILDING_NUMBER` |
| residence | `FCLT_BUILDING.BUILDING_TYPE` |
| floor keys | `FCLT_FLOOR.FCLT_FLOOR_KEY` |
| assignable area | `FCLT_FLOOR.ASSIGNABLE_AREA` |
| number of floors | `FCLT_FLOOR.FCLT_FLOOR_KEY` |

### Join keys

- `FCLT_BUILDING_ADDRESS.FCLT_BUILDING_KEY` = `FCLT_FLOOR.FCLT_BUILDING_KEY`
- `FCLT_BUILDING.FCLT_BUILDING_KEY` = `FCLT_FLOOR.FCLT_BUILDING_KEY`

### Domain knowledge

- "used as a residence" is predicated by "TABLE.BUILDING_TYPE = 'RESIDENT'"
- No relevant external evidence for 'residential' or 'used as a residence' in the provided list, so none added.

### Sub-questions

#### 1.

> For buildings with a building number of 'W85' that are used as a residence,  
> show the floor keys and their dense rank considering the current and 2 preceding rows ordered by the assignable area.

```sql
SELECT t1.FCLT_FLOOR_KEY,
       dense_rank() OVER (
                          ORDER BY t1.ASSIGNABLE_AREA ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS window_column
FROM FCLT_BUILDING_ADDRESS t0
JOIN FCLT_FLOOR t1 ON t0.FCLT_BUILDING_KEY = t1.FCLT_BUILDING_KEY
JOIN FCLT_BUILDING t2 ON t1.FCLT_BUILDING_KEY = t2.FCLT_BUILDING_KEY
WHERE t2.BUILDING_NUMBER = 'W85'
    AND t2.BUILDING_TYPE = 'RESIDENT'
```

---

## dw_239

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each school,  
> which departments that grant degrees have an average total units of courses (with more than 0 total units) greater than the overall average total units of all such courses in their school?  
> For each such department,  
> show the school name, department name, and the department's average total units.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.SCHOOL_NAME, sd.DEPARTMENT_NAME, sd.DEPARTMENT_CODE, AVG(ccc.TOTAL_UNITS) AS dept_avg_total_units
     FROM SIS_DEPARTMENT sd
     JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND ccc.TOTAL_UNITS > 0
     GROUP BY sd.SCHOOL_NAME, sd.DEPARTMENT_NAME, sd.DEPARTMENT_CODE),
     school_avg AS
    (SELECT SCHOOL_NAME, AVG(dept_avg_total_units) AS school_avg_total_units
     FROM inner_cte
     GROUP BY SCHOOL_NAME)
SELECT i.SCHOOL_NAME, i.DEPARTMENT_NAME, i.dept_avg_total_units
FROM inner_cte i
JOIN school_avg s ON i.SCHOOL_NAME = s.SCHOOL_NAME
WHERE i.dept_avg_total_units > s.school_avg_total_units
ORDER BY i.SCHOOL_NAME, i.dept_avg_total_units DESC;
```

### Tables

`SIS_DEPARTMENT`, `CIS_COURSE_CATALOG`

### Column mapping

| Phrase | Columns |
|---|---|
| school | `SIS_DEPARTMENT.SCHOOL_NAME` |
| departments | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| grant degrees | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| total units of courses | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| department's average total units | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`CIS_COURSE_CATALOG.DEPARTMENT_CODE` |

### Join keys

- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For each school,  
> what are the average, variance, and standard deviation of the total units of courses offered by each department in that school,  
> considering only departments that grant degrees, courses with more than 0 total units,  
> and only for the Mathematics department (Course 18)?

```sql
SELECT sd.SCHOOL_NAME, sd.DEPARTMENT_NAME, AVG(ccc.TOTAL_UNITS) AS avg_total_units,
       VARIANCE(ccc.TOTAL_UNITS) AS total_units_variance, STDDEV(ccc.TOTAL_UNITS) AS total_units_stddev
FROM SIS_DEPARTMENT sd
JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND ccc.TOTAL_UNITS > 0
    AND sd.DEPARTMENT_NAME = 'Mathematics'
    AND sd.DEPARTMENT_CODE = '18'
GROUP BY sd.SCHOOL_NAME, sd.DEPARTMENT_NAME
ORDER BY total_units_variance DESC;
```

---

## dw_240

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name, the average CIP program code for all undergraduate courses offered by that department (as the benchmark),  
> and for each course in that department,  
> show the course name, its CIP program code, and whether the course is a 'HIGH_CIP' (at least 10% greater than the department average), 'LOW_CIP' (at least 10% less than the department average), or 'AVERAGE'.  
> Only include departments that are degree granting and are Mathematics (Course 18).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, c.COURSE, c.CIP_PROGRAM_CODE
     FROM SIS_COURSE_DESCRIPTION c
     JOIN SIS_DEPARTMENT d ON c.DEPARTMENT = d.DEPARTMENT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND c.COURSE_LEVEL = 'U'
         AND d.DEPARTMENT_NAME = 'Mathematics'
         AND d.DEPARTMENT_CODE = '18'),
     dept_benchmark AS
    (SELECT DEPARTMENT_NAME, AVG(CIP_PROGRAM_CODE) AS avg_cip_code
     FROM inner_cte
     GROUP BY DEPARTMENT_NAME)
SELECT i.DEPARTMENT_NAME, d.avg_cip_code, i.COURSE, i.CIP_PROGRAM_CODE,
       CASE WHEN i.CIP_PROGRAM_CODE > d.avg_cip_code * 1.1 THEN 'HIGH_CIP' WHEN i.CIP_PROGRAM_CODE < d.avg_cip_code * 0.9 THEN 'LOW_CIP' ELSE 'AVERAGE'
       END AS cip_category
FROM inner_cte i
JOIN dept_benchmark d ON i.DEPARTMENT_NAME = d.DEPARTMENT_NAME
ORDER BY i.DEPARTMENT_NAME, i.COURSE;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| average CIP program code | `SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE` |
| undergraduate courses | `SIS_COURSE_DESCRIPTION.COURSE_LEVEL` |
| course name | `SIS_COURSE_DESCRIPTION.COURSE` |
| CIP program code | `SIS_COURSE_DESCRIPTION.CIP_PROGRAM_CODE` |
| degree granting | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Mathematics (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_COURSE_DESCRIPTION.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the average, range, and variance of CIP program codes for all undergraduate courses offered by that department,  
> where the department is degree granting and the department is Mathematics (Course 18).

```sql
SELECT d.DEPARTMENT_NAME, AVG(c.CIP_PROGRAM_CODE) AS avg_cip_code,
       MAX(c.CIP_PROGRAM_CODE) - MIN(c.CIP_PROGRAM_CODE) AS cip_code_range, VARIANCE(c.CIP_PROGRAM_CODE) AS cip_code_variance
FROM SIS_COURSE_DESCRIPTION c
JOIN SIS_DEPARTMENT d ON c.DEPARTMENT = d.DEPARTMENT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND c.COURSE_LEVEL = 'U'
    AND d.DEPARTMENT_NAME = 'Mathematics'
    AND d.DEPARTMENT_CODE = '18'
GROUP BY d.DEPARTMENT_NAME
ORDER BY cip_code_range DESC;
```

---

## dw_241

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For subjects offered in the term '2019FA' by the Chemistry department,  
> show the subject title, the dense rank of each subject considering the current and 2 preceding rows ordered by the number of enrolled students descending, the full name of the offering department, and the school name,  
> but only include courses that have course materials.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT tso.SUBJECT_TITLE,
            DENSE_RANK() OVER (
                               ORDER BY tso.NUM_ENROLLED_STUDENTS DESC ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS dense_rank_num_enrolled, sd.DEPARTMENT_FULL_NAME, tso.OFFER_DEPT_CODE
     FROM TIP_SUBJECT_OFFERED tso
     JOIN STUDENT_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
     WHERE tso.TERM_CODE = '2019FA'
         AND tso.OFFER_DEPT_NAME = 'Chemistry'
         AND tso.IS_NO_COURSE_MATERIAL = 'N')
SELECT inner_cte.SUBJECT_TITLE, inner_cte.dense_rank_num_enrolled, inner_cte.DEPARTMENT_FULL_NAME, sd.SCHOOL_NAME
FROM inner_cte
JOIN STUDENT_DEPARTMENT sd ON inner_cte.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE;
```

### Tables

`TIP_SUBJECT_OFFERED`, `STUDENT_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects | `TIP_SUBJECT_OFFERED.SUBJECT_TITLE` |
| term '2019FA' | `TIP_SUBJECT_OFFERED.TERM_CODE` |
| Chemistry department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| full name of the offering department | `STUDENT_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| school name | `STUDENT_DEPARTMENT.SCHOOL_NAME` |
| courses that have course materials | `TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL` |

### Join keys

- `STUDENT_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`

### Domain knowledge

- "courses with materials" is predicated by "TIP_SUBJECT_OFFERED.IS_NO_COURSE_MATERIAL = 'N'"
- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For subjects offered in the term '2019FA' by the Chemistry department,  
> show the subject title and the dense rank of each subject considering the current and 2 preceding rows ordered by the number of enrolled students descending,  
> along with the full name of the offering department,  
> but only include courses that have course materials.

```sql
SELECT tso.SUBJECT_TITLE,
       DENSE_RANK() OVER (
                          ORDER BY tso.NUM_ENROLLED_STUDENTS DESC ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS dense_rank_num_enrolled, sd.DEPARTMENT_FULL_NAME
FROM TIP_SUBJECT_OFFERED tso
JOIN STUDENT_DEPARTMENT sd ON tso.OFFER_DEPT_CODE = sd.DEPARTMENT_CODE
WHERE tso.TERM_CODE = '2019FA'
    AND tso.OFFER_DEPT_NAME = 'Chemistry'
    AND tso.IS_NO_COURSE_MATERIAL = 'N';
```

---

## dw_242

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For subjects offered in the academic year 2024 with total units equal to 12 in the Mathematics department,  
> show the department code, department name, subject code, subject number, subject title, total units, and the deviation of each subject's total units from the average total units of all Mathematics subjects offered in 2024.  
> Assign row numbers within each department ordered by subject code.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.DEPARTMENT_CODE, t0.DEPARTMENT_NAME, t1.SUBJECT_CODE, t1.SUBJECT_NUMBER, t1.SUBJECT_TITLE, t1.TOTAL_UNITS,
            ROW_NUMBER() OVER (PARTITION BY t0.DEPARTMENT_CODE
                               ORDER BY t1.SUBJECT_CODE) AS window_column
     FROM SIS_DEPARTMENT t0
     JOIN COURSE_CATALOG_SUBJECT_OFFERED t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT_CODE
     WHERE t1.ACADEMIC_YEAR = 2024
         AND t1.TOTAL_UNITS = 12
         AND t0.DEPARTMENT_NAME = 'Mathematics'),
     math_avg AS
    (SELECT t0.DEPARTMENT_CODE, AVG(t1.TOTAL_UNITS) AS avg_total_units
     FROM SIS_DEPARTMENT t0
     JOIN COURSE_CATALOG_SUBJECT_OFFERED t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT_CODE
     WHERE t1.ACADEMIC_YEAR = 2024
         AND t0.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY t0.DEPARTMENT_CODE)
SELECT i.DEPARTMENT_CODE, i.DEPARTMENT_NAME, i.SUBJECT_CODE, i.SUBJECT_NUMBER, i.SUBJECT_TITLE, i.TOTAL_UNITS,
       i.window_column, (i.TOTAL_UNITS - m.avg_total_units) AS deviation_from_avg
FROM inner_cte i
JOIN math_avg m ON i.DEPARTMENT_CODE = m.DEPARTMENT_CODE;
```

### Tables

`SIS_DEPARTMENT`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year 2024 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| total units equal to 12 | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| subject code | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` |
| subject number | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_NUMBER` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| average total units of all Mathematics subjects offered in 2024 | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For subjects offered in the academic year 2024 with total units equal to 12 in the Mathematics department,  
> show the department code, department name, subject code, subject number, subject title, total units, and assign row numbers within each department ordered by subject code.  
> Only include subjects from the Mathematics department.

```sql
SELECT t0.DEPARTMENT_CODE, t0.DEPARTMENT_NAME, t1.SUBJECT_CODE, t1.SUBJECT_NUMBER, t1.SUBJECT_TITLE, t1.TOTAL_UNITS,
       ROW_NUMBER() OVER (PARTITION BY t0.DEPARTMENT_CODE
                          ORDER BY t1.SUBJECT_CODE) AS window_column
FROM SIS_DEPARTMENT t0
JOIN COURSE_CATALOG_SUBJECT_OFFERED t1 ON t0.DEPARTMENT_CODE = t1.DEPARTMENT_CODE
WHERE t1.ACADEMIC_YEAR = 2024
    AND t1.TOTAL_UNITS = 12
    AND t0.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_243

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For subjects in the course catalog with a total of 12 units, offered in the fall term, and in the Mathematics department,  
> show the subject code, subject number, department name, subject title, total units, whether the subject is offered in the fall term, the offering department name, the subject enrollment number, the average subject enrollment number for the department as the benchmark, and whether the subject is a 'HIGH_ENROLLMENT' (at least 10% greater than average), 'LOW_ENROLLMENT' (at least 10% less than average), or 'AVERAGE'.  
> Also, assign row numbers within each department ordered by subject code.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT t0.SUBJECT_CODE, t0.SUBJECT_NUMBER, t0.DEPARTMENT_NAME, t0.SUBJECT_TITLE, t0.TOTAL_UNITS,
            t0.IS_OFFERED_FALL_TERM, t1.OFFER_DEPT_NAME, t2.SUBJECT_ENROLLMENT_NUMBER,
            ROW_NUMBER() OVER (PARTITION BY t0.DEPARTMENT_NAME
                               ORDER BY t0.SUBJECT_CODE) AS window_column
     FROM COURSE_CATALOG_SUBJECT_OFFERED t0
     JOIN SUBJECT_OFFERED t1 ON t0.TERM_CODE = t1.TERM_CODE
     JOIN SUBJECT_SUMMARY t2 ON t1.TERM_CODE = t2.TERM_CODE
     WHERE t0.TOTAL_UNITS = 12
         AND t0.IS_OFFERED_FALL_TERM = 'Y'
         AND t0.DEPARTMENT_NAME = 'Mathematics'),
     dept_benchmark AS
    (SELECT DEPARTMENT_NAME, AVG(SUBJECT_ENROLLMENT_NUMBER) AS benchmark
     FROM
         (SELECT t0.DEPARTMENT_NAME, t2.SUBJECT_ENROLLMENT_NUMBER
          FROM COURSE_CATALOG_SUBJECT_OFFERED t0
          JOIN SUBJECT_OFFERED t1 ON t0.TERM_CODE = t1.TERM_CODE
          JOIN SUBJECT_SUMMARY t2 ON t1.TERM_CODE = t2.TERM_CODE
          WHERE t0.TOTAL_UNITS = 12
              AND t0.IS_OFFERED_FALL_TERM = 'Y'
              AND t0.DEPARTMENT_NAME = 'Mathematics') sub
     GROUP BY DEPARTMENT_NAME)
SELECT i.SUBJECT_CODE, i.SUBJECT_NUMBER, i.DEPARTMENT_NAME, i.SUBJECT_TITLE, i.TOTAL_UNITS, i.IS_OFFERED_FALL_TERM,
       i.OFFER_DEPT_NAME, i.SUBJECT_ENROLLMENT_NUMBER, d.benchmark,
       CASE WHEN i.SUBJECT_ENROLLMENT_NUMBER > d.benchmark * 1.1 THEN 'HIGH_ENROLLMENT' WHEN i.SUBJECT_ENROLLMENT_NUMBER < d.benchmark * 0.9 THEN 'LOW_ENROLLMENT' ELSE 'AVERAGE'
       END AS enrollment_category, i.window_column
FROM inner_cte i
JOIN dept_benchmark d ON i.DEPARTMENT_NAME = d.DEPARTMENT_NAME;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `SUBJECT_OFFERED`, `SUBJECT_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| subjects in the course catalog | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE`<br>`COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_NUMBER`<br>`COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME`<br>`COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| total of 12 units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| offered in the fall term | `COURSE_CATALOG_SUBJECT_OFFERED.IS_OFFERED_FALL_TERM` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| subject code | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` |
| subject number | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_NUMBER` |
| department name | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| offering department name | `SUBJECT_OFFERED.OFFER_DEPT_NAME` |
| subject enrollment number | `SUBJECT_SUMMARY.SUBJECT_ENROLLMENT_NUMBER` |
| average subject enrollment number for the department | `SUBJECT_SUMMARY.SUBJECT_ENROLLMENT_NUMBER`<br>`COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| HIGH_ENROLLMENT | `SUBJECT_SUMMARY.SUBJECT_ENROLLMENT_NUMBER` |
| LOW_ENROLLMENT | `SUBJECT_SUMMARY.SUBJECT_ENROLLMENT_NUMBER` |
| AVERAGE | `SUBJECT_SUMMARY.SUBJECT_ENROLLMENT_NUMBER` |
| row numbers within each department ordered by subject code | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME`<br>`COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_CODE` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE` = `SUBJECT_OFFERED.TERM_CODE`
- `SUBJECT_OFFERED.TERM_CODE` = `SUBJECT_SUMMARY.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For subjects in the course catalog with a total of 12 units, offered in the fall term, and in the Mathematics department,  
> show the subject code, subject number, department name, subject title, total units, whether the subject is offered in the fall term, the offering department name, the subject enrollment number, and assign row numbers within each department ordered by subject code.

```sql
SELECT t0.SUBJECT_CODE, t0.SUBJECT_NUMBER, t0.DEPARTMENT_NAME, t0.SUBJECT_TITLE, t0.TOTAL_UNITS, t0.IS_OFFERED_FALL_TERM,
       t1.OFFER_DEPT_NAME, t2.SUBJECT_ENROLLMENT_NUMBER,
       ROW_NUMBER() OVER (PARTITION BY t0.DEPARTMENT_NAME
                          ORDER BY t0.SUBJECT_CODE) AS window_column
FROM COURSE_CATALOG_SUBJECT_OFFERED t0
JOIN SUBJECT_OFFERED t1 ON t0.TERM_CODE = t1.TERM_CODE
JOIN SUBJECT_SUMMARY t2 ON t1.TERM_CODE = t2.TERM_CODE
WHERE t0.TOTAL_UNITS = 12
    AND t0.IS_OFFERED_FALL_TERM = 'Y'
    AND t0.DEPARTMENT_NAME = 'Mathematics'
```

---

## dw_244

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding Mathematics),  
> show the department name, the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the clearing cost collector values for all associated administrative departments,  
> along with the department's full name and school name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_NAME, AVG(a.CLEARING_COST_COLLECTOR) AS avg_clearing_cost_collector,
            VARIANCE(a.CLEARING_COST_COLLECTOR) AS clearing_cost_collector_variance, STDDEV(a.CLEARING_COST_COLLECTOR) AS clearing_cost_collector_stddev
     FROM SIS_DEPARTMENT d
     JOIN SIS_ADMIN_DEPARTMENT a ON d.DEPARTMENT_CODE = a.SIS_ADMIN_DEPARTMENT_CODE
     WHERE d.IS_DEGREE_GRANTING = 'Y'
         AND d.DEPARTMENT_NAME != 'Mathematics'
         AND d.DEPARTMENT_CODE != '18'
     GROUP BY d.DEPARTMENT_NAME)
SELECT ic.DEPARTMENT_NAME, sd.DEPARTMENT_FULL_NAME, sd.SCHOOL_NAME, ic.avg_clearing_cost_collector,
       ic.clearing_cost_collector_variance, ic.clearing_cost_collector_stddev
FROM inner_cte ic
JOIN SIS_DEPARTMENT sd ON ic.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
ORDER BY ic.clearing_cost_collector_variance DESC;
```

### Tables

`SIS_DEPARTMENT`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| average of the clearing cost collector values | `SIS_ADMIN_DEPARTMENT.CLEARING_COST_COLLECTOR` |
| variance of the clearing cost collector values | `SIS_ADMIN_DEPARTMENT.CLEARING_COST_COLLECTOR` |
| standard deviation of the clearing cost collector values | `SIS_ADMIN_DEPARTMENT.CLEARING_COST_COLLECTOR` |
| department's full name | `SIS_DEPARTMENT.DEPARTMENT_FULL_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| Mathematics | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'" and "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For each department,  
> what is the average, variance, and standard deviation of the clearing cost collector values for all associated administrative departments,  
> considering only departments that are degree granting and are not the Mathematics department (Course 18)?

```sql
SELECT d.DEPARTMENT_NAME, AVG(a.CLEARING_COST_COLLECTOR) AS avg_clearing_cost_collector,
       VARIANCE(a.CLEARING_COST_COLLECTOR) AS clearing_cost_collector_variance, STDDEV(a.CLEARING_COST_COLLECTOR) AS clearing_cost_collector_stddev
FROM SIS_DEPARTMENT d
JOIN SIS_ADMIN_DEPARTMENT a ON d.DEPARTMENT_CODE = a.SIS_ADMIN_DEPARTMENT_CODE
WHERE d.IS_DEGREE_GRANTING = 'Y'
    AND d.DEPARTMENT_NAME != 'Mathematics'
    AND d.DEPARTMENT_CODE != '18'
GROUP BY d.DEPARTMENT_NAME
ORDER BY clearing_cost_collector_variance DESC;
```

---

## dw_245

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding Chemistry), that has offered more than 5 subjects,  
> what is the department name, the standard deviation (using STDDEV only and never STDDEV_POP) of the total units of subjects offered, and the most common student year among students in that department?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, STDDEV_SAMP(sos.TOTAL_UNITS) AS stddev_total_units
     FROM SIS_DEPARTMENT sd
     JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_NAME <> 'Chemistry'
     GROUP BY sd.DEPARTMENT_NAME
     HAVING COUNT(sos.SUBJECT_ID) > 5)
SELECT ic.DEPARTMENT_NAME, ic.stddev_total_units, msd.STUDENT_YEAR AS Most_Common_Student_Year
FROM inner_cte ic
LEFT JOIN
    (SELECT sd.DEPARTMENT_NAME, msd.STUDENT_YEAR, COUNT(*) AS year_count,
            ROW_NUMBER() OVER (PARTITION BY sd.DEPARTMENT_NAME
                               ORDER BY COUNT(*) DESC) AS rn
     FROM MIT_STUDENT_DIRECTORY msd
     JOIN SIS_DEPARTMENT sd ON msd.DEPARTMENT = sd.DEPARTMENT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_NAME <> 'Chemistry'
     GROUP BY sd.DEPARTMENT_NAME, msd.STUDENT_YEAR) msd ON ic.DEPARTMENT_NAME = msd.DEPARTMENT_NAME
AND msd.rn = 1
ORDER BY ic.DEPARTMENT_NAME;
```

### Tables

`MIT_STUDENT_DIRECTORY`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.IS_DEGREE_GRANTING`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| excluding Chemistry | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| more than 5 subjects | `SUBJECT_OFFERED_SUMMARY.SUBJECT_ID` |
| standard deviation of the total units of subjects offered | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| most common student year | `MIT_STUDENT_DIRECTORY.STUDENT_YEAR` |
| students in that department | `MIT_STUDENT_DIRECTORY.DEPARTMENT`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `MIT_STUDENT_DIRECTORY.DEPARTMENT` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Course 5" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"

### Sub-questions

#### 1.

> For each department,  
> what is the department name and the standard deviation of the total units of subjects offered by that department,  
> considering only departments that have offered more than 5 subjects, are degree granting, and are not the Chemistry department (Course 5)?

```sql
SELECT sd.DEPARTMENT_NAME, STDDEV_SAMP(sos.TOTAL_UNITS) AS stddev_total_units
FROM SIS_DEPARTMENT sd
JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_NAME <> 'Chemistry'
GROUP BY sd.DEPARTMENT_NAME
HAVING COUNT(sos.SUBJECT_ID) > 5
ORDER BY sd.DEPARTMENT_NAME;
```

---

## dw_246

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department's name, the school name, and calculate the range and variance of the total units for subjects offered by that department in the academic year 2022 and that are also listed in the CIS course catalog,  
> but only include departments that are Mathematics (Course 18).  
> Also, include the department's phone number from the SIS_ADMIN_DEPARTMENT table.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, MAX(ccso.TOTAL_UNITS) - MIN(ccso.TOTAL_UNITS) AS units_range,
            VARIANCE(ccso.TOTAL_UNITS) AS units_variance
     FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
     JOIN SIS_DEPARTMENT sd ON ccso.DEPARTMENT_CODE = sd.DEPARTMENT_CODE
     JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
     WHERE ccso.ACADEMIC_YEAR = 2022
         AND sd.DEPARTMENT_NAME = 'Mathematics'
         AND sd.DEPARTMENT_CODE = '18'
     GROUP BY sd.DEPARTMENT_NAME)
SELECT inner_cte.DEPARTMENT_NAME, sd.SCHOOL_NAME, ad.DEPARTMENT_PHONE_NUMBER, inner_cte.units_range, inner_cte.units_variance
FROM inner_cte
LEFT JOIN SIS_DEPARTMENT sd ON inner_cte.DEPARTMENT_NAME = sd.DEPARTMENT_NAME
LEFT JOIN SIS_ADMIN_DEPARTMENT ad ON sd.DEPARTMENT_CODE = ad.SIS_ADMIN_DEPARTMENT_CODE
ORDER BY inner_cte.units_range DESC;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `CIS_COURSE_CATALOG`

### Column mapping

| Phrase | Columns |
|---|---|
| department's name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| range of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| variance of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects offered by that department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` |
| academic year 2022 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| CIS course catalog | `CIS_COURSE_CATALOG.DEPARTMENT_CODE` |
| departments that are Mathematics (Course 18) | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department's phone number | `SIS_ADMIN_DEPARTMENT.DEPARTMENT_PHONE_NUMBER` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `CIS_COURSE_CATALOG.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For each department,  
> provide the department's name and calculate the range and variance of the total units for subjects offered by that department in the academic year 2022 and that are also listed in the CIS course catalog,  
> but only include departments that are Mathematics (Course 18).

```sql
SELECT sd.DEPARTMENT_NAME, MAX(ccso.TOTAL_UNITS) - MIN(ccso.TOTAL_UNITS) AS units_range,
       VARIANCE(ccso.TOTAL_UNITS) AS units_variance
FROM COURSE_CATALOG_SUBJECT_OFFERED ccso
JOIN SIS_DEPARTMENT sd ON ccso.DEPARTMENT_CODE = sd.DEPARTMENT_CODE
JOIN CIS_COURSE_CATALOG ccc ON sd.DEPARTMENT_CODE = ccc.DEPARTMENT_CODE
WHERE ccso.ACADEMIC_YEAR = 2022
    AND sd.DEPARTMENT_NAME = 'Mathematics'
    AND sd.DEPARTMENT_CODE = '18'
GROUP BY sd.DEPARTMENT_NAME
ORDER BY units_range DESC;
```

---

## dw_247

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> From the top 10 subject codes with the highest number of graduate-level courses in the 'Political Science' department, display each subject code's description, department name, school name, the total count of such courses, and the course description of the most recently added course (by last activity date) for that subject code.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ssc.SUBJECT_CODE_DESC, ssc.DEPARTMENT_NAME AS SUBJECT_DEPT_NAME, ssc.SCHOOL_NAME AS SUBJECT_SCHOOL_NAME,
            scd.COURSE_DESCRIPTION, scd.DEPARTMENT_NAME AS COURSE_DEPT_NAME, scd.SCHOOL_NAME AS COURSE_SCHOOL_NAME,
            scd.COURSE_LEVEL, DENSE_RANK() OVER (
                                                 ORDER BY scd.COURSE_LEVEL) AS course_level_dense_rank
     FROM SIS_SUBJECT_CODE ssc
     JOIN SIS_COURSE_DESCRIPTION scd ON ssc.SUBJECT_CODE = scd.COURSE
     WHERE ssc.SUBJECT_CODE_DESC IS NOT NULL
         AND scd.COURSE_LEVEL = 'G'
         AND scd.DEPARTMENT_NAME = 'Political Science')
SELECT icte.SUBJECT_CODE_DESC, icte.SUBJECT_DEPT_NAME, icte.SUBJECT_SCHOOL_NAME, sc_count.Course_Count,
       latest_course.Latest_COURSE_DESCRIPTION
FROM
    (SELECT SUBJECT_CODE_DESC, SUBJECT_DEPT_NAME, SUBJECT_SCHOOL_NAME, COUNT(*) AS Course_Count
     FROM inner_cte
     GROUP BY SUBJECT_CODE_DESC, SUBJECT_DEPT_NAME, SUBJECT_SCHOOL_NAME
     ORDER BY Course_Count DESC
     LIMIT 10) sc_count
JOIN inner_cte icte ON sc_count.SUBJECT_CODE_DESC = icte.SUBJECT_CODE_DESC
AND sc_count.SUBJECT_DEPT_NAME = icte.SUBJECT_DEPT_NAME
AND sc_count.SUBJECT_SCHOOL_NAME = icte.SUBJECT_SCHOOL_NAME
JOIN
    (SELECT SUBJECT_CODE_DESC, SUBJECT_DEPT_NAME, SUBJECT_SCHOOL_NAME, COURSE_DESCRIPTION AS Latest_COURSE_DESCRIPTION
     FROM
         (SELECT SUBJECT_CODE_DESC, SUBJECT_DEPT_NAME, SUBJECT_SCHOOL_NAME, COURSE_DESCRIPTION,
                 ROW_NUMBER() OVER (PARTITION BY SUBJECT_CODE_DESC, SUBJECT_DEPT_NAME, SUBJECT_SCHOOL_NAME
                                    ORDER BY COURSE_LEVEL DESC, COURSE_DESCRIPTION DESC) AS rn
          FROM inner_cte
          ORDER BY SUBJECT_CODE_DESC, COURSE_LEVEL DESC) ranked
     WHERE rn = 1) latest_course ON sc_count.SUBJECT_CODE_DESC = latest_course.SUBJECT_CODE_DESC
AND sc_count.SUBJECT_DEPT_NAME = latest_course.SUBJECT_DEPT_NAME
AND sc_count.SUBJECT_SCHOOL_NAME = latest_course.SUBJECT_SCHOOL_NAME
ORDER BY sc_count.Course_Count DESC;
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_COURSE_DESCRIPTION`

### Column mapping

| Phrase | Columns |
|---|---|
| subject codes | `SIS_SUBJECT_CODE.SUBJECT_CODE_DESC` |
| subject code's description | `SIS_SUBJECT_CODE.SUBJECT_CODE_DESC` |
| department name | `SIS_SUBJECT_CODE.DEPARTMENT_NAME`<br>`SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| school name | `SIS_SUBJECT_CODE.SCHOOL_NAME`<br>`SIS_COURSE_DESCRIPTION.SCHOOL_NAME` |
| graduate-level courses | `SIS_COURSE_DESCRIPTION.COURSE_LEVEL` |
| Political Science | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| total count of such courses | `SIS_COURSE_DESCRIPTION.COURSE_LEVEL`<br>`SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME`<br>`SIS_SUBJECT_CODE.SUBJECT_CODE_DESC` |
| course description of the most recently added course | `SIS_COURSE_DESCRIPTION.COURSE_DESCRIPTION` |

### Join keys

- `SIS_COURSE_DESCRIPTION.COURSE` = `SIS_SUBJECT_CODE.SUBJECT_CODE`
- `SIS_COURSE_DESCRIPTION.COURSE` = `SIS_SUBJECT_CODE.COURSE_NUMBER`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Course 17" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"

### Sub-questions

#### 1.

> List the subject code description, department name, and school name from the subject code table, and the course description, department name, school name, and the course level,  
> along with dense ranks over the course level ordered by course level, for courses where the subject code description is not null, the course level is 'G', and the department name is 'Political Science' (Course 17).

```sql
SELECT ssc.SUBJECT_CODE_DESC, ssc.DEPARTMENT_NAME AS SUBJECT_DEPT_NAME, ssc.SCHOOL_NAME AS SUBJECT_SCHOOL_NAME,
       scd.COURSE_DESCRIPTION, scd.DEPARTMENT_NAME AS COURSE_DEPT_NAME, scd.SCHOOL_NAME AS COURSE_SCHOOL_NAME,
       scd.COURSE_LEVEL, DENSE_RANK() OVER (
                                            ORDER BY scd.COURSE_LEVEL) AS course_level_dense_rank
FROM SIS_SUBJECT_CODE ssc
JOIN SIS_COURSE_DESCRIPTION scd ON ssc.SUBJECT_CODE = scd.COURSE
WHERE ssc.SUBJECT_CODE_DESC IS NOT NULL
    AND scd.COURSE_LEVEL = 'G'
    AND scd.DEPARTMENT_NAME = 'Political Science' ;
```

---

## dw_248

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the description of the academic year and the variance of the total units for all subjects offered in terms that are regular terms, have a term status of 'Previous', and are offered by the Mathematics department,  
> where this variance is greater than the overall variance of total units for all Mathematics subjects in regular, previous terms?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC,
            VARIANCE(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS total_units_variance
     FROM ACADEMIC_TERMS_ALL
     JOIN ACADEMIC_TERMS ON ACADEMIC_TERMS_ALL.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE
     WHERE ACADEMIC_TERMS.IS_REGULAR_TERM = 'Y'
         AND ACADEMIC_TERMS.TERM_STATUS = 'Previous'
         AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC)
SELECT ACADEMIC_YEAR, ACADEMIC_YEAR_DESC, total_units_variance
FROM inner_cte
WHERE total_units_variance >
        (SELECT VARIANCE(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS)
         FROM ACADEMIC_TERMS_ALL
         JOIN ACADEMIC_TERMS ON ACADEMIC_TERMS_ALL.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
         JOIN COURSE_CATALOG_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE
         WHERE ACADEMIC_TERMS.IS_REGULAR_TERM = 'Y'
             AND ACADEMIC_TERMS.TERM_STATUS = 'Previous'
             AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics')
ORDER BY total_units_variance DESC;
```

### Tables

`ACADEMIC_TERMS_ALL`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR` |
| description of the academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| variance of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects offered | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| regular terms | `ACADEMIC_TERMS.IS_REGULAR_TERM` |
| term status of 'Previous' | `ACADEMIC_TERMS.TERM_STATUS` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `ACADEMIC_TERMS_ALL.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the description of the academic year and the variance of the total units for all subjects offered in terms that are regular terms, have a term status of 'Previous', and are offered by the Mathematics department?

```sql
SELECT ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC,
       VARIANCE(COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS) AS total_units_variance
FROM ACADEMIC_TERMS_ALL
JOIN ACADEMIC_TERMS ON ACADEMIC_TERMS_ALL.TERM_CODE = ACADEMIC_TERMS.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ON ACADEMIC_TERMS.TERM_CODE = COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE
WHERE ACADEMIC_TERMS.IS_REGULAR_TERM = 'Y'
    AND ACADEMIC_TERMS.TERM_STATUS = 'Previous'
    AND COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ACADEMIC_TERMS.ACADEMIC_YEAR, ACADEMIC_TERMS.ACADEMIC_YEAR_DESC
ORDER BY total_units_variance DESC;
```

---

## dw_249

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> From the top 10 departments with the highest total number of enrolled students in courses offered by the School of Engineering or School of Science, display each department's name, the total number of enrolled students, the school name, and the course with the highest enrollment in that department,  
> along with the number of students enrolled in that course.  
> Only include departments that grant degrees or the Department of Mathematics,  
> and only consider departments where the total number of enrolled students is greater than 20.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT scd.DEPARTMENT_NAME, scd.SCHOOL_NAME, SUM(lso.NUM_ENROLLED_STUDENTS) AS total_enrolled_students
     FROM SIS_COURSE_DESCRIPTION scd
     JOIN SIS_SUBJECT_CODE ssc ON scd.COURSE = ssc.COURSE_NUMBER
     JOIN LIBRARY_SUBJECT_OFFERED lso ON ssc.COURSE_NUMBER = lso.COURSE_NUMBER
     WHERE scd.IS_DEGREE_GRANTING = 'Y'
         AND (scd.SCHOOL_NAME IN ('Engineering', 'Science')
              OR scd.DEPARTMENT_NAME = 'Mathematics')
     GROUP BY scd.DEPARTMENT_NAME, scd.SCHOOL_NAME
     HAVING total_enrolled_students > 20)
SELECT icte.DEPARTMENT_NAME, icte.total_enrolled_students, icte.SCHOOL_NAME,
       top_course.COURSE_NUMBER AS Most_Enrolled_Course, top_course.max_enrollment AS Course_Enrollment
FROM inner_cte icte
LEFT JOIN
    (SELECT scd.DEPARTMENT_NAME, lso.COURSE_NUMBER, lso.NUM_ENROLLED_STUDENTS AS max_enrollment,
            ROW_NUMBER() OVER (PARTITION BY scd.DEPARTMENT_NAME
                               ORDER BY lso.NUM_ENROLLED_STUDENTS DESC) AS rn
     FROM SIS_COURSE_DESCRIPTION scd
     JOIN SIS_SUBJECT_CODE ssc ON scd.COURSE = ssc.COURSE_NUMBER
     JOIN LIBRARY_SUBJECT_OFFERED lso ON ssc.COURSE_NUMBER = lso.COURSE_NUMBER
     WHERE scd.IS_DEGREE_GRANTING = 'Y'
         AND (scd.SCHOOL_NAME IN ('Engineering', 'Science')
              OR scd.DEPARTMENT_NAME = 'Mathematics')) top_course ON icte.DEPARTMENT_NAME = top_course.DEPARTMENT_NAME
AND top_course.rn = 1
ORDER BY icte.total_enrolled_students DESC
LIMIT 10;
```

### Tables

`SIS_COURSE_DESCRIPTION`, `SIS_SUBJECT_CODE`, `LIBRARY_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| departments | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| department's name | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |
| total number of enrolled students | `LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| school name | `SIS_COURSE_DESCRIPTION.SCHOOL_NAME` |
| course with the highest enrollment | `LIBRARY_SUBJECT_OFFERED.COURSE_NUMBER` |
| number of students enrolled in that course | `LIBRARY_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| School of Engineering | `SIS_COURSE_DESCRIPTION.SCHOOL_NAME` |
| School of Science | `SIS_COURSE_DESCRIPTION.SCHOOL_NAME` |
| departments that grant degrees | `SIS_COURSE_DESCRIPTION.IS_DEGREE_GRANTING` |
| Department of Mathematics | `SIS_COURSE_DESCRIPTION.DEPARTMENT_NAME` |

### Join keys

- `SIS_COURSE_DESCRIPTION.COURSE` = `SIS_SUBJECT_CODE.COURSE_NUMBER`
- `LIBRARY_SUBJECT_OFFERED.COURSE_NUMBER` = `SIS_SUBJECT_CODE.COURSE_NUMBER`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department, give the department name and calculate the total number of enrolled students in courses offered by the department of Engineering or Science,  
> where the total number of enrolled students is greater than 20,  
> and restrict the results to departments that grant degrees and to the Department of Mathematics.

```sql
SELECT scd.DEPARTMENT_NAME, SUM(lso.NUM_ENROLLED_STUDENTS) AS total_enrolled_students
FROM SIS_COURSE_DESCRIPTION scd
JOIN SIS_SUBJECT_CODE ssc ON scd.COURSE = ssc.COURSE_NUMBER
JOIN LIBRARY_SUBJECT_OFFERED lso ON ssc.COURSE_NUMBER = lso.COURSE_NUMBER
WHERE scd.IS_DEGREE_GRANTING = 'Y'
    AND (scd.SCHOOL_NAME IN ('Engineering', 'Science')
         OR scd.DEPARTMENT_NAME = 'Mathematics')
GROUP BY scd.DEPARTMENT_NAME
HAVING total_enrolled_students > 20;
```

---

## dw_250

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> what is the department code, department name, and the total number of enrolled students in all subjects offered by that department,  
> considering only departments where the total enrollment is more than one standard deviation (using STDDEV only and never STDDEV_POP) above the mean total enrollment across all departments,  
> and where the department is Mathematics (department code '18')?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME, SUM(tso.NUM_ENROLLED_STUDENTS) AS total_enrollment
     FROM SIS_DEPARTMENT sd
     JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
     JOIN STUDENT_DEPARTMENT std ON tso.OFFER_DEPT_CODE = std.DEPARTMENT_CODE
     WHERE sd.DEPARTMENT_CODE = '18'
     GROUP BY sd.DEPARTMENT_CODE, sd.DEPARTMENT_NAME
     HAVING SUM(tso.NUM_ENROLLED_STUDENTS) >
         (SELECT AVG(total_enrollment) + STDDEV(total_enrollment)
          FROM
              (SELECT SUM(tso2.NUM_ENROLLED_STUDENTS) AS total_enrollment
               FROM SIS_DEPARTMENT sd2
               JOIN TIP_SUBJECT_OFFERED tso2 ON sd2.DEPARTMENT_CODE = tso2.OFFER_DEPT_CODE
               JOIN STUDENT_DEPARTMENT std2 ON tso2.OFFER_DEPT_CODE = std2.DEPARTMENT_CODE
               GROUP BY sd2.DEPARTMENT_CODE) sub))
SELECT DEPARTMENT_CODE, DEPARTMENT_NAME, total_enrollment
FROM inner_cte;
```

### Tables

`SIS_DEPARTMENT`, `TIP_SUBJECT_OFFERED`, `STUDENT_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| total number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subjects offered by that department | `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE` |
| departments | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| Mathematics (department code '18') | `SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `STUDENT_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Mathematics" is predicated by "TABLE.DEPARTMENT_CODE = '18'"

### Sub-questions

#### 1.

> For each department,  
> what is the department code and the total number of enrolled students in all subjects offered by that department,  
> considering only departments where the total enrollment is more than one standard deviation above the mean total enrollment across all departments,  
> and where the department is Mathematics (department code '18')?

```sql
SELECT sd.DEPARTMENT_CODE, SUM(tso.NUM_ENROLLED_STUDENTS) AS total_enrollment
FROM SIS_DEPARTMENT sd
JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
JOIN STUDENT_DEPARTMENT std ON tso.OFFER_DEPT_CODE = std.DEPARTMENT_CODE
WHERE sd.DEPARTMENT_CODE = '18'
GROUP BY sd.DEPARTMENT_CODE
HAVING SUM(tso.NUM_ENROLLED_STUDENTS) >
    (SELECT AVG(total_enrollment) + STDDEV(total_enrollment)
     FROM
         (SELECT SUM(tso2.NUM_ENROLLED_STUDENTS) AS total_enrollment
          FROM SIS_DEPARTMENT sd2
          JOIN TIP_SUBJECT_OFFERED tso2 ON sd2.DEPARTMENT_CODE = tso2.OFFER_DEPT_CODE
          JOIN STUDENT_DEPARTMENT std2 ON tso2.OFFER_DEPT_CODE = std2.DEPARTMENT_CODE
          GROUP BY sd2.DEPARTMENT_CODE) sub);
```

---

## dw_251

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what is the variance and standard deviation (using STDDEV only and never STDDEV_POP) of the maximum enrollment for IAP activities offered in that year by the Mathematics department,  
> considering only activities that require advance sign-up and are not cancelled?  
> Also, provide the academic year description, the department phone number, and the school name.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, VARIANCE(isd.MAX_ENROLLMENT) AS max_enrollment_variance,
            STDDEV(isd.MAX_ENROLLMENT) AS max_enrollment_stddev
     FROM IAP_SUBJECT_DETAIL isd
     JOIN ACADEMIC_TERMS_ALL ata ON isd.TERM_CODE = ata.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON ata.TERM_CODE = ccso.TERM_CODE
     WHERE isd.ENROLLMENT_TYPE = 'Advance sign-up required'
         AND isd.IS_CANCELLED = 'N'
         AND isd.MAX_ENROLLMENT IS NOT NULL
         AND ccso.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC)
SELECT ic.ACADEMIC_YEAR, ic.ACADEMIC_YEAR_DESC, ic.max_enrollment_variance, ic.max_enrollment_stddev,
       ad.DEPARTMENT_PHONE_NUMBER AS department_phone, sd.SCHOOL_NAME AS school_name
FROM inner_cte ic
LEFT JOIN SIS_DEPARTMENT sd ON sd.DEPARTMENT_NAME = 'Mathematics'
LEFT JOIN SIS_ADMIN_DEPARTMENT ad ON sd.DEPARTMENT_CODE = ad.SIS_ADMIN_DEPARTMENT_CODE
ORDER BY ic.max_enrollment_variance DESC;
```

### Tables

`IAP_SUBJECT_DETAIL`, `ACADEMIC_TERMS_ALL`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| variance of the maximum enrollment | `IAP_SUBJECT_DETAIL.MAX_ENROLLMENT` |
| standard deviation of the maximum enrollment | `IAP_SUBJECT_DETAIL.MAX_ENROLLMENT` |
| IAP activities | `IAP_SUBJECT_DETAIL.MAX_ENROLLMENT` |
| offered in that year | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR` |
| Mathematics department | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |
| require advance sign-up | `IAP_SUBJECT_DETAIL.ENROLLMENT_TYPE` |
| not cancelled | `IAP_SUBJECT_DETAIL.IS_CANCELLED` |
| academic year description | `ACADEMIC_TERMS_ALL.ACADEMIC_YEAR_DESC` |
| department phone number | `SIS_ADMIN_DEPARTMENT.DEPARTMENT_PHONE_NUMBER` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |

### Join keys

- `ACADEMIC_TERMS_ALL.TERM_CODE` = `IAP_SUBJECT_DETAIL.TERM_CODE`
- `ACADEMIC_TERMS_ALL.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what is the variance and standard deviation of the maximum enrollment for IAP activities offered in that year by the Mathematics department,  
> considering only activities that require advance sign-up and are not cancelled?  
> Also, provide the academic year description.

```sql
SELECT ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC, VARIANCE(isd.MAX_ENROLLMENT) AS max_enrollment_variance,
       STDDEV(isd.MAX_ENROLLMENT) AS max_enrollment_stddev
FROM IAP_SUBJECT_DETAIL isd
JOIN ACADEMIC_TERMS_ALL ata ON isd.TERM_CODE = ata.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON ata.TERM_CODE = ccso.TERM_CODE
WHERE isd.ENROLLMENT_TYPE = 'Advance sign-up required'
    AND isd.IS_CANCELLED = 'N'
    AND isd.MAX_ENROLLMENT IS NOT NULL
    AND ccso.DEPARTMENT_NAME = 'Mathematics'
GROUP BY ata.ACADEMIC_YEAR, ata.ACADEMIC_YEAR_DESC
ORDER BY max_enrollment_variance DESC;
```

---

## dw_252

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department name and the total number of units for courses in the "Engineering" or "Non-MIT" schools,  
> where the total units for the department is greater than 1000,  
> and restrict the results to departments that are not "Political Science" (Course 17).  
> Additionally,  
> for each such department,  
> list the number of distinct courses offered in the most recent academic year available.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT s.DEPARTMENT_NAME, SUM(c.TOTAL_UNITS) AS total_units
     FROM SIS_SUBJECT_CODE s
     JOIN CIS_COURSE_CATALOG c ON s.SUBJECT_CODE = c.SUBJECT_CODE
     WHERE s.SCHOOL_NAME IN ('Engineering', 'Non-MIT')
         AND s.DEPARTMENT_NAME <> 'Political Science'
     GROUP BY s.DEPARTMENT_NAME
     HAVING SUM(c.TOTAL_UNITS) > 1000)
SELECT ic.DEPARTMENT_NAME, ic.total_units, COUNT(DISTINCT c.SUBJECT_NUMBER) AS num_courses_latest_year
FROM inner_cte ic
JOIN SIS_SUBJECT_CODE s ON ic.DEPARTMENT_NAME = s.DEPARTMENT_NAME
JOIN CIS_COURSE_CATALOG c ON s.SUBJECT_CODE = c.SUBJECT_CODE
WHERE c.ACADEMIC_YEAR =
        (SELECT MAX(ACADEMIC_YEAR)
         FROM CIS_COURSE_CATALOG)
GROUP BY ic.DEPARTMENT_NAME, ic.total_units
```

### Tables

`SIS_SUBJECT_CODE`, `CIS_COURSE_CATALOG`

### Column mapping

| Phrase | Columns |
|---|---|
| department | `SIS_SUBJECT_CODE.DEPARTMENT_NAME` |
| department name | `SIS_SUBJECT_CODE.DEPARTMENT_NAME` |
| total number of units | `CIS_COURSE_CATALOG.TOTAL_UNITS` |
| courses | `CIS_COURSE_CATALOG.SUBJECT_NUMBER` |
| Engineering | `SIS_SUBJECT_CODE.SCHOOL_NAME` |
| Non-MIT | `SIS_SUBJECT_CODE.SCHOOL_NAME` |
| Political Science | `SIS_SUBJECT_CODE.DEPARTMENT_NAME` |
| most recent academic year | `CIS_COURSE_CATALOG.ACADEMIC_YEAR` |
| number of distinct courses | `CIS_COURSE_CATALOG.SUBJECT_NUMBER` |

### Join keys

- `CIS_COURSE_CATALOG.SUBJECT_CODE` = `SIS_SUBJECT_CODE.SUBJECT_CODE`

### Domain knowledge

- "Political Science" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"
- "Course 17" is predicated by "TABLE.DEPARTMENT_NAME = 'Political Science'"

### Sub-questions

#### 1.

> For each department,  
> provide the department name and calculate the total number of units for courses in the "Engineering" or "Non-MIT" schools,  
> where the total units for the department is greater than 1000,  
> and restrict the results to departments that are not "Political Science" (Course 17).

```sql
SELECT s.DEPARTMENT_NAME, SUM(c.TOTAL_UNITS) AS total_units
FROM SIS_SUBJECT_CODE s
JOIN CIS_COURSE_CATALOG c ON s.SUBJECT_CODE = c.SUBJECT_CODE
WHERE s.SCHOOL_NAME IN ('Engineering', 'Non-MIT')
    AND s.DEPARTMENT_NAME <> 'Political Science'
GROUP BY s.DEPARTMENT_NAME
HAVING SUM(c.TOTAL_UNITS) > 1000;
```

---

## dw_253

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department in the Mathematics department,  
> what is the highest number of total units among subjects they offered in 2022?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT c.DEPARTMENT_CODE, d.DEPARTMENT_NAME, c.SUBJECT_ID, s.TOTAL_UNITS
     FROM COURSE_CATALOG_SUBJECT_OFFERED c
     JOIN SIS_DEPARTMENT d ON c.DEPARTMENT_CODE = d.DEPARTMENT_CODE
     JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
     AND c.SUBJECT_ID = s.SUBJECT_ID
     WHERE c.ACADEMIC_YEAR = 2022
         AND d.IS_DEGREE_GRANTING = 'Y'
         AND d.DEPARTMENT_NAME = 'Mathematics')
SELECT DEPARTMENT_NAME, MAX(TOTAL_UNITS) AS highest_total_units
FROM inner_cte
GROUP BY DEPARTMENT_NAME;
```

### Tables

`COURSE_CATALOG_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| Mathematics department | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| subjects they offered | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_ID`<br>`SUBJECT_OFFERED_SUMMARY.SUBJECT_ID` |
| 2022 | `COURSE_CATALOG_SUBJECT_OFFERED.ACADEMIC_YEAR` |
| total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |
| highest number of total units | `SUBJECT_OFFERED_SUMMARY.TOTAL_UNITS` |

### Join keys

- `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> How many subjects offered in 2022 by departments that are degree-granting and are in the Mathematics department had more than 6 total units?

```sql
SELECT COUNT(DISTINCT c.SUBJECT_ID) AS num_subjects
FROM COURSE_CATALOG_SUBJECT_OFFERED c
JOIN SIS_DEPARTMENT d ON c.DEPARTMENT_CODE = d.DEPARTMENT_CODE
JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
AND c.SUBJECT_ID = s.SUBJECT_ID
WHERE c.ACADEMIC_YEAR = 2022
    AND d.IS_DEGREE_GRANTING = 'Y'
    AND d.DEPARTMENT_NAME = 'Mathematics'
    AND s.TOTAL_UNITS > 6;
```

---

## dw_254

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each academic year,  
> what are the average, variance, and standard deviation (using STDDEV only and never STDDEV_POP) of the total units for subjects offered in the current term by the Mathematics department (Course 18),  
> and for each subject,  
> show its subject title, total units, and whether its total units are 'HIGH_UNIT' (at least 10% greater than the average), 'LOW_UNIT' (at least 10% less than the average), or 'AVERAGE_UNIT'?  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, AVG(ccso.TOTAL_UNITS) AS avg_total_units,
            VARIANCE(ccso.TOTAL_UNITS) AS total_units_variance, STDDEV(ccso.TOTAL_UNITS) AS total_units_stddev
     FROM ACADEMIC_TERM_PARAMETER atp
     JOIN ACADEMIC_TERMS AT ON atp.TERM_CODE = at.TERM_CODE
     JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
     WHERE atp.IS_CURRENT_TERM = 'Y'
         AND ccso.TOTAL_UNITS > 0
         AND ccso.DEPARTMENT_NAME = 'Mathematics'
     GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC)
SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, ccso.SUBJECT_TITLE, ccso.TOTAL_UNITS, cte.avg_total_units,
       cte.total_units_variance, cte.total_units_stddev,
       CASE WHEN ccso.TOTAL_UNITS > cte.avg_total_units * 1.1 THEN 'HIGH_UNIT' WHEN ccso.TOTAL_UNITS < cte.avg_total_units * 0.9 THEN 'LOW_UNIT' ELSE 'AVERAGE_UNIT'
       END AS unit_category
FROM ACADEMIC_TERM_PARAMETER atp
JOIN ACADEMIC_TERMS AT ON atp.TERM_CODE = at.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
JOIN inner_cte cte ON at.ACADEMIC_YEAR = cte.ACADEMIC_YEAR
AND at.ACADEMIC_YEAR_DESC = cte.ACADEMIC_YEAR_DESC
WHERE atp.IS_CURRENT_TERM = 'Y'
    AND ccso.TOTAL_UNITS > 0
    AND ccso.DEPARTMENT_NAME = 'Mathematics'
ORDER BY at.ACADEMIC_YEAR, ccso.SUBJECT_TITLE;
```

### Tables

`ACADEMIC_TERM_PARAMETER`, `ACADEMIC_TERMS`, `COURSE_CATALOG_SUBJECT_OFFERED`

### Column mapping

| Phrase | Columns |
|---|---|
| academic year | `ACADEMIC_TERMS.ACADEMIC_YEAR`<br>`ACADEMIC_TERMS.ACADEMIC_YEAR_DESC` |
| average of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| variance of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| standard deviation of the total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| subjects | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| subject title | `COURSE_CATALOG_SUBJECT_OFFERED.SUBJECT_TITLE` |
| total units | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| HIGH_UNIT | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| LOW_UNIT | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| AVERAGE_UNIT | `COURSE_CATALOG_SUBJECT_OFFERED.TOTAL_UNITS` |
| current term | `ACADEMIC_TERM_PARAMETER.IS_CURRENT_TERM` |
| Mathematics department (Course 18) | `COURSE_CATALOG_SUBJECT_OFFERED.DEPARTMENT_NAME` |

### Join keys

- `ACADEMIC_TERMS.TERM_CODE` = `ACADEMIC_TERM_PARAMETER.TERM_CODE`
- `ACADEMIC_TERMS.TERM_CODE` = `COURSE_CATALOG_SUBJECT_OFFERED.EFFECTIVE_TERM_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each academic year,  
> what are the average, variance, and standard deviation of the total units for subjects offered in the current term by the Mathematics department (Course 18),  
> including the academic year description?

```sql
SELECT at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC, AVG(ccso.TOTAL_UNITS) AS avg_total_units,
       VARIANCE(ccso.TOTAL_UNITS) AS total_units_variance, STDDEV(ccso.TOTAL_UNITS) AS total_units_stddev
FROM ACADEMIC_TERM_PARAMETER atp
JOIN ACADEMIC_TERMS AT ON atp.TERM_CODE = at.TERM_CODE
JOIN COURSE_CATALOG_SUBJECT_OFFERED ccso ON at.TERM_CODE = ccso.EFFECTIVE_TERM_CODE
WHERE atp.IS_CURRENT_TERM = 'Y'
    AND ccso.TOTAL_UNITS > 0
    AND ccso.DEPARTMENT_NAME = 'Mathematics'
GROUP BY at.ACADEMIC_YEAR, at.ACADEMIC_YEAR_DESC
ORDER BY total_units_variance DESC;
```

---

## dw_255

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each degree-granting department (excluding Chemistry),  
> list the department name, the range and variance of the number of enrolled students in subjects offered by that department, the full name of the corresponding administrative department, and the total number of distinct subjects offered by that department.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_NAME, MAX(tso.NUM_ENROLLED_STUDENTS) - MIN(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_range,
            VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_variance, sad.SIS_ADMIN_DEPARTMENT_NAME
     FROM SIS_DEPARTMENT sd
     JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
     LEFT JOIN SIS_ADMIN_DEPARTMENT sad ON sd.DEPARTMENT_CODE = sad.SIS_ADMIN_DEPARTMENT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '5'
     GROUP BY sd.DEPARTMENT_NAME, sad.SIS_ADMIN_DEPARTMENT_NAME)
SELECT inner_cte.DEPARTMENT_NAME, inner_cte.enrolled_students_range, inner_cte.enrolled_students_variance,
       inner_cte.SIS_ADMIN_DEPARTMENT_NAME, subj_counts.total_subjects
FROM inner_cte
JOIN
    (SELECT sd.DEPARTMENT_NAME, COUNT(DISTINCT tso.SUBJECT_ID) AS total_subjects
     FROM SIS_DEPARTMENT sd
     JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
     WHERE sd.IS_DEGREE_GRANTING = 'Y'
         AND sd.DEPARTMENT_CODE <> '5'
     GROUP BY sd.DEPARTMENT_NAME) subj_counts ON inner_cte.DEPARTMENT_NAME = subj_counts.DEPARTMENT_NAME
ORDER BY inner_cte.DEPARTMENT_NAME;
```

### Tables

`TIP_SUBJECT_OFFERED`, `SIS_DEPARTMENT`, `SIS_ADMIN_DEPARTMENT`

### Column mapping

| Phrase | Columns |
|---|---|
| degree-granting department | `SIS_DEPARTMENT.DEPARTMENT_NAME`<br>`SIS_DEPARTMENT.IS_DEGREE_GRANTING` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| number of enrolled students | `TIP_SUBJECT_OFFERED.NUM_ENROLLED_STUDENTS` |
| subjects offered by that department | `TIP_SUBJECT_OFFERED.SUBJECT_ID`<br>`TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE` |
| administrative department full name | `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_NAME` |
| distinct subjects offered | `TIP_SUBJECT_OFFERED.SUBJECT_ID` |
| excluding Chemistry | `SIS_DEPARTMENT.DEPARTMENT_CODE` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `TIP_SUBJECT_OFFERED.OFFER_DEPT_CODE`
- `SIS_ADMIN_DEPARTMENT.SIS_ADMIN_DEPARTMENT_CODE` = `SIS_DEPARTMENT.DEPARTMENT_CODE`

### Domain knowledge

- "degree-granting" is predicated by "TABLE.IS_DEGREE_GRANTING = 'Y'"
- "Course 5" is predicated by "TABLE.DEPARTMENT_CODE = '5'"

### Sub-questions

#### 1.

> For each department, give the department name, the range and the variance of the number of enrolled students in subjects offered by that department,  
> and what is the full name of the corresponding administrative department,  
> considering only departments that grant degrees and excluding the Chemistry department (Course 5)?

```sql
SELECT sd.DEPARTMENT_NAME, MAX(tso.NUM_ENROLLED_STUDENTS) - MIN(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_range,
       VARIANCE(tso.NUM_ENROLLED_STUDENTS) AS enrolled_students_variance, sad.SIS_ADMIN_DEPARTMENT_NAME
FROM SIS_DEPARTMENT sd
JOIN TIP_SUBJECT_OFFERED tso ON sd.DEPARTMENT_CODE = tso.OFFER_DEPT_CODE
LEFT JOIN SIS_ADMIN_DEPARTMENT sad ON sd.DEPARTMENT_CODE = sad.SIS_ADMIN_DEPARTMENT_CODE
WHERE sd.IS_DEGREE_GRANTING = 'Y'
    AND sd.DEPARTMENT_CODE <> '5'
GROUP BY sd.DEPARTMENT_NAME, sad.SIS_ADMIN_DEPARTMENT_NAME
ORDER BY sd.DEPARTMENT_NAME ;
```

---

## dw_256

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> For each department,  
> provide the department code, department name, and the total number of enrolled students in all subjects offered by that department,  
> but only for departments where the total number of enrolled students is more than one standard deviation (using STDDEV only and never STDDEV_POP) above the average total enrolled students across all departments,  
> and where the department is in the School of Science.  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT sd.DEPARTMENT_CODE, SUM(sos.NUM_ENROLLED_STUDENTS) AS total_enrolled_students
     FROM SIS_DEPARTMENT sd
     JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
     JOIN SIS_SUBJECT_CODE ssc ON ssc.DEPARTMENT_CODE = sd.DEPARTMENT_CODE
     GROUP BY sd.DEPARTMENT_CODE
     HAVING SUM(sos.NUM_ENROLLED_STUDENTS) >
         (SELECT AVG(total_enrolled) + STDDEV(total_enrolled)
          FROM
              (SELECT SUM(sos2.NUM_ENROLLED_STUDENTS) AS total_enrolled
               FROM SIS_DEPARTMENT sd2
               JOIN SUBJECT_OFFERED_SUMMARY sos2 ON sd2.DEPARTMENT_CODE = sos2.OFFER_DEPT_CODE
               JOIN SIS_SUBJECT_CODE ssc2 ON ssc2.DEPARTMENT_CODE = sd2.DEPARTMENT_CODE
               GROUP BY sd2.DEPARTMENT_CODE) t))
SELECT ic.DEPARTMENT_CODE, sd.DEPARTMENT_NAME, ic.total_enrolled_students
FROM inner_cte ic
JOIN SIS_DEPARTMENT sd ON ic.DEPARTMENT_CODE = sd.DEPARTMENT_CODE
WHERE sd.SCHOOL_NAME = 'Science';
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| total number of enrolled students | `SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |
| School of Science | `SIS_DEPARTMENT.SCHOOL_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "math" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"
- "Course 18" is predicated by "TABLE.DEPARTMENT_NAME = 'Mathematics'"

### Sub-questions

#### 1.

> For each department,  
> provide the department code and the total number of enrolled students in all subjects offered by that department,  
> considering only those departments where the total number of enrolled students is more than one standard deviation above the average total enrolled students across all departments,  
> and restrict your answer to the Mathematics department (Course 18).

```sql
SELECT sd.DEPARTMENT_CODE, SUM(sos.NUM_ENROLLED_STUDENTS) AS total_enrolled_students
FROM SIS_DEPARTMENT sd
JOIN SUBJECT_OFFERED_SUMMARY sos ON sd.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
JOIN SIS_SUBJECT_CODE ssc ON ssc.DEPARTMENT_CODE = sd.DEPARTMENT_CODE
WHERE sd.DEPARTMENT_NAME = 'Mathematics'
GROUP BY sd.DEPARTMENT_CODE
HAVING SUM(sos.NUM_ENROLLED_STUDENTS) >
    (SELECT AVG(total_enrolled) + STDDEV(total_enrolled)
     FROM
         (SELECT SUM(sos2.NUM_ENROLLED_STUDENTS) AS total_enrolled
          FROM SIS_DEPARTMENT sd2
          JOIN SUBJECT_OFFERED_SUMMARY sos2 ON sd2.DEPARTMENT_CODE = sos2.OFFER_DEPT_CODE
          JOIN SIS_SUBJECT_CODE ssc2 ON ssc2.DEPARTMENT_CODE = sd2.DEPARTMENT_CODE
          GROUP BY sd2.DEPARTMENT_CODE) t);
```

---

## dw_257

**Category:** domain-specific complex query · **Detailed:** nested · **DB:** `dw` · **Domain knowledge:** yes

### Question

> Among the departments that offered at least 5 subjects in 2021 (excluding Chemistry),  
> for each such department,  
> show the department code, department name, school name, the number of subjects offered, the total number of enrolled students in those subjects, and the subject with the highest enrollment (including its subject title and number of enrolled students).  
> Do not return any rounded answers.

### SQL

```sql
WITH inner_cte AS
    (SELECT d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, d.SCHOOL_NAME,
            COUNT(DISTINCT s.SUBJECT_OFFERED_SUMMARY_KEY) AS num_subjects_offered, SUM(COALESCE(s.NUM_ENROLLED_STUDENTS,
                                                                                           0)) AS total_enrolled_students
     FROM SIS_DEPARTMENT d
     JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
     WHERE s.TERM_CODE LIKE '2021%'
         AND (d.DEPARTMENT_CODE <> '5'
              AND d.DEPARTMENT_NAME <> 'Chemistry')
     GROUP BY d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, d.SCHOOL_NAME
     HAVING COUNT(DISTINCT s.SUBJECT_OFFERED_SUMMARY_KEY) >= 5)
SELECT ic.DEPARTMENT_CODE, ic.DEPARTMENT_NAME, ic.SCHOOL_NAME, ic.num_subjects_offered, ic.total_enrolled_students,
       sos.SUBJECT_TITLE AS highest_enrolled_subject_title, sos.NUM_ENROLLED_STUDENTS AS highest_enrolled_subject_students
FROM inner_cte ic
LEFT JOIN
    (SELECT s.OFFER_DEPT_CODE, s.SUBJECT_TITLE, s.NUM_ENROLLED_STUDENTS, s.SUBJECT_OFFERED_SUMMARY_KEY,
            ROW_NUMBER() OVER (PARTITION BY s.OFFER_DEPT_CODE
                               ORDER BY s.NUM_ENROLLED_STUDENTS DESC, s.SUBJECT_OFFERED_SUMMARY_KEY) AS rn
     FROM SUBJECT_OFFERED_SUMMARY s
     WHERE s.TERM_CODE LIKE '2021%') sos ON ic.DEPARTMENT_CODE = sos.OFFER_DEPT_CODE
AND sos.rn = 1
ORDER BY ic.num_subjects_offered DESC, ic.DEPARTMENT_CODE;
```

### Tables

`SIS_SUBJECT_CODE`, `SIS_DEPARTMENT`, `SUBJECT_OFFERED_SUMMARY`

### Column mapping

| Phrase | Columns |
|---|---|
| departments | `SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |
| department code | `SIS_DEPARTMENT.DEPARTMENT_CODE` |
| department name | `SIS_DEPARTMENT.DEPARTMENT_NAME` |
| school name | `SIS_DEPARTMENT.SCHOOL_NAME` |
| subjects offered | `SUBJECT_OFFERED_SUMMARY.SUBJECT_OFFERED_SUMMARY_KEY` |
| number of subjects offered | `SUBJECT_OFFERED_SUMMARY.SUBJECT_OFFERED_SUMMARY_KEY` |
| enrolled students | `SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |
| total number of enrolled students | `SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |
| subject with the highest enrollment | `SUBJECT_OFFERED_SUMMARY.SUBJECT_TITLE`<br>`SUBJECT_OFFERED_SUMMARY.NUM_ENROLLED_STUDENTS` |
| subject title | `SUBJECT_OFFERED_SUMMARY.SUBJECT_TITLE` |
| 2021 | `SUBJECT_OFFERED_SUMMARY.TERM_CODE` |
| Chemistry | `SIS_DEPARTMENT.DEPARTMENT_CODE`<br>`SIS_DEPARTMENT.DEPARTMENT_NAME` |

### Join keys

- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SIS_SUBJECT_CODE.DEPARTMENT_CODE`
- `SIS_DEPARTMENT.DEPARTMENT_CODE` = `SUBJECT_OFFERED_SUMMARY.OFFER_DEPT_CODE`

### Domain knowledge

- "Chemistry" is predicated by "TABLE.OFFER_DEPT_NAME = 'Chemistry'"
- "Chemistry" is predicated by "TABLE.DEPARTMENT_CODE = '5'"

### Sub-questions

#### 1.

> For each department that offered at least 5 subjects in 2021,  
> excluding the Chemistry department,  
> provide the department code, department name, school name, the number of subjects offered, and the total number of enrolled students in those subjects.

```sql
SELECT d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, d.SCHOOL_NAME,
       COUNT(DISTINCT s.SUBJECT_OFFERED_SUMMARY_KEY) AS num_subjects_offered, SUM(COALESCE(s.NUM_ENROLLED_STUDENTS,
                                                                                      0)) AS total_enrolled_students
FROM SIS_DEPARTMENT d
JOIN SUBJECT_OFFERED_SUMMARY s ON d.DEPARTMENT_CODE = s.OFFER_DEPT_CODE
WHERE s.TERM_CODE LIKE '2021%'
    AND (d.DEPARTMENT_CODE <> '5'
         AND d.DEPARTMENT_NAME <> 'Chemistry')
GROUP BY d.DEPARTMENT_CODE, d.DEPARTMENT_NAME, d.SCHOOL_NAME
HAVING COUNT(DISTINCT s.SUBJECT_OFFERED_SUMMARY_KEY) >= 5
ORDER BY num_subjects_offered DESC, d.DEPARTMENT_CODE
```

---
