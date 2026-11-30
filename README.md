# StudentHub — Student Mark Management System

#output



https://github.com/user-attachments/assets/30b7a6da-62e2-4786-90a8-1d197033579f


https://github.com/user-attachments/assets/9463f54e-dc6c-4cde-a9c9-cc95cdeea4c6



https://github.com/user-attachments/assets/53b2e0e1-63d6-4bb4-9e83-db2995c9ce6c


https://github.com/user-attachments/assets/17fbe90f-4585-447c-9e55-c89ab13784c2


https://github.com/user-attachments/assets/40bb24b9-16cb-4e83-a5cc-4e0dcd1fb885


https://github.com/user-attachments/assets/97b34ff0-2e92-4ca5-8035-407a4e94ea01


https://github.com/user-attachments/assets/9c061ee1-4a0a-4a1b-908e-02580e24a7a4



A Spring Boot 3.3.5 + Java 17 application with a responsive Charcoal & Electric Blue dashboard.

## Features

- Dashboard with record count, highest/lowest marks, class average, pass rate, top performers and charts.
- Add and edit student examination records with required-field validation.
- Automatic grade display (A+ 90–100, A 80–89, B 70–79, C 60–69, D 50–59, F 0–49).
- Search, grade filtering, sorting, delete and CSV export.
- Subject overview calculated from saved records.
- Analytics, ranked results, pass/fail summaries and printable reports.
- REST API backed by Spring Data JPA.
- H2 default profile for a quick first run; optional MySQL profile for persistent local data.
- Responsive layout and larger, high-visibility typography.

> **Data model note:** One saved row represents one student's result for one subject and exam date. The existing backend stores student name, subject, marks and exam date. The Subjects page summarizes the subjects already present in those rows; it is not a separate subject-master CRUD module.

## Requirements

- JDK 17 or later
- Maven 3.6+
- MySQL 8 only if you choose the MySQL profile


## Run from Windows terminal

Open a terminal in the project folder and run:

```bash
mvn spring-boot:run
```

Then open http://localhost:8080/

## Database Configuration

### Default: H2 (Quick Start)

The default profile uses an in-memory H2 database. It is suitable for trying the application without installing MySQL. Data is reset when the application stops.

H2 console: http://localhost:8080/h2-console

- JDBC URL: `jdbc:h2:mem:studentmarks`
- Username: `sa`
- Password: Leave blank.

### Optional: MySQL (Persistent Data)

1. Start MySQL Server.
2. Create database `student_marks` (the JDBC URL also requests automatic creation if permitted).
3. Open `src/main/resources/application-mysql.properties`.
4. Set `spring.datasource.username` and `spring.datasource.password` to your own local MySQL credentials. Do not publish real credentials.
5. In Eclipse, open **Run Configurations → Arguments → Program arguments** and add:

```text
--spring.profiles.active=mysql
```

6. Run the application and open http://localhost:8080/

## REST API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/marks` | Add a record (201) |
| GET | `/api/v1/marks` | List records |
| GET | `/api/v1/marks/{studentId}` | Get one record |
| PUT | `/api/v1/marks/{studentId}` | Update a record |
| DELETE | `/api/v1/marks/{studentId}` | Delete a record (204) |
| GET | `/api/v1/marks/reports/threshold?minMarks=40` | Threshold report |
| GET | `/api/v1/marks/reports/subject?subject=Mathematics` | Subject report |
| GET | `/api/v1/marks/reports/top?limit=3` | Top performers report |

### Example Request Body

```json
{
  "studentName": "Asha Rao",
  "subject": "Mathematics",
  "marks": 92,
  "examDate": "2026-11-30"
}
```

## Important

The browser dashboard loads Bootstrap, Bootstrap Icons and Chart.js from public CDNs, so those visual libraries require an internet connection in the browser.

The Spring Boot application and database run locally.

Build execution could not be verified in the generation environment because Maven is not installed there; import with Maven in Eclipse or run `mvn spring-boot:run` on your computer.


