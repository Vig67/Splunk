Week 1

During the first week, I focused on learning the fundamentals of Splunk and understanding how it is used to collect, search, analyse and visualise machine-generated data. The training introduced me to the Splunk interface, searching techniques, data analysis commands, field extraction and dashboard creation.

I uploaded sample web logs to practise searching through events. I also performed 10 keyword, and wildcard searches to locate specific information within the logs.
Some of the searches included:

error – to find error messages.

failed – to identify failed activities.

login – to find login-related events.

admin – to locate administrator-related activities.

fail* – to find words beginning with fail.

*error* – to find events containing error.

user*	to find terms beginning with user.

"connection refused" to find the exact phrase connection refused.

*warning* - to find events containing warning anywhere.


I continued with Splunk Fundamentals and practised using Search Processing Language (SPL) commands to analyse and summarise data.
The commands I worked with included:
This once 

stats count by – counts events and groups them according to a selected field.

top – identifies the most frequently occurring values.

rare – identifies the least frequently occurring values.

table – displays selected fields in a table.

sort – arranges search results in ascending or descending order.









Week 2
Splunk Query Language and Data Analysis
Drill eval, where, if, case, coalesce and rex.
Write 10 searches that create calculated fields.





Day 1 
I was learning and practising Splunk Search Processing Language (SPL), 
with particular attention to creating calculated fields and extracting useful information from log data.


I worked on the following SPL commands:

eval: Used to create calculated fields and perform calculations.

where: Used to filter events based on specific conditions.

if: Used to classify data based on true or false conditions.

case: Used to categorise events using multiple conditions.

coalesce: Used to handle missing field values by selecting the first available value.

rex: Used to extract specific information from raw log events using regular expressions.



The practical exercise involved writing 10 SPL searches using the uploaded datasets, 
including access logs, security logs, vendor sales logs and product price data.
I improved my understanding of how to manipulate and analyse data in Splunk. 
I also learned how to extract information from raw logs, create new fields, 
perform calculations and classify events based on different conditions.



Day 2
Drill timechart, chart, dedub, bin and streastats. 

focused on understanding and applying the following SPL commands:

timechart: Used to analyse data trends over time and display results in charts.

chart: Used to organise and compare data through statistical tables.

dedup: Used to remove duplicate records and identify unique values.

bin: Used to group numerical values or timestamps into specific intervals.

streamstats: Used to calculate running statistics across events as they are processed.

The practical exercise involved writing 10 SPL searches using the uploaded datasets, particularly the web access logs and security logs.

The searches focused on analysing website traffic, comparing HTTP response codes, 
identifying unique IP addresses, grouping events into time intervals and calculating 
running request counts and moving averages.


I improved my understanding of how to analyse log data using Splunk.
I learned how to identify traffic patterns, compare results, remove duplicate entries, 
group events into intervals and calculate running statistics.



Campare day 1 and day 2 

Day 1: Data Manipulation
Focused on creating calculated fields.
Used eval, where, if, case, coalesce and rex.
Concentrated on extracting, transforming and classifying data.
Helped understand and modify individual log events.

Day 2: Data Analysis
Used timechart, chart, dedup, bin and streamstats.
Used timechart, chart, dedup, bin and streamstats.
Concentrated on identifying trends, patterns and duplicates.
Concentrated on identifying trends, patterns and duplicates.
Focused on analysing and visualising data.
