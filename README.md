# Authentication Frontend - React Application

Beautiful, modern React UI for the Authorization Service backend.

## Features

- 🎨 Modern Material-UI design
- 🔐 Complete authentication flow (Login, Register, Password Reset)
- 👥 Role-based access (User, Owner, Admin)
- 🛡️ Protected routes with authentication
- 📱 Responsive design for all devices
- ⚡ Fast and optimized with React hooks
- 🎯 Admin dashboard for user management

## Tech Stack

- React 18
- Material-UI (MUI)
- React Router v6
- Axios for API calls
- Context API for state management

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Backend server running on http://localhost:8081

## Installation

```bash
# Install dependencies
npm install
```

## Running the Application

```bash
# Start development server
npm start
```

The application will open at `http://localhost:3000`

## Available Pages

### Public Pages
- `/login` - Login page with role selection (User/Owner/Admin)
- `/register` - Registration page with role selection
- `/forgot-password` - Password reset request page

### Protected Pages
- `/dashboard` - User dashboard (requires authentication)
- `/admin/dashboard` - Admin dashboard (requires ADMIN role)

## Features by Page

### Login Page
- Role selection (User, Owner, Admin)
- Email and password authentication
- Link to registration and password reset
- Error handling with user-friendly messages

### Registration Page
- Role selection (User, Owner, Admin)
- Complete user information form
- Password confirmation validation
- Success message with auto-redirect

### Forgot Password Page
- Email input for password reset
- Success confirmation
- Link back to login

### User Dashboard
- Welcome message with user info
- Role and status display
- Quick action buttons
- Logout functionality

### Admin Dashboard
- Two tabs: Pending Approvals and All Users
- Approve/Reject pending users
- View all users with their status
- Unlock locked accounts
- Real-time data refresh

## API Integration

The frontend connects to the backend API at `http://localhost:8081/api`

### Endpoints Used
- `POST /auth/register/{role}` - User registration
- `POST /auth/login/{role}` - User login
- `POST /auth/forgot-password` - Password reset request
- `GET /admin/users/pending` - Get pending users (Admin only)
- `GET /admin/users` - Get all users (Admin only)
- `POST /admin/users/{id}/approve` - Approve user (Admin only)
- `POST /admin/users/{id}/reject` - Reject user (Admin only)
- `POST /admin/users/{id}/unlock` - Unlock account (Admin only)

## Authentication Flow

1. User logs in with email, password, and role
2. Backend returns JWT token and user data
3. Token is stored in localStorage
4. Token is automatically added to all API requests
5. Protected routes check for valid token
6. Admin routes additionally check for ADMIN role

## Project Structure

```
auth-frontend/
├── public/
├── src/
│   ├── components/
│   │   ├── Login.js
│   │   ├── Register.js
│   │   ├── ForgotPassword.js
│   │   ├── Dashboard.js
│   │   ├── AdminDashboard.js
│   │   └── PrivateRoute.js
│   ├── context/
│   │   └── AuthContext.js
│   ├── services/
│   │   └── api.js
│   ├── App.js
│   ├── index.js
│   └── index.css
├── package.json
└── README.md
```

## Building for Production

```bash
# Create production build
npm run build
```

The build folder will contain optimized production files.

## Environment Variables

Create a `.env` file in the root directory:

```env
REACT_APP_API_URL=http://localhost:8081/api
```

## Troubleshooting

### CORS Issues
Make sure the backend CORS configuration allows `http://localhost:3000`

### API Connection Failed
- Verify backend is running on port 8081
- Check network tab in browser DevTools
- Verify API endpoints match backend routes

### Authentication Not Working
- Clear localStorage and try again
- Check JWT token format in localStorage
- Verify token is being sent in Authorization header

## Testing Credentials

After registering, you can test with:

**User Account:**
- Email: user@example.com
- Password: Password123
- Role: User

**Admin Account:**
- Email: admin@example.com
- Password: Admin123
- Role: Admin

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is part of the Authorization Service application.
