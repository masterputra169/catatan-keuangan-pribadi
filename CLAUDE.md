# CLAUDE.md - AI Assistant Guide

## Project Overview

**Catatan Keuangan Pribadi** is a personal finance tracking web application built as a UTS (Mid-Term Exam) project. It allows users to track income and expenses with role-based access control (Guest vs Admin).

### Core Features
- **Guest Users**: Can view all transactions and add new transactions
- **Admin Users**: Full CRUD operations (Create, Read, Update, Delete) + Analytics dashboard
- **Transaction Management**: Track income (pemasukan) and expenses (pengeluaran) with categories
- **Financial Analytics**: Summary cards showing total income, expenses, and balance
- **Simple Authentication**: Demo login system (username: `admin`, password: `admin123`)

---

## Technology Stack

### Core Technologies
- **React** 19.1.1 - UI framework
- **Vite** 7.1.7 - Build tool and dev server
- **React Router DOM** 7.9.5 - Client-side routing
- **Tailwind CSS** 4.1.16 - Utility-first CSS framework

### Development Tools
- **ESLint** 9.36.0 - Code linting with React-specific rules
- **PostCSS** 8.5.6 - CSS processing
- **Autoprefixer** 10.4.21 - CSS vendor prefixing

### Build Configuration
- Vite with React plugin (`@vitejs/plugin-react`)
- Tailwind CSS Vite plugin (`@tailwindcss/vite`)
- ES Module format
- React StrictMode enabled

---

## Architecture & Design Patterns

### Atomic Design Pattern
The project follows **Atomic Design methodology** for component organization:

```
components/
├── atoms/          # Basic building blocks (Button, Input, Select)
├── molecules/      # Simple combinations (FormField, TransactionRow, TransactionCard)
├── organisms/      # Complex components (Navbar, Header, Footer, TransactionForm, TransactionTable)
└── ProtectedRoute.jsx  # Route guard component
```

**Design Philosophy:**
- **Atoms**: Smallest, reusable UI elements (buttons, inputs, selects)
- **Molecules**: Combinations of atoms forming simple functional units
- **Organisms**: Complex components combining atoms and molecules
- **Pages**: Complete views that compose organisms and other components

### State Management
- **Local State**: React `useState` for component-level state
- **Context API**: `AuthContext` for global authentication state
- **Props Drilling**: Transaction data passed from `App.jsx` to child components
- **No External State Library**: Keeps the project simple and lightweight

---

## Directory Structure

```
catatan-keuangan-pribadi/
├── src/
│   ├── components/
│   │   ├── atoms/
│   │   │   ├── Button.jsx          # Reusable button with variants
│   │   │   ├── Input.jsx           # Form input component
│   │   │   └── Select.jsx          # Dropdown select component
│   │   ├── molecules/
│   │   │   ├── FormField.jsx       # Unified form field (Input/Select)
│   │   │   ├── TransactionCard.jsx # Mobile-friendly transaction card
│   │   │   └── TransactionRow.jsx  # Table row for transactions
│   │   ├── organisms/
│   │   │   ├── AdminAnalytics.jsx  # Admin dashboard analytics
│   │   │   ├── Footer.jsx          # App footer
│   │   │   ├── Header.jsx          # Page header
│   │   │   ├── Navbar.jsx          # Navigation bar
│   │   │   ├── SummaryCards.jsx    # Financial summary cards
│   │   │   ├── TransactionForm.jsx # Add/Edit transaction form
│   │   │   └── TransactionTable.jsx # Admin transaction table
│   │   └── ProtectedRoute.jsx      # Route protection HOC
│   ├── context/
│   │   └── AuthContext.jsx         # Authentication context & hook
│   ├── pages/
│   │   ├── AboutPage.jsx           # About/Info page
│   │   ├── AdminPage.jsx           # Admin dashboard (protected)
│   │   ├── EditPage.jsx            # Edit transaction (protected)
│   │   ├── FormPage.jsx            # Add transaction page
│   │   ├── HomePage.jsx            # Main dashboard
│   │   └── LoginPage.jsx           # Login page
│   ├── assets/
│   │   └── react.svg               # React logo
│   ├── App.jsx                     # Root component & routing
│   ├── App.css                     # App-specific styles
│   ├── main.jsx                    # Entry point
│   └── index.css                   # Global styles & Tailwind imports
├── index.html                      # HTML template
├── package.json                    # Dependencies & scripts
├── vite.config.js                  # Vite configuration
├── eslint.config.js                # ESLint configuration
└── README.md                       # Standard Vite+React readme
```

---

## Key Application Logic

### Authentication System (`src/context/AuthContext.jsx`)

**Location**: `src/context/AuthContext.jsx:10-18`

