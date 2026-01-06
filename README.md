# 🍽️ Feast & Book - Restaurant Reservation Platform

A full-featured, modern web application for restaurant management, designed to streamline the dining experience. Users can browse menus, place orders, and make advanced reservations for tables or private events seamlessly.

## 👤 Developed By
**Abdulrahman Helali**

## 🚀 Live Demo
[Insert Your GitHub Pages/Vercel Link Here]

## ✨ Key Features

### 📅 Advanced Reservation System
- **Flexible Booking**: Choose between standard **Dining** or **Event** reservations.
- **Customization**: Select date, time duration, number of guests, and decoration preferences.
- **Validation**: Smart form validation using custom hooks (`useReservation`) to ensure accurate booking details.

### 🍔 Menu & Ordering
- **Interactive Menu**: Browse dishes with categories and detailed descriptions.
- **Cart Management**: Add items, adjust quantities, and proceed to checkout.
- **Order Tracking**: View active and past orders in the user profile.

### 🔐 Authentication & Profile
- **Multi-Step Sign Up**: A guided registration process (Restaurant Info -> User Info -> Security).
- **Secure Access**: Protected routes using `AuthContext` and Guards.
- **User Dashboard**: Manage bookings, reviews, and personal details.

### 🎨 UI/UX Design
- **Responsive Layout**: Built with **Bootstrap** and custom CSS for a mobile-first experience.
- **Toast Notifications**: Real-time feedback using `react-hot-toast`.
- **Modular Architecture**: Feature-sliced folder structure for scalability.

## 🛠️ Technologies Used

- **Frontend**: React.js (Vite)
- **State Management & Data Fetching**:
  - **React Query (TanStack Query)**: For efficient server state management.
  - **Context API**: For global app state (Auth).
- **Styling**: Bootstrap 5, CSS3 Variables.
- **Forms & Validation**: Custom Hooks.
- **Routing**: React Router DOM.
- **HTTP Client**: Axios.

## 📂 Project Structure

```text
restaurant-app/
├── src/
│   ├── features/         # Feature-based modules (Auth, Reservation, Menu...)
│   ├── shared/           # Reusable components (Navbar, Footer, Loaders)
│   ├── routes/           # App routing configuration
│   ├── assets/           # Images and Icons
│   ├── App.jsx           # Main entry point with Providers
│   └── main.jsx          # React DOM rendering
└── README.md             # Documentation
```
##

## 🔧 How to Run

## Clone the repository:

## Bash

git clone [https://github.com/AbdulrhmanHulali/restaurant-reservation-system.git](https://github.com/AbdulrhmanHulali/restaurant-reservation-system.git)
Navigate to the project folder:

## Bash

cd restaurant-reservation-system
Install dependencies:

## Bash

npm install
Start the development server:

## Bash

npm run dev

##📬 Contact
For any inquiries or collaboration, please reach out to Abdulrahman Helali.
abdulrhmanhelali1@gmail.com