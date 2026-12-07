Project Summary and My Learning Journey
​1. About the Dataset and Tools
​Dataset Source: I downloaded the My Uber Drives - 2016 dataset from Kaggle to practice data cleaning and exploratory data analysis.
​Tools Used: I worked on this project locally in VS Code using Jupyter Notebook with Python libraries including Pandas, NumPy, Matplotlib, and Seaborn.
​Time Invested: In total, it took me around 5 to 6 hours to clean the data, frame the questions, fix bugs, and format the charts properly.
​2. How I Approached the Analysis
​Data Inspection: First, I inspected the raw CSV file to find missing values and formatting issues.
​Feature Engineering: Next, I converted the start and end dates into datetime format to extract useful columns like month, weekday, trip duration in minutes, time of day, and whether a ride was a round trip.
​Analytical Framing: Finally, I created 7 analysis questions to check round-trip counts, distance stats by purpose, peak travel days and months, Business vs. Personal categories, and top pickup cities.
​3. Challenges I Faced and Fixed
While coding, I ran into a few errors and had to check Pandas and Seaborn documentation along with Stack Overflow to fix them:
​File Path Error: Loading the CSV file gave a Unicode error because of backslashes in my Windows folder path. I fixed this by adding r before the file path string.
​Summary Row and Hidden Columns: The dataset had a Totals row at the bottom that affected my counts, and Pandas was hiding middle columns. I used pd.set_option to view all columns and sliced off the last row.
​Missing Purpose Values: Many rows had blank values in the PURPOSE column. Instead of deleting those trips, I filled them with NOT and removed only the remaining null rows.
​Spelling Mistakes and Unknown Locations: While checking the Top 10 Starting Locations chart, I noticed Karachi was spelled as Kar?chi and Unknown Location was showing up near the top. I went back to my cleaning cell and used the replace function and filtering to fix the spelling and remove Unknown Location rows.
​Chart Label Overlapping: The x-axis labels on my weekly, monthly, and city charts were overlapping. I rotated the labels by 45 degrees, applied different color palettes, and added legend boxes so the charts look clean and easy to read.
​4. GitHub Repository Link
​Project URL: https://github.com/ksaravanan2k04-del/guvi-assignment-2
