# 🎓 Student Record Management API

Backend API built with **Node.js** and **Express.js** designed to manage student records. This project performs full CRUD operations by persisting data locally in a JSON file using the Node.js native `fs` module, demonstrating file handling, asynchronous programming, and backend fundamentals without the overhead of a traditional database.

---

## 🏷️ Badges

[![GitHub License](https://img.shields.io/github/license/your-username/Student-Record-Management-API?style=flat-square&color=blue)](LICENSE)
[![GitHub Repo Size](https://img.shields.io/github/repo-size/your-username/Student-Record-Management-API?style=flat-square)](https://github.com/your-username/Student-Record-Management-API)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D%2018.0.0-brightgreen?style=flat-square&logo=node.js)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/express-v4.x-lightgrey?style=flat-square&logo=express)](https://expressjs.com/)

---

## 📌 Table of Contents

* [🚀 Features](#-features)
* [🛠️ Tech Stack](#️-tech-stack)
* [📋 API Architecture & Endpoints](#-api-architecture--endpoints)
  * [Endpoint Summary](#endpoint-summary)
  * [Sample JSON Payloads](#sample-json-payloads)
* [💻 Getting Started](#-getting-started)
  * [Prerequisites](#prerequisites)
  * [Installation](#installation)
  * [Running the Server](#running-the-server)
* [📂 Project Structure](#-project-structure)
* [🤝 Contributing](#-contributing)
* [📝 License](#-license)
* [📬 Contact](#-contact)

---

## 🚀 Features

* **Full CRUD Lifecycle:** Create, Read, Update, and Delete student profiles seamlessly.
* **Zero-Database Persistence:** Leverages the native Node.js `fs/promises` module to read/write safely to a local `students.json` file.
* **Data Validation:** Implements basic request body verification to prevent malformed data from corrupting the JSON store.
* **RESTful Design:** Uses semantic HTTP methods (`GET`, `POST`, `PUT`, `DELETE`) and proper HTTP status codes (`200 OK`, `201 Created`, `404 Not Found`).

---

## 🛠️ Tech Stack

| Technology | Purpose | Documentation |
| :--- | :--- | :--- |
| **Node.js** | JavaScript Runtime | [nodejs.org](https://nodejs.org/) |
| **Express.js** | Web Framework | [expressjs.com](https://expressjs.com/) |
| **fs Module** | Built-in File System Core | [nodejs.org/api/fs](https://nodejs.org/api/fs.html) |
| **Nodemon** | Development Server Automation | [nodemon.io](https://nodemon.io/) |

---

## 📋 API Architecture & Endpoints

### Endpoint Summary

All routes are prefixed with `/api/v1` (or your preferred routing pattern).

| Method | Endpoint | Description | Status Code (Success) |
| :--- | :--- | :--- | :--- |
| <kbd>**GET**</kbd> | `/api/students` | Retrieve all student records | `200 OK` |
| <kbd>**GET**</kbd> | `/api/students/:id` | Retrieve a specific student by ID | `200 OK` |
| <kbd>**POST**</kbd> | `/api/students` | Add a new student record | `201 Created` |
| <kbd>**PUT**</kbd> | `/api/students/:id` | Update an existing student's details | `200 OK` |
| <kbd>**DELETE**</kbd> | `/api/students/:id` | Delete a student record | `200 OK` |

### Sample JSON Payloads

#### `POST /api/students`

> **Headers:** `Content-Type: application/json`

```json
{
  "name": "Alex Morgan",
  "age": 20,
  "major": "Computer Science",
  "email": "alex.morgan@example.com"
}
```

#### `PUT /api/students/:id`

> **Headers:** `Content-Type: application/json`

```json
{
  "major": "Data Science & AI"
}
```

---

## 💻 Getting Started

### Prerequisites

Before spinning up the server, make sure you have the following installed:

* [Node.js](https://nodejs.org/) (v18.x or higher recommended)
* **npm** (comes bundled with Node)
* An API client like [Postman](https://www.postman.com/) or [Thunder Client](https://www.thunderclient.com/)

### Installation

1. **Clone the repository:**

```bash
git clone https://github.com/your-username/Student-Record-Management-API.git
cd Student-Record-Management-API
```

2. **Install project dependencies:**

```bash
npm install
```

3. **Initialize the local data store:**

   Create a `students.json` file inside your data directory (e.g., `./src/data/students.json`) and initialize it with an empty array:

```json
[]
```

### Running the Server

**Development mode** (with live reload via Nodemon):

```bash
npm run dev
```

**Production mode:**

```bash
npm start
```

Once running, the terminal will report: `Server is tracking records on http://localhost:3000`

---

## 📂 Project Structure

```plaintext
Student-Record-Management-API/
├── src/
│   ├── controllers/      # Route controllers (fs file operations & business logic)
│   │   └── studentController.js
│   ├── data/             # Local database simulation folder
│   │   └── students.json # Persistent JSON data target
│   ├── routes/           # Express router files
│   │   └── studentRoutes.js
│   └── app.js            # Express app & middleware setup
├── server.js             # Server entry point
├── package.json          # Node dependencies & scripts
└── README.md             # Project documentation
```

---

## 🤝 Contributing

Contributions make the open-source community an amazing place to learn, inspire, and create. Any contributions you make are greatly appreciated.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

---

## 📬 Contact

Have questions or suggestions? Feel free to open an [issue](https://github.com/your-username/Student-Record-Management-API/issues) or reach out directly.
