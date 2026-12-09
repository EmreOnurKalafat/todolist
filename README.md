# Tech Career Todo App

Final project for the Techcareer Full Stack Web Developer Bootcamp (2023).

## About

A todo list app built for the bootcamp. The goal was to practise full stack web development.
A user can keep a todo list, add new todos, mark them as done and delete them.

- **Backend:** Java 17, Spring Boot 3, Spring Data JPA, Spring Security, MySQL
- **Frontend:** React (Vite), Axios, Bootstrap 5

## Frontend

The frontend is in the `fronted` folder.

![Frontend](./img/frontend.png)

Requirements: Node.js and npm.

```bash
cd fronted
npm install
npm run dev
```

Vite prints the local URL (by default http://localhost:5173).

## Backend

Spring Boot project. All dependencies are in `pom.xml`.

![Backend](./img/backend.png)

Requirements: Java 17 and a local MySQL server.

1. Create the database in MySQL:

   ```sql
   CREATE DATABASE todolist;
   ```

2. Set the passwords as environment variables. They are not stored in the repository.

   | Variable       | Used for                                                    |
   |----------------|-------------------------------------------------------------|
   | `DB_PASSWORD`  | Password of the MySQL user `root` (`spring.datasource.password`) |
   | `APP_PASSWORD` | Password of the Spring Security user `super` (`spring.security.user.password`) |

   ```bash
   export DB_PASSWORD=your-mysql-password
   export APP_PASSWORD=choose-a-password
   ```

   If `APP_PASSWORD` is not set, Spring Security generates a password and prints it in the log at startup.

3. Start the backend from the project root:

   ```bash
   ./mvnw spring-boot:run
   ```

The API runs on http://localhost:4444. Requests need HTTP Basic auth with the user `super`.

## API endpoints

| Method | Path                               | Description                                 |
|--------|------------------------------------|---------------------------------------------|
| POST   | `/users`                           | Add a user                                  |
| POST   | `/users/{userId}/todos`            | Add a todo for a user                       |
| POST   | `/users/todos/{todoId}`            | Toggle a todo between done and not done     |
| GET    | `/users/{userId}`                  | Get a user and their data                   |
| DELETE | `/users/{userId}`                  | Delete a user                               |
| DELETE | `/users/{userId}/todos/{todoId}`   | Delete a todo of a user                     |

**Status:** unfinished bootcamp project (Techcareer Full Stack Web Developer Bootcamp, 2023). User login is not implemented and the frontend is only partly connected to the API.