```javascript
const login = (username, password) => {
  // Simple authentication (for demo purposes)
  if (username === 'admin' && password === 'admin123') {
    setIsLoggedIn(true);
    setUser({ username: 'admin', role: 'admin' });
    return true;
  }
  return false;
};
```

**Important Notes:**
- This is a **demo authentication system** (not production-ready)
- No password hashing or secure storage
- No session persistence (state resets on page refresh)
- Credentials hardcoded: `admin` / `admin123`

**Custom Hook**: `useAuth()` - Provides access to auth state and methods

### Route Protection (`src/components/ProtectedRoute.jsx`)

**Purpose**: Redirects unauthenticated users to `/login`

```javascript
const ProtectedRoute = ({ children }) => {
  const { isLoggedIn } = useAuth();
  if (!isLoggedIn) {
    return <Navigate to="/login" replace />;
  }
  return children;
};
```

**Protected Routes**:
- `/admin` - Admin dashboard with full transaction management
- `/edit/:id` - Edit individual transactions

**Public Routes**:
- `/` - Home page (read + create for guests)
- `/input` - Add transaction form (accessible to all)
- `/about` - About page
- `/login` - Login page

### Transaction Data Management (`src/App.jsx`)

**Data Structure**:
```javascript
{
  id: Number,           // Unique ID (generated using Date.now())
  date: String,         // ISO date format (YYYY-MM-DD)
  type: String,         // 'pemasukan' or 'pengeluaran'
  category: String,     // Category name (varies by type)
  description: String,  // Transaction description
  amount: String        // Amount in Rupiah (stored as string)
}
```

**CRUD Operations** (`src/App.jsx:42-61`):
- **CREATE**: `handleAddTransaction()` - Adds ID and prepends to array
- **READ**: Transactions array passed via props
- **UPDATE**: `handleUpdateTransaction()` - Maps and replaces by ID
- **DELETE**: `handleDeleteTransaction()` - Filters out by ID

**Initial State**: Contains 3 sample transactions for demonstration

### Categories System

**Income Categories** (`src/components/organisms/TransactionForm.jsx:48-54`):
- Gaji (Salary)
- Bonus
- Investasi (Investment)
- Lainnya (Other)

**Expense Categories** (`src/components/organisms/TransactionForm.jsx:55-63`):
- Makanan (Food)
- Transport
- Belanja (Shopping)
- Tagihan (Bills)
- Hiburan (Entertainment)
- Lainnya (Other)

**Dynamic Category Loading**: Categories change based on selected transaction type

---

## Development Workflows

### Getting Started

```bash
# Install dependencies
npm install

# Start development server (http://localhost:5173)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run linter
npm run lint
```

### Development Server
- **URL**: http://localhost:5173 (default Vite port)
- **Hot Module Replacement (HMR)**: Enabled via Vite
- **Fast Refresh**: React Fast Refresh for instant updates

### Build Output
- **Directory**: `dist/`
- **Ignored by Git**: Listed in `.gitignore`
- **Optimized**: Minified and bundled for production

---

## Code Conventions & Best Practices

### File Naming
- **Components**: PascalCase (e.g., `Button.jsx`, `HomePage.jsx`)
- **Utilities**: camelCase (if applicable)
- **Extensions**: `.jsx` for all React components

### Component Structure
```javascript
// 1. Imports
import { useState } from 'react';
import ComponentName from './components/ComponentName';

// 2. Component definition
const MyComponent = ({ prop1, prop2 }) => {
  // 3. Hooks
  const [state, setState] = useState(initialValue);

  // 4. Event handlers
  const handleEvent = () => {
    // logic
  };

  // 5. Render
  return (
    <div>
      {/* JSX */}
    </div>
  );
};

// 6. Export
export default MyComponent;
```

### Styling Conventions
- **Tailwind CSS**: Primary styling method using utility classes
- **Responsive Design**: Mobile-first approach
- **Color Scheme**:
  - Primary: Blue (blue-600, blue-700)
  - Success/Income: Green (green-600, green-700)
  - Danger/Expense: Red (red-600, red-700)
  - Secondary: Gray (gray-600, gray-700)
  - Admin: Purple (purple-500, purple-700)

### Button Variants (`src/components/atoms/Button.jsx:3-8`)
```javascript
const variants = {
  primary: "bg-blue-600 hover:bg-blue-700 text-white",
  secondary: "bg-gray-600 hover:bg-gray-700 text-white",
  success: "bg-green-600 hover:bg-green-700 text-white",
  danger: "bg-red-600 hover:bg-red-700 text-white"
};
```

