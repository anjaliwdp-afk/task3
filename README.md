# Task3 - Basic CRUD Application with User Authentication

A simple web application built with PHP and MySQL that lets users register, log in, and manage blog posts. Users can create, read, update, and delete their own posts. This project was created as part of an internship task to demonstrate fundamental web development skills.

## Features
- User registration and login (passwords are securely hashed)
- Session management – only logged-in users can add/edit/delete posts
- Create new blog posts with title and content
- View all posts on a single page
- Edit and delete only your own posts
- Clean and responsive design using HTML and CSS

## Technologies Used
- PHP (with PDO for database interaction)
- MySQL
- HTML5, CSS3
- Apache (XAMPP)

## How to Set Up and Run Locally

### Prerequisites
- Install [XAMPP](https://www.apachefriends.org/) (or any local server with PHP and MySQL)

### Steps
1. **Clone or download this repository**  
   - If you have Git: `git clone https://github.com/your-username/task3.git`  
   - Or download the ZIP and extract it.

2. **Move the folder to your server's root directory**  
   - For XAMPP, copy the `task3` folder into `C:\xampp\htdocs\`.

3. **Start Apache and MySQL**  
   - Open the XAMPP Control Panel and click "Start" for both Apache and MySQL.

4. **Create the database**  
   - Open phpMyAdmin by visiting `http://localhost/phpmyadmin` in your browser.  
   - Click "New" and create a database named `blog`.  
   - Run the following SQL commands to create the required tables:

   ```sql
   CREATE TABLE users (
       id INT AUTO_INCREMENT PRIMARY KEY,
       username VARCHAR(50) UNIQUE NOT NULL,
       password VARCHAR(255) NOT NULL,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );

   CREATE TABLE posts (
       id INT AUTO_INCREMENT PRIMARY KEY,
       title VARCHAR(255) NOT NULL,
       content TEXT NOT NULL,
       user_id INT,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
   );
