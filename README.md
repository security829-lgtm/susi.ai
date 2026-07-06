# 🤖 SUSI.AI Web Application

<div align="center">
  <img src="https://susi.ai/static/images/susi-logo.svg" alt="SUSI.AI Logo" width="35%" />
</div>

## 🚀 About SUSI.AI

**SUSI.AI** is an advanced open-source **Artificial Intelligence system** that combines pattern matching, internet data integration, data flow processing, and intelligent inference engines. It's designed to understand natural language, learn from interactions, and provide intelligent responses at scale.

Powered by a sophisticated backend API and a beautiful React-based web interface, SUSI enables:
- 🧠 **Conversational AI** – Natural language understanding and response generation
- 🎯 **Pattern Matching** – Intelligent rule-based inference
- 🌐 **Data Integration** – Real-time internet data fetching and processing
- 🔧 **Skill Management** – Extensible skill system for custom functionality
- 📊 **Analytics Dashboard** – Monitor usage, performance, and user interactions

---

## ✨ Key Features

### 🗣️ **Smart Conversational Interface**
- Real-time chat experience with typing indicators
- Multi-language support with Weblate integration
- Context-aware responses using advanced inference

### 🛠️ **Extensible Skill System**
- Custom Skills CMS for creating and managing AI behaviors
- Skill templates and templates library
- Version control and rollback capabilities

### 🌍 **Global Reach**
- Multi-language support (40+ languages)
- Internationalization framework (react-intl)
- Country-specific data and localization

### 🔐 **Enterprise Features**
- Admin dashboard for user and skill management
- Authentication and authorization system
- Cookie policy and privacy controls
- Org charts and team management

### 📈 **Rich Analytics**
- Real-time performance monitoring
- Usage statistics and insights
- Data visualization with Recharts
- Integration with Google Analytics (react-ga)

### 🎮 **Smart Speaker Support**
- Dedicated smart speaker UI components
- Voice-optimized interface
- Cross-device compatibility

---

## 🛠️ Tech Stack

```
Frontend:
├── React 16.13.1 – UI framework
├── Redux – Global state management
├── Material-UI – Design system & components
├── Styled Components – CSS-in-JS styling
├── React Router – Client-side routing
├── Axios – HTTP client

Visualization & UX:
├── Recharts – Data visualization
├── Material Table – Data tables
├── React Leaflet – Maps integration
├── React Player – Media playback
├── React Emoji Render – Rich emoji support

Development:
├── Webpack – Module bundler
├── Babel – JavaScript transpiler
├── ESLint & Prettier – Code quality
├── Jest & Enzyme – Testing framework
├── Husky – Pre-commit hooks
```

---

## 📁 Architecture

SUSI.AI follows a **modular, Redux-based architecture**:

```
src/
├── components/          # React components (About, Auth, ChatApp, CMS, etc.)
├── redux/              # State management (actions, reducers, middleware)
├── apis/               # Backend API integration
├── helpers/            # AJAX & data fetching utilities
├── utils/              # Common utility functions
├── constants/          # Application constants
└── assets/             # Images, translations, static files
```

**Key Principles:**
- **Separation of Concerns** – Components, redux, APIs are isolated
- **Reusable Modules** – Shared components for consistency
- **Redux Flow** – Unidirectional data flow for predictability
- **i18n-Ready** – Multi-language support built-in

---

## 🚀 Quick Start

### Prerequisites
- Node.js ≥ 6
- Yarn ≥ 3

### Installation

```bash
# Clone the repository
git clone https://github.com/security829-lgtm/susi.ai.git
cd susi.ai

# Install dependencies
yarn install

# Start development server
yarn start

# Visit the app at http://localhost:3000
```

### Docker Installation

```bash
docker build --tag susi.ai:1.0 .
docker run -p 3000:3000 -d susi.ai:1.0
```

### Production Build

```bash
yarn build     # Build for production
yarn deploy    # Deploy to Surge
```

