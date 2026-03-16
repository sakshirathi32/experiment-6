Aim:
To study and implement conditional statements in Python using if, if-else, and if-elif-else constructs to solve different decision-making problems.

Theory:
Conditional statements in Python allow programs to make decisions based on given conditions. The if statement executes a block of code when a specified condition evaluates to true. The else statement executes when the condition is false, while the elif statement is used to check multiple conditions sequentially.

These statements are generally used with relational operators (>, <, ==, >=, <=) and logical operators (and, or, not) to compare values and control the flow of a program. Conditional statements play an important role in solving real-world problems such as grading systems, number classification, eligibility checking, salary calculations, tax computation, and other logic-based tasks. They form an essential part of programming by enabling structured decision-making.

Algorithm 1: Check Whether a Number is Positive, Negative, or Zero

Start

Input a number from the user.

If the number is greater than zero, display “Positive number.”

Else if the number is equal to zero, display “Zero.”

Otherwise, display “Negative number.”

Stop

Algorithm 2: Check Whether a Number is Even or Odd

Start

Input a number from the user.

Find the remainder when the number is divided by 2.

If the remainder is equal to 1, display “Odd number.”

Otherwise, display “Even number.”

Stop

Algorithm 3: Find the Largest of Three Numbers

Start

Input three numbers from the user.

If the first number is greater than or equal to the other two numbers, select it as the largest.

Else if the second number is greater than or equal to the other two numbers, select it as the largest.

Otherwise, select the third number as the largest.

Display the largest number.

Stop

Algorithm 4: Display Grade Based on Marks

Start

Input the marks from the user.

If marks ≥ 90, display “Grade A.”

Else if marks ≥ 75 and < 90, display “Grade B.”

Else if marks ≥ 60 and < 75, display “Grade C.”

Else if marks ≥ 40 and < 60, display “Grade D.”

Otherwise, display “Failed.”

Stop

Algorithm 5: Check Whether a Year is a Leap Year

Start

Input a year from the user.

If the year is divisible by 400, it is a leap year.

Else if the year is divisible by 4 but not divisible by 100, it is a leap year.

Otherwise, it is not a leap year.

Display the result.

Stop

Algorithm 6: Check Whether Characters are Vowels or Consonants

Start

Input a word from the user.

Read each character of the word one by one.

Check whether the character is a vowel (a, e, i, o, u in both uppercase and lowercase).

If true, display that the character is a vowel.

Otherwise, display that the character is a consonant.

Repeat the process for all characters in the word.

Stop

Algorithm 7: Calculate the Gross Salary of an Employee

Start

Input the basic salary of the employee.

If the basic salary ≤ 10000:

HRA = 20% of basic salary

DA = 80% of basic salary

Else if the basic salary ≤ 20000:

HRA = 25% of basic salary

DA = 90% of basic salary

Otherwise:

HRA = 30% of basic salary

DA = 95% of basic salary

Calculate Gross Salary = Basic Salary + HRA + DA.

Display the gross salary.

Stop

Algorithm 8: Calculate Annual Income Tax Based on Income

Start

Input the taxable annual income.

If income ≤ 250000, tax = 0.

Else if income ≤ 500000, tax = 5% of (income − 250000).

Else if income ≤ 1000000, tax = 20% of (income − 500000) plus tax from the previous slab.

Otherwise, tax = 30% of (income − 1000000) plus tax from the previous slabs.

Display the calculated tax.

Stop

Algorithm 9: Date Increment Using Split Function

Start

Input a date in the format DD/MM/YYYY.

Split the date using “/” as the separator.

Convert the day, month, and year into integers.

Create a list containing the number of days in each month.

Check whether the entered month is valid.

If the month is February and the year is a leap year, set the number of days in February to 29.

Check whether the entered day is valid for the given month.

If the day is less than the maximum days of that month, increase the day by 1.

Otherwise, set the day to 1 and increase the month by 1.

If the month becomes greater than 12, reset the month to 1 and increase the year by 1.

Display the incremented date.

Stop

Conclusion:
Thus, Python conditional statements using if, elif, and else were successfully studied and implemented. The programs demonstrated decision-making for tasks such as number classification, finding the largest value, grading evaluation, leap year determination, vowel and consonant identification, salary calculation, income tax computation, and date increment. These examples helped in understanding how conditional logic is used to solve real-world problems effectively in Python programming.
