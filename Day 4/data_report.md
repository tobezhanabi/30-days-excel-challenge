# Day 4 – Sorting and Filtering in Excel

**Challenge:** 28 Days of Data Analytics Challenge  
**Track:** Excel  
**Day:** 04  
**Topic:** Sorting and Filtering Data

## Overview

Today’s challenge focuses on organising and narrowing down a dataset so that useful information is easier to find and analyse.

The workbook contains **200 online course sales records** across different months, courses, and regions. I will practise sorting one column, sorting by multiple columns, applying filters, and creating a custom sort order.

## Objective

By the end of this exercise, I should be able to:

- Sort numerical data from highest to lowest and lowest to highest.
- Sort records using more than one column (multi-level sorting).
- Apply filters to display records that meet specific conditions.
- Use a custom sort order when alphabetical sorting is not appropriate.
- Calculate profit margin and use sorting and filtering to investigate it.

## Dataset

**Workbook:** `Day04_Practice_Challenge.xlsx`  
**Worksheet:** `Course Sales`

| Column | Description |
|---|---|
| Month | Month in which the course sale was recorded |
| Course | Name of the online course |
| Region | Sales region |
| Sales ($) | Revenue generated |
| Expenses ($) | Expenses incurred |
| Profit ($) | Profit or loss recorded |

The dataset contains 200 records, excluding the header row.

## Topics Covered

### 1. Single-column sorting

Sorting rearranges the rows based on the values in a selected column.

Examples:
- Sort `Sales ($)` from **Largest to Smallest** to bring the highest sales to the top.
- Sort `Profit ($)` from **Largest to Smallest** to identify the highest-profit records.

### 2. Multiple-column sorting

Multi-level sorting uses two or more columns to organise records.

For this exercise:
1. Set `Profit ($)` as the primary sort level.
2. Add `Month` as the secondary sort level.
3. Sort the month values alphabetically, as specified in the workbook instructions.

The secondary sort determines the order of records that have the same primary sort value.

### 3. Filtering

Filtering temporarily displays only the rows that meet selected conditions. It does not delete the other records.

Apply each of these filters separately and review the matching records:

- **Sales:** greater than `$6,000`.
- **Profit:** between `$1,000` and `$3,000`.
- **Region:** show only `North` and `West`.

### 4. Custom sorting

A custom sort lets you arrange text values in an order that is meaningful rather than simply alphabetical.

For an additional practice task, sort `Month` in calendar order:

`Jan → Feb → Mar → Apr → May → Jun → Jul → Aug → Sep → Oct → Nov → Dec`

This is useful because alphabetical sorting does not follow the calendar sequence.

> **Note:** The workbook’s required multi-column task asks for Month to be sorted alphabetically. The calendar-month custom sort is an additional exercise, so keep it separate from that required task.

### 5. Profit margin

Add a new column named `Profit Margin`.

Use this formula in the first data row:

```excel
=F2/D2
```

Where:
- `F2` is `Profit ($)`.
- `D2` is `Sales ($)`.

Fill the formula down for all records, then format the column as a percentage.

Use sorting to find the **highest profit margin** and filtering/sorting to investigate the **lowest profit margin**. Keep negative margins: they indicate records where the profit value is negative relative to sales.

## Practical Exercises

Complete the following tasks using the `Course Sales` worksheet.

1. Sort `Sales ($)` from highest to lowest.
2. Sort by `Profit ($)`, then by `Month` alphabetically.
3. Filter the dataset to show:
   - Sales greater than `$6,000`.
   - Profit between `$1,000` and `$3,000`.
   - Records from the `North` or `West` region.
4. Add the `Profit Margin` column using `Profit ($) / Sales ($)`.
5. Sort the profit margin to identify the highest value.
6. Identify the lowest profit margin.
7. Complete the additional custom sort exercise by arranging months in calendar order.

**Important:** Apply filters and sorts carefully. Make sure the full dataset is included and that each row stays together when sorting. Do not sort only one column, as this can mismatch the records.

## Excel Features Practised

- Sort Smallest to Largest / Largest to Smallest
- Sort by multiple levels
- Custom Lists in the Sort dialog
- Number Filters
- Text Filters
- Filter by multiple selected values
- Calculated columns
- Percentage number formatting

**Shortcut:** `Ctrl + Shift + L` toggles filters on or off.

## Skills Developed

- Organising and analysing tabular data.
- Comparing records using multiple sorting criteria.
- Isolating records that meet numerical and text conditions.
- Creating and interpreting a calculated percentage metric.
- Identifying unusually high or low values in a dataset.

## Files

- `Day04_Practice_Challenge.xlsx` – Original practice workbook.
- `README.md` – Documentation of the Day 4 exercise.

## Key Takeaway

Sorting changes the order in which records are displayed, while filtering controls which records are visible. Multi-level sorting and custom lists provide more control when analysing real-world datasets.

---

**Challenge:** 28 Days of Data Analytics Challenge  
**Track:** Excel  
**Day:** 04 – Sorting and Filtering  