---

## 🧪 Development Workflow

```bash
# Linting & Code Quality
yarn lint              # Run ESLint
yarn format            # Format with Prettier

# Testing
yarn test              # Run tests with Jest

# Pre-commit hooks (automatic)
# Runs lint-staged on commit, formatting and linting modified files
```

---

## 📚 Documentation

- **[Project Information](https://github.com/security829-lgtm/susi.ai/blob/master/docs/PROJECT_INFORMATION.md)** – Overview and project details
- **[Architecture Guide](https://github.com/security829-lgtm/susi.ai/blob/master/docs/ARCHITECTURE.md)** – Detailed architecture breakdown
- **[Design System](https://github.com/security829-lgtm/susi.ai/blob/master/docs/DESIGN.md)** – UI/UX guidelines
- **[API Keys Configuration](https://github.com/security829-lgtm/susi.ai/blob/master/docs/API_KEYS.md)** – Third-party integrations setup
- **[Deployment Guide](https://github.com/security829-lgtm/susi.ai/blob/master/docs/DEPLOY.md)** – Deploy to production
- **[Translations & i18n](https://github.com/security829-lgtm/susi.ai/blob/master/docs/TRANSLATION.md)** – Add new languages

---

## 🌐 Translations

Help translate SUSI.AI into your language via **[Weblate](https://hosted.weblate.org/engage/susi-ai/)**:

- 40+ languages supported
- Community-driven translations
- Easy contribution workflow

```bash
# Update translation files
yarn translate

# Sync with Weblate
weblate push
```

---

## 🤝 Contributing

We welcome contributions from developers, designers, and translators!

### Getting Started
1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/your-feature`
3. **Code** with our standards (ESLint + Prettier)
4. **Test** your changes: `yarn test`
5. **Commit** with clear messages
6. **Push** and open a **Pull Request**

### Development Standards
- ✅ Run `yarn lint` before committing
- ✅ Write tests for new features
- ✅ Follow Material-UI design guidelines
- ✅ Update documentation as needed

---

## 🐛 Troubleshooting

### Port Already in Use
```bash
# Use a different port
webpack-dev-server --port 3001
```

### Module Not Found
```bash
# Clear node_modules and reinstall
rm -rf node_modules yarn.lock
yarn install
```

### Build Issues
```bash
# Clear webpack cache
rm -rf node_modules/.cache
yarn build
```

---

## 📞 Communication

- **📧 Mailing List:** [SUSI.AI Google Group](https://groups.google.com/group/susiai/)
- **💬 Chat:** [Gitter Channel](https://gitter.im/fossasia/susi_webchat)
- **🐦 Twitter:** [@susiai_](https://twitter.com/susiai_)
- **📄 Docs:** [Official Documentation](https://docs.susi.ai)

---

## 📊 Project Stats

- **Language:** JavaScript (React)
- **License:** GNU Lesser General Public License v2.1
- **Repository:** [security829-lgtm/susi.ai](https://github.com/security829-lgtm/susi.ai)
- **Upstream:** [fossasia/susi.ai](https://github.com/fossasia/susi.ai)
- **Community:** 40+ languages, 800+ stars

---

## 🎯 Roadmap

- ✅ Multi-language support
- ✅ Smart speaker integration
- ✅ Admin dashboard
- 🚧 Enhanced AI model integration
- 🚧 Real-time collaboration features
- 🚧 Advanced analytics
- 🚧 Native mobile apps

---

## 📄 License

This project is licensed under the **GNU Lesser General Public License v2.1**.

See [LICENSE](https://github.com/security829-lgtm/susi.ai/blob/master/LICENSE) for details.

---

<div align="center">

**⭐ If you find SUSI.AI useful, please star the repository!**

[View on GitHub](https://github.com/security829-lgtm/susi.ai) • [Visit susi.ai](https://susi.ai) • [Join the Community](https://gitter.im/fossasia/susi_webchat)

</div>
