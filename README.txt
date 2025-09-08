Expense Tracker – README
Project Overview

This is a Java Maven Project named Expense Tracker.
It allows the user to:

Add Expenses

View Expenses

View Total Expenses

Display a Chart (using JFreeChart)

Exit

Prerequisites

Install Java JDK 8+

Install Apache Maven 3+

Steps to Build & Run

Open a terminal / PowerShell inside the project folder:

cd "FINAL VOC PROJECT"


Build the project with Maven:

mvn clean package


After building, the executable JAR will be created in:

target/expense-tracker-1.0-SNAPSHOT.jar


Run the application using:

java -jar target/expense-tracker-1.0-SNAPSHOT.jar

Input Instructions

When the program runs, you will see:

==== Expense Tracker ====
1. Add Expense
2. View Expenses
3. View Total
4. Show Chart
5. Exit
Enter choice:


Example usage:

Enter 1 → Add Expense → Enter description & amount

Enter 2 → View all expenses entered so far

Enter 3 → View total amount spent

Enter 4 → Display chart analysis

Enter 5 → Exit the program