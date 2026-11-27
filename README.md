Lab 4: Secure Connect and Communication Platform

Developed by: Dipanshu

"Dipanshu - Secure Connect and Communication Platform" (images/dipanshu-readme.png)

A backend application built using Node.js, Express.js, MongoDB, JWT Authentication, and Socket.IO. This project demonstrates secure user authentication, protected notes management, access control, and real-time communication.

Technologies Used

- Node.js
- Express.js
- MongoDB
- JWT (JSON Web Token)
- Socket.IO
- Postman
- Visual Studio Code

1. Health Check

The Health Check API verifies whether the backend server is running properly.

Endpoint: "GET /api/health"

The API returns a response confirming that the server is running.

2. Signup and Login

The application provides user registration and login functionality.

User Signup

Endpoint: "POST /api/auth/signup"

Users can register by providing their username, email, and password.

User Login

Endpoint: "POST /api/auth/login"

Registered users can log in using their credentials. On successful authentication, the API returns a JWT token.

3. Protected Notes API

The Protected Notes API allows authenticated users to manage their personal notes.

Operations:

- GET "/api/notes" – Retrieve notes.
- POST "/api/notes" – Create a new note.
- GET "/api/notes/:id" – Retrieve a specific note.
- PUT "/api/notes/:id" – Update an existing note.
- DELETE "/api/notes/:id" – Delete a note.

Protected routes require a valid Bearer Token.

4. Access Control

Access control ensures that only authorized users can access restricted resources.

The application demonstrates:

- JWT-based authentication.
- Token validation.
- Protected API routes.
- Unauthorized access handling.
- Role-based access restrictions where configured.

5. Socket.IO and EventEmitter

Socket.IO demonstrates real-time communication between connected clients and the server.

The implementation covers:

- Establishing a WebSocket connection.
- Handling connection and disconnection events.
- Sending and receiving messages.
- Listening for custom events.
- Event-driven communication using EventEmitter.

6. API Testing

The API endpoints and responses were tested using Postman.

Testing includes:

- Server health check.
- User registration and login.
- Authentication token generation.
- Protected notes operations.
- Unauthorized access handling.
- Socket.IO communication.

Conclusion

This project demonstrates practical backend development concepts, including REST APIs, authentication, authorization, database operations, access control, and real-time communication.

Project Developer: Dipanshu
<img width="1094" height="1438" alt="WhatsApp Image 2026-11-27 at 9 42 09 PM" src="https://github.com/user-attachments/assets/82de9b08-ea1a-4935-9cb4-b5632fb9de83" />
