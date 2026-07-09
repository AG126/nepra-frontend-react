# NPera - Smart Vehicle Authorization Platform

NPera (National Permit Era) is a premium, modern website for a smart vehicle authorization platform. This is a fully responsive, production-ready website built with React 18, Vite, Tailwind CSS, and Framer Motion.

## 🌟 Features

- **Modern Premium Design**: Glassmorphism effects, smooth animations, and elegant UI
- **Fully Responsive**: Mobile, tablet, and desktop optimized
- **High Performance**: Built with Vite for fast development and production builds
- **Smooth Animations**: Powered by Framer Motion for delightful user interactions
- **SEO Optimized**: Proper semantic HTML and meta tags
- **Accessibility**: WCAG compliant with proper ARIA labels
- **TypeScript**: Type-safe React components

## 📋 Pages

### 1. Home Page
- **Navbar**: Animated logo, navigation links, mobile hamburger menu
- **Hero Section**: Futuristic design with animated background particles
- **Features Section**: 4 premium feature cards with scroll animations
- **Timeline/How It Works**: Beautiful step-by-step process visualization
- **Carousel**: Auto-playing carousel with navigation controls
- **Vision Section**: Mission statement with metrics
- **CTA Section**: Call-to-action for registration
- **Future Integration**: Information about upcoming hardware
- **Footer**: Links and social media

### 2. Register Page
- **Premium Registration Form**
  - Full Name validation
  - Mobile number validation (Indian format)
  - License number validation (Indian DL format)
  - Vehicle registration number validation
  - Terms & Conditions agreement
  - Real-time error messages
  - Success animation on submission

## 🛠 Tech Stack

- **React 18**: UI library
- **Vite**: Build tool and dev server
- **TypeScript**: Type safety
- **Tailwind CSS**: Utility-first CSS framework
- **Framer Motion**: Animation library
- **React Router DOM**: Client-side routing
- **Swiper**: Carousel/slider functionality
- **Lucide React**: Icon library

## 🎨 Design System

### Color Palette
- **Primary**: `#0066FF` (Bright Blue)
- **Dark**: `#0A1929` (Deep Navy)
- **Dark Light**: `#1a2332` (Light Navy)
- **Text Secondary**: `#8892AA` (Light Gray)
- **White**: `#FFFFFF`

### Typography
- **Display Font**: Poppins (headers)
- **Body Font**: Inter (body text)

### Effects
- Glassmorphism with backdrop blur
- Soft glowing effects
- Smooth transitions and animations
- Animated gradient backgrounds
- Particle network animations

## 📦 Installation

### Prerequisites
- Node.js 16+ and npm/yarn

### Setup

1. **Extract the project**
```bash
unzip npera-website.zip
cd npera-website
```

2. **Install dependencies**
```bash
npm install
# or
yarn install
# or
pnpm install
```

3. **Start development server**
```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

The application will open at `http://localhost:3000`

## 🚀 Build & Deploy

### Build for production
```bash
npm run build
# or
yarn build
```

The optimized build will be in the `dist` folder.

### Preview production build
```bash
npm run preview
# or
yarn preview
```

## 📂 Project Structure

```
npera-website/
├── src/
│   ├── components/
│   │   ├── Navbar.tsx              # Navigation bar with mobile menu
│   │   ├── NperaLogo.tsx           # Animated logo component
│   │   ├── Hero.tsx                # Hero section
│   │   ├── HeroIllustration.tsx    # Futuristic SVG illustration
│   │   ├── Features.tsx            # Feature cards section
│   │   ├── Timeline.tsx            # How it works timeline
│   │   ├── Carousel.tsx            # Feature carousel
│   │   ├── Vision.tsx              # Mission/vision section
│   │   ├── CTA.tsx                 # Call-to-action section
│   │   ├── FutureIntegration.tsx   # Future roadmap info
│   │   ├── RegisterForm.tsx        # Registration form
│   │   ├── Footer.tsx              # Footer component
│   │   └── ParticleBackground.tsx  # Animated particle background
│   ├── pages/
│   │   ├── Home.tsx                # Home page
│   │   └── Register.tsx            # Registration page
│   ├── App.tsx                     # Main app with routing
│   ├── main.tsx                    # React entry point
│   └── index.css                   # Global styles
├── index.html                      # HTML entry point
├── package.json                    # Dependencies
├── tailwind.config.js              # Tailwind configuration
├── postcss.config.js               # PostCSS configuration
├── vite.config.ts                  # Vite configuration
├── tsconfig.json                   # TypeScript configuration
└── README.md                       # This file
```

## 🎯 Key Features Explained

### 1. Responsive Design
- Mobile-first approach
- Tailored breakpoints for mobile, tablet, and desktop
- Touch-friendly buttons and interactive elements
- Optimized navbar with hamburger menu

### 2. Animations
- Page load animations with staggered effects
- Scroll-triggered animations for sections
- Hover effects on interactive elements
- Smooth page transitions
- Particle background with network connections

### 3. Form Validation
- Real-time validation feedback
- Format validation for:
  - Mobile numbers (Indian format: 10 digits starting with 6-9)
  - License numbers (Indian DL format)
  - Vehicle registration numbers
- Success animation on form submission
- Error messages with icons

### 4. Performance Optimizations
- Code splitting with Vite
- Lazy loading of components
- Optimized CSS with Tailwind
- Efficient animations
- Image optimization ready

## 🔧 Customization

### Change Brand Colors
Edit `tailwind.config.js`:
```javascript
colors: {
  'primary': '#0066FF',  // Change this
  'dark': '#0A1929',     // And this
}
```

### Modify Animations
Edit specific component files to adjust animation timing and effects. Framer Motion documentation: https://www.framer.com/motion/

### Update Content
Simply edit the text in respective component files. All content is centralized and easy to find.

## 📱 Responsive Breakpoints

- **Mobile**: < 640px (sm)
- **Tablet**: 640px - 1024px (md)
- **Desktop**: 1024px+ (lg)

## ♿ Accessibility

- Semantic HTML structure
- ARIA labels for interactive elements
- Keyboard navigation support
- Color contrast compliance
- Reduced motion support with `prefers-reduced-motion`

## 📊 Browser Support

- Chrome/Edge: Latest 2 versions
- Firefox: Latest 2 versions
- Safari: Latest 2 versions
- Mobile browsers: Latest versions

## 📝 Form Validation Rules

### Full Name
- Minimum 3 characters
- No numbers or special characters allowed

### Mobile Number
- Must be 10 digits
- Must start with 6-9 (Indian format)

### License Number
- Format: AA01AB1234561234561 (Indian DL format)
- Alphanumeric with specific pattern

### Vehicle Number
- Format: MH02AB1234 (Indian registration format)
- State code + 2 digits + letters + numbers

## 🚢 Deployment

### Vercel (Recommended)
1. Push code to GitHub
2. Connect repository to Vercel
3. Vercel auto-detects Vite config
4. Deploy with one click

### Netlify
1. Connect GitHub repository
2. Set build command: `npm run build`
3. Set publish directory: `dist`
4. Deploy automatically on push

### Docker
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "run", "preview"]
```

## 📄 License

This project is created for NPera - The Revolution in Smart Vehicle Authorization.

## 🤝 Support

For issues or questions, please refer to the component documentation or React/Vite documentation.

---

**Created with ❤️ for NPera**
