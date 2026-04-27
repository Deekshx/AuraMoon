# AuraMoon Period Tracker 🌙

A beautiful, feature-rich menstrual cycle tracking application with AI chat support, educational content, and relaxation games. Built with React, TypeScript, Tailwind CSS, and Vite.

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Status](https://img.shields.io/badge/status-Production%20Ready-brightgreen.svg)

---

## ✨ Features

### 📊 Period Tracking
- **Smart Calendar:** Visual cycle tracking with automatic phase prediction
- **Countdown Timer:** Know exactly when your next period is coming
- **Phase Information:** Real-time display of current menstrual cycle phase
- **Cycle Analytics:** Automatic calculation of average cycle length

### 🎮 Wellness Games
- **Breathing Exercise:** 4-7-8 breathing technique for stress relief
- **Cat Care:** Interactive pet care game for relaxation
- **Bubble Pop:** Fun bubble-popping stress relief game

### 💬 AI Assistant
- Intelligent chatbot for period-related questions
- Personalized health recommendations
- Cycle phase-specific advice
- 24/7 availability for health queries

### 📚 Educational Content
- **Cycle Phases:** Learn about Menstrual, Follicular, Ovulatory, and Luteal phases
- **Nutrition Guide:** Phase-specific nutrition recommendations
- **Exercise Tips:** Optimal exercises for each cycle phase
- **Health Information:** Comprehensive period health education

### 👤 Profile Management
- **Period Tracking:** Log your period dates easily
- **Custom Cycle Length:** Input your personal cycle information
- **Data Persistence:** All data saved locally in your browser
- **Privacy First:** No data sent to external servers

---

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ or npm 8+
- Git (optional, for cloning)

### Installation & Running

```bash
# Clone the repository
git clone https://github.com/Deekshx/AuraMoon-PeriodTrackerweb.git
cd AuraMoon-PeriodTrackerweb

# Install dependencies
npm install

# Start development server
npm run dev

# Open browser to http://localhost:8080
```

### Build for Production

```bash
# Create optimized production build
npm run build

# Preview production build
npm run preview

# Deploy the 'dist' folder to your hosting provider
```

---

## 📱 Pages & Navigation

### Available Routes

| Route | Page | Description |
|-------|------|-------------|
| `/` | Home | Main dashboard with cycle overview |
| `/calendar` | Calendar | Visual period tracking |
| `/games` | Games | Relaxation games for stress relief |
| `/info` | Information | Educational content about cycles |
| `/chat` | Chat | AI-powered health assistant |
| `/profile` | Profile | Personal cycle tracking settings |

### Navigation

- **Fixed bottom navigation bar** for easy access to all pages
- **Mobile-optimized** with touch-friendly buttons
- **Active state indicators** showing current page

---

## 🏗️ Project Structure

```
src/
├── components/
│   ├── AIChatBox.tsx              # AI chatbot interface
│   ├── Navigation.tsx             # Bottom navigation bar
│   ├── PeriodCalendar.tsx         # Calendar component
│   ├── PeriodCountdown.tsx        # Countdown timer
│   ├── PeriodPhaseInfo.tsx        # Phase information display
│   ├── StarryBackground.tsx       # Animated background
│   ├── games/
│   │   ├── BreathingGame.tsx      # Breathing exercise
│   │   ├── BubblePopGame.tsx      # Bubble pop game
│   │   └── CatGame.tsx            # Cat care game
│   └── ui/                        # shadcn/ui components
├── pages/
│   ├── Index.tsx                  # Home page
│   ├── CalendarPage.tsx           # Calendar page
│   ├── ChatPage.tsx               # Chat page
│   ├── GamesPage.tsx              # Games page
│   ├── InfoPage.tsx               # Info page
│   ├── ProfilePage.tsx            # Profile page
│   └── NotFound.tsx               # 404 page
├── context/
│   └── PeriodContext.tsx          # Global period data context
├── lib/
│   ├── period-utils.ts            # Period calculation utilities
│   └── utils.ts                   # Helper functions
├── hooks/
│   ├── use-mobile.tsx             # Mobile detection hook
│   └── use-toast.ts               # Toast notification hook
├── App.tsx                        # Main app component
├── main.tsx                       # Entry point
└── index.css                      # Global styles
```

---

## 🛠️ Technology Stack

### Frontend
- **React 18.3.1** - UI library
- **TypeScript** - Type safety
- **Vite 5.4** - Fast build tool
- **Tailwind CSS 3.4** - Utility-first CSS
- **React Router 6.26** - Routing

### UI Components
- **shadcn/ui** - High-quality UI components
- **Radix UI** - Accessible component primitives
- **Lucide React** - Beautiful icons
- **Sonner** - Toast notifications

### Data & State
- **React Context API** - Global state management
- **React Query 5.56** - Server state management
- **date-fns** - Date manipulation
- **localStorage** - Client-side data persistence

### Form & Validation
- **React Hook Form 7.53** - Efficient form handling
- **Zod 3.23** - TypeScript-first schema validation

---

## 🎨 Design Features

- **Aurora-themed UI** with purple and pink gradients
- **Animated starry background** for immersive experience
- **Dark mode** optimized for night usage
- **Responsive design** for all screen sizes
- **Smooth animations** and transitions
- **Accessibility-first** approach with ARIA labels

---

## 💾 Data Storage

- **LocalStorage:** All user data saved locally in browser
- **No backend:** Complete privacy, no data collection
- **Automatic sync:** Data persists across sessions
- **Export ready:** Easy to implement data export feature

---

## 🚀 Deployment Options

### **Recommended: Vercel (FREE)**
```bash
# 1. Push to GitHub
# 2. Go to vercel.com
# 3. Import your GitHub repository
# 4. Deploy!
```

### Alternative Platforms
- **Netlify** - Free tier with auto-deployments
- **Firebase Hosting** - Free with Google account
- **GitHub Pages** - Free GitHub native hosting
- **Traditional Hosting** - AWS, DigitalOcean, etc.

See [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) for detailed instructions.

---

## 📊 Performance

- **Optimized Build:**
  - 424.48 kB JavaScript (131.78 kB gzipped)
  - 64.48 kB CSS (11.22 kB gzipped)
  
- **Fast Load Times:**
  - Lazy route loading
  - Tree-shaking of unused code
  - Optimized images
  - CSS minification

---

## 🔒 Privacy & Security

✅ **Privacy-First Design:**
- All data stored locally on user's device
- No data collection or tracking
- No external API calls for personal data
- HIPAA-friendly implementation

✅ **Security Features:**
- No sensitive data transmission
- XSS protection through React
- CSRF protection with SPA architecture
- Secure by default

---

## 🐛 Troubleshooting

### Port Already in Use
```bash
# Use a different port
npm run dev -- --port 3000
```

### Dependencies Installation Issues
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm cache clean --force
npm install
```

### LocalStorage Not Working
- Check if running on HTTPS
- Clear browser cache and cookies
- Try in private/incognito window
- Check browser storage quota

---

## 🤝 Contributing

Contributions are welcome! Please feel free to:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

---

## 📄 License

This project is open source and available under the MIT License.

---

## 💬 Support & Credits

- **Developer:** Uma Deekshitha
- **Created:** 2025
- **GitHub:** [Deekshx](https://github.com/Deekshx)

### Special Thanks
- shadcn/ui for amazing components
- React community for incredible tools
- All contributors and supporters

---

## 🎯 Roadmap

### Coming Soon
- [ ] Multi-language support
- [ ] Community features
- [ ] Advanced analytics
- [ ] API integration for sync
- [ ] Mobile app versions
- [ ] Wearable integration
- [ ] Push notifications
- [ ] Dark/Light theme toggle

---

## 📞 Questions?

For questions or support:
- Create an issue on GitHub
- Check the [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)
- Review the [Documentation](./docs)

---

**Made with 💜 for menstruators everywhere**

---

## ⭐ Star & Follow

If you find this project helpful, please consider:
- ⭐ Starring the repository
- 🔄 Sharing with others
- 💬 Providing feedback
- 🤝 Contributing

Thank you! 🌙✨
