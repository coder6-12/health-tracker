Health & Fitness Tracker
Overview
The Health & Fitness Tracker is a web-based application designed to help users monitor and manage their overall health. This system allows users to log various health metrics such as blood pressure, sugar levels, sleep patterns, workout routines, and nutrition plans. The platform includes a user-friendly interface where users can track their health data and visualize progress over time. An integrated admin panel allows administrators to manage users, review health reports, and oversee platform activities efficiently.

Q: What technologies did you use?

Frontend: HTML, CSS, JavaScript, Bootstrap
Backend: PHP
Database: MySQL
Admin Panel: PHP with session-based authentication

----------->>>>>  Features

User Authentication: Secure login, registration, and password recovery.
Admin Panel: Access user reports, manage accounts, and monitor platform activities.
Health Tracking Modules:
BMI Calculator – Calculates and categorizes BMI.
Blood Pressure & Sugar Logging – Logs BP & Sugar readings.
Nutrition Planning – Allows users to track their diet plans and calorie intake.
Workout Tracking – Users can log exercise routines and fitness activities.
Sleep Tracking – Monitors sleep patterns and generates insights.
Health Reports & Progress Analysis: Generates insights into user health trends.
Profile Management: Users can update personal information and manage health data.
Reminder System: Sends alerts for scheduled activities (e.g., medication, workouts, sleep routines).


____________________________________________________________________________________________________________________________
--------------->>>>>>>> Installation & Setup
1.Setup Database
    Open phpMyAdmin and create a new database (e.g., health_tracker).
    Import database_setup.sql into the created database to set up tables and data structures.
    
2. Configure Database Connection
   Modify db_connect.php with your database credentials:
$host = "localhost";
$username = "root";  // Change if needed
$password = "";  // Change if needed
$database = "health_tracker";
$conn = new mysqli($host, $username, $password, $database);

3.Start Local Server
    Move the project folder to htdocs (if using XAMPP).
    Start Apache and MySQL from the XAMPP control panel.
    Open your browser and visit:
    http://localhost/health-tracker/

    
4.. Admin Login (Default Credentials)
     Username: admin
     Password: admin123
     
________________________________________
-------------->>>>>>>>    Project Structure


Main Files:
•	index.html – Main landing page.
•	dashboard.php – User dashboard displaying health insights.
•	profile.php – User profile and settings management.
•	bp_sugar.php – Allows users to log and view blood pressure and sugar records.
•	nutrition.php – Meal tracking and nutritional insights.
•	workout.php – Logs workouts and tracks exercise routines.
•	sleep.php – Logs sleep data and provides sleep quality reports.
•	reports.php – Generates visualized health reports based on user data.

Authentication:
•	register.php – Handles new user registration.
•	login.php – Manages user authentication.
•	logout.php – Logs users out of the system.
•	forgot_password.php – Allows password recovery.

Admin Panel:
•	admin_login.php – Admin authentication page.
•	admin_dashboard.php – Main admin panel for managing users and reports.

Additional Utility Files:
•	db_connect.php – Establishes a database connection.
•	session_check.php – Ensures users stay logged in securely.
•	helpers.php – Contains reusable functions for various operations.
________________________________________

------------->>>>>>> How to Use

1.	User Registration: Sign up with a valid email and personal details.
2.	Logging Health Data: Enter health metrics daily using the respective modules.
3.	Viewing Reports: Access graphical health reports in the dashboard.
4.	Admin Supervision: Admins can view, manage, and analyze user health records.
5.	Reminders & Alerts: Users receive scheduled reminders for workouts and medication.



