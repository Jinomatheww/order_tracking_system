Live Order Tracking System
About The Project

The Live Order Tracking System is a web-based application designed to track orders in real time. It allows merchants to create orders, operations teams to monitor and update order statuses, and users to view the latest order updates instantly.

The system uses WebSockets to provide real-time updates without refreshing the page. Orders are updated live as soon as their status changes.

This project focuses on real-time communication, role-based access, and a clean, functional user interface.

Features

User authentication with role-based access (Merchant, Operations Team)

Merchants can create new orders

Operations team can view and manage all orders

Real-time order status updates using WebSockets

Order filtering and searching

Pagination for handling multiple orders

Secure logout functionality

Responsive UI for better usability

Tech Stack
Frontend

React.js

PrimeReact

JavaScript

HTML5

CSS3

Backend

FastAPI

WebSockets

JWT Authentication

Database

PostgreSQL

Getting Started

Follow the steps below to run or contribute to this project.

1. Fork the repository

Fork this repository to your GitHub account.

2. Clone your forked repository
git clone https://github.com/<your_username>/order_tracking_system.git

3. Navigate to the project directory
cd order_tracking_system

4. Set up the backend
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt


Run the backend server:

uvicorn main:app --reload

5. Set up the frontend
cd frontend
npm install
npm run dev

6. Environment Variables

Create a .env file in the backend directory and configure:

Database connection

JWT secret key

WebSocket settings

Contribution Guidelines

Fork the repository

Create a new branch

git checkout -b feature-name


Make necessary changes

Commit your changes

git commit -m "Describe your changes"


Push to your fork

git push origin feature-name


Create a Pull Request with a clear description
