# User Management REST API

A simple **User Management API** built with **Node.js (Express)** and **SQLite**.  
Implements full CRUD operations with optional search and sorting.

---

##  Features
- Create, read, update, and delete users
- Search users by name
- Sort results by any field (`id`, `name`, `email`, `age`)
- SQLite persistence
- Clean modular structure (`server.js`, `db.js`, `routes/users.js`)

---

##  Project Structure 

user-management-api/
├── server.js          # Entry point
├── db.js              # SQLite setup
├── routes/
│   └── users.js       # User routes (CRUD)
├── package.json       # Dependencies & scripts
├── users.db           # SQLite database file
└── server.http        # Sample requests for testing 


---

## ⚙️ Setup

1. Clone or download this repository.
2. Install dependencies:
   ```bash
   npm install

Start the server:
 npm run dev 

 Server runs at: http://localhost:3000

