# Jovac-FullStack

A simple HTML registration form with client-side JavaScript validation. This project is part of a full-stack learning track (Jovac).

## Overview

`form.html` is a self-contained registration page with three fields — name, email, and password — and a `checkData()` function that validates user input before allowing submission.

## Features

- Registration form with **Name**, **Email**, and **Password** fields
- Client-side validation on submit:
  - All fields are required
  - Password must be at least 8 characters
  - Email must contain both `@` and `.`
- Success/error feedback via browser alerts

## Getting Started

No build tools or dependencies are required.

1. Clone the repository:
   ```bash
   git clone https://github.com/Anmolsharmaa7/Jovac-FullStack.git
   ```
2. Open `form.html` directly in your browser:
   ```bash
   cd Jovac-FullStack
   open form.html   # macOS
   # or just double-click the file / drag it into your browser
   ```

## Project Structure

```
Jovac-FullStack/
└── form.html   # Registration form with validation logic
```

## Roadmap

- [ ] Add CSS styling
- [ ] Replace alerts with inline error messages
- [ ] Connect to a backend for real registration/storage
- [ ] Add password strength indicator

## Tech Stack

- HTML5
- Vanilla JavaScript

## License

No license specified yet. Consider adding one (e.g., MIT) if you plan to share or accept contributions.
