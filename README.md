# Excel project - data cleaning and report

__A report on hospital admissions.__ Both an xslx and pdf versions are available here. The table "Top 10 patients with the biggest sum of outstanding payments" expands to reveal charge types in the middle column - this is the only feature that's lost in the pdf version.

## Data source:
- synthetic, created by: Nudrat Abbas (www.kaggle.com/nudratabbas),
- accessed: 15.12.2026,
- license: CC BY-NC-SA 4.0,
- link: www.kaggle.com/datasets/nudratabbas/healthcare-data-cleaning-hard,
- disclaimer: "This dataset is entirely synthetic and was created for educational and data-cleaning practice. It contains no real patient records and should not be used for clinical, medical, financial, operational, or research decision-making. All names, identifiers, locations, diagnoses, admissions, and billing information are synthetic".

## Data cleaning (Power Query):

Table patients:
- extracted state abbreviation from \[address\],
- unified the spelling in the columns \[gender\] and \[insurance\_provider\],
- parsed date with culture type "en-US",
- unified the format of phone numbers.

Table admissions:
- parsed dates with culture type "en-US",
- added column \[date\_diff\] with the difference between discharge dates and admission dates,
- verified date integrity by checking if \[date\_diff\] is always non-negative,
- wrote a function (f\_unscramble_dates) which swaps discharge and admission dates if their difference comes out negative,
- unified the spelling of department names,
- wrote an integrity check for future records which returns an error message and a list of IDs if a misspelled department name cannot be categorised into one of the known department names,
- wrote an integrity check on the foreign key which returns an error message and a table of faulty records if any values in the column \[patient_id\] cannot be found in the primary key column of the table patients,
- removed all rows whose foreign key leads nowhere.

Table billing:
- unified the spelling of \[payment\_status\] and \[amount\] (currency in dollars),
- replaced blank with "unspecified" in \[charge\_type\],
- parsed date with culture type "en-US",
- wrote an integrity check (like the one in table admissions) on the foreign key which compares it to the primary key of table admissions,
- removed rows whose foreign key leads nowhere.

Table diagnoses:
- unified the spelling of \[severity\],
- removed column \[icd\_code\] (disease types) due to being unnormalised - one or two values in one cell, created an additional table diagnoses-codes instead,
- removed column \[diagnosis\_description\] due to being unnecessary for an Excel report - it contained sentences.
- checked foreign key integrity (as above) with the primary key in table admissions,
- removed rows which failed the foreign key integrity check.

Table diagnoses-codes:
- started from raw data on diagnoses (the same file as table diagnoses),
- removed all columns except \[diagonsis\_id\] and \[icd\_code\],
- extracted the second values from column \[icd\_codes\] into an additional column,
- unified the spelling of ICD codes,
- merged both ICD code columns into a third column by appending one to the other,
- removed both old ICD code columns,
- checked foreign key integrity with table diagnoses,
- removed rows which failed the foreign key integrity check,
- added an index column (since appending the table to itself makes IDs repeat).

## Report (Excel sheets):
- since I did not have access to Power Pivot and to the data model, I had to fake table relationships by creating columns in one table which referenced another table - this was possible thanks to the integrity checks I did in Power Query,
- added a special column to calculate the percentage of critical cases for every disease - the column \[trick\_for\_%\_critical\] in table diagnoses-codes is calculated by assigning each record the number 1 if the case is critical and 0 if it isn't and dividing that number by the count of all cases with this record's ICD (disease) code where severity is not blank. This is because it's the proportion of critical cases from cases where severity is known (i.e. not blank). Then in the pivot table the column \[trick\_for\_%\_critical\] is aggregated by using summation;
- added column \[duration\] to table admissions which is the difference in days between the discharge date and the admission date,
- added column \[amount_per_day\] to table billing which is the result of dividing the amount paid by the duration of stay,
- added column \[quarter\] in table billing and in table admissions which is a concatenation of the year and quarter from the payment and admission dates respectively,
- added column \[is_2026\] in table billing which indicates if the year is 2026 or earlier,
- added column \[is_paid\] in table billing which indicates if payment_status is "paid" or any other,
- otherwise all visuals use columns as the came out of Power Query.
