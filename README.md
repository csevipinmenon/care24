# Healthcare Booking System

A full-stack web application for booking healthcare services and managing caregiver appointments.

## Overview

This is a comprehensive healthcare service platform that connects users with professional caregivers. The system allows users to browse caregivers, book services, manage appointments, and provides administrators with tools to manage caregivers, services, and bookings.

## Features

### User Features

- **Authentication & Authorization**: Secure user registration and login
- **Caregiver Discovery**: Browse and filter caregivers by services
- **Booking Management**: Book services, view booking history, and manage appointments
- **User Dashboard**: Track active bookings and personal information
- **User Profile**: Update personal details and preferences

### Caregiver Features

- **Caregiver Dashboard**: View and manage assigned bookings
- **Profile Management**: Update caregiver information and qualifications
- **Service Management**: Manage offered services

### Admin Features

- **Admin Dashboard**: Overview of system statistics
- **User Management**: View and manage all users
- **Caregiver Management**: Manage caregiver profiles and verification
- **Service Management**: Create and manage healthcare services
- **Booking Management**: Monitor all bookings in the system

### Security

- JWT-based authentication
- Role-based access control (User, Caregiver, Admin)
- Password encryption
- Protected API endpoints

## Tech Stack

### Backend

- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **JWT** - Authentication
- **Bcrypt** - Password hashing

### Frontend

- **React** - UI library
- **Vite** - Build tool
- **Context API** - State management
- **Axios** - HTTP client
- **CSS** - Styling

## Project Structure

```
healthCare/
├── backend/                  # Node.js/Express API
│   ├── src/
│   │   ├── config/          # Database configuration
│   │   ├── controllers/     # Request handlers
│   │   ├── middleware/      # Custom middleware (auth, etc)
│   │   ├── models/          # MongoDB schemas
│   │   ├── routes/          # API routes
│   ├── utils/               # Utility functions
│   ├── server.js            # Entry point
│   └── package.json
│
└── frontend/                # React/Vite application
    ├── src/
    │   ├── components/      # Reusable components
    │   ├── pages/           # Page components
    │   ├── context/         # Context API setup
    │   ├── utils/           # Utility functions
    │   ├── style/           # CSS stylesheets
    │   ├── App.jsx
    │   └── main.jsx
    ├── public/              # Static assets
    ├── index.html
    ├── vite.config.js
    └── package.json
```

## Installation

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB (local or cloud instance)

### Backend Setup

1. Navigate to the backend directory:

```bash
cd backend
```

2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in the backend directory:

```
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
```

4. Seed the database with initial data (optional):

```bash
node utils/seedServices.js
```

5. Create an admin user (optional):

```bash
node utils/createAdmin.js
```

### Frontend Setup

1. Navigate to the frontend directory:

```bash
cd frontend
```

2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in the frontend directory:

```
VITE_API_URL=http://localhost:5000/api
```

## Running the Application

### Start Backend Server

```bash
cd backend
npm start
```

The server will run on `http://localhost:5000`

### Start Frontend Development Server

```bash
cd frontend
npm run dev
```

The frontend will run on `http://localhost:5173` (or the port shown in your terminal)

## API Endpoints

### Authentication Routes

- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user

### User Routes

- `GET /api/users/:id` - Get user profile
- `PUT /api/users/:id` - Update user profile

### Caregiver Routes

- `GET /api/caregivers` - Get all caregivers
- `GET /api/caregivers/:id` - Get caregiver details
- `PUT /api/caregivers/:id` - Update caregiver profile

### Service Routes

- `GET /api/services` - Get all services
- `POST /api/services` - Create service (Admin only)
- `PUT /api/services/:id` - Update service (Admin only)
- `DELETE /api/services/:id` - Delete service (Admin only)

### Booking Routes

- `GET /api/bookings` - Get user's bookings
- `POST /api/bookings` - Create new booking
- `GET /api/bookings/:id` - Get booking details
- `PUT /api/bookings/:id` - Update booking status

### Admin Routes

- `GET /api/admin/stats` - Get dashboard statistics
- `GET /api/admin/users` - Get all users
- `GET /api/admin/caregivers` - Get all caregivers
- `GET /api/admin/bookings` - Get all bookings

## Data Models

### User

- ID, Email, Password, Name, Phone, Address, Role (User/Caregiver/Admin)

### Caregiver

- ID, Name, Phone, Email, Specialization, Experience, Verification Status, Services

### Service

- ID, Name, Description, Price, Category

### Booking

- ID, User ID, Caregiver ID, Service ID, Date, Time, Status, Notes

## Usage

### For End Users

1. Register or login to your account
2. Browse available caregivers
3. View caregiver details and reviews
4. Book a caregiver for specific services
5. Track booking status in your dashboard
6. Manage your profile

### For Caregivers

1. Register as a caregiver
2. Create your professional profile
3. Add services you offer
4. Accept/manage incoming bookings
5. Update your availability

### For Administrators

1. Login with admin credentials
2. Access the admin dashboard
3. Manage users and caregivers
4. Add/edit services
5. Monitor all bookings and transactions

## Environment Variables

### Backend

- `PORT` - Server port (default: 5000)
- `MONGODB_URI` - MongoDB connection string
- `JWT_SECRET` - Secret key for JWT tokens
- `NODE_ENV` - Environment (development/production)

### Frontend

- `VITE_API_URL` - Backend API base URL

## Building for Production

### Backend

```bash
cd backend
npm start
```

### Frontend

```bash
cd frontend
npm run build
```

The built files will be in the `dist` folder.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

## Support

For support, email support@healthcareapp.com or open an issue on GitHub.

## Troubleshooting

### Backend won't start

- Check if MongoDB is running and connected
- Verify `.env` file has correct configuration
- Ensure all dependencies are installed

### Frontend shows blank page

- Clear browser cache and refresh
- Check browser console for errors
- Verify `VITE_API_URL` in `.env` is correct
- Ensure backend server is running

### Authentication errors

- Check JWT token expiration
- Verify `JWT_SECRET` matches between frontend and backend
- Ensure user credentials are correct

## Future Enhancements

- Real-time notifications
- Video consultation capability
- Payment gateway integration
- Rating and review system
- Advanced search and filtering
- Mobile app
- Multilingual support
