# Full-Stack AI-Driven Web Application


## 1. Project Overview

This was a comprehensive **group project** for my ["Data Intensive Computing"] course as part of my Master's in Computer Science.

The goal was to build a complete, end-to-end system from scratch that could analyze a customer dataset, train a machine learning model, and serve real-time predictions through a full-stack web application.

## 2. Tech Stack

* **Frontend:** React.js, JavaScript
* **Backend:** Python, Flask (for the REST API)
* **Database:** PostgreSQL
* **AI/ML:** Scikit-learn (Logistic Regression, K-Means)

## 3. Project Status: Case Study (Academic Policy)

This repository serves as a **case study** to document the project's architecture and my personal contributions. **The source code for this project is kept private** to comply with the University at Buffalo's academic integrity policies for this course.

## 4. My Role & Contributions

As a member of a 3-person team, my primary responsibilities were focused on the **backend architecture, database, and API integration.**

Specifically, I:
* **Designed the PostgreSQL schema** to store all customer and sales data.
* **Wrote and optimized the SQL queries** that the backend API would use to feed data to the machine learning model.
* **Co-developed the Python/Flask RESTful API** that served as the "brain" of the application, connecting the frontend to the database.
* **Helped integrate the Scikit-learn model** into the API, ensuring that the frontend received predictions in a clean JSON format.

## 5. Architecture & Key Features

We designed this application as a 3-tier system:

* **Frontend (React):** A responsive user interface, built by my teammates, that allows users to see predictions.
* **Backend (Flask):** The API I co-developed, which receives requests, queries the database, and returns a prediction.
* **Database (PostgreSQL):** The database I designed, which stores all historical data.

## 6. Challenges & What I Learned

This project taught me how to connect disparate systems (a web UI, a Python API, a SQL database, and an ML model) into a single, functioning product. The biggest challenge was writing efficient SQL queries to feed the ML model in real-time. This project solidified my full-stack and database design skills.
