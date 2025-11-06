# 💰 Finova - AI-Powered Personal Finance Management

<div align="center">

![Finova Banner](https://img.shields.io/badge/Finova-Finance%20%26%20Innovation-14b8a6?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTEyIDJMMiA3TDEyIDEyTDIyIDdMMTIgMloiIHN0cm9rZT0id2hpdGUiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8+CjxwYXRoIGQ9Ik0yIDEyTDEyIDE3TDIyIDEyIiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPgo8L3N2Zz4=)

**Smart decisions. Simple money. Future ready.**

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![Convex](https://img.shields.io/badge/Convex-Backend-FF6B6B)](https://convex.dev/)
[![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python)](https://www.python.org/)

[Features](#-features) • [Demo](#-demo) • [Installation](#-installation) • [Tech Stack](#-tech-stack) • [Contributing](#-contributing)

</div>

---

## 📋 Overview

Finova is a comprehensive personal finance management application that combines real-time data synchronization with AI-powered financial advice. Built with modern web technologies and IBM's Granite AI model, it provides personalized insights to help users achieve their financial goals.

### ✨ Key Highlights

- 🤖 **AI Financial Assistant** - Powered by IBM Granite 3.2-2B running locally
- 📊 **Real-time Dashboard** - Live updates across all components
- 💡 **Smart Suggestions** - Context-aware financial recommendations
- 🎯 **Goal Tracking** - Set and monitor savings goals with progress visualization
- 📈 **Investment Tools** - Mutual funds, SIP planner, and stock market insights
- 🧮 **Financial Calculators** - EMI, SIP, Tax, and FD calculators
- 📱 **Responsive Design** - Works seamlessly on desktop and mobile

---

## 🎯 Features

### Core Features

| Feature | Description |
|---------|-------------|
| **Expense Tracking** | Monitor daily expenses by category with visual analytics |
| **Budget Planning** | Create and manage monthly budgets with smart alerts |
| **Goal Management** | Set financial goals and track progress in real-time |
| **AI Chat Assistant** | Get personalized financial advice based on your data |
| **Smart Insights** | AI-generated recommendations for optimization |
| **Financial Reports** | Comprehensive analytics and spending patterns |
| **Multi-Currency** | Support for Indian Rupees (₹) with INR-specific products |

### AI Capabilities

- **Context-Aware Advice** - Uses your actual financial data for personalized responses
- **Local Processing** - 100% privacy with on-device AI (no data sent to cloud)
- **Financial Expertise** - Trained on budgeting, investing, tax planning, and Indian financial products
- **Conversation Memory** - Maintains context across multiple exchanges

---

## 🎥 Demo

### Dashboard Overview
![Dashboard](https://via.placeholder.com/800x400/14b8a6/ffffff?text=Dashboard+Screenshot)

### AI Chat Assistant
![AI Chat](https://via.placeholder.com/800x400/14b8a6/ffffff?text=AI+Chat+Screenshot)

### Budget Planner
![Budget](https://via.placeholder.com/800x400/14b8a6/ffffff?text=Budget+Planner+Screenshot)

> **Note:** Replace placeholder images with actual screenshots after deployment

---

## 🛠 Tech Stack

### Frontend
- **Framework:** React 19 + TypeScript
- **Build Tool:** Vite
- **Styling:** TailwindCSS
- **State Management:** React Hooks + Convex Real-time Queries
- **UI Components:** Custom components with Tailwind

### Backend
- **Database:** Convex (Real-time NoSQL)
- **Authentication:** Convex Auth (Username/Password + Anonymous)
- **AI Backend:** Flask (Python)
- **AI Model:** IBM Granite 3.2-2B via Ollama

### AI & ML
- **Model:** IBM Granite 3.2-2B (2 billion parameters)
- **Runtime:** Ollama (local inference)
- **Integration:** REST API via Flask
- **Context Window:** Uses last 10 messages + user financial data

### Development Tools
- **Package Manager:** npm
- **Version Control:** Git
- **Linting:** ESLint
- **Type Checking:** TypeScript

---

## 📦 Installation

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18 or higher) - [Download](https://nodejs.org/)
- **Python** (v3.9 or higher) - [Download](https://www.python.org/)
- **Ollama** - [Download](https://ollama.ai/)
- **Git** - [Download](https://git-scm.com/)

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/finova.git
cd finova
```

### Step 2: Install Ollama & Granite Model

```bash
# Install Ollama (if not already installed)
# Visit https://ollama.ai/download

# Pull the Granite 3.2-2B model
ollama pull granite3.2:2b

# Verify installation
ollama list
```

### Step 3: Setup Frontend

```bash
# Install dependencies
npm install

# Configure Convex
npx convex dev

# Follow the prompts to create a Convex account (free tier available)
```

### Step 4: Setup AI Backend

```bash
# Navigate to backend folder
cd backend

# Create virtual environment (recommended)
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install Python dependencies
pip install flask flask-cors ollama

# Start the Flask server
python server.py
```

### Step 5: Configure Environment Variables

Create a `.env` file in the root directory:

```env
# Convex (automatically generated during setup)
VITE_CONVEX_URL=your_convex_url_here

# Backend API URL
VITE_BACKEND_URL=http://localhost:5000

# Optional: Custom port for Vite
VITE_PORT=5173
```

### Step 6: Start the Application

**Terminal 1 - Frontend:**
```bash
npm run dev
```

**Terminal 2 - Backend (in `backend/` folder):**
```bash
python server.py
```

**Terminal 3 - Convex (if not auto-started):**
```bash
npx convex dev
```

### Step 7: Access the Application

Open your browser and navigate to:
```
http://localhost:5173
```

---

## 🚀 Quick Start

### First Time Setup

1. **Create an Account**
   - Click "Sign Up" on the login page
   - Enter username and password
   - Or use "Continue as Guest" for quick demo

2. **Set Your Financial Profile**
   - Go to Settings
   - Enter monthly income and current savings
   - Set your financial goals

3. **Start Using Features**
   - Add your first expense
   - Create a budget plan
   - Ask the AI assistant for advice

### Sample Questions for AI Assistant

- "Based on my current finances, how much should I save?"
- "What are good investment options for beginners in India?"
- "How can I reduce my monthly expenses?"
- "Explain the 50/30/20 budgeting rule"

---

## 📁 Project Structure

```
finova/
├── 📁 convex/                    # Backend Logic (Convex)
│   ├── schema.ts                 # Database schema
│   ├── dashboard.ts              # Main queries & mutations
│   ├── auth.ts                   # Authentication config
│   └── _generated/               # Auto-generated types
│
├── 📁 backend/                   # AI Backend (Flask)
│   ├── server.py                 # Flask server with Ollama
│   └── requirements.txt          # Python dependencies
│
├── 📁 src/                       # Frontend Source
│   ├── App.tsx                   # Main app & routing
│   ├── Dashboard.tsx             # Dashboard layout
│   ├── SignInForm.tsx            # Authentication UI
│   │
│   ├── 📁 components/            # Feature Components
│   │   ├── QuickActions.tsx      # Add expense/income/goals
│   │   ├── AIChat.tsx            # AI assistant interface
│   │   ├── ExpenseTracker.tsx    # Expense management
│   │   ├── BudgetPlanner.tsx     # Budget creation
│   │   ├── GoalManager.tsx       # Goals tracking
│   │   ├── Calculators.tsx       # Financial calculators
│   │   ├── InvestingTrading.tsx  # Investment tools
│   │   ├── SmartSuggestions.tsx  # AI recommendations
│   │   ├── InsightsReports.tsx   # Analytics
│   │   └── Sidebar.tsx           # Navigation
│   │
│   └── 📁 ai/                    # AI Type Definitions
│       └── aiTypes.ts
│
├── 📄 package.json               # Node dependencies
├── 📄 tailwind.config.js         # Tailwind configuration
├── 📄 tsconfig.json              # TypeScript config
├── 📄 vite.config.ts             # Vite configuration
└── 📄 README.md                  # This file
```

---

## 🔧 Configuration

### Backend Configuration

Edit `backend/server.py` to customize:

```python
# Model selection
MODEL_NAME = 'granite3.2:2b'  # Change to use different models

# Server settings
HOST = '0.0.0.0'  # Listen on all interfaces
PORT = 5000       # Backend port

# AI parameters
TEMPERATURE = 0.7      # Response creativity (0.0-1.0)
MAX_TOKENS = 400       # Maximum response length
TOP_P = 0.9           # Nucleus sampling
```

### Frontend Configuration

Edit `src/components/AIChat.tsx`:

```typescript
// Backend URL
const BACKEND_URL = 'http://localhost:5000';

// Health check interval (milliseconds)
const HEALTH_CHECK_INTERVAL = 30000; // 30 seconds
```

---

## 📊 Database Schema

### Core Tables

```typescript
// Users & Profiles
users          // Managed by Convex Auth
userProfiles   // User financial data (income, savings, persona)

// Financial Data
transactions   // Income/expense records with categories
goals          // Savings goals with target & progress
budgets        // Monthly budget limits by category
insights       // AI-generated recommendations
```

### Example Document Structure

```typescript
// Transaction
{
  userId: Id<"users">,
  type: "income" | "expense",
  amount: number,
  category: string,
  description: string,
  date: number,
  createdAt: number
}

// Goal
{
  userId: Id<"users">,
  name: string,
  targetAmount: number,
  savedAmount: number,
  deadline: number,
  emoji: string,
  createdAt: number
}
```

---

## 🔐 Security & Privacy

### Data Protection
- ✅ **Local AI Processing** - All AI inference happens on your machine
- ✅ **Encrypted Storage** - Convex provides encryption at rest
- ✅ **Secure Authentication** - Password hashing and session management
- ✅ **No Third-party Analytics** - Your financial data stays private

### Best Practices
- Never commit `.env` files to Git
- Use strong passwords for accounts
- Keep dependencies updated
- Review Convex dashboard permissions

---

## 🧪 Testing

### Run Tests (Coming Soon)

```bash
# Frontend tests
npm test

# Backend tests
cd backend
pytest
```

### Manual Testing Checklist

- [ ] User can sign up and sign in
- [ ] Dashboard displays correct financial data
- [ ] Can add expenses and income
- [ ] Can create and track goals
- [ ] AI chat responds correctly
- [ ] Budget alerts trigger properly
- [ ] Calculators compute accurately

---

## 🚢 Deployment

### Frontend Deployment (Vercel)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

### Backend Deployment

**Option 1: Railway**
1. Connect your GitHub repo
2. Set environment variables
3. Deploy `backend/` folder

**Option 2: Docker**
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY backend/ .
RUN pip install -r requirements.txt
CMD ["python", "server.py"]
```

### Environment Variables for Production

```env
# Frontend
VITE_CONVEX_URL=https://your-convex-app.convex.cloud
VITE_BACKEND_URL=https://your-backend-url.com

# Backend
OLLAMA_HOST=http://localhost:11434
PORT=5000
```

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

### Contributing Guidelines

1. **Fork the Repository**
   ```bash
   git fork https://github.com/yourusername/finova.git
   ```

2. **Create a Feature Branch**
   ```bash
   git checkout -b feature/AmazingFeature
   ```

3. **Make Your Changes**
   - Follow the existing code style
   - Add comments for complex logic
   - Update documentation if needed

4. **Commit Your Changes**
   ```bash
   git commit -m "Add: Amazing new feature"
   ```

5. **Push to Branch**
   ```bash
   git push origin feature/AmazingFeature
   ```

6. **Open a Pull Request**
   - Describe your changes
   - Link any relevant issues
   - Wait for review

### Code Style

- **TypeScript:** Use strict typing, avoid `any`
- **Python:** Follow PEP 8 guidelines
- **Components:** One component per file
- **Naming:** Use descriptive names (camelCase for JS/TS, snake_case for Python)

---

## 🐛 Known Issues

- [ ] AI responses may be slow on low-end hardware (Granite 3.2 requires ~4GB RAM)
- [ ] Mobile view needs optimization for smaller screens
- [ ] Export feature not yet implemented
- [ ] Limited to single currency (INR)

---

## 📝 Roadmap

### Version 2.0 (Planned)

- [ ] Multi-currency support
- [ ] Bank account integration
- [ ] Receipt scanning with OCR
- [ ] Investment portfolio tracking
- [ ] Tax calculation and filing assistance
- [ ] Collaborative budgets (family/roommates)
- [ ] Mobile app (React Native)
- [ ] Export to Excel/PDF
- [ ] Bill reminders and auto-pay

### Version 1.1 (In Progress)

- [x] AI chat assistant
- [x] Real-time synchronization
- [x] Goal tracking
- [ ] Data export feature
- [ ] Email notifications

---

## 📚 Resources

### Documentation
- [Convex Documentation](https://docs.convex.dev/)
- [Ollama Documentation](https://github.com/ollama/ollama)
- [IBM Granite Model](https://www.ibm.com/granite)
- [React Documentation](https://react.dev/)
- [TailwindCSS](https://tailwindcss.com/docs)

### Tutorials
- [Building with Convex](https://docs.convex.dev/tutorial)
- [Ollama Python Library](https://github.com/ollama/ollama-python)
- [Flask Quick Start](https://flask.palletsprojects.com/quickstart/)

---

## 💬 Support

### Get Hel
