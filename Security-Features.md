# Security Features

## JWT (JSON Web Tokens)
When a user logs in, a JWT is generated and stored in an HTTP-only cookie. This token contains a unique identifier for the user, which is then verified on the server for each protected route. This ensures that only authenticated users can access restricted resources.

## Encryption
Passwords are encrypted using a strong hashing algorithm before they are stored in the database. This ensures that even if the database is compromised, attackers cannot retrieve plaintext passwords.