# Fullstack QuizApp

A comprehensive fullstack quiz application built with **Java Spring Boot** backend and **React** frontend.

## 🎯 Features

- User authentication and registration with JWT
- Create, read, update, and delete (CRUD) quiz operations
- Take quizzes with real-time scoring and timer
- View quiz results and statistics
- Responsive UI design with Bootstrap
- RESTful API architecture
- MySQL database integration
- Docker support for easy deployment

## 🛠️ Tech Stack

### Backend
- **Java 11+**
- **Spring Boot 3.x**
- **Spring Data JPA**
- **Spring Security with JWT**
- **MySQL**
- **Maven**

### Frontend
- **React 18+**
- **React Router**
- **Axios for API calls**
- **Bootstrap CSS**
- **npm**

## 📁 Project Structure

```
Fullstack-QuizApp/
├── backend/                 # Spring Boot application
├── frontend/                # React application
├── docker-compose.yml       # Docker orchestration
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Java 11 or higher
- Node.js 14+ and npm
- MySQL 5.7+
- Git

### Option 1: Using Docker (Recommended)

```bash
docker-compose up --build
```

Access the application at:
- Frontend: http://localhost:3000
- Backend API: http://localhost:8080

### Option 2: Manual Setup

#### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Create MySQL database:
```bash
mysql -u root -p
CREATE DATABASE quizapp;
```

3. Update `src/main/resources/application.properties` with your database credentials

4. Build and run:
```bash
mvn clean install
mvn spring-boot:run
```

Backend runs on: `http://localhost:8080`

#### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file:
```bash
REACT_APP_API_URL=http://localhost:8080/api
```

4. Start development server:
```bash
npm start
```

Frontend runs on: `http://localhost:3000`

## 📚 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Quizzes
- `GET /api/quizzes` - Get all quizzes
- `GET /api/quizzes/{id}` - Get quiz by ID
- `POST /api/quizzes` - Create new quiz
- `PUT /api/quizzes/{id}` - Update quiz
- `DELETE /api/quizzes/{id}` - Delete quiz

### Questions
- `GET /api/questions/quiz/{quizId}` - Get questions by quiz ID
- `POST /api/questions` - Create new question
- `PUT /api/questions/{id}` - Update question
- `DELETE /api/questions/{id}` - Delete question

### Results
- `GET /api/results` - Get all results
- `GET /api/results/user` - Get user results
- `POST /api/results` - Submit quiz result

## 🐳 Docker Support

The application includes Docker Compose configuration for:
- MySQL database
- Spring Boot backend
- React frontend

Run with: `docker-compose up --build`

## 📝 License

This project is licensed under the MIT License.

## 👨‍💻 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
