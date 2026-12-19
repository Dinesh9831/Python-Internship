# Week 4 -- Mini Project: Expense Tracker

As part of Week 4 of my internship, I developed a command-line Expense
Tracker application using Python. The primary objective of this project
was to build a simple application that allows users to record, manage,
and analyse their daily expenses while maintaining the data even after
the program is closed.

The application allows users to add expenses by entering the date,
category, and amount. It provides options to display all recorded
expenses, calculate total expenditure for each category, and generate a
monthly expense summary. I used Python dictionaries and lists to
organise expense records and implemented separate functions to make the
code modular, reusable, and easier to maintain.

To achieve data persistence, I integrated Python's CSV module. The
application automatically saves expense records into a CSV file and
loads the existing records whenever the program starts. I also
implemented input validation to handle incorrect date formats, empty
categories, non-numeric amounts, and negative or zero values.

For demonstration and testing, I added 16 sample expenses for November
2026. The monthly summary calculated a total expenditure of ₹14,585,
identified Rent as the highest spending category with ₹8,000, and
calculated an average daily expenditure of ₹486.17 over 30 days. I also
performed 10 functional tests, and all 10 tests passed successfully. The
results were independently verified against the generated CSV file.

Through this project, I gained practical experience in Python functions,
dictionaries, file handling, CSV operations, input validation, loops,
and data analysis. I also understood the importance of data persistence
and modular programming when developing practical applications.

## Future Enhancements

I would like to introduce expense editing and deletion, monthly budget
alerts, graphical representations of category-wise spending, and search
and filtering options to make the application more user-friendly and
informative.

## Colab link
https://colab.research.google.com/drive/1WMQdOUFFzuZMDKG2SaqIHfZvKEacIJal?usp=sharing
