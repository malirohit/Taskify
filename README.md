Taskfiy

Taskfiy is a simple full-stack Todo application built with React, Express, and MySQL, deployed using AWS services.
It showcases a minimal authentication flow and per-user todo storage.
The project is structured into a frontend (Vite React app) and a backend API (Node.js/Express) with MySQL hosted on AWS RDS.

🧩 Repository Layout
Taskfiy/
├── backend/              # Express API
│   ├── server.js         # Main server and API endpoints
│   ├── routes/
│   │   └── authRoute.js  # Auth router (register/login)
│   ├── db.js             # MySQL connection (AWS RDS)
│   └── .env              # Environment variables (example values commented)
│
└── frontend/             # React (Vite) SPA
    ├── src/
    │   ├── App.jsx              # Router + main app
    │   ├── services/
    │   │   └── authService.ts   # API helpers (register, login)
    │   ├── pages/
    │   │   ├── LoginPage.jsx
    │   │   ├── SignupPage.jsx
    │   │   └── TodoPage.jsx
    └── vite.config.js           # Vite configuration

⚙️ Technologies Used
Frontend

React (Vite)

Tailwind CSS

Axios

React Router DOM

Backend

Node.js

Express.js

MySQL (hosted on AWS RDS)

dotenv

AWS Services

AWS EC2 — Hosted backend server

AWS RDS — Managed MySQL database

AWS S3 (optional) — Used for static asset storage

AWS IAM — Managed secure access roles and permissions

🌟 Features

User Authentication:
Registration and login endpoints built with Express and MySQL.

Per-User Todo Storage:
CRUD operations for todos linked to authenticated users.

Frontend Authentication Flow:
Implemented using register and login helper functions from authService.ts
.

Responsive UI:
Minimal and modern UI with Tailwind CSS.

AWS-Based Deployment:
Backend on EC2, database on RDS, and frontend optionally deployed via S3 + CloudFront or Vercel.

🚀 Getting Started
Prerequisites

Node.js ≥ 18

MySQL (Local or AWS RDS instance)

AWS Account (for EC2, RDS setup)

1. Clone Repository
git clone [repository-url]

2. Backend Setup
cd backend
npm install


Set up your .env file:

DB_HOST=<your-rds-endpoint>
DB_USER=<your-db-user>
DB_PASS=<your-db-password>
DB_NAME=<your-db-name>
PORT=3000


Run backend server:

npm run dev      # Uses nodemon for development
# or
npm start        # Runs server.js normally

3. Frontend Setup
cd frontend
npm install
npm run dev


Frontend runs on default Vite port 5173 and communicates with backend API at http://localhost:3000.

🔌 API Overview
Method	Endpoint	Description
POST	/register	Register new user
POST	/login	Authenticate user
POST	/api/todos	Create a new todo
GET	/api/todos/:userId	Fetch todos for a user
DELETE	/api/todos/:id	Delete a todo by ID

See full implementations in:

backend/server.js

backend/routes/authRoute.js

🛡️ Security Notes & Improvements

Passwords are currently stored in plain text for demo purposes — replace with bcrypt for hashing.

Implement JWT authentication for secure routes.

Move all sensitive credentials to AWS Secrets Manager or environment variables.

Use HTTPS with AWS Certificate Manager for production.

💡 Deployment Overview (AWS)
Component	AWS Service	Description
Frontend	S3 + CloudFront / Vercel	Host static build files
Backend	EC2 (Node.js App)	Express server
Database	RDS (MySQL)	Managed relational database
Storage (optional)	S3	Store assets or logs
Monitoring	CloudWatch	Logs and performance metrics
🗂️ Useful Files

backend/server.js
 — Express server & routes

backend/routes/authRoute.js
 — Auth endpoints

backend/db.js
 — MySQL database connection

frontend/src/App.jsx
 — Main app router

frontend/src/services/authService.ts
 — API calls

frontend/src/pages/TodoPage.jsx
 — Todo list UI

🧑‍💻 Future Enhancements

Add JWT authentication with refresh tokens

Integrate AWS Cognito for user management

Add user-specific S3 storage for file attachments

Implement HTTPS and CORS best practices

📜 License

This project is licensed under the MIT License.