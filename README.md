# SS Surya Graphics Showcase

A modern, responsive website showcasing SS Surya Graphics services and portfolio built with React, TypeScript, Tailwind CSS, and Vite.

## 🚀 Features

- **Modern Design**: Clean, professional design with Tailwind CSS
- **Responsive**: Mobile-first responsive design
- **Fast**: Built with Vite for optimal performance
- **TypeScript**: Full type safety
- **Component Library**: Built with shadcn/ui components
- **SEO Optimized**: Meta tags and proper routing

## 🛠️ Tech Stack

- **Frontend**: React 18 + TypeScript
- **Styling**: Tailwind CSS + shadcn/ui
- **Build Tool**: Vite
- **Routing**: React Router DOM
- **Icons**: Lucide React
- **Forms**: React Hook Form + Zod validation

## 📦 Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd erode-graphics-showcase-main

# Install dependencies
npm install

# Start development server
npm run dev
```

## 🚀 Deployment

### Netlify (Recommended)

1. **Connect to Netlify**:
   - Push your code to GitHub
   - Connect your GitHub repository to Netlify
   - Netlify will automatically detect the build settings

2. **Build Settings** (Auto-detected):
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Node version: 18

3. **Environment Variables** (if needed):
   - Add any environment variables in Netlify dashboard

4. **Custom Domain**:
   - Configure your custom domain in Netlify settings

### Manual Deployment

```bash
# Build for production
npm run build:prod

# Preview build
npm run preview

# Deploy to any static hosting service
```

### Vercel Alternative

The project also includes `vercel.json` configuration for easy deployment on Vercel.

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── ui/             # shadcn/ui components
│   └── Layout.tsx      # Main layout component
├── pages/              # Page components
├── assets/             # Images and static assets
├── hooks/              # Custom React hooks
├── lib/                # Utility functions
└── main.tsx           # App entry point
```

## 🎨 Customization

### Colors
Update the color scheme in `tailwind.config.ts` and `src/index.css`.

### Content
Modify the content in respective page components under `src/pages/`.

### Images
Replace images in `src/assets/` and `src/portfolio_images/`.

## 📱 Responsive Design

The website is fully responsive with breakpoints:
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

## 🚀 Performance Optimizations

- Code splitting with manual chunks
- Optimized image loading
- CSS and JS minification
- Proper caching headers
- Lazy loading for components

## 🔧 Development

```bash
# Development server
npm run dev

# Build for development
npm run build:dev

# Build for production
npm run build:prod

# Type checking
npm run type-check

# Linting
npm run lint

# Preview production build
npm run preview
```

## 📄 License

© 2025 SS Surya Graphics. All rights reserved.

## 🤝 Support

For support or questions, please contact SS Surya Graphics.
