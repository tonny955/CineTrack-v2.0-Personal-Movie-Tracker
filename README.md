# 🎬 CineTrack v2.0 – Personal Movie Tracker

**CineTrack** is a web-based Personal Movie Tracking System designed to help users organize their movie collections, manage their watchlists, track watched movies, record personal reviews, and monitor entertainment expenses.

With its modern cinema-inspired dark interface, interactive dashboard, and mood-based movie randomizer, CineTrack makes managing your movie-watching experience easier and more enjoyable.

---

## ✨ Features

### 1. 🎥 Movie Management (CRUD)

Manage your personal movie collection with complete CRUD functionality.

- **Add Movie** – Add movies with their title, genre, release year, status, rating, poster URL, and personal notes.
- **View Movies** – Display saved movies in a responsive poster-based gallery.
- **Edit Movie** – Update movie information through a pre-filled modal.
- **Delete Movie** – Remove movies with a confirmation dialog.
- **Movie Status** – Categorize movies as Watchlist or Watched.
- **Star Rating** – Rate movies from 1 to 5 stars.
- **Personal Reviews** – Save personal thoughts and short reviews.

### 2. 📊 Dashboard & Analytics

Monitor your movie-watching activity through automatically updated dashboard statistics.

- Total Movies
- Total Watched Movies
- Total Watchlist Movies
- Total Cinema & Streaming Expenses
- Average Movie Rating
- Most Watched Genres
- Recently Added Movies

### 3. 🔍 Search & Filtering

Find movies quickly using interactive search and filtering tools.

- Real-time movie search by title or genre.
- Filter movies by All, Watchlist, and Watched.
- Advanced filtering by genre, release year, rating, and streaming platform.
- Dynamic movie gallery updates without requiring a page reload.

### 4. 🎲 Mood-Based Movie Randomizer

Not sure what to watch? Let CineTrack decide!

Choose your current mood and get a random movie recommendation from your Watchlist.

Available mood categories:
- Stress Reliever
- Thriller / Exciting
- Emotional / Want to Cry
- Mind-Bending

This feature helps users discover what to watch based on their current mood.

### 5. 💸 Cinema & Streaming Expense Tracker

Keep track of your entertainment expenses.

- Record cinema and streaming platforms.
- Add movie ticket and snack expenses.
- Track the amount spent per movie.
- Automatically calculate total movie expenses.
- View your overall entertainment spending through the dashboard.

Supported platforms and venues may include:
- SM Cinema
- Netflix
- Disney+
- Amazon Prime Video
- Other Streaming Platforms

### 6. 👥 Movie Memory Log

Keep personal memories associated with every movie you've watched.

- Record who you watched with.
- Choose between Solo, Friends, Partner, or Family.
- Save your movie-watching experience.
- Track rewatch history and favorite movies.

### 7. 🎨 Responsive Cinema Dark-Mode UI

Enjoy a modern and user-friendly interface inspired by cinema aesthetics.

- Dark-mode interface.
- Responsive movie gallery.
- Movie poster previews.
- Interactive dashboard cards.
- Clean navigation and organized layouts.
- Mobile, tablet, and desktop compatibility.

### 8. 🔐 Security Features

- PHP PDO prepared statements.
- SQL Injection protection.
- `htmlspecialchars()` for output escaping.
- Input validation and sanitization.
- Confirmation dialogs for destructive actions.
- User authentication and account-based movie management (when implemented).

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling and responsive design |
| JavaScript | Interactive features and real-time filtering |
| PHP 8 | Backend processing |
| MySQL | Database management |
| PDO | Secure database operations |
| Chart.js | Data visualization and analytics |
| Bootstrap Icons | Interface icons |

---

## 📂 Project Structure

```text
CineTrack/
│
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── images/
│
├── config/
│   └── database.php
│
├── includes/
│   ├── header.php
│   ├── sidebar.php
│   └── footer.php
│
├── api/
│   ├── add_movie.php
│   ├── update_movie.php
│   ├── delete_movie.php
│   └── get_movies.php
│
├── index.php
├── dashboard.php
├── movies.php
├── watchlist.php
├── watched.php
├── randomizer.php
├── expenses.php
├── login.php
├── register.php
├── database.sql
└── README.md
```

*Note: This is a suggested project structure. Adjust the filenames and folders according to your actual implementation.*

---

## ⚙️ Installation & Setup

Follow these steps to run CineTrack locally.

### Prerequisites

- XAMPP
- PHP 8.0 or higher
- MySQL / MariaDB
- Web Browser
- Code Editor (VS Code recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/CineTrack.git
```

### Step 2: Move the Project

Place the project folder inside your XAMPP `htdocs` directory.

```text
C:\xampp\htdocs\CineTrack
```

### Step 3: Start XAMPP

Open XAMPP Control Panel and start:

- Apache
- MySQL

### Step 4: Create the Database

1. Open phpMyAdmin.
2. Create a new database named:

```sql
cinetrack_db
```

3. Import the `database.sql` file into the newly created database.

### Step 5: Configure Database Connection

Update your database configuration file:

```php
<?php

$host = "localhost";
$dbname = "cinetrack_db";
$username = "root";
$password = "";

try {
    $pdo = new PDO(
        "mysql:host=$host;dbname=$dbname;charset=utf8mb4",
        $username,
        $password
    );

    $pdo->setAttribute(
        PDO::ATTR_ERRMODE,
        PDO::ERRMODE_EXCEPTION
    );

} catch (PDOException $e) {
    die("Database connection failed.");
}
?>
```

### Step 6: Run the Application

Open your browser and visit:

```text
http://localhost/CineTrack/
```

---

## 🗄️ Database Overview

Suggested database tables:

| Table | Description |
|---|---|
| users | Stores user account information |
| movies | Stores movie details and watch status |
| movie_expenses | Stores cinema and streaming expenses |
| movie_memories | Stores viewing companions and memories |
| movie_moods | Stores mood categories and movie associations |

---

## 🚀 Future Improvements

- [ ] User Login and Registration
- [ ] Individual User Movie Collections
- [ ] Movie API Integration
- [ ] Automatic Movie Poster Retrieval
- [ ] Personalized Movie Recommendations
- [ ] Advanced Movie Statistics
- [ ] Export Movie Collection to PDF or CSV
- [ ] Watch Time Tracker
- [ ] Monthly and Yearly Expense Reports
- [ ] Cloud Deployment

---

## 🎯 Project Purpose

CineTrack was developed as a mini web development project to demonstrate practical implementation of CRUD operations, database management, backend processing, JavaScript interactivity, and responsive user interface design.

It aims to provide users with a convenient platform for organizing their movie collections while keeping track of their viewing habits, ratings, memories, and entertainment expenses.

---

## 👨‍💻 Developer

**Anthony C. Ambat**

BS Information Technology Student

**Project:** CineTrack v2.0 – Personal Movie Tracker

---

## 📄 License

This project is intended for educational and portfolio purposes. You may modify and improve it for personal learning and development.

---

⭐ If you find this project interesting, consider giving the repository a star!
