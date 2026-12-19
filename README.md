# Secure Login System with Alerts

A web-based login system built for a Cyber Security final project. It focuses on stopping unauthorized access caused by weak login validation.

**Live project:** https://vikshita-hegde.github.io/SecureLoginSystem/

## Problem Statement

Weak login systems allow unauthorized access due to lack of proper validation. Many sites accept easy passwords, allow unlimited wrong attempts, and never warn users about attacks.

## Features

- Registration with username rules and a live password checklist and strength meter
- Salted password hashing using PBKDF2 (SHA-256, 150,000 rounds)
- Generic error message ("Incorrect username or password") to prevent username guessing
- Account lockout for 30 seconds after 3 failed attempts, with a live countdown
- Real-time alerts for failed attempts, lockout, successful login, and inactivity
- Warning after login showing failed attempts since the last successful login
- Automatic logout after 60 seconds of inactivity
- Security log of events (REGISTER, LOGIN OK, LOGIN FAIL, LOCKOUT, TIMEOUT, LOGOUT)
- Responsive design with light and dark theme support

## Tech Stack

- HTML5, CSS3, JavaScript (ES6)
- Web Crypto API (salt generation and PBKDF2 hashing)
- localStorage (demo accounts as hashes, and the security log)
- Git, GitHub and GitHub Pages

## How to Run

1. Open the live link above, or
2. Download this repository and open `index.html` in a browser.

## Limitations

This is a browser-only demo. Real systems also need a server, a database, HTTPS, and server-side rate limiting.

## Future Scope

- Backend server with a real database (MySQL or MongoDB)
- bcrypt or Argon2 hashing on the server
- Two-factor authentication (OTP or authenticator app)
- Email or SMS alerts for new logins and lockouts
- Forgot-password and change-password features
- IP and device tracking for unusual logins
- CAPTCHA and server-side rate limiting
- Admin dashboard

## Author

Vikshita Hegde
