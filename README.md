# ✈️ AviSafe Pro Luxury Edition

<div align="center">

![AviSafe Pro](https://img.shields.io/badge/AviSafe-Pro%20Luxury-gold?style=for-the-badge)
![Version](https://img.shields.io/badge/version-2.0.0-blue?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)

**Premium Flight Safety Inspection System**

A cinematic aviation safety platform for checking pilot readiness, aircraft condition, environment risk, external pressure, and decision making before flight.

[Download Latest Release](../../releases) • [Report Bug](../../issues) • [Request Feature](../../issues)

</div>

---

## 🌟 Features

### 🩺 IMSAFE Checklist
Complete pilot personal readiness assessment covering:
- **I**llness - Physical health status
- **M**edication - Drug effects on performance
- **S**tress - Mental pressure evaluation
- **A**lcohol - Bottle-to-throttle compliance
- **F**atigue - Sleep and alertness check
- **E**motions - Emotional state assessment

### 🛩️ PAVE Assessment
Comprehensive flight risk management:
- **P**ilot - Currency, training, proficiency
- **A**ircraft - Airworthiness, maintenance, fuel
- **V**ironment (Environment) - Weather, terrain, airspace
- **E**xternal Pressures - Schedule, passengers, deadlines

### 🧠 DECIDE Model
Structured decision-making process:
1. **D**etect - Identify hazards
2. **E**valuate - Rate severity
3. **C**onsider - Generate options
4. **I**ntegrate - Merge with constraints
5. **D**ecide - Commit to plan
6. **E**xecute & Reassess - Monitor and adapt

### 📊 Dashboard & Reporting
- Real-time risk gauge with GO/NO-GO decision
- Visual progress bars and metrics
- Professional PDF export for documentation
- Persistent data storage (localStorage)

---

## 🚀 Quick Start

### Prerequisites
- [Node.js](https://nodejs.org) (v16 or higher)
- npm (comes with Node.js)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/avisafe-pro-luxury.git
cd avisafe-pro-luxury
```

2. **Install dependencies**
```bash
npm install
```

3. **Run the application**
```bash
npm start
```

---

## 📦 Build Executable

### Windows Installer (NSIS)
```bash
npm run build-win
```
Creates: `dist/AviSafe Pro Luxury Setup 2.0.0.exe`

### Portable Version
```bash
npm run build-portable
```
Creates: `dist/AviSafe Pro Luxury 2.0.0.exe` (no installation required)

The built files will be in the `dist/` folder.

---

## 🎨 Screenshots

### Home Screen
Premium landing page with luxury gradient design and animated elements.

### Dashboard
Real-time risk assessment with circular gauge and color-coded metrics.

### IMSAFE Checklist
Interactive sliders for each personal readiness factor.

### Report Generation
Professional output with print/PDF export capability.

---

## 🛠️ Technology Stack

- **Electron** - Desktop application framework
- **HTML5/CSS3** - Modern responsive UI
- **Vanilla JavaScript** - No framework dependencies
- **LocalStorage** - Persistent data storage
- **Electron Builder** - Packaging and distribution

---

## 📋 Project Structure

```
avisafe-pro-luxury/
├── index.html          # Main application UI
├── main.js             # Electron main process
├── package.json        # Project configuration
├── README.md           # Documentation (English)
├── README_ARABIC.txt   # Documentation (Arabic)
└── dist/               # Built executables (after build)
```

---

## 🎓 Educational Purpose

This project was developed as a university aviation safety demonstration system. It implements industry-standard aviation safety frameworks:

- **IMSAFE** - FAA personal minimums checklist
- **PAVE** - Risk management methodology
- **DECIDE** - Aeronautical decision-making model

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Ahmed Ashraf**

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## ⭐ Show Your Support

Give a ⭐️ if this project helped you!

---

<div align="center">

**Made with ❤️ for Aviation Safety**

</div>
