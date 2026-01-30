# Mike Benko IV - P12416936
# CPSC-236 Lab-1
# MikeBenko_Lab1.ipynb

# **Section 2.1 (Student Registration)**

# Print Header
print("Registration Form\n")

# User Input
name_first = input("First Name: ")
name_last = input("Last Name: ")
birth_year = input("Birth Year: ")

# Prompts the user to enter their personal information.
# Create Full Name
full_name = name_first + " " + name_last
Combines first and last name with a space in between.

# Create Temporary Password
temp_password = name_first + "*" + birth_year
Builds a password using the first name, an asterisk, and the birth year.

# Display Results
print()
print("Welcone", full_name + "!")
print("Your registration is complete!")
print("Your temporary password is: " + temp_password)
# Outputs the welcome message and generated password.

# **Section 2.2 (Pay Check Calc)**

# Print Header and Tax Rate
print("Pay Check Calculator\n")
tax_rate = 18

# Displays the title and stores the tax rate in a variable for easy changes.
# User Input (Decimal Values)
hours_worked = float(input("Hours Worked: "))
hourly_rate = float(input("Hourly Pay Rate: "))

# Collects numeric input and converts it to floating-point values.
# Calculations
gross_pay = hours_worked * hourly_rate
tax_amount = gross_pay * (tax_rate / 100)
take_home_pay = gross_pay - tax_amount

# Computes gross pay, tax amount, and take-home pay.
# Display Results (Rounded float)

# **Section 2.3 (Travel Time Calc)**

# Print Header
print("Travel Time Calculator\n")
Displays the program title.

# User Input (Integers Only)
miles = int(input("Enter Miles: "))
mph = int(input("Enter Miles per Hour: "))

# Collects distance and speed as integers.
# Convert to Total Minutes
total_hours = miles / mph
total_minutes = int(total_hours * 60)

# Calculates total travel time in minutes.
# Split Into Hours and Minutes
hours = total_minutes // 60
minutes = total_minutes % 60

# Uses integer division and modulus to separate hours and remaining minutes.
# Display Results
print("\nEstimated Travel Time")
print("Hours:", hours)
print("Minutes:", minutes)

# Outputs the estimated travel time in a readable format.
print("\nGross Pay:", round(gross_pay, 2))
print("Tax Rate:", str(tax_rate) + "%")
print("Tax Amount:", round(tax_amount, 2))
print("Take Home Pay:", round(take_home_pay, 2))

# Prints the results, rounding numbers to two decimal places.
