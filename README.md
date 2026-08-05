# Government Scheme Eligibility Checker

**Government Scheme Eligibility Checker** is a full-stack, production-ready solution featuring a Flutter cross-platform frontend application and a Node.js (Express) REST API backend with PostgreSQL database support.

## Project Highlights

- **Frontend Application**: Clean, modular Flutter codebase located in `flutter_app/` with Material Design 3, accessibility options, voice command search, AI chatbot, and application tracking.
- **REST API Backend**: Node.js Express server (`backend/`) supplying endpoints for authentication, scheme discovery, eligibility calculations, AI queries, application submissions, and admin analytics.
- **Live Localhost Web Interface**: Running on `http://localhost:5000` with interactive citizen & admin controls.
- **Downloadable ZIP File**: Full source code bundled into `gov_scheme_eligibility_checker.zip`.

## Quick Start

### 1. Run Backend & Localhost App
```bash
cd backend
npm install
npm start
```
Then visit **`http://localhost:5000`** in your browser.

### 2. Run Flutter App
```bash
cd flutter_app
flutter pub get
flutter run -d chrome
```
