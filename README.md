Book Management REST API
This is a simple REST API built with Node.js and Express to manage a list of books.
The API supports basic CRUD operations (Create, Read, Update, Delete) and uses in-memory storage (data resets when the server restarts).

🛠 Tech Stack
Node.js

Express.js

Postman (for API testing)

📂 Project Structure
bash
Copy
Edit
book-api/
├── index.js         # Main server file
├── package.json     # Project metadata & dependencies
└── node_modules/    # Installed dependencies
🚀 Getting Started
1️⃣ Clone or Create the Project
bash
Copy
Edit
mkdir book-api
cd book-api
2️⃣ Initialize Node.js
bash
Copy
Edit
npm init -y
3️⃣ Install Dependencies
bash
Copy
Edit
npm install express
4️⃣ Create index.js
Paste the API code (already provided) into index.js.

▶️ Running the Server
bash
Copy
Edit
node index.js
Server will run at:
http://localhost:3000

📌 API Endpoints
Method	Endpoint	Description
GET	/books	Get all books
GET	/books/:id	Get a book by ID
POST	/books	Add a new book
PUT	/books/:id	Update a book by ID
DELETE	/books/:id	Delete a book by ID


{
  "title": "Atomic Habits",
  "author": "James Clea
