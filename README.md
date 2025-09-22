# 🚀 React Portfolio Website

A modern, responsive portfolio website built with React.js featuring smooth animations, mobile-first design, and interactive components. This project showcases a complete developer portfolio with sections for services, skills, projects, and contact information.

## 📸 Screenshots

### Desktop Views

#### 🏠 Landing Section
![Landing Section](Landing.png)
*Hero section with responsive design and beautiful gradient backgrounds*

#### ⚙️ Services Section
![Services Section](services.png)
*4-column service cards layout showcasing offered services*

#### 🛠️ Skills Section
![Skills Section](skills.png)
*Technical skills showcase with modern card design*

#### 💼 Portfolio Section
![Portfolio Section](porject.png)
*Project gallery displaying completed works and case studies*

#### 📧 Contact Section
![Contact Section](contact.png)
*Contact form and information with social media links*

## ✨ Features

### 🎨 Design & UI
- **Fully Responsive Design** - Optimized for all devices (desktop, tablet, mobile)
- **Modern Gradient Backgrounds** - Beautiful gradient color schemes throughout
- **Smooth Animations** - Powered by Framer Motion for engaging user interactions
- **Mobile Sidebar Navigation** - Collapsible sidebar with burger menu for mobile devices (≤550px)
- **Progressive Image Loading** - Different images for desktop and mobile views
- **Navigation Dots** - Side navigation with active section highlighting
- **Social Media Integration** - Fixed social media links sidebar

### 📱 Mobile Optimization
- **Mobile-First Approach** - Designed primarily for mobile experience
- **Responsive Breakpoints**:
  - Large Desktop: `1200px+`
  - Desktop: `900px - 1199px`
  - Tablet: `768px - 899px`
  - Mobile: `550px - 767px`
  - Small Mobile: `≤549px`
- **Touch-Friendly Interface** - Optimized for touch interactions
- **Mobile Sidebar** - Complete navigation and social links in mobile sidebar

### 🎯 Sections
- **Home/Landing** - Hero section with responsive imagery
- **Services** - 4-column service cards layout (responsive grid)
- **Skills** - Technical skills showcase
- **Portfolio** - Project gallery and case studies
- **Contact** - Contact form and information

### ⚡ Performance
- **Optimized Bundle** - Created with Create React App
- **Smooth Scrolling** - Enhanced navigation experience
- **Lazy Loading** - Efficient resource management
- **CSS-in-JS** - Styled Components for better performance

## 🛠️ Technologies Used

### Frontend
- **React.js** (v19.1.1) - Component-based UI library
- **Styled Components** (v6.1.19) - CSS-in-JS styling solution
- **Framer Motion** (v12.23.18) - Animation library for React

### Development Tools
- **Create React App** - React application boilerplate
- **React Scripts** (v5.0.1) - Build tools and configuration
- **Testing Library** - Component testing utilities

### Assets & Images
- **Custom Graphics** - Landing.png (desktop), Landing2.png (mobile)
- **Social Icons** - SVG icons for GitHub, LinkedIn, Facebook, Instagram
- **Favicon & App Icons** - Complete PWA icon set


## 📱 Responsive Design

### Desktop View (1200px+)
- Full header navigation with logo and menu items
- 4-column service cards layout
- Large landing image (Landing.png)
- Fixed social media sidebar
- Navigation dots for section jumping

### Tablet View (768px - 1199px)
- Condensed header layout
- 3-column service cards
- Responsive image scaling
- Maintained social media and navigation elements

### Mobile View (≤767px)
- **Mobile Sidebar Navigation**:
  - Burger menu button (≤550px)
  - Slide-out sidebar with navigation links
  - Social media links in sidebar
  - Smooth open/close animations
- **Optimized Layouts**:
  - Single-column service cards
  - Mobile-specific image (Landing2.png) for screens ≤600px
  - Full-height image scaling
  - Touch-optimized button sizes

## 🎨 Styling Architecture

### Styled Components Structure
```javascript
// Example component styling
const StyledComponent = styled.div`
  // Base styles
  
  @media (max-width: 1200px) {
    // Large tablet styles
  }
  
  @media (max-width: 900px) {
    // Small tablet styles
  }
  
  @media (max-width: 768px) {
    // Mobile styles
  }
  
  @media (max-width: 550px) {
    // Small mobile styles
  }
`;
```

### Color Scheme
- **Primary Gradients**: Purple to pink (`#8b5cf6`, `#a855f7`, `#ec4899`)
- **Background Gradients**: Blue to purple (`#667eea`, `#764ba2`)
- **Accent Color**: Gold (`#FFD700`) for active states
- **Text Colors**: White and semi-transparent variants

## 🔧 Component Architecture

### Main Components
```
src/
├── components/
│   ├── Header.jsx          # Navigation & Mobile Sidebar
│   ├── Home.jsx           # Landing/Hero Section
│   ├── Services.jsx       # Services Grid
│   ├── Skills.jsx         # Skills Showcase
│   ├── Portfolio.jsx      # Project Gallery
│   ├── Contact.jsx        # Contact Form
│   ├── NavigationDots.jsx # Section Navigation
│   └── SocialMedia.jsx    # Social Links
├── App.js                 # Main App Component
└── index.js              # React DOM Entry
```

### Key Features Implementation

#### Mobile Sidebar (Header.jsx)
- Burger menu toggle for screens ≤550px
- Slide-out animation with overlay
- Navigation links with active state highlighting
- Social media integration within sidebar

#### Responsive Images (Home.jsx)
- Conditional rendering based on screen size
- Landing.png for desktop (>600px)
- Landing2.png for mobile (≤600px)
- Full-height scaling on mobile devices

#### Grid Layouts (Services.jsx)
- CSS Grid with `repeat(4, 1fr)` for desktop
- Progressive column reduction for smaller screens
- Responsive card sizing and spacing


## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Developer

**Youssef Khalfaoui**
- GitHub: [@Youssef-Khalfaoui](https://github.com/Youssef-Khalfaoui)
- LinkedIn: [Youssef Khalfaoui](https://www.linkedin.com/in/youssef-khalfaoui-1ab40a325/)

## 📧 Contact

For any questions or suggestions, feel free to reach out through the contact form on the website or via social media links.

---

⭐ If you found this project helpful, please give it a star!
