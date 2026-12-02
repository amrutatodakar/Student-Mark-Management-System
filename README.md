
# StudentHub – Student Mark Management System

A web-based Student Mark Management System developed using Java, Spring Boot and MySQL/H2 to manage student examination records, calculate grades and analyse academic performance through an interactive dashboard.

## Features

- Add new student examination records.
- View all student records.
- Update existing student details and marks.
- Delete student records.
- Search students by name or subject.
- Filter records based on grades.
- Sort student records by marks, name and examination date.
- Automatically calculate student grades.
- Display highest and lowest marks.
- Calculate overall class average.
- Display top-performing students.
- Visualise student performance using charts.
- Generate subject-wise performance summaries.
- Generate academic performance reports.
- Export student records as CSV files.
- Print performance reports.
- Responsive dashboard interface.

## Technologies Used

- Java 17
- Spring Boot 3.3.5
- Spring MVC
- Spring Data JPA
- Hibernate
- H2 Database
- MySQL
- HTML5
- CSS3
- JavaScript
- Bootstrap 5
- Bootstrap Icons
- Chart.js
- Maven

## Project Modules

**1. Dashboard**
- Displays total student records.
- Shows highest and lowest marks.
- Calculates class average.
- Displays pass percentage.
- Shows top three performers.
- Displays marks leaderboard and grade distribution charts.

**2. Student Management**
- Add student examination records.
- Edit existing records.
- Delete student records.
- Store student name, subject, marks and examination date.

**3. Student Records**
- View all saved student records.
- Search by student name or subject.
- Filter records according to grades.
- Sort records by marks, name and examination date.
- Export records to CSV.

**4. Performance Analytics**
- Compare student marks.
- Display student rankings.
- Analyse grade distribution.
- Identify top-performing students.

**5. Subject Management**
- Display subjects from saved examination records.
- Calculate subject-wise average marks.
- Display highest and lowest marks for each subject.
- Show the number of records for each subject.

**6. Reports**
- Generate class performance summaries.
- Display pass and fail records.
- Calculate pass percentage.
- Display class average.
- Generate grade-wise charts.
- Print academic reports.

## Grade Calculation

| Grade | Marks Range |
|---|---|
| A+ | 90–100 |
| A | 80–89 |
| B | 70–79 |
| C | 60–69 |
| D | 50–59 |
| F | 0–49 |

Pass marks are considered 40 and above for the pass percentage calculation.

## Student Record Details

The system manages the following information:

- Student ID
- Student Name
- Subject
- Marks
- Examination Date
- Automatically calculated Grade

## Validation Rules

- Student name is required.
- Student name must not exceed 100 characters.
- Subject name is required.
- Subject name must not exceed 50 characters.
- Marks are required.
- Marks must be between 0 and 100.
- Examination date is required.
- Only whole-number marks are accepted.

## Database Setup

The project supports H2 Database and MySQL.

**Default Database – H2**

1. The application uses H2 as its default database.
2. No separate database installation is required.
3. Student records are stored in an in-memory database.
4. Data is reset when the application stops.

H2 Console:

`http://localhost:8080/h2-console`

JDBC URL:

`jdbc:h2:mem:studentmarks`

**Optional Database – MySQL**

1. Install and start MySQL Server.
2. Create a database named `student_marks`.
3. Open `application-mysql.properties`.
4. Configure your MySQL username and password.
5. Activate the MySQL Spring profile using:

`--spring.profiles.active=mysql`

## How to Run

1. Clone or download this repository.
2. Extract the project.
3. Open Eclipse IDE or Spring Tool Suite.
4. Select File → Import → Maven → Existing Maven Projects.
5. Select the project folder.
6. Finish the import and wait for Maven dependencies to download.
7. Open `StudentMarkApplication.java`.
8. Run the application as a Spring Boot App.
9. Open your browser and visit:

`http://localhost:8080/`

## API Endpoints

Base URL: `/api/v1/marks`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/marks` | Add a student record |
| GET | `/api/v1/marks` | Get all student records |
| GET | `/api/v1/marks/{studentId}` | Get student record by ID |
| PUT | `/api/v1/marks/{studentId}` | Update student record |
| DELETE | `/api/v1/marks/{studentId}` | Delete student record |
| GET | `/api/v1/marks/reports/threshold?minMarks=40` | Filter by minimum marks |
| GET | `/api/v1/marks/reports/subject?subject=Mathematics` | Filter by subject |
| GET | `/api/v1/marks/reports/top?limit=3` | Get top-performing students |



##Live Website:https://student-mark-management-system-production-d81f1dac.up.railway.app/


## Screenshots

### 1. Dashboard
![StudentHub Dashboard](screenshots/DashBoard.png)



<img width="1916" height="908" alt="DashBoard" src="https://github.com/user-attachments/assets/44765059-8840-4248-9eaf-cf7d7077eed4" />






























<img width="1912" height="902" alt="DashBord" src="https://github.com/user-attachments/assets/1ef809e1-3fc8-431e-a8ff-678e1417dccd" />

















### 2. Student Input Data
![Student Input Data](screenshots/Input_Data.png)
















<img width="1915" height="911" alt="Input_Data" src="https://github.com/user-attachments/assets/ecaa6aa9-87e0-423e-a204-6d5c54372194" />








### 3. Save Student Record
![Save Student Record](screenshots/Save_Record.png)

















<img width="1916" height="912" alt="Save_Record" src="https://github.com/user-attachments/assets/917dc412-299f-465f-994d-837059f967d6" />



### 4. Search Student Records
![Search Student Records](screenshots/Search_Data.png)














<img width="1917" height="912" alt="Search_Data" src="https://github.com/user-attachments/assets/e65cf2b3-37a1-4179-a091-07ff67eb7133" />











### 5. Grade-Based Filtering
![Grade-Based Filtering](screenshots/Grade_Based.png)











<img width="1917" height="902" alt="Grade_Based" src="https://github.com/user-attachments/assets/86d6a7a4-cc09-4dce-b82a-02a635681d46" />









### 6. Alphabetical Sorting (A–Z)
![Alphabetical Sorting](screenshots/Alphabet_Wise(A-Z).png)












<img width="1917" height="907" alt="Alphabet_Wise(A-Z)" src="https://github.com/user-attachments/assets/66f0b607-a8f4-4179-b306-d96c7201a4b5" />








### 7. Performance Analysis
![Performance Analysis](screenshots/Performance_Analysis.png)








<img width="1915" height="907" alt="Performance_Analysis" src="https://github.com/user-attachments/assets/ae1d2a15-a7fe-4375-bbd3-ce61ff538e67" />








### 8. Subject Overview
![Subject Overview](screenshots/Subjects.png)














<img width="1916" height="907" alt="Subjects" src="https://github.com/user-attachments/assets/794bc469-bd57-46f8-af30-a4fb23e8db57" />












### 9. Academic Reports
![Academic Reports](screenshots/Report.png)



















<img width="1916" height="912" alt="Save_Record" src="https://github.com/user-attachments/assets/c188e5dc-3062-4aff-adce-cbef7ff4fcc2" />


