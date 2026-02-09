# 0209-continue-with-pandas
1️⃣ Loading Data
pd.read_csv() → load CSV files
pd.read_excel() → load Excel files
Always check your path; in Colab, mount Google Drive for persistent storage.
2️⃣ Exploring Data
df.head() → first 5 rows
df.tail() → last 5 rows
df.info() → column types, non-null counts
df.describe() → quick summary of numeric columns
df.shape → number of rows & columns
df.columns → column names
df.dtypes → data types

import pandas as pd
df=pd.read_csv("raw_sales_data.csv", encoding='latin1')
df.head()

df.describe() Cheat Sheet
describe() summarizes data to give you a quick sense of your dataset’s distribution, trends, and potential issues.
1️⃣ Basic Usage
df.describe()
By default, only numeric columns are summarized.
Output includes:
count → number of non-missing values
mean → average
std → standard deviation
min → minimum value
25% → first quartile (25th percentile)
50% → median (50th percentile)
75% → third quartile (75th percentile)
max → maximum value
Example:
age	salary
count	4	4
mean	29.25	58750
std	7.57	15207
min	22	45000
25%	23.5	48750
50%	27.5	55000
75%	33.75	66250
max	40	80000
2️⃣ Include All Columns
df.describe(include='all')
Works on numeric and text (object) columns.
For text columns, you’ll see:
count → number of non-missing entries
unique → number of unique values
top → most frequent value
freq → frequency of the top value
3️⃣ Percentiles
You can customize percentiles:
df.describe(percentiles=[0.1, 0.25, 0.5, 0.75, 0.9])
Shows 10th, 25th, 50th, 75th, 90th percentiles.
Useful for spotting extreme values or outliers.
