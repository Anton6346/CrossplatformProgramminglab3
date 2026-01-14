# Crossplatform Programming – Laboratory Work 3

## 📌 Description
This project is an ASP.NET Core MVC web application developed as Laboratory Work №3
for the course **Crossplatform Programming**.

The application demonstrates:
- ASP.NET Core MVC architecture
- OAuth2 authentication using Google Identity
- Authorization with restricted access to protected pages
- Cross-platform execution (Windows, Linux, macOS)

---

## ⚙️ Technologies
- ASP.NET Core MVC (.NET 7 / .NET 8)
- Google OAuth2 (Google Identity Platform)
- Cookie Authentication
- Bootstrap 5
- C#
- Git / GitHub

---

## 🧩 Application Features

### 🔹 Public pages
- Welcome page with laboratory description
- Login page

### 🔹 Authentication & Authorization
- Authentication implemented using OAuth2
- Google Identity Platform is used as OAuth2 Authorization Server
- Cookie Authentication is used for session management
- Access to protected pages is restricted using `[Authorize]` attribute

### 🔹 User pages (authorized only)
- User Profile page
- Subroutines page

### 🔹 Subroutines
1. Factorial calculation
2. Prime number check
3. Temperature converter (Celsius ↔ Fahrenheit)

Each subroutine contains:
- Description
- Input fields
- Output result

---

## 🔐 Authentication Flow
1. User clicks "Login with Google"
2. Google OAuth2 authentication is performed
3. User is redirected back to the application
4. Authorized user gets access to protected resources

---

## 🚀 How to Run the Project

### Requirements
- .NET SDK 7 or 8
- Visual Studio 2022 / Rider / VS Code
- Internet connection (for Google OAuth)
🌍 Crossplatform Support

ASP.NET Core is fully cross-platform and can be executed on:

Windows

Linux

macOS

📂 Repository

The project is uploaded to GitHub and ready for demonstration and defense.

👤 Author

Student: [Антон Козоріз]
Course: Crossplatform Programming
Laboratory Work №3
