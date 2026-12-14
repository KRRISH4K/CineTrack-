# CineTrack – Movie & Series Discovery & Watchlist Platform

A simple, beginner-friendly web application built using HTML, CSS, JavaScript, procedural PHP, and MySQL.

## Folder Structure

```text
CineTrack/
├── index.html
├── movies.html
├── tvshows.html
├── details.html
├── watchlist.html
├── reviews.html
├── css/
│   └── style.css
├── js/
│   ├── movies.js
│   └── main.js
├── php/
│   ├── connect.php
│   └── save_action.php
├── database/
│   └── cinetrack.sql
├── assets/
│   ├── images/
│   └── icons/
└── README.md
```

## Features
- Browse trending movies and TV shows
- Search titles by name and filter by genre
- View full details (release year, rating, duration, and overview)
- Add titles to a personal Watchlist and update status (`Plan to Watch`, `Watching`, `Watched`)
- Post and read user ratings and reviews

## Installation & How to Run Using XAMPP
1. Extract `CineTrack.zip` and move the `CineTrack` folder into your XAMPP `htdocs` directory (for example, `C:\xampp\htdocs\CineTrack`).
2. Open **XAMPP Control Panel** and start **Apache** and **MySQL**.
3. Open your browser and go to `http://localhost/phpmyadmin`.
4. Click **Import**, choose `database/cinetrack.sql`, and click **Go** to create the `cinetrack_db` database, tables, and sample data.
5. Open `http://localhost/CineTrack/index.html` in your browser to use the website.