### Form Validation
- **Client-side only**: No server validation (local-only app)
- **Required fields**: Checked in `handleSubmit` functions
- **User feedback**: Alert dialogs for validation errors
- **Example** (`src/components/organisms/TransactionForm.jsx:28-32`):
```javascript
if (!formData.category || !formData.description || !formData.amount) {
  alert('⚠️ Mohon lengkapi semua field!');
  return;
}
```

### Currency Formatting
```javascript
parseFloat(transaction.amount).toLocaleString('id-ID')
```
- Uses Indonesian locale for number formatting
- Displays as: `5.000.000` for 5 million

---

## ESLint Configuration

### Rules (`eslint.config.js:25-27`)
```javascript
rules: {
  'no-unused-vars': ['error', { varsIgnorePattern: '^[A-Z_]' }],
}
```

**Key Points**:
- Unused variables are errors (except those matching `^[A-Z_]`)
- React Hooks rules enabled (recommended-latest)
- React Refresh plugin for HMR
- ECMAScript 2020+ features supported

---

## Git Workflow & Branching

### Current Branch
- **Active Branch**: `claude/claude-md-mi1nvoag1psu1ekm-01KhTmE2rHR2esmw38xnhSiV`
- **Branch Pattern**: All Claude AI branches must start with `claude/` and end with session ID
- **Status**: Clean working directory

### Commit Guidelines
```bash
# Good commit messages
git commit -m "Add transaction deletion feature for admin users"
git commit -m "Fix date picker default value bug"
git commit -m "Update summary cards calculation logic"

# Bad commit messages (avoid)
git commit -m "fix"
git commit -m "update"
git commit -m "changes"
```

### Git Operations
- **Push**: Always use `git push -u origin <branch-name>`
- **Fetch**: Prefer specific branches `git fetch origin <branch-name>`
- **Retry Logic**: Network failures retry up to 4 times with exponential backoff

---

## AI Assistant Guidelines

### When Modifying This Project

#### 1. Respect the Architecture
- **Maintain Atomic Design**: Add new components in the correct directory (atoms/molecules/organisms)
- **Component Placement**:
  - `atoms/` - Single-purpose, highly reusable elements
  - `molecules/` - Combination of 2-3 atoms
  - `organisms/` - Complex, feature-specific components
  - `pages/` - Full page layouts

#### 2. Authentication & Authorization
- **Always check `isLoggedIn`** from `useAuth()` before rendering admin features
- **Protect sensitive routes** with `<ProtectedRoute>` wrapper
- **Guest vs Admin**:
  - Guests: Can view and add transactions
  - Admins: Full CRUD + analytics dashboard

#### 3. State Management
- **Transaction state lives in `App.jsx`** - Don't create duplicate state
- **Use Context for global state** (currently only AuthContext)
- **Props for data flow** - Pass transaction handlers down
- **Avoid prop drilling** by using composition or Context when needed

#### 4. Styling
- **Use Tailwind classes** - Avoid writing custom CSS unless absolutely necessary
- **Follow existing color scheme** (blue, green, red, gray, purple)
- **Maintain responsive design** - Test on mobile and desktop
- **Use existing Button variants** - Don't create inline button styles

#### 5. Forms & Validation
- **Always validate user input** before processing
- **Provide clear error messages** in Indonesian (project language)
- **Reset forms after submission**
- **Use FormField molecule** for consistent form UI

#### 6. Data Handling
- **IDs**: Generate using `Date.now()` (simple unique ID)
- **Dates**: Use ISO format `YYYY-MM-DD`
- **Amounts**: Store as strings, parse for calculations
- **Categories**: Keep synchronized between form options and transaction types

#### 7. Routing
- **Public routes**: `/`, `/about`, `/login`, `/input`
- **Protected routes**: `/admin`, `/edit/:id`
- **Navigation**: Use `useNavigate()` hook, not `<Link>` for programmatic navigation
- **URL parameters**: Access via `useParams()` for `/edit/:id`

#### 8. Code Quality
- **Run ESLint** before committing: `npm run lint`
- **Check for unused variables** (enforced by ESLint)
- **Use descriptive variable names** in Indonesian or English
- **Comment complex logic** but keep comments minimal

#### 9. Testing Checklist
Before submitting changes:
- [ ] Test as Guest user (not logged in)
- [ ] Test as Admin user (logged in)
- [ ] Verify route protection works
- [ ] Check responsive design (mobile + desktop)
- [ ] Run `npm run build` to ensure no build errors
- [ ] Run `npm run lint` to check for linting issues

#### 10. Common Patterns to Follow

**Adding a new page:**
```javascript
// 1. Create component in src/pages/
// 2. Add route in src/App.jsx
// 3. Update Navbar if needed (src/components/organisms/Navbar.jsx)
```

