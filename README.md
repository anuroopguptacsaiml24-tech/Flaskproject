# Flask Auth App

A simple Flask-based authentication system with user registration, login, and password hashing using bcrypt.

## Features

- User registration with email validation
- Secure login with bcrypt password hashing
- Session management
- Dashboard for logged-in users
- Logout functionality
- SQLite database for user storage

## Project Structure

```
FlaskAuthpp/
├── app.py                 # Main Flask application
├── activate.bat           # Virtual environment activation script
├── requirements.txt       # Python dependencies
├── .gitignore            # Git ignore rules
├── database.db           # SQLite database (auto-created)
└── templates/
    ├── base.html         # Base template
    ├── index.html        # Home page
    ├── register.html     # Registration page
    ├── login.html        # Login page
    └── dashboard.html    # User dashboard
```

## Installation

1. **Clone or download the project:**
   ```bash
   cd FlaskAuthpp
   ```

2. **Create a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   venv\Scripts\activate  # On Windows
   # or
   source venv/bin/activate  # On macOS/Linux
   ```

3. **Install dependencies:**
   ```bash
   pip install Flask Flask-SQLAlchemy bcrypt
   ```

4. **Run the application:**
   ```bash
   python app.py
   ```

5. **Open your browser and navigate to:**
   ```
   http://localhost:5000
   ```

## Usage

### Register a New User
1. Navigate to the registration page
2. Enter your name, email, and password
3. Click "Register"
4. You'll be redirected to the login page

### Login
1. Enter your email and password
2. Click "Login"
3. You'll be taken to your dashboard on successful login

### Logout
1. Click the "Logout" button on the dashboard
2. You'll be logged out and redirected to the login page

## Dependencies

- **Flask** - Web framework
- **Flask-SQLAlchemy** - SQL toolkit and Object Relational Mapper (ORM)
- **bcrypt** - Password hashing library

## Security Notes

- Passwords are hashed using bcrypt before storage
- Sessions are used to maintain user login state
- Change the `secret_key` in production to a strong, random value

## Future Enhancements

- Email verification
- Password reset functionality
- Two-factor authentication
- User profile management
- Forgot password recovery

## License

This project is open source and available under the MIT License.

## Support

For issues or questions, please create an issue in the repository.
