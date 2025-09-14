# Weekly Assignment 2: Your Smart Energy Meter — Usage and Insights

## Instructions

This assignment is about analyzing energy consumption. You will build a console application that provides insight into meter readings and helps determine the size of a household based on annual consumption. This gives you a practical perspective on working with real data.

### Getting Started

- New project: Create a new C# Console app:
  ```bash
  dotnet new console -n "project-name"
  ```
  This will be the basis of your energy analysis tool.
- The data: Work with a list of 365 daily electricity meter readings for a full year (not a leap year). Each value in the list is the end-of-day reading in kWh.
  - Data list: https://gist.github.com/joco-avans/99d507a68d316cf896dee66ca2c5b788
- Tip: Feel free to generate your own (alternative) list via a Large Language Model (LLM) to test your program with different scenarios.
- Loading the data: Copy the entire list into your `Program.cs` file.
  - Note: In practice, you would load data from a database or file, but for now this is the fastest way to get started.

## Build Your Program

We’ll split the assignment into parts. Work step by step to implement everything correctly.

### Task 1: Yearly Overview

Calculate the total energy consumption for the entire year. Display the following clearly in the console:

- The starting reading on January 1 is: [start reading] kWh  
- The ending reading on December 31 is: [end reading] kWh  
- The annual consumption is: [calculated consumption] kWh

### Task 2: Consumption per Month

Use the meter readings to calculate total consumption for each month. Display 12 separate lines:

- January consumption: [value] kWh  
- February consumption: [value] kWh  
- …  
- December consumption: [value] kWh

Tips:
- Use an `enum` to print the months (put it in a separate `.cs` file).
- You may use for-loops. Think about how to distribute the days across the 12 months.
- Consider using `DateOnly` to iterate over days and check the month to map readings to months (as in the referenced example screenshot).

### Task 3: Monthly Overview in a New List (extra, small challenge)

Create a new `List<double>` and store the calculated monthly consumptions (12 numbers).

- Add January’s consumption as the first element, February as the second, etc.
- After filling this list, verify that the sum of all monthly consumptions equals the total annual consumption from Task 1.
- Print the check result to the console, e.g.:
  - `Monthly vs. yearly consumption check: [Result]`

### Task 4: How Large Is the Household?

Using the annual consumption from Task 1, determine household size.

- Find the table: Use the Nibud website for average energy consumption per household size:  
  https://www.nibud.nl/onderwerpen/uitgaven/kosten-energie-water/#Elektriciteitsverbruik  
  (If the link is broken, search for a recent “Nibud electricity consumption table”.)
- Determine household size: Use a `switch` statement to map annual consumption to a category (e.g., single-person household, two-person household, etc.).
- Print the result, e.g.:
  - `Based on the annual consumption, this household likely belongs to: [Household size]`

## Challenge

Identify the days with the highest energy consumption:

- Show the top 3 days with the highest consumption.
- Compare these with the average daily consumption.

Example of neat console output:

- On January 1 the consumption was the highest: [value] kWh  
- On March 16 followed with: [value] kWh  
- In third place: April 1 with [value] kWh

The average daily consumption was: [avg_value] kWh
