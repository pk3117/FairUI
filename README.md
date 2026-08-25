# FairUI - Hackathon Frontend Template

A modern React + Tailwind CSS frontend template built with Vite for hackathons and rapid prototyping.

## Features

- ⚛️ **React 18** - Modern React with hooks
- 🎨 **Tailwind CSS** - Utility-first CSS framework
- 🚀 **Vite** - Fast build tool and development server
- 📱 **Responsive Design** - Mobile-first approach
- 🛣️ **React Router** - Client-side routing
- 📁 **Organized Structure** - Clean project organization

## Project Structure

```
FairUI-frontend/
├── index.html              # Entry HTML file
├── package.json            # Dependencies and scripts
├── vite.config.js          # Vite configuration
├── tailwind.config.js      # Tailwind CSS configuration
├── postcss.config.js       # PostCSS configuration
└── src/
    ├── main.jsx            # Application entry point
    ├── App.jsx             # Main App component with routing
    ├── index.css           # Global styles with Tailwind
    ├── components/
    │   └── layout/
    │       ├── Navbar.jsx  # Navigation component
    │       └── Footer.jsx  # Footer component
    ├── pages/              # Page components (to be added)
    ├── components/         # Reusable components (to be added)
    ├── utils/
    │   └── dummyData.js    # Dummy data for prototyping
    └── hooks/              # Custom React hooks (to be added)
```
<img width="1918" height="922" alt="Screenshot 2026-04-20 091613" src="https://github.com/user-attachments/assets/15ab348f-5389-42aa-be2e-6de5aab6531b" />

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or yarn

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Available Routes

- `/` - Home page
- `/dashboard` - Dashboard page
- `/about` - About page

## Customization

### Colors

The project includes a custom color palette in `tailwind.config.js`:
- **Primary**: Blue shades (`primary-50` to `primary-900`)
- **Secondary**: Slate shades (`secondary-50` to `secondary-900`)
- **Accent**: Fuchsia shades (`accent-50` to `accent-900`)

### Adding New Pages

1. Create a new component in `src/pages/`
2. Add a route in `src/App.jsx`:

```jsx
import MyPage from './pages/MyPage'

// Add to Routes:
<Route path="/my-page" element={<MyPage />} />
```

### Adding Dummy Data

Add your dummy data to `src/utils/dummyData.js` and import it where needed:

```jsx
import { users, products } from '../utils/dummyData'
```

## Tech Stack

- **React** - UI Library
- **Tailwind CSS** - CSS Framework
- **Vite** - Build Tool
- **React Router DOM** - Routing

## License

MIT License - Feel free to use for your hackathon projects!

