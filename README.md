This is our Github repo for this project.

<h1>Project Name:</h1> <h3>E-Commerce Master</h3> <h1>Team Members:</h1> <h3>1. Zakaria Ahmed Jim (2020331050)</h3>

<h1>E-Commerce Master</h1> E-Commerce Master is a full-stack web application built using the MERN stack that enables users to browse products, create and manage listings, and interact with items through a dynamic and responsive interface. The platform demonstrates core e-commerce functionalities such as product management, user authentication, and interactive UI features.<br>

<h1>Table of Contents</h1><br>

Features<br>
Technologies Used<br>
Installation<br>
Usage<br>
API Endpoints<br>

<h1>Features</h1><br>

User Features:<br>
Browse products in a dynamic feed.<br>
View product details with images and descriptions.<br>
Like or interact with products.<br>

Authentication Features:<br>
User registration and login.<br>
JWT-based authentication.<br>
Secure session handling.<br>

Product Management Features:<br>
Create new product listings.<br>
Update existing product details.<br>
Delete product listings.<br>

General Features:<br>
Responsive UI for multiple devices.<br>
State management using Redux.<br>
RESTful API integration.<br>
Error handling and notifications.<br>

<h1>Technologies Used</h1><br>

Frontend:<br>
React.js<br>
Redux (State Management)<br>
Material UI / CSS<br>

Backend:<br>
Node.js<br>
Express.js<br>

Database:<br>
MongoDB<br>

Other:<br>
JWT (Authentication)<br>
Axios (API calls)<br>

<h1>Installation</h1><br>

Follow these steps to set up the project locally.<br>

Prerequisites:<br>
Node.js<br>
npm or Yarn<br>
MongoDB (local or Atlas)<br>

Steps:<br>

Clone the repository:<br>
git clone <link><br>
cd project-folder<br>

Install backend dependencies:<br>
cd server<br>
npm install<br>

Install frontend dependencies:<br>
cd client<br>
npm install<br>

Set up environment variables:<br>
Create a .env file in the server directory and add:<br>
MONGO_URI=your_mongodb_uri<br>
JWT_SECRET=your_secret_key<br>

Run the backend server:<br>
npm start<br>

Run the frontend:<br>
npm start<br>

The app will be available at http://localhost:3000<br>

<h1>Usage</h1><br>

Register or log in:<br>
Create an account or log in to access features.<br>

Users:<br>
Browse available products.<br>
Create and manage product listings.<br>
Interact with products (like/view).<br>

<h1>API Endpoints</h1><br>

GET /products: Fetch all products.<br>
POST /products: Create a new product.<br>
PATCH /products/:id: Update a product.<br>
DELETE /products/:id: Delete a product.<br>
PATCH /products/:id/like: Like a product.<br>
POST /users/signin: User login.<br>
POST /users/signup: User registration.<br>

<h1>Guidelines</h1><br>

Follow MERN stack best practices.<br>
Maintain clean separation of frontend and backend.<br>
Use Redux efficiently for state management.<br>
Handle API errors properly.<br>
Do not commit sensitive data (.env files).<br>

<h1>License</h1><br> This project is licensed under the MIT License. See the LICENSE file for details.