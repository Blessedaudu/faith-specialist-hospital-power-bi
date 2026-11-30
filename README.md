# Faith Specialist Hospital | Hospital Admission Outcomes

**A Power BI portfolio project by Blessed Audu**

What can hospital admission records tell us about why patients leave against medical advice and where recorded deaths are concentrated?

I explored this question using 1,478 admission records from Faith Specialist Hospital. I started by checking what each row represented and when blank fields mattered. I then built a Power BI dashboard and used the findings to identify two areas for follow-up: financial barriers among patients discharged against medical advice and the causes of recorded deaths among older patients in Emergency Medicine.

## Hospital overview

| Measure | Result |
| --- | ---: |
| Total admissions | 1,478 |
| Discharges against medical advice (DAMA) | 276 |
| DAMA rate | 18.67% |
| Recorded deaths | 290 |
| Recorded death rate | 19.62% |

The reporting period was unspecified. The figures describe the admissions in the dataset.

![Hospital overview showing headline metrics, recorded DAMA reasons, and outcome rates by age group](Faith-Hospital-Overview.png)

## How I prepared and checked the data

### 1. I identified what each table represented

I worked with four tables. Before calculating any rates, I checked what each table contributed and which fields could connect the records.

| Table | What I used it for |
| --- | --- |
| Admission details | Admission IDs, DAMA status and reasons, recorded deaths and causes, chronic condition flags, and the doctor linked to each admission |
| Patient details | Age, sex, marital status, education, and occupation |
| Doctors | Doctor IDs and specializations used to group admissions |
| Risk factors | Alcohol history, tobacco history, and NSAID use |

The admission table was the starting point for the analysis. I checked `Admission ID` for duplicates in Power Query and found none. That gave me 1,478 admission records as the denominator for the overall outcome rates. Throughout the report, I describe that figure as **admissions**.

I also checked `Doctor ID`. The same doctor ID can appear on multiple admissions, so I grouped the admission records by doctor ID to confirm that repetition was expected. Those repeated IDs let me count how many admissions were linked to each doctor in the dataset.

### 2. I investigated blanks in the DAMA reason field

At first, around 81% of the admissions had a blank `Reason For Dama` field. To understand what that meant, I filtered the data to admissions marked `DAMA = Yes`. All **276** had a reason recorded.

That check changed how I interpreted the blanks. A DAMA reason is expected for an admission that ended in DAMA. Checking completeness within those 276 admissions gave me the answer I needed.

I kept **Financial Constraint** and **Financial Incapability** as separate categories because the dataset did not define whether they meant the same thing. That decision preserved the original recorded reasons and made it possible to show exactly what was counted.

### 3. I grouped ages and kept missing ages visible

I created a calculated `Age Group` column in DAX to compare admissions across **Under 25**, **25–44**, **45–64**, and **65+**. Records with missing ages were labelled **Age not recorded**.

The detailed table retained those five admissions so they remained visible in the analysis. The overview age chart shows the four groups with recorded ages. This matters because the missing-age group had two DAMA admissions out of five, which would appear as a large percentage despite the small denominator.

I also kept **Not Recorded** visible in the education breakdown. Education was unrecorded for 936 of the 1,478 admissions, including 227 of the 290 recorded deaths. That limited how confidently I could interpret differences by education level.

### 4. I built measures and checked the denominators

I used `COUNTROWS` for Total Admissions and created separate measures for DAMA Admissions and Recorded Deaths. I calculated each outcome rate by dividing its count by total admissions in the group being viewed. For example:

    DAMA Rate = DIVIDE([DAMA Admissions], [Total Admissions])

That same measure gives **276 ÷ 1,478 = 18.67%** for the full dataset and **18 ÷ 63 = 28.57%** for the under-25 group. I kept counts beside percentages in the detailed tables so readers could see how many admissions were behind each rate.

## What I found

### 1. Admission outcomes by demographic group

Among admissions with a recorded age, the **under-25 group had the highest DAMA rate**, at **28.57%** (18 of 63 admissions). The **65+ group had the highest recorded death rate**, at **22.82%** (94 of 412 admissions).

I also examined outcomes by sex, marital status, education level, and occupation. The results by sex were close. The DAMA rate was **19.07%** for male admissions and **18.26%** for female admissions. The recorded death rates were **19.74%** and **19.50%**, respectively. The age findings became the focus of the follow-up page because they gave me two specific groups to investigate.

### 2. Recorded reasons for discharge against medical advice

**Financial Constraint** was the leading recorded reason for DAMA, appearing in **224 of the 276 DAMA admissions**. Financial Incapability and No Improvement each accounted for 19 admissions, and Doctors’ Strike accounted for 14.

I then built a matrix with **Age Group** as the rows and **Reason For Dama** as the columns. Keeping all age groups visible let me check whether the hospital-wide pattern also appeared among younger patients. Financial Constraint was recorded for **15 of the 18 under-25 DAMA admissions**.

The under-25 specialty table answered a different question: where were those DAMA admissions recorded? **Cardiology** had the highest observed rate in that age group, at **44.44%** (4 of 9 admissions). **Emergency Medicine** had the largest count, with **9 of the 18** under-25 DAMA admissions and a rate of **36.00%** (9 of 25 admissions). Showing both measures made it clear why each specialty stood out.

