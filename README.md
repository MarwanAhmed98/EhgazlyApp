# 🏟️ Ehgazly App

A modern web application for booking and managing sports courts — built to make finding and reserving a court fast, simple, and hassle-free.

**🔗 Live Demo:** [ehgezlly.netlify.app](https://ehgezlly.netlify.app/)

---

## 📌 Overview

Ehgazly is a frontend-focused booking platform built with Angular. It streamlines the entire flow of browsing available courts, picking a date, and confirming a reservation — all wrapped in a clean, responsive interface backed by a scalable component architecture.

---

## ✨ Features

- 🏟️ Browse available courts with dynamic data rendering
- 📅 Select dates and manage bookings
- 🔄 Real-time UI updates based on user interaction
- 🧠 Smart state handling for selected courts
- ✅ Form validation with user-friendly feedback
- 📱 Fully responsive design across devices

---

## 👥 User Roles & Permissions

Ehgazly supports three user roles, each with a tailored set of capabilities:

### 🎾 Player
- Browse and search available courts
- View court details, pricing, and availability
- Book and reserve courts
- Edit or cancel existing bookings
- Manage personal profile
- Rate and review courts after booking

### 🏢 Court Owner
- Add and manage owned courts
- View and manage incoming bookings
- Set and update pricing and available time slots
- Access performance reports and booking analytics for their courts

### 🛡️ Admin
- Manage all users (players, court owners, and admins)
- Oversee and manage all courts on the platform
- Access platform-wide reports and analytics
- Configure system settings

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Framework | Angular 19 |
| Languages | TypeScript, JavaScript |
| Styling | Tailwind CSS |
| Deployment | Netlify |
| Tools | Git, GitHub |

---

## ⚙️ Installation & Setup

```bash
# Clone the repository
git clone https://github.com/MarwanAhmed98/EhgazlyApp.git

# Navigate into the project
cd EhgazlyApp

# Install dependencies
npm install

# Run the development server
ng serve
```

The app will be available at `http://localhost:4200/`.

---

## 🚀 Usage

1. Open the application in your browser
2. Browse the list of available courts
3. Select your preferred court
4. Choose a date and confirm your booking

---

## 🧩 Project Structure

```
src/
└── app/
    ├── core/                  # Singleton services, guards, interceptors & app-wide logic
    ├── layouts/                # Layout components (navbar, sidebar, footer, etc.)
    ├── shared/                 # Reusable UI components, directives & pipes
    ├── app.component.html      # Root component template
    ├── app.component.scss      # Root component styles
    ├── app.component.spec.ts   # Root component unit tests
    ├── app.component.ts        # Root component logic
    ├── app.config.ts           # Application configuration
    ├── app.config.server.ts    # Server-side rendering configuration
    ├── app.routes.ts           # Application routes
    └── app.routes.server.ts    # Server-side rendering routes
```

---

## 🎨 UI & UX Approach

- Designed with a focus on simplicity and clarity
- Clean, modern layout using Tailwind CSS
- Smooth interactions and consistent responsive behavior across screen sizes

---

## 🔮 Future Improvements

- 🗄️ Backend integration for a real, persistent booking system
- 💳 Payment integration
- 🔔 Notifications & booking reminders
- ⭐ Enhanced review & rating system with moderation

---

## 👨‍💻 Author

**Marwan Ahmed Mohamed**
GitHub: [@MarwanAhmed98](https://github.com/MarwanAhmed98)

---

## ⭐ Final Note

This project reflects strong frontend fundamentals, component-based architecture, and attention to user experience — a solid portfolio piece showcasing real-world Angular development.