**Adding a new form field:**
```javascript
// Use FormField molecule for consistency
<FormField
  label="Field Label"
  type="text|number|date|select"
  name="fieldName"
  value={formData.fieldName}
  onChange={handleChange}
  required
/>
```

**Adding a new transaction category:**
```javascript
// Update categoryOptions in src/components/organisms/TransactionForm.jsx
// Ensure it's in the correct type (pemasukan or pengeluaran)
```

**Conditional rendering based on auth:**
```javascript
const { isLoggedIn } = useAuth();

{isLoggedIn ? (
  <AdminFeature />
) : (
  <GuestMessage />
)}
```

### What NOT to Do

- **Don't bypass authentication** - Always respect protected routes
- **Don't modify AuthContext credentials** without discussing with user
- **Don't add external state management** (Redux, Zustand) without justification
- **Don't break Atomic Design** - Keep components in correct directories
- **Don't use inline styles** - Use Tailwind classes
- **Don't remove existing transactions** - They serve as demo data
- **Don't add backend integration** - This is a frontend-only project
- **Don't persist state** - Current design is session-based only
- **Don't modify build configuration** without discussing first
- **Don't change language** - Keep UI in Indonesian (Bahasa Indonesia)

---

## Common Tasks & Solutions

### Adding a New Transaction Category

**File**: `src/components/organisms/TransactionForm.jsx:47-63`

1. Locate the `categoryOptions` constant
2. Add to appropriate array (`pemasukan` or `pengeluaran`)
3. Follow existing format: `{ value: 'Name', label: 'Name' }`

### Adding Analytics to Admin Dashboard

**File**: `src/components/organisms/AdminAnalytics.jsx`

1. Receive `transactions` prop
2. Calculate metrics using `reduce()` or `filter()`
3. Display in card or chart format
4. Use Tailwind for styling

### Adding Form Validation

**Pattern**:
```javascript
const handleSubmit = (e) => {
  e.preventDefault();

  // Validation
  if (!field1 || !field2) {
    alert('⚠️ Error message in Indonesian');
    return;
  }

  // Process data
  onSubmit(formData);

  // Reset form
  setFormData(initialState);
};
```

### Formatting Currency

**Use this pattern**:
```javascript
const formatted = `Rp ${parseFloat(amount).toLocaleString('id-ID')}`;
// Output: Rp 5.000.000
```

### Accessing Route Parameters

```javascript
import { useParams } from 'react-router-dom';

const EditPage = ({ transactions, onUpdateTransaction }) => {
  const { id } = useParams();
  const transaction = transactions.find(t => t.id === parseInt(id));
  // ...
};
```

---

## Future Enhancement Opportunities

These features could be added while maintaining the current architecture:

1. **LocalStorage Persistence**: Save transactions and auth state to browser storage
2. **Export Functionality**: Export transactions to CSV/Excel
3. **Date Range Filtering**: Filter transactions by date range
4. **Category Management**: Allow users to add custom categories
5. **Multi-user Support**: Multiple user accounts with separate transaction lists
6. **Charts & Graphs**: Visualize spending patterns over time
7. **Budget Tracking**: Set and monitor monthly budgets by category
8. **Receipt Upload**: Attach images to transactions
9. **Search & Filter**: Advanced filtering by category, amount, description
10. **Dark Mode**: Toggle between light and dark themes

**Note**: Any enhancements should maintain the Atomic Design pattern and existing authentication model.

---

## Troubleshooting

### Common Issues

**Issue**: Changes not reflecting in browser
- **Solution**: Check HMR console, try hard refresh (Ctrl+Shift+R)

**Issue**: Routing not working
- **Solution**: Ensure `BrowserRouter` wraps all routes in `App.jsx`

**Issue**: Protected route redirects even when logged in
- **Solution**: Check `AuthContext` state, verify `login()` returns `true`

**Issue**: Transactions not updating
- **Solution**: Verify CRUD handlers in `App.jsx` are passed correctly via props

**Issue**: Build fails
- **Solution**: Run `npm run lint`, fix errors, check for unused imports

**Issue**: Styling not applying
- **Solution**: Ensure Tailwind is imported in `index.css`, check class names

---

## Contact & Resources

### Project Information
- **Project Type**: Academic (UTS Project)
- **Language**: Indonesian (Bahasa Indonesia)
- **Framework**: React 19 + Vite 7
- **License**: Not specified

### Useful Links
- [React Documentation](https://react.dev)
- [Vite Documentation](https://vitejs.dev)
- [Tailwind CSS Documentation](https://tailwindcss.com)
- [React Router Documentation](https://reactrouter.com)

---

**Last Updated**: 2025-11-16
**Version**: 1.0.0
**Maintained By**: AI Assistants following this guide