![Under-25 DAMA rates by specialty and recorded reasons for DAMA across age groups](Faith-Hospital-DAMA-Follow-up.png)

### 3. Chronic conditions and admission outcomes

I created separate Yes/No comparisons for each condition. For each one, I counted admissions flagged **Yes** and divided that count by all 1,478 admissions to describe how common the recorded flag was in the dataset. An admission could have more than one condition.

| Recorded condition | Admissions flagged Yes | Share of all admissions |
| --- | ---: | ---: |
| Stroke | 347 | 23.48% |
| Chronic kidney disease (CKD) | 324 | 21.92% |
| Peptic ulcer disease (PUD) | 168 | 11.37% |
| Diabetes mellitus (DM) | 166 | 11.23% |
| Cancer | 32 | 2.17% |

I also compared DAMA and recorded death rates within each condition’s Yes and No groups. For instance, the recorded death rate was **30.72%** among admissions flagged for diabetes and **18.22%** among admissions without that flag. These were descriptive comparisons. Differences in age, severity at presentation, and other conditions could influence the results.

### 4. Risk-factor history and admission outcomes

I built separate Yes/No tables for alcohol history, tobacco history, and NSAID use. Each table showed total admissions, DAMA counts and rates, and recorded death counts and rates.

One difference stood out in the alcohol history comparison. The DAMA rate was **26.57%** among admissions with an alcohol history recorded as Yes (38 of 143) and **17.83%** among those recorded as No (238 of 1,335). This gave me a difference to describe and a question for further investigation. The analysis did not establish why the groups differed.

### 5. Admission volume and outcomes by specialty and doctor

I compared admission volume, DAMA, and recorded deaths by specialty, then added doctor ID to see how the linked admissions were distributed within specialties.

Across all ages, **Emergency Medicine** had the most admissions (384), the most DAMA admissions (82), and the highest recorded death rate (**31.51%**, or 121 of 384). **Anesthesiology** had the highest DAMA rate (**28.43%**, or 29 of 102), followed by **General Surgery** (**26.73%**, or 54 of 202). This was another place where the count and the rate answered different questions.

One doctor ID was linked to **210 admissions**. Without admission dates, shift schedules, or hours worked, I could describe that figure as admission volume in the dataset. A staffing or individual performance assessment would also need information on working hours, patient severity, and how admissions were assigned.

## From dashboard findings to management questions

### Financial barriers and DAMA

The hospital-wide chart showed that Financial Constraint was the most common recorded reason for DAMA. The follow-up matrix showed that it also accounted for 15 of the 18 DAMA admissions in the under-25 group.

My recommendation is to ask patients and caregivers **when costs became a barrier to continuing care**. A short survey or follow-up conversation could help management understand whether patients need earlier cost information, support with insurance coverage, or help when they cannot afford to continue treatment. Management could use those findings to explore partnerships with health maintenance organisations (HMOs), government programmes, or nonprofit partners.

### Recorded deaths among older admissions in Emergency Medicine

Among admissions aged 65 and older, **Emergency Medicine recorded 37 deaths across 117 admissions (31.62%)**, the highest recorded death rate by specialty in that age group. Nephrology followed at **25.71%** (18 of 70), then Cardiology at **22.73%** (15 of 66).

I filtered the cause-of-death table to **Emergency Medicine and age 65+**. Of those 37 deaths, **sepsis** was the most frequently recorded cause (12), followed by **pulmonary embolism** and **stroke**, tied at seven each.

My recommendation is to start with a focused review of those cases. For sepsis, I would ask when it was first documented, what was known at presentation, and whether the charts identify opportunities to improve recognition or infection prevention. For pulmonary embolism, I would ask whether the records show when it was suspected or diagnosed and whether risk assessment and prevention were documented where appropriate. The Power BI results identify which records to review. Determining whether a death was preventable would require clinical case review.

![Recorded death rates by specialty for ages 65 and older, with causes of death in Emergency Medicine](Faith-Hospital-Deaths-Follow-up.png)

## How I designed the dashboard

I used the **Hospital Overview** page to give management three things at a glance: the scale of admissions and outcomes, the leading recorded reasons for DAMA, and the age groups that stood out. The **Outcome Follow-up** page let me investigate those findings using specialty tables, the age-by-reason matrix, and the cause-of-death breakdown for older admissions in Emergency Medicine.

I used charts for the overview, tables for exact counts and percentages, and tooltips to show the admission and outcome counts behind the bars. The portfolio screenshots show aggregate results.

## What the data could support

The dataset had no admission dates or timestamps, so I could not establish the reporting period, test whether outcomes were increasing, or compare weeks, months, or shifts. The outcome comparisons were descriptive. They helped me identify which groups and recorded reasons deserved a closer look.

The part of this analysis I’m most proud of was following the questions that came up after I built the overview. I could see that younger admissions had the highest DAMA rate among the recorded age groups, then check what reasons were documented for those discharges. I could see that older admissions had the highest recorded death rate, then narrow the review to a specialty and examine its recorded causes. That is how I went from a dashboard of hospital outcomes to two specific conversations management could act on.# faith-specialist-hospital-power-bi
Power BI portfolio project exploring hospital admission outcomes, DAMA, and recorded deaths.
