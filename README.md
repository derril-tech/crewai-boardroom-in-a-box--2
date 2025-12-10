# 🏛️ Boardroom-in-a-Box
**Powered by CrewAI + OpenAI**

🌐 **[View Live Application](https://crewai-boardroom-in-a-box.vercel.app)**

> **Simulate executive board meetings with AI. Enter a strategic scenario and watch as AI agents—CEO, CFO, CMO, CTO, COO, and Facilitator—debate, analyze, and produce actionable board decisions in real-time.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB.svg)](https://react.dev/)
[![CrewAI](https://img.shields.io/badge/CrewAI-Multi_Agent-purple.svg)](https://www.crewai.com/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-black.svg)](https://vercel.com/)

---

## ✨ What It Does

Boardroom-in-a-Box is an intelligent board simulation platform that uses a **multi-agent CrewAI workflow** to:

1. **Simulate Board Meetings** — Six AI agents (CEO, CFO, CMO, CTO, COO, Facilitator) debate strategic scenarios
2. **Real-Time Streaming** — Watch the discussion unfold message-by-message with smooth animations
3. **Structured Decisions** — Generate actionable board summaries with KPIs, risks, and next steps
4. **AI-Powered Insights** — Analyze patterns across simulations for strategic recommendations

All in a beautiful, modern interface with no page reloads.

---

## 🎯 Core Features

### 🤖 **AI-Powered Simulation**
- **Multi-Agent Orchestration** — CrewAI coordinates 6 specialized executive agents
- **Real OpenAI Integration** — GPT-4.1-mini for intelligent, role-specific perspectives
- **Custom Agent Personalities** — Configure each executive's goals, backstory, and risk profile
- **Simulation Templates** — Quick-start with pre-built scenarios (product launch, market expansion, etc.)

### 📊 **Rich Visualizations**
- **Color-Coded Transcript** — Each executive role has distinct visual identity
- **Interactive Decision Summary** — Expandable sections with KPIs, risks, and action items
- **Timeline Scrubber** — Replay simulations step-by-step
- **Real-Time Streaming** — Messages appear sequentially with typing indicators

### 🎨 **Modern UI/UX**
- **Single-Page Architecture** — Smooth state-driven transitions, no page reloads
- **Dark/Light Mode** — Beautiful theme with system preference support
- **Video Backgrounds** — Dynamic hero videos with theme-aware switching
- **Mobile-First** — Responsive design with 44px+ touch targets
- **Micro-Animations** — Smooth transitions and delightful interactions

### 📱 **Full Feature Set**

| Feature | Description |
|---------|-------------|
| 🎬 **Real-Time Streaming** | Watch board discussions unfold message-by-message |
| 📋 **Interactive Transcript** | Color-coded messages with role badges and sentiment |
| 📊 **Decision Summary** | Structured output with KPIs, risks, and next steps |
| 📤 **Export Options** | Download simulations as Markdown or PDF |
| 🔗 **Share Links** | Generate shareable links for read-only viewing |
| 📈 **AI Insights** | Analyze patterns across multiple simulations |
| 🔄 **Compare Simulations** | Side-by-side comparison of different scenarios |
| ⚙️ **Custom Agents** | Configure executive personalities and perspectives |
| 📚 **Templates** | Pre-built scenarios for quick starts |
| 🎮 **Timeline Replay** | Scrub through simulations step-by-step |
| 🔍 **Dashboard Filters** | Search and sort past simulations |
| 📱 **Mobile Optimized** | Full feature parity on mobile devices |

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React 19.2 with App Router |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Utility-first styling |
| **Radix UI** | Accessible component primitives |
| **next-themes** | Theme management |
| **Framer Motion** | Smooth animations |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API |
| **CrewAI** | Multi-agent AI orchestration |
| **OpenAI GPT-4.1** | Intelligent agent responses |
| **Pydantic v2** | Data validation |

### **Data & Cache** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL persistence (RPC functions) |
| **Upstash Redis** | Job queue & caching |

### **Deployment** 🚀
| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting |
| **Railway** | Backend API |

---

## 📖 User Guide

### Getting Started

1. **Enter a Scenario** — Describe a strategic decision (e.g., "Launch a subscription fitness app targeting busy professionals")
2. **Choose a Template** (Optional) — Select from pre-built scenarios for quick starts
3. **Customize Agents** (Optional) — Adjust executive personalities and perspectives
4. **Run Simulation** — Watch the board debate unfold in real-time
5. **Explore Results** — Review transcript, decision summary, and export options

### Understanding Your Results

| Section | What It Shows |
|---------|---------------|
| **Transcript** | Color-coded discussion with each executive's perspective |
| **Decision Statement** | Clear board decision (Approved/Deferred/Rejected/Exploratory) |
| **KPIs** | 3-7 specific, measurable metrics to track |
| **Risks** | 3-7 specific threats with potential impact |
| **Next Steps** | 3-7 concrete actions with owners (roles) and timeframes |

### Pro Tips

- **Be specific** with your scenario for more targeted analysis
- **Use templates** to quickly explore different strategic contexts
- **Customize agents** to match your organization's decision-making style
- **Compare simulations** to see how different scenarios are evaluated
- **Export results** for documentation and sharing with stakeholders

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** — Clean, professional interface
- 🌙 **Dark Mode** — Easy on the eyes
- 🖥️ **System** — Follows OS preference

### Agent Configuration
- **Goals** — Define what each executive prioritizes
- **Backstory** — Set experience level and expertise
- **Risk Profile** — Configure risk tolerance (Conservative/Moderate/Aggressive)

### Simulation Templates
- Product Launch
- Market Expansion
- Technology Adoption
- Strategic Pivot
- Resource Allocation

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Simulation Time | ~30-60 seconds |
| Frontend Bundle | Optimized with Next.js 16 |
| Lighthouse Score | 90+ |
| Mobile Ready | ✅ Yes (44px+ touch targets) |
| Real-Time Streaming | Smooth message-by-message display |

---

## 🛡️ Security

- ✅ Secure database access via RPC functions (no public schema exposure)
- ✅ API rate limiting
- ✅ CORS protection for API endpoints
- ✅ Environment variables for all secrets
- ✅ Input sanitization and validation
- ✅ Row Level Security (RLS) on all database tables

---

## 👨‍💻 Creator

**Derril Filemon**  
*AI Engineer & Fullstack Developer*  
📍 Goteborg, Sweden

This project demonstrates proficiency in:
- 🤖 **AI/ML Integration** — CrewAI multi-agent workflows, OpenAI GPT-4.1, prompt engineering
- ⚛️ **Modern React** — Next.js 16, React 19.2, Server Components, App Router
- 🐍 **Python Backend** — FastAPI, async/await, Pydantic v2
- 🎨 **UI/UX Design** — Responsive design, animations, accessibility, theme systems
- ☁️ **Cloud Architecture** — Supabase, Upstash Redis, Railway, Vercel
- 🔧 **DevOps** — CI/CD, environment management, monitoring, testing

---

## 🙏 Acknowledgments

- **[CrewAI](https://www.crewai.com/)** — Multi-agent orchestration framework
- **[OpenAI](https://openai.com/)** — GPT-4.1 API
- **[Supabase](https://supabase.com/)** — Database & infrastructure
- **[Upstash](https://upstash.com/)** — Redis caching
- **[Railway](https://railway.app/)** — Backend deployment
- **[Vercel](https://vercel.com/)** — Frontend hosting
- **[Radix UI](https://www.radix-ui.com/)** — Accessible components
- **[Tailwind CSS](https://tailwindcss.com/)** — Utility-first styling

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

[Live Demo](https://crewai-boardroom-in-a-box.vercel.app)

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
