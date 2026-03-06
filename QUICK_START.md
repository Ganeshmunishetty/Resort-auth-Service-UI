# Quick Start Guide

## Step 1: Start the Backend

Make sure your Spring Boot backend is running:

```bash
# In the root directory (authorization-service)
./mvnw spring-boot:run
```

Backend will run on: `http://localhost:8081`

## Step 2: Start the Frontend

```bash
# Navigate to frontend directory
cd auth-frontend

# Install dependencies (first time only)
npm install

# Start the development server
npm start
```

Frontend will open automatically at: `http://localhost:3000`

## Step 3: Test the Application

### Register a New User

1. Click "Don't have an account? Sign Up"
2. Select role (User/Owner/Admin)
3. Fill in the form:
   - Username: testuser
   - Email: test@example.com
   - Password: Password123
   - Confirm Password: Password123
   - Age: 25
   - Gender: Male
   - Phone: 1234567890
4. Click "Sign Up"
5. You'll be redirected to login

### Login

1. Select the same role you registered with
2. Enter email and password
3. Click "Sign In"
4. You'll be redirected to the dashboard

### Test Admin Features

1. Register an admin account
2. Login as admin
3. You'll see the Admin Dashboard with:
   - Pending Approvals tab
   - All Users tab
   - Approve/Reject buttons
   - Unlock account functionality

### Test Password Reset

1. Click "Forgot password?" on login page
2. Enter your email
3. Check backend logs for reset token
4. (Email functionality requires SMTP configuration)

## Common Issues

### Port Already in Use

If port 3000 is already in use:
```bash
# Windows
set PORT=3001 && npm start

# Linux/Mac
PORT=3001 npm start
```

### Backend Not Responding

- Check if backend is running on port 8081
- Check MySQL is running
- Verify `.env` file has correct database credentials

### CORS Errors

The backend is already configured to allow `http://localhost:3000`
If you change the frontend port, update `application.properties`:
```properties
cors.allowed.origins=http://localhost:3000,http://localhost:3001
```

## Features to Test

✅ User Registration (User/Owner/Admin roles)
✅ User Login with role selection
✅ Dashboard access after login
✅ Admin Dashboard (approve/reject users)
✅ Account lockout (5 failed login attempts)
✅ Password reset request
✅ Logout functionality
✅ Protected routes (try accessing /admin/dashboard as a user)

## Next Steps

- Customize the theme in `src/App.js`
- Add more pages and features
- Implement profile editing
- Add user settings page
- Integrate email templates
- Add notifications/toasts
- Implement real-time updates

Enjoy your beautiful authentication system! 🚀
