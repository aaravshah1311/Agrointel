<h1 align="center">🌾 AgroIntel</h1>
<p align="center">
  <em>AI-assisted crop planning and farm intelligence platform with weather-aware recommendations.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-Web_Framework-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/OpenWeather-API-eb6e4b?style=for-the-badge&logo=openweathermap&logoColor=white" alt="OpenWeather" />
  <img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" alt="MIT License" />
  <img src="https://img.shields.io/badge/Status-Active-0ea5e9?style=for-the-badge" alt="Status" />
</p>
  <p align="center">
    <a href="https://github.com/aaravshah1311">
    <img src="https://img.shields.io/badge/Made%20By-Aarav%20Shah-4fd1d6?style=for-the-badge" alt="Made by Aarav Shah" />
    </a>
  </p>

---

## 🚀 Overview

**AgroIntel** is a full-stack web application designed to help farmers and agri-focused users make better crop decisions using:

- user profile + land details,
- weather insights from OpenWeather,
- crop recommendation logic,
- crop timeline and planning views.

The application uses **Node.js + Express + EJS** on the server side and **MySQL** for persistent storage.

---

## ✨ Core Features

- 🔐 User authentication (signup/login/logout)
- 👤 User profile with land area and location
- 🌦️ Weather-aware dashboard using OpenWeather API
- 🌱 Crop recommendation and selection workflow
- 🧠 Nearest-neighbour crop matching over a bundled `Crop_recommendation.csv` dataset
- 📅 Crop timeline and harvest-date estimation
- 🧪 Land check page with simulated soil + weather signals

---

## 🧠 How Crop Recommendation Works

1. Your profile city and land details are read on the dashboard.
2. Live weather (temperature, humidity, rainfall) is fetched from OpenWeather.
3. Soil values (N, P, K, pH) come from simulated per-city soil data in `ml_models/ml_service.js`.
4. The service compares those seven values against every row of `Crop_recommendation.csv`
   using Euclidean distance and returns the **top 12 unique crop matches**.
5. Selecting a crop stores a sowing date, computes a harvest date from the crop duration
   table, and renders a timeline on the dashboard.

---

## 🖼️ Screenshots

<div align="center">
  <img src="pic/img1.png" alt="AgroIntel Dashboard" width="49%" />
  <img src="pic/img2.png" alt="AgroIntel Crop Recommendation" width="49%" />
</div>

<p align="center">
  <sub><strong>Left:</strong> Dashboard View &nbsp;•&nbsp; <strong>Right:</strong> Crop Recommendation / Selection View</sub>
</p>

---

## 🧱 Project Structure

```text
Agrointel/
├── config/
│   └── db.js
├── controllers/
│   ├── authController.js
│   └── userController.js
├── ml_models/
│   ├── Crop_recommendation.csv
│   └── ml_service.js
├── routes/
│   ├── auth.js
│   └── user.js
├── views/
├── database_schema.sql
├── server.js
└── package.json
```

---

## ⚙️ Installation

### 1) Clone the repository

```bash
git clone https://github.com/aaravshah1311/Agrointel.git
cd Agrointel
```

### 2) Install dependencies

```bash
npm install
```

---

## 🗄️ Database Setup (MySQL)

### 1) Create database and tables

Use the included SQL schema file:

```bash
mysql -u root -p < database_schema.sql
```

This creates:
- `agrointel_db` database
- `users` table
- `user_crops` table

### 2) Verify MySQL is running

Make sure your MySQL server is running and accessible at the host/port you configure in `.env`.

---

## 🔐 Environment Variables (`.env`)

Create a `.env` file in the project root:

```env
DB_HOST=127.0.0.1
DB_USER=YOUR-MYSQL-USERNAME
DB_PASSWORD=YOUR-MYSQL-PASSWORD
DB_NAME=agrointel_db
SESSION_SECRET=RANDOME-SESSION-SECERET-STRING
OPENWEATHER_API_KEY=OPENWEATHER-API-KEY
```

### Notes

- `DB_USER` / `DB_PASSWORD`: your MySQL credentials
- `SESSION_SECRET`: any long random secret string
- `OPENWEATHER_API_KEY`: your API key from OpenWeather

---

## ▶️ Run the Application

### Start in development/local mode

```bash
npm start
```

Server will start at:

```text
http://127.0.0.1:3000
```

---

## 🧪 Common Setup Checklist

- [ ] MySQL server is running
- [ ] Database imported from `database_schema.sql`
- [ ] `.env` file created with valid credentials
- [ ] Dependencies installed with `npm install`
- [ ] OpenWeather API key added

---

## 🛠️ Tech Stack

- **Backend:** Node.js, Express.js
- **Templating:** EJS
- **Database:** MySQL (`mysql2`)
- **Auth/Security:** `bcryptjs`, `express-session`, `connect-flash`
- **External API:** OpenWeather API

---

## 📌 Troubleshooting

- **Database connection errors**
  - Double-check `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` in `.env`.
- **Weather data shows N/A**
  - Confirm `OPENWEATHER_API_KEY` is valid and active.
- **Session/login issues**
  - Ensure `SESSION_SECRET` is set and restart the server.

---

## 🤝 Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) for setup notes,
coding style, and the pull-request process.

---

## 📄 License

Released under the [MIT License](LICENSE).

---

## 👤 Author

**Aarav Shah**

- GitHub: https://github.com/aaravshah1311/
- Email: ap.aaravshah1311@gmail.com

---

<div align="center">
  <sub>Built for smarter crop decisions with practical, weather-aware agricultural intelligence.</sub>
</div>
