# Implicit Cost of a 4-Hour Training | Excel Project

## Project Overview

**Project Title**: Implicit Cost of a 4-Hour Training
**Level**: Beginner to Intermediate
**Tool**: Microsoft Excel (formulas, lookups, PivotTable, data validation, what-if model)
**Dataset**: Synthetic employee roster (150 employees). No real employee information is used.

This project estimates the true cost of hosting a company-wide training. The trainer invoice is only part of the story. Every hour employees spend in training is an hour they are not working, and for revenue-generating employees it is an hour they are not billing clients. The workbook calculates both the visible costs and the hidden ones, then tests how the total changes with the training length and the audience.

## Business Problem

The company is hosting a 4-hour training. Leadership wants the **true cost**, not just the trainer invoice, and wants to know how the cost changes if the session is shorter or only certain employees attend.

## Objectives

1. **Clean the data**: Standardize inconsistent values and handle missing salaries.
2. **Calculate employee-level cost**: Fully loaded hourly labor cost, labor cost of the training, and lost billable revenue.
3. **Calculate the total cost**: Combine employee time, lost revenue, and out-of-pocket costs (trainer, platform, materials).
4. **Summarize with a PivotTable and chart**: See where the cost concentrates.
5. **Build a what-if model**: Change the training length and the audience to compare scenarios.

## Dataset

The data lives in the `Employees` sheet (150 rows). The first nine columns are the raw data, and the last four are calculated.

| Column | Description |
|---|---|
| Employee ID | Unique employee identifier |
| Department | Employee's department (Consulting, Sales, Client Services, Finance, HR, IT, Legal, Marketing, Operations) |
| Job Title | Employee's job title |
| Level | Analyst, Senior, Manager, Director, or VP |
| Annual Salary | Base salary |
| Revenue Generating | Whether the employee bills clients (Yes/No) |
| Billing Rate ($/hr) | Hourly rate billed to clients (revenue-generating only) |
| Billable Utilization | Share of working time that is billed (revenue-generating only) |
| Attending Training | Whether the employee attends (Yes/No) |
| **Fully loaded Labor Cost (/hr)** | *Calculated:* hourly salary cost including benefits |
| **Labor Cost of Training/ attendee** | *Calculated:* labor cost of the training time for attendees |
| **Lost Billable Rev** | *Calculated:* billable revenue lost while attending |
| **Total Est Labor/Rev Cost** | *Calculated:* labor cost plus lost billable revenue |

## Assumptions

These are stored as inputs in the `Scenario & Assumptions` sheet, so changing a value updates the whole model.

| Assumption | Value |
|---|---|
| Training hours | 4 |
| Paid hours per year | 2,080 (40 hours x 52 weeks) |
| Benefits load | 25% of salary |
| Trainer / external facilitator fee | $6,500 (total) |
| Platform / venue cost | $1,800 (total) |
| Materials cost | $15 per attendee |

## Approach

### 1. Data Cleaning

- **Standardized "Revenue Generating":** changed any `Y` records to `Yes` to match the `Yes` / `No` format used elsewhere.
- **Handled missing salaries:** 3 employees had no salary. Rather than delete them or use a company-wide average, each missing salary was estimated with the **average of similar employees** (same department, job title, and level) to keep the spread narrow:

| Employee | Group used | Min | Max | Average (used) | Median |
|---|---|---|---|---|---|
| E1053 | Operations > Director | $183,100 | $203,500 | **$190,667** | $185,400 |
| E1111 | Consulting > Manager | $119,900 | $132,300 | **$125,920** | $126,700 |
| E1010 | Client Services > Senior | $75,200 | $97,200 | **$83,286** | $76,800 |

There was not enough Client Services data to calculate a group average for E1010, so employees with a similar title and level were used, filtered to revenue-generating employees only.

### 2. Employee-Level Calculations

