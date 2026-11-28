<p align="center">
  <img src="public/images/logohakkie.svg" alt="Hakkie logo" width="96">
</p>

<h1 align="center">Hakkie</h1>

<p align="center">
  A Twitter-inspired social network built from scratch in plain PHP and MySQL.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white" alt="PHP 8.2">
  <img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Sass-CC6699?logo=sass&logoColor=white" alt="Sass">
</p>

---

## About

Hakkie is a social networking app where users post text and images and interact through comments, likes, follows and messages. I built it without a framework to understand how the pieces of a web application fit together: routing, sessions, authentication, database access and file uploads.

## Features

- **Accounts:** sign up, log in, Google sign-in, and password recovery by email (PHPMailer)
- **Posts:** text and image posts with a live character counter and image preview
- **Interactions:** likes, comments, follows, and a followers / following list
- **Messages and notifications**
- **Privacy:** block and mute other users
- **Settings:** profile editing, password change and a light / dark theme switch

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | PHP 8.2 (no framework), custom router, Composer autoloading |
| Database | MySQL (users, posts, files, likes, comments, follows, messages, blocks, notifications) |
| Frontend | HTML, Sass/CSS and vanilla JavaScript |
| Libraries | `vlucas/phpdotenv`, `phpmailer/phpmailer`, `google/apiclient` |

## Running locally

**Requirements:** PHP 8.2, MySQL and [Composer](https://getcomposer.org/). [XAMPP](https://www.apachefriends.org/) is the easiest way to get PHP and MySQL together.

1. Clone the project into XAMPP's `htdocs` folder so it is served at `http://localhost/hakkie/`:
   ```bash
   git clone https://github.com/FelipeEstevanatto/hakkie.git
   cd hakkie
   ```
2. Install the dependencies:
   ```bash
   composer install
   ```
3. Copy `.env.example` to `.env` and fill in your database credentials, plus the PHPMailer and Google OAuth settings if you want email recovery and Google sign-in.
4. Create the database tables:
   ```bash
   composer run setup-database
   ```
5. Open `http://localhost/hakkie/` and create an account.

## License

See [LICENSE](LICENSE).
