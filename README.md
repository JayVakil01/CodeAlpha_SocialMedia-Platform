# 🌐 CodeAlpha - Advanced Social Media Platform

This repository contains **Task 2** for the CodeAlpha Full Stack Development Internship. It is a fully functional Social Media feed built with a strong focus on relational database architecture and RESTful API design.

## 🚀 Product Features & Architecture
* **Relational Database Design:** Utilizes strict Foreign Key constraints linking Users, Posts, and Likes to ensure data integrity.
* **Composite Keys:** Prevents duplicate interactions (e.g., users liking the same post twice) at the database level.
* **Dynamic Feed:** Real-time DOM manipulation using Vanilla JS to instantly render posts, users, and like counts.
* **Secure Authentication:** Complete registration and login system with backend verification.

## 🛠️ Tech Stack
* **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript
* **Backend:** Node.js, Express.js
* **Database:** SQLite3

## 💻 How to Run Locally
1. **Clone the repository:** `git clone [Your-GitHub-Link]`
2. **Install dependencies:** `npm install`
3. **Start the server:** `node server.js`
4. **View the app:** Navigate to `http://localhost:3000`

*Note: The relational SQLite database (`social.db`) will auto-generate upon the first server start.*