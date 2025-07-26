# 🥷 Flying Ninja Game

![Flying Ninja Game](frontend/public/ninja.png)

## 📖 Overview

Flying Ninja is an exciting 2D side-scrolling game that brings the thrill of ninja agility to your screen! Guide your ninja through challenging obstacles and aim for the highest score in this addictive and fun-filled adventure.

## 🎮 Game Features

- **Simple Controls**: Use the spacebar to control your ninja's movement
- **Dynamic Obstacles**: Navigate through continuously generated obstacles
- **Score System**: Earn points for each successfully dodged obstacle
- **Global Leaderboard**: Compete with players worldwide and showcase your skills
- **Smooth Graphics**: Enjoy fluid animations and responsive gameplay
- **Cross-Platform**: Play on any modern web browser

## 🎯 How to Play

1. Press spacebar to make your ninja jump/fly upward
2. Release spacebar to let your ninja descend
3. Avoid hitting the obstacles
4. Each successfully passed obstacle awards you points
5. Try to achieve the highest score possible
6. Add your score to the global leaderboard when the game ends

## 🚀 Getting Started

### Quick Start with ICP Ninja
The fastest way to start playing is through ICP Ninja:
1. Click the "Run" button in the upper right corner
2. The game will be deployed instantly to the mainnet
3. Start playing immediately!

[![Open in ICP Ninja](https://icp.ninja/assets/open.svg)](https://icp.ninja/i?g=https://github.com/izakivengeance/OFU)

### Local Development Setup

#### Prerequisites
- Internet Computer SDK (IC SDK)
- Node.js and npm
- Modern web browser

#### Installation Steps

1. **Install IC SDK**
   ```bash
   # Follow the installation guide at
   https://internetcomputer.org/docs/building-apps/getting-started/install
   ```

2. **Get the Project**
   - Option 1: Download from ICP Ninja using the 'Download files' button
   - Option 2: Clone from GitHub repository

3. **Setup Project**
   ```bash
   # Navigate to project directory
   cd flying-ninja

   # Install dependencies
   npm install
   ```

4. **Launch Local Development**
   ```bash
   dfx start --background --clean && dfx deploy
   ```

## 🛡️ Security Notes

For developers building upon this project:
- Review the [ICP security best practices](https://internetcomputer.org/docs/building-apps/security/overview)
- Implement additional security measures as needed
- Regularly update dependencies
- Test thoroughly before deployment

## 🔧 Technical Stack

- **Frontend**: React.js with Vite
- **Backend**: Internet Computer (IC) canister
- **Smart Contracts**: Rust
- **Deployment**: ICP Network

## 🐛 Troubleshooting

Common issues and solutions:

1. **Game not loading?**
   - Check your internet connection
   - Clear browser cache
   - Ensure JavaScript is enabled

2. **Controls not responding?**
   - Make sure your keyboard's spacebar is working
   - Check if any other keys are stuck
   - Try refreshing the page

3. **Deployment issues?**
   - Verify IC SDK installation
   - Check network connectivity
   - Ensure all dependencies are installed

## 🤝 Contributing

We welcome contributions! Here's how you can help:
- Report bugs
- Suggest new features
- Submit pull requests
- Share the game with others

## 🌟 Credits

- Game assets and artwork created for Flying Ninja
- Built with love for the ICP community
- Special thanks to all contributors and players
