# Personal Portfolio Website

## Project Overview

This is a Full Stack Personal Portfolio Website developed using HTML, CSS, JavaScript, Node.js, Express.js, and MongoDB Atlas.

The website showcases personal information, skills, projects, and includes a contact form. Messages submitted through the contact form are stored in MongoDB Atlas using a REST API built with Express.js.

## Features

* Responsive Portfolio Website
* Skills Section
* Projects Section
* Contact Form
* MongoDB Atlas Database Integration
* Express.js Backend API
* Message Storage and Retrieval

## Technologies Used

* HTML5
* CSS3
* JavaScript
* Node.js
* Express.js
* MongoDB Atlas
* Mongoose
* dotenv

## Project Structure

portfolio/

├── public/

│ ├── index.html

│ ├── style.css

│ ├── script.js

│ └── img1.jpg

├── server/

│ ├── server.js

│ └── .env

├── package.json

└── README.md

## Installation

1. Clone or download the project.

2. Install dependencies:

npm install

3. Create a `.env` file inside the `server` folder:

PORT=5000

MONGODB_URI=your_mongodb_connection_string

4. Start the server:

node server/server.js

5. Open the portfolio website using Live Server or your browser.

## API Endpoints

### Submit Contact Form

POST /api/contact

Stores contact form messages in MongoDB Atlas.

### View Messages

GET /api/messages

Displays all saved messages.

## Author

Sourabha D

## License

This project is created for educational and internship purposes.
