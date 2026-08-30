# Medical Appointment No-Shows

An exploratory data analysis of the **No-Show Appointments** dataset, completed for Udacity's *Investigate a Dataset* project. This portfolio version focuses on the factors associated with whether a patient attended a scheduled medical appointment.

> **Privacy note:** This repository is a portfolio presentation of the analysis and intentionally excludes the raw dataset and patient-level records.

## Research question

What factors are associated with patients missing scheduled appointments?

The analysis focuses on waiting time, patient age, appointment weekday, and scholarship status.

This is an exploratory, descriptive analysis. It identifies patterns in the observed data; it does not establish that any characteristic causes a patient to miss an appointment.

## Tools

- Python
- pandas for data cleaning, transformation, and analysis
- Matplotlib for visualization
- Jupyter Notebook for the analytical workflow

## Data preparation

- Inspected 110,527 appointment records for missing values, duplicates, and unusual values; no missing values or duplicate rows were found.
- Removed one record with an invalid age of `-1`.
- Converted the scheduling columns to datetime values and calculated waiting days.
- Removed five records whose appointment dates preceded their scheduling dates.
- Derived appointment weekday and a binary missed-appointment indicator.
- Produced a cleaned analytical dataset of 110,521 rows and 17 columns.

## Key findings

- The overall no-show rate was approximately **20.2%**—about one in five scheduled appointments.
- Missed appointments had a longer average wait: **15.8 days**, compared with **8.8 days** for attended appointments.
- Patients who missed appointments were younger on average: **34.3 years**, compared with **37.8 years** among attendees.
- No-show rates varied only slightly across weekdays. Saturday had the highest rate, but the Saturday sample was very small.
- Scholarship recipients had a **23.7%** no-show rate, compared with **19.8%** among non-recipients.

## Visual summary

The charts below use only the verified aggregate summary statistics from the analysis; no patient-level records are included.

![Overall appointment outcomes: 79.8% attended and 20.2% no-show](images/attendance-rate.svg)

![Average waiting time: 8.8 days for attended appointments and 15.8 days for missed appointments](images/lead-time.svg)

![No-show rate by scholarship status: 19.8% without scholarship and 23.7% with scholarship](images/scholarship-status.svg)

## Limitations

- The analysis is observational and supports association, not causation.
- The dataset covers a specific place and time, so results may not generalize to other health systems.
- No statistical hypothesis tests were performed, so observed differences should not be treated as statistically significant.
- Other factors not examined here may influence attendance.
- The very small number of Saturday appointments limits confidence in the weekday comparison.

## Repository scope

This repository is a portfolio presentation of the analysis and is intentionally kept separate from the original Udacity submission. It includes only reviewed, aggregate project materials and excludes the raw dataset and patient-level records.

