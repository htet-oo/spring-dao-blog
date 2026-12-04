# Spring DAO Blog

[日本語版はこちら](README.md) | English

A blog management web application built with Java and the Spring Framework.

The project uses a layered architecture (Controller → Service → DAO) with Spring MVC, Spring Security, Hibernate, MySQL, JSP, and JSTL. It covers user management, authentication and authorization, blog post management, password recovery by email, form validation, profile image upload, search, and Excel export.

## Demo

**[Watch the demo video (2 min 48 sec)](https://drive.google.com/file/d/1ztkML6-Fw7Bpvos8hyWWZaYHSGxrQYm4/view?usp=sharing)**

The video walks through:

- Login and the error message for invalid credentials
- Password recovery: request, reset email, and setting a new password
- Creating a user with a profile image
- Editing and deleting users
- Searching users
- Exporting the user list to Excel
- Creating, editing, deleting, and searching blog posts

## Features

### Authentication & Authorization

- Login and logout with Spring Security
- Role-based authorization (Admin and User)
- BCrypt password encryption
- Password recovery by email with a secure reset token

### User Management

- Create, edit, and delete users
- Search users
- Upload and display profile images
- Role assignment
- Export user information to Excel

### Blog Post Management

- Create, view, edit, and delete posts
- Search posts
- View posts by a specific user
- Post ownership: users can manage only their own posts

### Validation

- Form validation with Bean Validation
- Required field checks and input error messages

## Tech Stack

| Area | Technologies |
| --- | --- |
| Backend | Java 17, Spring Framework 5.3, Spring MVC, Spring Security 5.8, Hibernate ORM, Hibernate Validator |
| Database | MySQL 8.0 |
| Frontend | JSP, JSTL, HTML5, CSS3, Bootstrap |
| Tools & Libraries | Eclipse, Apache Maven, Apache Tomcat, Git, GitHub, Lombok, Apache POI, JavaMail, MySQL Connector/J |

## Architecture

The application is split into layers so that presentation, business logic, and data access stay separate.

```text
Browser
   |
   v
Controller Layer
   |
   v
Service Layer
   |
   v
DAO Layer
   |
   v
Hibernate / JDBC
   |
   v
MySQL Database
```

| Layer | Responsibility | Examples |
| --- | --- | --- |
| Controller | Handles HTTP requests, form submissions, and validation, and talks to the service layer | `UserController`, `PostController`, `ForgetPasswordController` |
| Service | Contains business logic and coordinates the controllers and DAOs | `UserService`, `PostService`, `RoleService` |
| DAO | Handles database operations: create, retrieve, update, search, delete | `UserDao`, `PostDao`, `RoleDao` |
| Entity | Maps database tables and relationships with JPA/Hibernate | `User`, `Post`, `Role` |

## Security

Spring Security protects application resources and enforces role-based access control.

| Role | Permissions |
| --- | --- |
| Admin | Create, edit, and delete users; view user information; view posts |
| User | Log in; create, edit, and delete their own posts; view other users' posts; search users and posts; reset their password |

Post ownership is checked using the ID of the currently authenticated user.

### Password Security

Passwords are never stored as plain text. They are encoded with `BCryptPasswordEncoder` before being saved to MySQL, both when a user is created and when a password is changed.

```text
Plain Password -> BCryptPasswordEncoder -> BCrypt Hash -> MySQL
```

### Password Recovery

```text
Forgot Password -> Enter Email -> Generate Reset Token -> Send Email
   -> Password Reset Link -> Create New Password -> BCrypt Encryption -> Update Database
```

## Excel Export

The user list can be exported to an Excel file with Apache POI. The export includes name, email, and created date.

## Image Upload

Profile images can be uploaded when creating or editing a user. They are stored in `src/main/webapp/resources/img/` and shown in the user list.

## Screenshots

### Login

![Login](GitPhoto/Login.png)

### Admin: User List

![Admin User List](GitPhoto/UserList.png)

### User Home

![User Home](GitPhoto/UserHomeView.png)

### Create Post

![Create Post](GitPhoto/UserPostCreatView.png)

### Admin: Create User

![Admin Create User](GitPhoto/AdminUserCreate.png)

### Admin: View Another User's Posts

![Admin Viewing Other User's Posts](GitPhoto/AdminViewingOtherPost.png)

### Search User

![Search User](GitPhoto/SearchUser.png)

### Export User List to Excel

![Export User List to Excel](GitPhoto/ExportingUserListExcel.png)

### Password Reset Email

![Password Reset Email](GitPhoto/PasswordResetLinkEmail.png)

### Password Reset

![Password Reset](GitPhoto/PasswordResetViaEmail.png)

## Getting Started

### Prerequisites

- Java 17
- Apache Maven
- Apache Tomcat
- MySQL 8.0

### Setup

1. Clone the repository.

   ```bash
   git clone https://github.com/htet-oo/spring-dao-blog.git
   ```

2. Create a MySQL database for the application.
3. Update the database connection settings (URL, username, password) in the project configuration.
4. Update the mail (SMTP) settings used for password recovery emails.
5. Build the project with Maven and deploy it to Tomcat.

Do not commit real database or email credentials to the repository.

## What I Learned

- Building a Java web application with Spring MVC and a layered architecture
- Authentication, authorization, and role-based access control with Spring Security
- Working with Hibernate and MySQL, including CRUD operations and search
- Protecting passwords with BCrypt and implementing token-based password recovery by email
- Form validation, file upload, and Excel generation with Apache POI
- Version control with Git and GitHub

## Future Improvements

- Improve the UI/UX design
- Add pagination for users and posts
- Improve post search
- Improve error handling
- Add automated tests
- Strengthen the security configuration
- Add post categories and tags
- Add user profile editing

## Author

**HTET OO WAI YAN**

GitHub: [htet-oo](https://github.com/htet-oo)
