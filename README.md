# University_Erp
# University ERP System

A comprehensive Java-based desktop application designed to manage university operations. It features Role-Based Access Control (RBAC) to serve the distinct needs of Admins, Instructors, and Students through a secure, modern GUI.

---

## 🚀 Key Features

*   **Role-Based Access Control (RBAC):** Dedicated modules for Students, Instructors, and Administrators.
*   **Authentication & Security:** 
    *   Secure password hashing using jBCrypt.
    *   Account locking mechanisms after failed attempts.
*   **Student Module:** Browse the course catalog, register for classes, and view grades/transcripts.
*   **Instructor Module:** Manage course sections, view gradebooks, and enter student grades.
*   **Admin Module:** Comprehensive user and course management, system maintenance mode, and database backup/restore functionality.
*   **Notifications System:** Real-time personal and broadcast alerts (e.g., grade updates).
*   **Transcript Generation:** Automated generation and formatting of student transcripts.

---

## 🛠 Technology Stack

*   **Language:** Java 17
*   **Build Tool:** Maven
*   **GUI Framework:** Swing
    *   **Theming:** FlatLaf
    *   **Layout:** MigLayout
*   **Database:** MySQL 8.x
    *   **Connection Pooling:** HikariCP
    *   **Driver:** `mysql-connector-java`
*   **Security:** jBCrypt (Password Hashing)
*   **Utilities:** OpenCSV (Data Export/Import)
*   **Testing:** JUnit 5 (Jupiter)

---

## 🗄️ Database Setup

The system relies on two separate MySQL databases to separate authentication data from general ERP data.

1.  Ensure MySQL is installed and running on your local machine.
2.  Create the two required databases:
```sql
    CREATE DATABASE auth_db;
    CREATE DATABASE erp_db;
    ```
3.  Import the provided SQL dump files (located in the `sql/` directory) to initialize the schemas and default data:
    *   `auth_db_backup.sql`
    *   `erp_db_backup.sql`

### Default Credentials
*(Note: Replace or remove these in a production environment)*
*   **Admin:** `admin1` 
*   **Instructor:** `inst1` 
*   **Student:** `stu1` / `stu2`

---

## ⚙️ Compilation and Execution

This project uses Maven for dependency management and building. 

1.  **Clone the repository:**
```bash
    git clone [https://github.com/yourusername/university-erp.git](https://github.com/yourusername/university-erp.git)
    cd university-erp/ap1_project
    ```

2.  **Build the project:**
```bash
    mvn clean install
    ```

3.  **Run the application:**
```bash
    mvn exec:java -Dexec.mainClass="erp.university.Main"
    ```
    *(Note: Update the `exec.mainClass` path if your main launch class differs).*

---

## 🧪 Testing

The project includes comprehensive test suites covering Acceptance Tests, Negative/Edge Cases, Security Tests, and UI/UX Tests. 

To run the JUnit test suite:
```bash
mvn test
