# Synthetic Data Generation Prompt for Microsoft Copilot

## Role & Context

You are an expert QA data engineer specializing in test data generation for enterprise software platforms. You are creating mock test data for MindBridge's new bulk learner-import tool to ensure its validation logic functions perfectly under compliance constraints.

## Instructions

Generate a synthetic dataset of learners exactly following the rules and format constraints below.

## Data Rules

1. **Row Count:** Exactly 50 data rows plus 1 header row.
2. **Schema:** Five columns in this exact order: `user\_id`, `full\_name`, `email`, `country`, `signup\_date`.
3. **Invalid Records:** Exactly 5 of the 50 email addresses must be deliberately malformed and invalid for testing validation rules. The remaining 45 email addresses must be completely valid email format, such as having a local part, an @ symbol, and a valid domain structure.
4. **Uniqueness:** All `user\_id` values and `email` values must be entirely unique across the dataset (no duplicates).
5. **Date Format:** The `signup\_date` must strictly use the `YYYY-MM-DD` format.

## Format Constraint

Output the result as raw CSV text ONLY. Do not include any conversational commentary, introductory text, markdown explanations, or code block fences (do not wrap the output in ```). Begin immediately with the header row. Do not mark or flag which emails are invalid.





user\_id,full\_name,email,country,signup\_date U1001,Emma Johnson,emma.johnson@example.com,United States,2024-01-05 U1002,Liam Smith,liam.smith@example.org,Canada,2024-01-12 U1003,Olivia Brown,olivia.brown@example.net,United Kingdom,2024-01-18 U1004,Noah Davis,noah.davis@example.com,Australia,2024-01-24 U1005,Ava Wilson,ava.wilson@example.org,Germany,2024-02-02 U1006,William Moore,william.moore@example.net,France,2024-02-08 U1007,Sophia Taylor,sophia.taylor@example.com,Spain,2024-02-14 U1008,James Anderson,james.anderson@example.org,Italy,2024-02-20 U1009,Isabella Thomas,isabella.thomas@example.net,Netherlands,2024-02-27 U1010,Benjamin Jackson,benjamin.jackson@example.com,Brazil,2024-03-03 U1011,Mia White,mia.white@example.org,Mexico,2024-03-10 U1012,Lucas Harris,lucas.harris@example.net,India,2024-03-15 U1013,Charlotte Martin,charlotte.martin@example.com,Singapore,2024-03-22 U1014,Henry Thompson,henry.thompson@example.org,Japan,2024-03-28 U1015,Amelia Garcia,amelia.garcia@example.net,South Korea,2024-04-04 U1016,Alexander Martinez,alexander.martinez@example.com,New Zealand,2024-04-10 U1017,Harper Robinson,harper.robinson@example.org,South Africa,2024-04-17 U1018,Michael Clark,michael.clark@example.net,Sweden,2024-04-23 U1019,Evelyn Rodriguez,evelyn.rodriguez@example.com,Norway,2024-04-29 U1020,Daniel Lewis,daniel.lewis@example.org,Denmark,2024-05-06 U1021,Abigail Lee,abigail.lee@example.net,Finland,2024-05-12 U1022,Matthew Walker,matthew.walker@example.com,Ireland,2024-05-18 U1023,Emily Hall,emily.hall@example.org,Belgium,2024-05-25 U1024,Joseph Allen,joseph.allen@example.net,Austria,2024-06-01 U1025,Elizabeth Young,elizabeth.young@example.com,Switzerland,2024-06-07 U1026,David Hernandez,david.hernandez@example.org,Portugal,2024-06-14 U1027,Avery King,avery.king@example.net,Greece,2024-06-20 U1028,Andrew Wright,andrew.wright@example.com,Poland,2024-06-26 U1029,Ella Lopez,ella.lopez@example.org,Czech Republic,2024-07-03 U1030,Christopher Hill,christopher.hill@example.net,Hungary,2024-07-09 U1031,Scarlett Scott,scarlett.scott@example.com,Romania,2024-07-15 U1032,Joshua Green,joshua.green@example.org,Bulgaria,2024-07-22 U1033,Grace Adams,grace.adams@example.net,Croatia,2024-07-28 U1034,Ryan Baker,ryan.baker@example.com,Slovakia,2024-08-04 U1035,Chloe Nelson,chloe.nelson@example.org,Slovenia,2024-08-10 U1036,Nathan Carter,nathan.carter@example.net,Lithuania,2024-08-16 U1037,Victoria Mitchell,victoria.mitchell@example.com,Latvia,2024-08-23 U1038,Isaac Perez,isaac.perez@example.org,Estonia,2024-08-29 U1039,Hannah Roberts,hannah.roberts@example.net,Luxembourg,2024-09-05 U1040,Gabriel Turner,gabriel.turner@example.com,Malta,2024-09-11 U1041,Lily Phillips,lily.phillips@example.org,Cyprus,2024-09-17 U1042,Julian Campbell,julian.campbell@example.net,Iceland,2024-09-24 U1043,Zoey Parker,zoey.parker@example.com,Chile,2024-09-30 U1044,Levi Evans,levi.evans@example.org,Argentina,2024-10-06 U1045,Nora Edwards,nora.edwards@example.net,Peru,2024-10-13 U1046,Caleb Collins,caleb.collins#example.com,Colombia,2024-10-19 U1047,Penelope Stewart,penelope.stewart@example,Uruguay,2024-10-25 U1048,Jack Sanchez,jack.sanchez@.com,Ecuador,2024-11-01 U1049,Aria Morris,aria.morris.example.com,Vietnam,2024-11-07 U1050,Samuel Rogers,samuel.rogers@example..com,Thailand,2024-11-14

