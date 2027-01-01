# Excel project - data cleaning and report

## Data cleaning (Power Query):

Table patients:
- extracted state abbreviation from address,
- unified the spelling in the columns gender and insurance provider,
- parsed date with culture type "en-US",
- unified the format of phone numbers.

Table admissions:
- parsed dates with culture type "en-US",
- added column date_diff with the difference between discharge dates and admission dates,
- verified date integrity by checking if date_diff is always non-negative,
- wrote a function (f_unscramble_dates) which swaps discharge and admission dates if their difference comes out negative,
- unified the spelling of department names,
- wrote an integrity check for future records which returns an error message and a list of IDs if a misspelled department name cannot be categorised into one of the known department names,
- wrote an integrity check on the foreign key which returns an error message and a table of faulty records if any values in the column patient_id cannot be found in the primary key column of the table patients,
- removed all rows whose foreign key leads nowhere.

Table billing:
- unified the spelling of payment_status and amount (currency, in dollars),
- replaced blank with "unspecified" in charge_type,
- parsed date with culture type "en-US",
- wrote an integrity check (like the one in table admissions) on the foreign key which compares it to the primary key of table admissions,
- removed rows whose foreign key leads nowhere.

Table diagnoses:
- unified the spelling of severity,
- removed column icd_code (disease types) due to being unnormalised - one or two values in one cell, created an additional table diagnoses-codes instead,
- removed column diagnosis_description due to being unnecessary for an Excel report - it contained sentences.
- checked foreign key integrity (as above) with the primary key in table admissions,
- removed rows which failed the foreign key integrity check.

Table diagnoses-codes:
- started from raw data on diagnoses (the same file as table diagnoses),
- removed all columns except diagonsis_id and icd_code,
- extracted the second values from column icd_codes into an additional column,
- unified the spelling of ICD codes,
- merged both ICD codes columns into a third column by appending one to the other,
- removed both old ICD codes columns,
- checked foreign key integrity with table diagnoses,
- removed rows which failed the foreign key integrity check (this step is unnecessary if no one modifies this table by hand),
- added an index column (since appending the table to itself makes IDs repeat).

## Report (Excel sheets):

...

Data source:
- synthetic, created by: Nudrat Abbas (www.kaggle.com/nudratabbas),
- accessed: 15.12.2026,
- license: CC BY-NC-SA 4.0,
- link: www.kaggle.com/datasets/nudratabbas/healthcare-data-cleaning-hard,
- disclaimer: "This dataset is entirely synthetic and was created for educational and data-cleaning practice. It contains no real patient records and should not be used for clinical, medical, financial, operational, or research decision-making. All names, identifiers, locations, diagnoses, admissions, and billing information are synthetic".
