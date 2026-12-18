Title: I made a free thermodynamics property lookup tool for ME students (water/steam, R-134a, air, ideal gases)

Hey everyone — I put together a browser-based thermodynamics lookup tool for students.

It currently includes:
- Saturated water/steam lookups by temperature or pressure
- Water state checks using temperature and pressure
- A limited superheated-steam table with interpolation
- Saturated R-134a lookups
- Air property lookups and isentropic-process calculations
- Ideal-gas property and isentropic calculations for several gases
- SI/English unit switching and worked explanations

The goal is to make common property lookups and unit conversions quicker while studying. It runs in a browser and does not require an account.

Important limitation: this is a student study aid, not a certified engineering reference. Some tables have limited ranges, some results use interpolation or approximations, and the built-in data have not yet been independently checked against every table in a specific textbook edition. Please verify values against your course's required tables before using them for graded work.

Live tool: https://thermo-lookup.onrender.com

Feedback and bug reports are welcome, especially if you can provide the textbook table and a test case that does not match.
