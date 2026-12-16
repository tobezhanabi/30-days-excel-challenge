# Day 8: Logical Functions – Data Quality Report

## 1. Overview
Today's Excel challenge focused on Logical Functions using a University Student Performance dataset.

The objective was to use logical formulas to evaluate student performance, assign grade categories, and identify students who may require academic intervention.

**Dataset:** Student Performance  
**Total Records:** 375  
**Functions Practiced:**
- IF
- IFS (nested IF alternative)
- AND
- OR
- Conditional Formatting

## 2. Tasks Completed

### Task 1: Determine Pass Status
Used the IF function to determine whether students passed or failed based on their final examination scores.

**Formula used:**
```excel
=IF(F2>50,"Pass","Fail")
```

**Important observation:** The instructions specified a passing score of 50 or above (>=50), while the implemented formula uses >50.

Five students scored exactly 50. These students would be incorrectly classified as Fail under the implemented formula.

The corrected formula should be:

```excel
=IF(F2>=50,"Pass","Fail")
```

### Task 2: Assign Grade Category
Used nested IF statements to categorize students according to their final examination scores.

**Formula used:**
```excel
=IF(F2>=85,"Distinction",IF(F2>=60,"Pass","Fail"))
```

**Grading criteria:**
- 85 and above: Distinction
- 60–84: Pass
- Below 60: Fail

**Results:**
- Distinction: 79 students
- Pass: 132 students
- Fail: 164 students

### Task 3: Flag Students Needing Intervention

Used the OR function to identify students who require academic intervention.

**Criteria:**
- Attendance below 75%, OR
- Final examination score below 50.

**Formula used:**
```excel
=IF(OR(D2<75,F2<50),"Needs Intervention","OK")
```

**Results:**
- Needs Intervention: 235 students
- OK: 140 students

This helps the university identify students who may need additional academic support.

## 3. Conditional Formatting

Applied conditional formatting to highlight student performance and intervention statuses.

The intended formatting was:

- Red fill: Needs Intervention
- Green fill: OK

The workbook contains conditional formatting rules, but the intervention column needs further checking because a red rule for "Needs Intervention" was not detected.

## 4. Data Quality Findings

| Investigation | Finding |
|---|---|
| Total records | 375 |
| Missing Student IDs | None |
| Missing Names | None |
| Missing Courses | None |
| Missing Attendance values | None |
| Missing Test Scores | None |
| Missing Final Exam Scores | None |
| Duplicate Student IDs | None |

All 375 student records contain values in the six main data columns, and all Student IDs are unique.

## 5. Issues Identified

1. The Pass Status formula uses `>50` instead of `>=50`, creating incorrect classifications for students scoring exactly 50.
2. The conditional formatting rules for the Intervention Flag require verification.
3. An existing summary in the worksheet reports 89 records, whereas the dataset contains 375 records. This summary should be checked or refreshed before being used for reporting.

## 6. Key Learning Outcomes

Through this exercise, I practiced:

- Using IF to make logical decisions.
- Applying nested IF statements to create multiple grading categories.
- Using OR to evaluate multiple conditions.
- Applying conditional formatting to make important information visually identifiable.
- Translating academic performance rules into spreadsheet formulas.
- Identifying formula inconsistencies that can affect reporting accuracy.

## 7. Conclusion

This exercise demonstrated how Excel Logical Functions can transform raw student records into meaningful information for decision-making.

Rather than manually reviewing 375 student records, logical formulas can automatically categorize performance and flag students who may require intervention.

**Day 6 completed.**
