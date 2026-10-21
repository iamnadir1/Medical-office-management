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

##  Technology Stack

# Web application

. Backend: PHP  with PDO for database access
. Database: MySQL 
. Frontend: HTML5, CSS3, and JavaScript
. Web server: Apache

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

# Interface Behaviour

. Reusable pop-up forms: Add and edit actions use the same form, with JavaScript filling the fields for editing.
. Live search and filters: Search results update by hiding non-matching table rows without a full page reload.
. Delete confirmation: Deletion actions ask for confirmation.
. Dynamic prescription form: Users can add multiple medication rows.
. Consultation form: Selecting an appointment automatically selects its patient.

# Roles and Access

. admin : All modules, including user management 
. doctor : All modules except user management 
. secretary : All modules except user management 

# Typical Workflow

1. Register a patient from **Patients**.
2. Schedule a visit from **Appointments**.
3. Start the consultation from the appointment, record the diagnosis, and save it. The appointment is marked as completed.
4. Create a prescription from the consultation, add medications and dosage instructions, and save or print it.
5. Create a medical certificate or work-leave document and save or print it.
6. Open the patient's history to review the record or print the full history.

