# Stay_Smart - Hostel Management System 🏨

Stay_Smart is a comprehensive web-based hostel management system designed to streamline the administration of hostel facilities, room allocations, student records, and warden activities. 

## 🌟 Features

* **Admin Dashboard:** Complete overview and control over hostel operations.
* **Warden Panel:** Manage room requests, check-ins, student details, payments, and handle complaints.
* **Student Portal:** Access room details, view announcements, submit room requests, and lodge complaints.
* **Database Management:** Secure handling of user data and hostel records.

## 💻 Technologies Used

* **Frontend:** HTML, CSS, JavaScript
* **Backend:** PHP
* **Database:** MySQL
* **Tools:** VS Code, XAMPP/WAMP

## 🚀 Installation & Setup

To run this project on your local machine, follow these steps:

1. Download and install [XAMPP](https://www.apachefriends.org/) (or WAMP/MAMP).
2. Clone this repository or download the source code as a ZIP file.
3. Extract the folder and move it to your local server directory:
   * For XAMPP: `C:\xampp\htdocs\Stay_Smart`
4. Open the XAMPP Control Panel and start **Apache** and **MySQL**.
5. Open your web browser and navigate to `http://localhost/phpmyadmin/`.
6. Create a new database named `hostel_management`.
7. Click on the **Import** tab and upload the `hostel_management.sql` file provided in the repository.
8. Update the database connection settings in the project files (e.g., inside the `includes/` or `security/` folders) if necessary.
9. Open a web browser and go to `http://localhost/Stay_Smart` to run the application.

## 📂 Folder Structure

* `admin/` - Admin panel files
* `warden/` - Warden dashboard and management files (payments, rooms, students)
* `student/` - Student portal files
* `assets/` & `images/` - CSS, JS, and image resources
* `includes/` - Reusable PHP components (header, footer, config)
* `hostel_management.sql` - Database backup file

---
*Developed by Sachini Kalpana, Piyumi Wasana, Dulmini Hansika,Nethmi Dilmindi,Heshani Nethmini*
