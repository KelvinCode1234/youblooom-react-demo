# youbloom React Demo

A responsive, mobile-first React directory application built with Vite, React Router v6, Context API, and Tailwind CSS. Users sign in with a validated Kenyan phone number, search a live directory fetched from JSONPlaceholder, and inspect individual user profiles.

## Tech Stack

- **Framework:** React 18 (JavaScript) + Vite
- **Routing:** React Router v6
- **State Management:** React Context API + `localStorage` session persistence
- **Styling:** Tailwind CSS v4 (`@tailwindcss/vite`)
- **API:** [JSONPlaceholder Users](https://jsonplaceholder.typicode.com/users)
- **Testing:** Vitest + React Testing Library + `@testing-library/jest-dom`

> **Testing Tool Note:** **Vitest** was chosen as the preferred alternative to Jest because it runs natively on the Vite transform pipeline with zero duplicate Babel/ESM configuration while preserving Jest-compatible assertions via `@testing-library/jest-dom`.

## Setup & Commands

```bash
# Install dependencies
npm install

# Start development server (http://localhost:5173)
npm run dev

# Run unit and component tests
npm test

# Build for production
npm run build
```

## Test Login Number

Use the mock Kenyan phone number below on `/login`:

- **Phone number:** `+254712345678`

Validation enforces `+254` followed by 9 digits, shows inline error messages for empty, wrong prefix, wrong length, non-digit, or unknown numbers, and persists authentication across refreshes via `localStorage`. For security hygiene, the test number is intentionally omitted from the live UI hints, placeholders, and error messages.

## Folder Structure

```text
public/
  youbloom.webp
src/
  components/
    ErrorMessage.jsx
    Header.jsx
    Loader.jsx
    ProtectedRoute.jsx
    SearchBar.jsx
    UserCard.jsx
  context/
    AuthContext.jsx
  pages/
    LoginPage.jsx
    LoginPage.test.jsx
    UserDetailPage.jsx
    UsersPage.jsx
    UsersPage.test.jsx
  services/
    api.js
  test/
    setup.js
  utils/
    validators.js
    validators.test.js
  App.jsx
  index.css
  main.jsx
vercel.json
```
# youblooom-react-demo
