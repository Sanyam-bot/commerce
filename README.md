# Commerce 🛒

An eBay-like e-commerce auction platform built with Django — created as part of [CS50's Web Programming with Python and JavaScript](https://cs50.harvard.edu/web/) (Project 2).

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the App](#running-the-app)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [Contributing](#contributing)

---

## Overview

Commerce is a full-stack web application that lets users create auction listings, place bids, manage a personal watchlist, and leave comments on listings. When a seller closes an auction, the highest bidder is automatically declared the winner.

---

## Features

- **User Authentication** — Register, log in, and log out securely.
- **Create Listings** — Post an auction listing with a title, description, starting bid, optional image URL, and category.
- **Bidding** — Place bids on active listings; only bids higher than the current price are accepted.
- **Watchlist** — Add or remove listings from a personal watchlist to track items of interest.
- **Close Auctions** — Listing owners can close an auction; the highest bidder wins.
- **Comments** — Logged-in users can leave comments on any listing.
- **Categories** — Browse listings filtered by category (Electronics, Fashion, Home & Garden, Sports, and more).
- **Admin Panel** — Manage all models via Django's built-in admin interface.

---

## Tech Stack

| Layer      | Technology                     |
|------------|-------------------------------|
| Backend    | Python 3, Django               |
| Database   | SQLite (default), swappable via Django settings |
| Frontend   | HTML, CSS (Django templates)  |
| Auth       | Django's built-in auth system  |

---

## Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Sanyam-bot/commerce.git
   cd commerce
   ```

2. **Create and activate a virtual environment**

   ```bash
   python -m venv venv
   source venv/bin/activate      # macOS / Linux
   venv\Scripts\activate         # Windows
   ```

3. **Install dependencies**

   ```bash
   pip install django
   ```

4. **Apply database migrations**

   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **(Optional) Create a superuser for the admin panel**

   ```bash
   python manage.py createsuperuser
   ```

### Running the App

```bash
python manage.py runserver
```

Open your browser and navigate to [http://127.0.0.1:8000](http://127.0.0.1:8000).

The Django admin panel is available at [http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin).

---

## Project Structure

```
commerce/
├── auctions/               # Main Django app
│   ├── templates/auctions/ # HTML templates
│   ├── static/             # Static assets (CSS, images)
│   ├── models.py           # Database models (User, Auctionlistings, Bids, Comments)
│   ├── views.py            # Request handlers / business logic
│   ├── urls.py             # App URL routing
│   ├── forms.py            # Django form classes
│   └── admin.py            # Admin panel configuration
├── commerce/               # Django project configuration
│   ├── settings.py
│   └── urls.py
└── manage.py               # Django management CLI
```

---

## Usage

| Page | URL | Description |
|------|-----|-------------|
| Home | `/` | Browse all active listings |
| Register | `/register/` | Create a new account |
| Login | `/login/` | Sign in to your account |
| Create Listing | `/create/` | Post a new auction (login required) |
| Listing Detail | `/listings/<id>` | View listing, place a bid, or leave a comment |
| Watchlist | `/watchlist/` | View your saved listings (login required) |
| Categories | `/categories/` | Browse listings by category |

---

## Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

