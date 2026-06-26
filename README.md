# TaskFlow

**TaskFlow** is a simple and clean full-stack task management application that helps users organize their daily tasks with authentication, status tracking, and due dates.

This project was built to practice and solidify **real-world full-stack development concepts**, including authentication, CRUD operations, API design, and frontend state management.

---

## Features

- User authentication (Register / Login)
- Create, update, and delete tasks
- Task statuses: Pending, In Progress, Completed
- Due date selection with overdue detection
- Loading states & disabled actions during requests
- Centralized backend error handling
- User-friendly toast notifications
- Responsive UI (mobile & desktop)
- Protected routes using JWT authentication

---

## Tech Stack

### Frontend

- React
- Axios
- React Router
- Tailwind CSS
- Shadcn/UI
- date-fns
- Sonner (toast notifications)

### Backend

- Node.js
- Express.js
- MongoDB + Mongoose
- JWT Authentication
- bcrypt
- Centralized error handling middleware

---

## Project Structure

```sh
taskflow/
│   # React (Vite)
├── frontend/
│   ├── components
│   ├── pages
│   ├── services
│   ├── context
│   ├── lib
│   └── ...
│
│   # Node (Express)
├── backend/
│   ├── controllers
│   ├── routes
│   ├── models
│   ├── middleware
│   ├── config
│   └── ...
└─...
```

---

## Getting Started

### Prerequisites

- Node.js
- MongoDB (local or Atlas)

---

### 1️⃣ Clone the repository

```bash
git clone https://github.com/abdelhafid37/taskflow.git
cd taskflow
```

---

### Backend setup

```bash
cd server
npm install
```

Create a `.env` file:

```env
PORT=5001
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
JWT_EXPIRE=30d
CLIENT_URL=http://localhost:5173
```

Start the backend:

```bash
npm run dev
```

---

### Frontend setup

```bash
cd ../client
npm install
npm run dev
```

---

## Authentication Flow

- JWT token is stored in `localStorage`
- Token is attached to every protected request
- Expired or invalid tokens trigger **automatic logout**
- Tokens and user data are cleared on logout

---

## Error Handling

### Backend

- Centralized error handler middleware
- Consistent error responses
- Proper HTTP status codes (400, 401, 403, 404, 500)

### Frontend

- Toast notifications for all API errors
- Disabled buttons during requests
- Loading indicators for better UX

---

## What I Learned

- Designing REST APIs properly
- Handling authentication and authorization
- Managing global auth state in React
- Structuring a real-world full-stack project
- Handling loading, error, and edge states
- Writing cleaner, more maintainable code

---

## Future Improvements

- Task search & filtering
- Pagination
- User profile settings
- Dark mode
- Unit & integration testing

---

## Author

**Abdelhafid**

- Passionate about web development & software engineering
- Focused on learning by building real projects

---

## License

This project is for learning and portfolio purposes.
