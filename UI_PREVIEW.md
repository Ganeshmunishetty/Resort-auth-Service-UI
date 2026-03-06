# UI Preview - React Frontend

## 🎨 Design Overview

The frontend features a modern, professional design with:
- Beautiful gradient background (purple to blue)
- Material-UI components
- Smooth animations
- Responsive layout
- Clean, intuitive interface

## 📱 Pages

### 1. Login Page (`/login`)
```
┌─────────────────────────────────────┐
│                                     │
│         🔒 Sign In                  │
│                                     │
│    [User] [Owner] [Admin]          │
│                                     │
│    Email Address                    │
│    ┌─────────────────────────┐    │
│    │ test@example.com        │    │
│    └─────────────────────────┘    │
│                                     │
│    Password                         │
│    ┌─────────────────────────┐    │
│    │ ••••••••••              │    │
│    └─────────────────────────┘    │
│                                     │
│    ┌─────────────────────────┐    │
│    │      SIGN IN            │    │
│    └─────────────────────────┘    │
│                                     │
│  Forgot password? | Sign Up         │
│                                     │
└─────────────────────────────────────┘
```

**Features:**
- Role toggle buttons (User/Owner/Admin)
- Email and password fields
- Sign in button with loading state
- Links to forgot password and registration
- Error messages displayed at top
- Gradient background
- Centered card design

### 2. Registration Page (`/register`)
```
┌─────────────────────────────────────┐
│                                     │
│      👤 Create Account              │
│                                     │
│    [User] [Owner] [Admin]          │
│                                     │
│    Username                         │
│    ┌─────────────────────────┐    │
│    │                         │    │
│    └─────────────────────────┘    │
│                                     │
│    Email Address                    │
│    ┌─────────────────────────┐    │
│    │                         │    │
│    └─────────────────────────┘    │
│                                     │
│    Password      Confirm Password   │
│    ┌──────────┐  ┌──────────┐     │
│    │          │  │          │     │
│    └──────────┘  └──────────┘     │
│                                     │
│    Age           Gender             │
│    ┌──────────┐  ┌──────────┐     │
│    │          │  │ Male ▼   │     │
│    └──────────┘  └──────────┘     │
│                                     │
│    Phone Number                     │
│    ┌─────────────────────────┐    │
│    │                         │    │
│    └─────────────────────────┘    │
│                                     │
│    ┌─────────────────────────┐    │
│    │      SIGN UP            │    │
│    └─────────────────────────┘    │
│                                     │
│    Already have an account? Sign In │
│                                     │
└─────────────────────────────────────┘
```

**Features:**
- Role selection toggle
- Complete user information form
- Password confirmation
- Gender dropdown (Male/Female/Other)
- Age and phone number fields
- Success message with auto-redirect
- Link back to login

### 3. Forgot Password Page (`/forgot-password`)
```
┌─────────────────────────────────────┐
│                                     │
│      📧 Forgot Password             │
│                                     │
│  Enter your email address and we'll │
│  send you a link to reset password  │
│                                     │
│    Email Address                    │
│    ┌─────────────────────────┐    │
│    │                         │    │
│    └─────────────────────────┘    │
│                                     │
│    ┌─────────────────────────┐    │
│    │   SEND RESET LINK       │    │
│    └─────────────────────────┘    │
│                                     │
│         Back to Sign In             │
│                                     │
└─────────────────────────────────────┘
```

**Features:**
- Email input field
- Send reset link button
- Success confirmation message
- Link back to login
- Clean, simple interface

### 4. User Dashboard (`/dashboard`)
```
┌─────────────────────────────────────────────────┐
│                                                 │
│  📊 Dashboard                    [Logout]       │
│                                                 │
│  ┌──────────────────┐  ┌──────────────────┐   │
│  │                  │  │                  │   │
│  │  👤 Welcome!     │  │  Quick Actions   │   │
│  │                  │  │                  │   │
│  │  testuser        │  │  [View Profile]  │   │
│  │                  │  │  [Settings]      │   │
│  │  Role: USER      │  │  [Help & Support]│   │
│  │  Status: APPROVED│  │                  │   │
│  │                  │  │                  │   │
│  └──────────────────┘  └──────────────────┘   │
│                                                 │
│  ┌───────────────────────────────────────┐    │
│  │  Account Information                  │    │
│  │                                       │    │
│  │  Your account is active and in good   │    │
│  │  standing. You have full access to    │    │
│  │  all features available for your role.│    │
│  │                                       │    │
│  └───────────────────────────────────────┘    │
│                                                 │
└─────────────────────────────────────────────────┘
```

**Features:**
- Welcome card with user avatar
- User information display (username, role, status)
- Quick action buttons
- Account information card
- Logout button in header
- Clean card-based layout

### 5. Admin Dashboard (`/admin/dashboard`)
```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  🛡️ Admin Dashboard                      [Logout]      │
│                                                         │
│  [Pending Approvals] [All Users]                       │
│  ─────────────────                                     │
│                                                         │
│  ┌─────────────────────────────────────────────────┐  │
│  │ Username │ Email        │ Role │ Status │ Actions│  │
│  ├─────────────────────────────────────────────────┤  │
│  │ john     │ john@ex.com  │ USER │ PENDING│        │  │
│  │          │              │      │        │[✓][✗] │  │
│  ├─────────────────────────────────────────────────┤  │
│  │ jane     │ jane@ex.com  │ OWNER│ PENDING│        │  │
│  │          │              │      │        │[✓][✗] │  │
│  └─────────────────────────────────────────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Features:**
- Two tabs: Pending Approvals & All Users
- Table view with user details
- Approve (✓) and Reject (✗) buttons
- Status chips with colors
- Failed login attempts counter
- Unlock account button for locked users
- Real-time data refresh
- Professional table layout

## 🎨 Color Scheme

### Primary Colors
- **Primary Blue**: #1976d2
- **Secondary Pink**: #dc004e
- **Success Green**: #4caf50
- **Warning Orange**: #ff9800
- **Error Red**: #f44336

### Background
- **Gradient**: Purple (#667eea) to Blue (#764ba2)
- **Cards**: White with elevation shadow
- **Text**: Dark gray on white, white on colored backgrounds

## 📱 Responsive Design

### Desktop (> 960px)
- Full-width layout
- Side-by-side cards
- Large buttons and text
- Spacious padding

### Tablet (600px - 960px)
- Adjusted card widths
- Stacked cards
- Medium buttons
- Comfortable spacing

### Mobile (< 600px)
- Full-width cards
- Stacked form fields
- Touch-friendly buttons
- Optimized spacing

## ✨ Animations

- Smooth page transitions
- Button hover effects
- Loading spinners
- Fade-in alerts
- Card elevation on hover

## 🎯 User Experience

### Feedback
- ✅ Success messages (green)
- ❌ Error messages (red)
- ⏳ Loading states (spinners)
- 💬 Helpful tooltips

### Navigation
- Clear breadcrumbs
- Intuitive links
- Back buttons
- Auto-redirects after actions

### Accessibility
- Semantic HTML
- ARIA labels
- Keyboard navigation
- Screen reader support
- High contrast text

## 🔧 Customization

All colors, fonts, and spacing can be easily customized in:
- `src/App.js` - Theme configuration
- `src/index.css` - Global styles
- Component files - Individual styling

## 📸 Screenshots

To see the actual UI:
1. Start the application
2. Open http://localhost:3000
3. Navigate through the pages

The UI is modern, professional, and production-ready!
