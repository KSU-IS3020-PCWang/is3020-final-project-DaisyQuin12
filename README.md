# IS 3020 Final Project

## Student and Project Information

- Student name: Daisy Quintanar
- GitHub username: DaisyQuin12
- Project title: appointment_scheduler
- Application purpose: Keep track of appointments

## How to Run the Application

 The application uses Python 3 and requires the appointment_scheduler.py file and the data folder. 
 To run the application, open the project in PyCharm, select appointment_scheduler.py, and click the green Run button. 
 Once the menu appears enter a number from 1 to 5 to select an option.

## Major Features

 The major features in my appointment scheduler include adding appointments, viewing appointments, searching for 
 appointments by customer name, deleting appointments, and exiting the application. The application also prevents 
 double bookings, validates dates and times, displays appointments in chronological order, and saves appointment information.

## Python Concepts Used

 My application uses functions to organize different tasks. Lists and dictionaries are used to store appointment 
 information. Conditionals are used to handle menu choices, while loops allow the application to continue running 
 until the user chooses to exit. A CSV file is used to save and retrieve appointments. Try/except statements are used
 to handle invalid inputs and missing files.

## Data Files

The application uses a CSV file called appointments.csv, which is located in the data folder. The file stores the following information:
* id: Unique appointment number
* name: Customer’s name
* number: Customer’s phone number
* date: Date of the appointment
* time: Time of the appointment
* reason: Reason for the appointment

* The file allows appointments to remain saved even after the application is closed.

## Testing Summary
I tested the application throughout the development process to make sure it worked properly. I tested double bookings,
invalid dates and times, chronological sorting, and invalid menu choices. I also tested exiting and restarting the 
application to make sure it continued to run properly.


## AI Use
I used ChatGPT to assist with developing and improving my appointment scheduler. Some of the improvements included
preventing double bookings, validating dates and times, sorting appointments, adding docstrings and comments, and 
improving exception handling. I tested the changes in PyCharm to make sure the application continued to work properly.

Complete `AI_USAGE.md` and summarize the most important AI-assisted improvements here.
