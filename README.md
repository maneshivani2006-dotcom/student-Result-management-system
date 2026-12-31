# student-Result-management-system
Mini Project
# student-result-management
## team members
- Sarika Pawar
- Sakshi Khumbhar
- Shivani mane
- Pooja mohite
- tanvi pawar
## project description
The Student Result Management System is a web-based application developed using Python, Flask, HTML, CSS, and SQLite.
The main purpose of this project is to manage student information and academic results efficiently. Students can register themselves by entering their personal details such as name, roll number, email, mobile number, class, and password.
The application stores student information securely in an SQLite database. Registered students can log in using their email and password and view their dashboard.
This system helps to reduce manual paperwork, save time, and manage student records easily.
## tools & technology
1. Programming Language
    Python 3.12

2. Frontend Technologies
    HTML5 – Used to create web pages and registration forms.
    CSS3 – Used to design and style the website.

3. Backend Technology
    Python Flask – Used to handle server-side operations and connect frontend with database.

4. Database
    SQLite – Used to store student registration details and login information.

5. Development Tools
    Visual Studio Code (VS Code) – Used for writing and editing code.
    Web Browser – Used to run and test the web application.
    DB Browser for SQLite – Used to view and manage database records.

6. Python Libraries
    Flask
    sqlite3
    Werkzeug

   ## Features of Student Result Management System

- Login and Authentication: Provides secure login facilities for students, teachers, and administrators.
- Student Information Management: Stores and manages student details such as name, roll number, class, department, and enrollment number.
- Marks Entry: Allows teachers to enter and update students' marks for different subjects.
- Result Calculation: Automatically calculates total marks, percentage, grades, and pass/fail status.
- Result Publication: Allows administrators to publish examination results online.
- Result Checking: Students can log in and view their examination results anytime.
- Result Download and Print: Allows students to download and print their mark sheets or result reports.
- Search and Filter: Provides options to search results using roll number, student name, class, or examination.
- Report Generation: Generates result reports for individual students, classes, and departments.
- Result Correction: Allows authorized staff to correct errors in marks and update results.
- Data Security: Protects student information and examination results from unauthorized access.
- Admin Dashboard: Provides administrators with a dashboard to manage students, teachers, subjects, marks, and results.

  ## User Story Creation-student Result management
  
 -As an admin, I want to log in to the system so that I can securely access the dashboard.
 
 -As an admin, I want to add new student details so that student records can be maintained.
 
-As a student, I want to log in using my credentials.

 -As a student, I want to view my personal profile.
 
  -As a teacher, I want to log in to the system.
  
  -As a teacher, I want to view the list of assigned students.

  -As a user, I want to log in securely.
  
 - As a user, I want to log out from the system.
   
 - As an admin, I want to generate class-wise result reports.
   
 -As an admin, I want to generate subject-wise result reports.

## acceptance Criteria

.US01 – Login and Authentication

   - Given the user has a valid account.
   -  When the user enters a correct username and password.
   -Then the system should allow the user to log in.

.US02 – Student Information Management

   -Given the admin is logged in.

   - When the admin enters student details and clicks Save.

   - Then the system should save the student information.

.US03 – Marks Entry

   - Given the teacher is logged in.

   - When the teacher enters student marks and submits them.

   - Then the system should save the marks successfully.

.US04 – Result Calculation

   - Given student marks are entered.

   - When the admin calculates the result.

   - Then the system should display total marks, percentage, grade and pass/fail status.

.US05 – Result Publication

   - Given the final results are ready.

   - When the admin clicks Publish Result.

   - Then the system should publish the results online.

.US06 – Result Checking

   - Given the student is logged in.

   - When the student opens the Result section.

   - Then the system should display the student's examination result.

.US07 – Result Download and Print

   - Given the student's result is published.

  -  When the student clicks Download Marksheet.

  -  Then the system should download the marksheet.

.US08 – Search and Filter

   - Given the admin is logged in.

  -  When the admin searches using a student roll number.

   - Then the system should display the matching student record.

.US09 – Result Correction

   - Given authorized staff is logged in.

   - When the staff corrects and saves student marks.

    - Then the system should update the result correctly.

    


