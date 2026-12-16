# Student Internship Portal – MERN Stack

## Project Overview

The Student Internship Portal is a web application developed using the MERN stack. It allows students to explore available internships, view internship details, and submit internship applications.

The application uses React for the frontend, Node.js and Express.js for the backend, and MongoDB for storing application records.

## Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | MongoDB schema and model management |
| Vite | Frontend development server |
| React Router | Frontend navigation |
| CSS | User interface styling |
| Git & GitHub | Version control |

## Features

- View available internships.
- Search and explore internship opportunities.
- View individual internship details.
- Submit internship applications.
- Validate application form inputs.
- Store application records in MongoDB.
- Retrieve submitted applications.
- Handle API errors and duplicate applications.

## Project Structure

```text
projectfullstack/
│
├── client/
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── api.js
│       └── styles.css
│
├── server/
│   └── src/
│       ├── server.js
│       ├── routes/
│       ├── models/
│       ├── middleware/
│       └── data/
│
└── README.md
```

## Application Architecture

### Frontend

The frontend is developed using React.js.

- `main.jsx` initializes the React application and BrowserRouter.
- `App.jsx` contains the main components and application routes.
- `api.js` handles HTTP communication with the backend.
- `styles.css` contains global styling.

### Backend

The backend uses Node.js and Express.js.

- Handles incoming API requests.
- Provides internship information.
- Accepts and processes applications.
- Uses centralized error handling.
- Communicates with MongoDB through Mongoose.

### Database

MongoDB is used to store student application records.

The Application model contains:

- studentName
- email
- rollNumber
- internshipId
- internshipTitle

Mongoose schema validation and a compound unique index on email and internshipId help maintain data consistency and prevent duplicate applications for the same internship.

**Note:** Internship catalogue information is maintained as static data in the backend. Application records are stored in MongoDB.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check backend health |
| GET | `/api/internships` | Retrieve internships |
| GET | `/api/internships/:id` | Retrieve internship details |
| POST | `/api/applications` | Submit an application |
| GET | `/api/applications` | Retrieve applications |

## Installation and Setup

### Prerequisites

- Node.js
- npm
- MongoDB database
- Git

### 1. Clone the repository

```bash
git clone https://github.com/dharsh455/projectfullstack.git
cd projectfullstack
```

### 2. Install frontend dependencies

```bash
cd client
npm install
```

### 3. Install backend dependencies

Open another terminal:

```bash
cd server
npm install
```

### 4. Configure environment variables

Create the backend `.env` file inside the server folder.

```env
MONGODB_URI=your_mongodb_connection_string
PORT=5000
CLIENT_URL=http://localhost:5173
```

Configure the frontend API URL in the client environment if required:

```env
VITE_API_URL=http://localhost:5000/api
```

Replace the MongoDB connection string with your own connection string. Never upload database credentials or secrets to GitHub.

### 5. Run the application

Run the frontend and backend using the scripts available in their respective `package.json` files.

Check available scripts with:

```bash
npm run
```

Start the appropriate development script in each terminal.

## Application Screenshots

Add actual screenshots of your running application in the `screenshots` folder.

### Home Page

![Home Page](screenshots/home.png)

### Internship Details

![Internship Details](screenshots/internship-details.png)

### Application Form

![Application Form](screenshots/application-form.png)

### Applications Page

![Applications Page](screenshots/applications.png)

## Code0 AI-Assisted Development Activities

Code0 was used as a development assistance tool to analyze the existing project. The following activities were performed without modifying application source files.

### Activity 1: Project Architecture Analysis

**Objective:** Understand the overall project structure and request flow.

**Code0 assistance:**
- Mapped the React frontend and Express backend.
- Identified the main project files and responsibilities.
- Traced communication between frontend, API routes, and MongoDB.

**Independent verification:** Reviewed the existing project files and their implementation.

**Outcome:** Understood the overall MERN application architecture.

### Activity 2: Backend API and Security Audit

**Objective:** Review backend routes, validation, and security.

**Code0 assistance:**
- Analyzed internship and application API routes.
- Reviewed request validation and error handling.
- Identified potential security and data-access concerns.
- Highlighted the risk of public access to student application information.

**Independent verification:** Reviewed the existing Express routes and backend middleware.

**Outcome:** Identified backend limitations and possible security improvements.

### Activity 3: MongoDB and Mongoose Analysis

**Objective:** Understand database integration.

**Code0 assistance:**
- Reviewed MongoDB connection configuration.
- Analyzed the Application schema and validation rules.
- Identified the compound unique index.
- Examined database create and read operations.
- Identified database-related limitations.

**Independent verification:** Reviewed the Mongoose model, database connection, and application routes.

**Outcome:** Understood how application records are stored and retrieved.

### Activity 4: React Frontend Analysis

**Objective:** Understand frontend implementation.

**Code0 assistance:**
- Analyzed React component structure.
- Reviewed React Router implementation.
- Examined state management using useState.
- Reviewed useEffect and API integration.
- Identified frontend maintainability limitations.

**Independent verification:** Reviewed main.jsx, App.jsx, api.js, and styles.css.

**Outcome:** Understood frontend navigation, state management, and communication with the backend.

### Activity 5: Application Workflow Testing Review

**Objective:** Identify important application test cases.

**Code0 assistance:**
- Identified test cases for internship listing and details.
- Reviewed application submission and retrieval workflows.
- Identified validation and duplicate application scenarios.
- Examined backend error-handling scenarios.
- Identified missing test coverage and possible edge cases.

**Independent verification:** Reviewed the existing routes, validation logic, and database operations.

**Outcome:** Prepared suggested test cases and identified areas requiring further testing.

**Important:** These activities involved read-only analysis. No application source code was modified by Code0 during these reviews. Suggested test cases are not claimed as executed tests.

## Known Limitations

- Most frontend components are maintained in a single App.jsx file.
- The application does not currently implement authentication.
- The application retrieval endpoint is publicly accessible and exposes student information.
- Internship catalogue data is static.
- Automated frontend and backend test suites are not currently available.
- API pagination and advanced access control are not implemented.
- Additional validation and security improvements are possible.

## Future Enhancements

- Implement student and administrator authentication.
- Add role-based access control.
- Improve API security and data privacy.
- Add automated testing.
- Introduce pagination and advanced filtering.
- Separate frontend components into individual files.
- Improve deployment configuration.

## Repository

GitHub: https://github.com/dharsh455/projectfullstack

## Developer

**Priyadharshan R**  
B.E. Computer Science and Engineering  
Kumaraguru College of Technology

**Project:** Student Internship Portal  
**Technology:** MERN Stack