| New column | Formula |
|---|---|
| Fully loaded Labor Cost (/hr) | `=ROUND(Salary x (1 + Benefits load) / Paid hours per year, 0)` |
| Labor Cost of Training / attendee | `=IF(Attending = "Yes", Hourly Labor Cost x Training hours, 0)` |
| Lost Billable Rev | `=IF(AND(Revenue Generating = "Yes", Attending = "Yes"), Billing rate x Utilization x Training hours, 0)` |
| Total Est Labor/Rev Cost | `=Labor Cost of Training + Lost Billable Rev` |

### 3. Total Cost

| Component | Formula |
|---|---|
| Total labor cost of training | Sum of the Labor Cost of Training column |
| Total trainer cost (out of pocket) | Facilitator fee + platform cost + (materials per attendee x number attending) |
| Total lost billable revenue | Sum of the Lost Billable Rev column |
| **Total cost of the training** | Labor cost + lost billable revenue + trainer cost |

### 4. PivotTable

A PivotTable summarizes **Sum of Total Est Labor/Rev Cost** with:

- **Rows:** Level, then Department
- **Columns:** Revenue Generating
- **Values:** Sum of Total Est Labor/Rev Cost


<img width="582" height="925" alt="image" src="https://github.com/user-attachments/assets/606970db-aff9-4af0-a8d8-66605252c908" />


### 5. What-If Model

A second block of the model changes the **training length** and the **audience**. A dropdown (data validation) selects the audience, and a lookup table returns the labor cost and head count for that group:

| Audience | Who attends |
|---|---|
| All | Everyone attending |
| CSuite | VPs and Directors |
| Management | Managers |
| High-Lev | VPs, Directors, and Managers |
| Low-Lev | Seniors and Analysts |

Training length options are 2, 4, and 8 hours.

## Results

**Total cost of the 4-hour training (133 attendees)**

| Component | Amount | Share |
|---|---|---|
| Employee time (labor cost) | $33,928.00 | 49.0% |
| Lost billable revenue | $25,063.24 | 36.2% |
| Trainer, platform, and materials | $10,295.00 | 14.9% |
| **Total** | **$69,286.24** | **100%** |

The average cost per attendee is **$520.95**.

**Employee time and lost revenue by department** (excluding the $10,295 of out-of-pocket costs)

| Department | Attendees | Labor Cost | Lost Billable Revenue | Total |
|---|---|---|---|---|
| Consulting | 34 | $8,776.00 | $12,688.48 | $21,464.48 |
| Client Services | 13 | $3,668.00 | $6,428.32 | $10,096.32 |
| Sales | 16 | $3,760.00 | $5,946.44 | $9,706.44 |
| Operations | 20 | $5,564.00 | $0.00 | $5,564.00 |
| Finance | 17 | $4,324.00 | $0.00 | $4,324.00 |
| IT | 16 | $3,764.00 | $0.00 | $3,764.00 |
| Marketing | 8 | $1,948.00 | $0.00 | $1,948.00 |
| Legal | 5 | $1,196.00 | $0.00 | $1,196.00 |
| Human Resources | 4 | $928.00 | $0.00 | $928.00 |
| **Total** | **133** | **$33,928.00** | **$25,063.24** | **$58,991.24** |

**By level**

| Level | Attendees | Total | Cost per Attendee |
|---|---|---|---|
| VP | 4 | $4,629.52 | $1,157.38 |
| Director | 16 | $10,977.72 | $686.11 |
| Manager | 31 | $16,194.16 | $522.39 |
| Senior | 43 | $16,178.72 | $376.25 |
| Analyst | 39 | $11,011.12 | $282.34 |

**What-if scenarios (4-hour training)**

| Audience | Attendees | Total Cost |
|---|---|---|
| All | 133 | $69,286.24 |
| High-Lev (VP, Director, Manager) | 51 | $40,866.40 |
| Low-Lev (Senior, Analyst) | 82 | $36,719.84 |
| Management (Manager) | 31 | $24,959.16 |
| CSuite (VP, Director) | 20 | $24,207.24 |

**What-if scenarios (all attendees, by training length)**

| Training Length | Total Cost |
|---|---|
| 2 hours | $39,790.62 |
| 4 hours | $69,286.24 |
| 8 hours | $128,277.48 |

