## DSA Tracker Web Application

A **Data Structures and Algorithms (DSA) Tracker** that helps students and developers organize, track, and practice DSA problems effectively.
It provides an intuitive interface to **add, update, filter, and manage** problems by **pattern** and **difficulty**, making your DSA journey structured and consistent.

---

## Features

Add new DSA problems with detailed descriptions  
View problems categorized by **pattern** (e.g., DP, Greedy, Graph, etc.)  
Filter problems by **difficulty** (Easy / Medium / Hard)  
Update or delete problems easily  
Search functionality for quick access  
Track your overall **progress** efficiently  


---

## Tech Stack

| Layer        | Technology            |
| ------------ | --------------------- |
| **Backend**  | Spring Boot           |
| **Database** | MySQL                 |
| **Frontend** | HTML, CSS, JavaScript |
| **Tools**    | Postman, Git          |
| **API Type** | REST APIs             |

---

## API Endpoints

| Method     | Endpoint                       | Description                |
| ---------- | ------------------------------ | -------------------------- |
| **POST**   | `/api/problems`                | Add a new problem          |
| **GET**    | `/api/problems`                | Get all problems           |
| **GET**    | `/api/problems/{id}`           | Get problem by ID          |
| **POST**   | `/api/problems/{id}`           | Update a problem           |
| **DELETE** | `/api/problems/{id}`           | Delete a problem           |
| **GET**    | `/api/pattern/{pattern}`       | Get problems by pattern    |
| **GET**    | `/api/difficulty/{difficulty}` | Get problems by difficulty |

---

## Database Schema (Example)

**Table Name:** `problems`

| Column Name   | Type                                         | Description                               |
| ------------- | -------------------------------------------- | ----------------------------------------- |
| `id`          | INT (Primary Key, Auto Increment)            | Unique problem ID                         |
| `title`       | VARCHAR(255)                                 | Problem title                             |
| `description` | TEXT                                         | Problem description                       |
| `pattern`     | VARCHAR(100)                                 | e.g., Dynamic Programming, Graph          |
| `difficulty`  | ENUM('Easy', 'Medium', 'Hard')               | Difficulty level                          |
| `link`        | VARCHAR(255)                                 | Link to the problem (LeetCode, GFG, etc.) |
| `status`      | ENUM('Not Started', 'In Progress', 'Solved') | Practice status                           |

---

## How to Run the Project

###Backend Setup (Spring Boot)

1. Clone the repository

   ```bash
   git clone https://github.com/yourusername/dsa-tracker.git
   cd dsa-tracker
   ```

2. Configure MySQL in `application.properties`

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/dsa_tracker
   spring.datasource.username=root
   spring.datasource.password=yourpassword
   spring.jpa.hibernate.ddl-auto=update
   ```

3. Build and run the application

   ```bash
   mvn spring-boot:run
   ```

4. Test APIs using **Postman** or any REST client.

---

### Frontend Setup

1. Open the `frontend` folder.
2. Launch `index.html` in your browser.
3. Ensure it connects to your running Spring Boot backend (`http://localhost:8080/api/...`).

---

## Future Enhancements

* ✅ User Authentication (Login/Register)
* ✅ Progress Analytics Dashboard
* ✅ Dark Mode
* ✅ Integration with LeetCode/GFG APIs
