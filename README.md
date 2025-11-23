# 🍩 Donut SMP - Money Methods & Guides Website

A comprehensive website for Donut SMP players featuring money-making methods, base finder tools, auction house flipping guides, calculators, and an admin panel.

## ✨ Features

### 📊 Dashboard
- Live server status with real-time player count
- Server statistics (TPS, uptime, trades)
- Online players list
- Market trends and top players

### 💰 Money Methods
- Farming & Mining guides
- Mob farm strategies
- Villager trading hubs
- Enderman farms
- Slime farms
- Fishing farms
- **All farms show average profit/hour ranges**

### 🗺️ Base Finder
- Biome analysis guide
- Resource proximity calculator
- Hidden base strategies
- Base location finder tools

### 🏪 Auction House
- Live flipping methods
- Current best items to flip
- Flipping strategy guide
- AI-powered price tracker

### 🧮 Calculators
- Profit calculator
- Time-based earnings calculator
- Auction house flipping calculator
- Currency converter

### 🛠️ Tools
- Coordinate calculator
- Server time converter
- Random item generator
- XP calculator
- Seed analyzer
- Location backup manager

### 🔐 Admin Panel
- Visitor tracking with IP addresses
- Block/unblock users
- Real-time statistics
- Search and filter visitors

### 🤖 AI Chat Assistant
- Interactive chat for server questions
- Context-aware responses
- Help with money methods, base finding, and more

## 🚀 Setup

1. **Clone or download this repository**
   ```bash
   git clone https://github.com/yourusername/donut-smp-website.git
   cd donut-smp-website
   ```

2. **Open `index.html` in a web browser**
   - Simply double-click `index.html` or
   - Use a local server: `python -m http.server 8000` then visit `http://localhost:8000`

3. **Configure Server Settings** (Optional)
   - Open `index.html` in a text editor
   - Find `DONUT_SMP_CONFIG` section (around line 1245)
   - Update `serverIP` with your Minecraft server address
   - Set `usePublicAPI: true` to enable real player count

4. **Configure Discord Webhook** (Optional)
   - Find `sendDiscordWebhook()` function
   - Update the webhook URL with your Discord webhook

5. **Set Admin IP** (Optional)
   - Find `ADMIN_CONFIG` section
   - Update `adminIP` with your IP address

## 📁 File Structure

```
donut-smp-website/
├── index.html          # Main website file
├── README.md           # This file
├── .gitignore          # Git ignore file
└── example-api-server.js  # Example backend server (optional)
```

## 🎨 Customization

### Colors
The website uses a yellow and black color scheme. To change colors:
- Search for `#FFD700` (yellow) and `#000000` (black) in `index.html`
- Replace with your preferred colors

### Server Integration
To connect to a real Minecraft server API:
1. Set up a backend server (see `example-api-server.js`)
2. Update `API_CONFIG.baseUrl` in `index.html`
3. Set `useRealAPI: true`

## 🔧 Technologies Used

- **HTML5** - Structure
- **CSS3** - Styling with animations
- **JavaScript** - Functionality and interactivity
- **LocalStorage** - Data persistence
- **Discord Webhooks** - Visitor notifications

## 📝 Notes

- All data is stored locally in the browser (LocalStorage)
- No backend required for basic functionality
- Real server data requires API integration
- Admin panel only accessible from configured admin IP

## 🌐 Deployment

### GitHub Pages
1. Push to GitHub
2. Go to repository Settings > Pages
3. Select source branch (usually `main`)
4. Your site will be live at `https://yourusername.github.io/donut-smp-website`

### Other Hosting
- Upload `index.html` to any web hosting service
- No build process required - works as static HTML

## 📄 License

This project is open source and available for personal use.

## 🤝 Contributing

Feel free to fork, modify, and use this project for your own Minecraft server!

## ⚠️ Disclaimer

This website is for educational and entertainment purposes. Make sure to comply with your server's rules and guidelines.

---

Made with ❤️ for Donut SMP players