These scenarios keep the trainer, platform, and fixed costs the same regardless of length, and only the materials cost changes with attendance.

## Chart

![Implicit Cost of Training by Department](cost_by_department.png)

## Findings

- **The true cost is about 6.7x the visible cost.** The out-of-pocket cost is only **$10,295**, but including employee time and lost billable revenue brings the total to **$69,286.24**.
- **Employee time is the biggest piece.** It makes up **49.0%** of the total, followed by lost billable revenue at **36.2%** and out-of-pocket costs at **14.9%**.
- **Revenue-generating employees drive the hidden cost.** They are **62 of 133 attendees (47%)** but account for about **69%** of the employee time and lost revenue cost (**$40,547.24** of **$58,991.24**).
- **Three departments carry most of the cost.** Consulting (**$21,464.48**), Client Services (**$10,096.32**), and Sales (**$9,706.44**) make up about **70%** of employee time and lost revenue. These are the revenue-generating departments.
- **Cost per attendee rises with seniority.** A VP attendee costs about **$1,157**, while an Analyst costs about **$282**.
- **Training length matters most.** Cutting the session from 4 to 2 hours lowers the total from **$69,286.24** to **$39,790.62**, a saving of about **$29,500 (43%)**. An 8-hour session would nearly double the cost to **$128,277.48**.
- **A smaller audience lowers cost.** Limiting the session to VPs and Directors costs **$24,207.24**, versus **$69,286.24** for everyone.

## Recommendation for Leadership

1. **Budget for the true cost, not the invoice.** Plan on roughly **$69,000** for a 4-hour, company-wide session, about 6.7x the **$10,295** that appears on invoices.
2. **Protect billable time.** Revenue-generating staff are less than half of attendees but over two-thirds of the cost. Schedule sessions in low-utilization periods, or run separate shorter sessions for Consulting, Client Services, and Sales.
3. **Shorten the session if the content allows.** Moving from 4 to 2 hours saves about **$29,500** in this model.
4. **Target the audience.** If the content applies mainly to certain levels, a focused session costs a fraction of a company-wide one. Compare the cost of each group before deciding who must attend.
5. **Review the value of the training.** With a cost near **$520 per attendee**, confirm that the expected benefit justifies the spend.

## Assumptions & Limitations

- The data is **synthetic** and created for portfolio purposes.
- **Double counting:** for revenue-generating attendees, the model adds both labor cost and lost billable revenue. Because salary is paid whether or not the employee is in training, counting both may overstate the cost. If salary is treated as paid either way, and only lost revenue is counted for revenue-generating attendees, the total would be **$53,802.24** instead of **$69,286.24**.
- The hourly labor cost is **rounded to the nearest dollar**, which changes the total labor cost by less than $30.
- Three missing salaries were **estimated** using averages of similar employees.
- Lost billable revenue assumes each revenue-generating employee would have billed at their utilization rate during the training hours.
- Trainer, platform, and venue costs are treated as **fixed** and do not change with training length.
- Only attendance, salary, and billing data are included. Travel, lost productivity after the session, and the benefits of the training are not measured.

## Skills Demonstrated

- Data cleaning and imputation in Excel
- Formulas: `IF`, `AND`, `ROUND`, `SUMIF`, `SUMIFS`, `COUNTIFS`, `VLOOKUP`
- Absolute and cross-sheet references to an assumptions sheet
- Data validation (dropdowns)
- PivotTables
- What-if scenario modeling
- Turning results into a recommendation for leadership

## Repository Contents

- `Training_Cost_Analysis.xlsx`: the workbook (assumptions, employee data, calculations, PivotTable, and what-if model)
- `README.md`: this file
- `images/`: PivotTable screenshot and cost chart

## Author - Diane Gordon

This project is part of my data analytics portfolio, showcasing Excel skills for finance and business analyst roles.

- **LinkedIn**: https://www.linkedin.com/in/diagordon/ 
- **GitHub**: https://github.com/secretlyblu?tab=repositories
