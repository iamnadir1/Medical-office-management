#  Medical Office Management System

A web-based application for managing the daily operations of a medical practice, including patients, appointments, consultations, prescriptions, medical certificates, work leave, and printable documents.

This project is a web migration of a medical office management desktop application that I originally built using **Java, Java Swing, and NetBeans**. I then reimplemented and adapted its functionality for the web using **PHP, MySQL, HTML, CSS, and JavaScript**.

# Features

. Login: Sign-in, session-based authentication, incorrect-password feedback, and logout 
. Dashboard: Overview totals, today's and upcoming appointments, recent consultations, and quick-add actions 
. Patients: Add, edit, delete, and search patient records; patient edits are recorded in the modification log 
. Patient History: View a patient's details, consultations, appointments, prescriptions, certificates, and modification
history 
. Appointments: Create, edit, delete, update status (Scheduled / Completed / Cancelled), and filter by status 
. Consultations: Record diagnoses, optionally link a consultation to an appointment, and start prescription creation 
. Medications: Maintain a medication catalogue with names, dosage details, and forms 
. Prescriptions: Select a consultation, add multiple medications with dosage instructions, save, and print 
. Certificates: Create medical certificates and work-leave documents with start and end dates, then print them 
. User Management: Admin-only account and role management 
. Printing: Print-ready prescriptions, medical certificates, work leave, and complete patient histories 

# Technology Stack

# Web application

. Backend: PHP 
. Database: MySQL 
. Frontend: HTML5, CSS3, and JavaScript
. Web server: PHP's built-in development server

### Original desktop application

. Language: Java
. GUI: Java Swing
. IDE: NetBeans

#  How It Works

# Request Flow

1. The browser requests a page, such as `patients.php`.
2. Shared initialization code starts the session, checks authentication, and verifies CSRF tokens on form submissions. Unauthenticated users are redirected to the login page.
3. For a `POST` request, the page reads the requested action, runs the corresponding database operation using prepared statements, sets a success or error message, and redirects back to the page.
4. For a `GET` request, the page retrieves data from MySQL and renders the HTML view.
5. JavaScript adds client-side interactions in the browser.

# Roles and Access

. admin : All modules, including user management 
. doctor : All modules except user management 
. secretary : All modules except user management 

# Requirements

- PHP 8 or newer with the PDO MySQL extension enabled
- MySQL or MariaDB
- Apache or another compatible PHP web server
- A modern web browser

XAMPP or WAMP can provide a local development environment.

# Place the Project on the Web Server

1. Copy the project folder into the web server's document directory, such as `htdocs` or `www`.
2. Create a `sessions` folder inside the project.
3. Ensure the web server has permission to write to that folder.

# Security

The web version includes the following security measures:

- Prepared statements with PDO to help prevent SQL injection.
- CSRF tokens on form submissions.
- **Escaped output** to help prevent cross-site scripting (XSS).
- Password hashing with PHP's `password_hash()` function.
- Session ID regeneration at login.
- Role-based restriction of the user management page to administrators.

# Java Desktop Version to Web Version

The web application was developed from a desktop project that I originally built using **Java Swing in NetBeans**. During the migration, I adapted the application's workflows and functionality to a browser-based PHP application.

This project demonstrates experience with both desktop and web application development, relational database integration, and adapting an existing application's functionality to a different technology stack.





