# Password Strength Analyzer

A browser-based tool that evaluates user-entered passwords for length, complexity, uniqueness, predictable patterns, and reuse risk.

## Features

- Scores password strength from 0 to 100.
- Checks length, character variety, repeated characters, keyboard sequences, and common password words.
- Suggests stronger password alternatives.
- Demonstrates password reuse prevention by saving SHA-256 hashes in browser local storage.
- Runs fully in the browser; passwords are not sent to a server.

## How to Use

Open `outputs/password-strength-analyzer.html` in a browser.

1. Enter a password.
2. Review the score, metrics, and feedback.
3. Generate or use a stronger alternative.
4. Optionally save a hash to test password reuse detection.

## Security Notes

This project is educational. Real production systems should use dedicated password hashing algorithms such as Argon2id, bcrypt, or scrypt with unique salts, not plain SHA-256. SHA-256 is used here only to demonstrate the idea of storing hashes instead of raw passwords in a local browser demo.
