# 🎓 MuckeligAgent LMS

**Cloud-Native Agentic Learning Management System**

> *Muckelig* (German) — cozy, snug, comfortable. Learning should feel that way.

---

## 🎯 The Problem

You have materials. PDFs, notes, videos, bookmarks — scattered everywhere.
You know you *should* study. But where to start? How much today? What's next?

The gap between **having knowledge** and **absorbing knowledge** is not content — it's structure, timing, and motivation.

This is true for:
- 🧑‍💻 **A developer** with 20 tabs of documentation to learn
- 🏢 **An HR manager** who needs to train a team but has no time to build courses
- 🎓 **A student** drowning in lecture PDFs before exams

---

## 💡 The Solution

**MuckeligAgent LMS** is an AI-powered system that turns your raw materials into a personalized daily learning routine.

**You upload. Agents do the rest.**

```
You upload 5 PDFs about Kubernetes
         ↓
CourseGen Agent analyzes content, finds topics & dependencies
         ↓
Creates a 2-week learning path with 10-15 min daily micro-portions
         ↓
Every morning, CoachAgent sends you:

  ☀️ "Доброго ранку! Сьогодні 12 хв про Pod lifecycle —
      якраз під каву. Ready?"

         ↓
After each session — quick recap quiz
         ↓
ProgressAgent tracks what you know, what needs review
         ↓
Tomorrow's portion adapts to your pace
```

---

## 🤖 AI Agents (MVP)

Three focused agents, each with a clear job:

### CourseGen Agent
**Input:** Raw materials (PDFs, docs, notes, links)
**Job:** Analyze → Extract topics → Detect dependencies → Split into micro-portions → Build learning path
**Output:** Structured course with daily portions of 10-15 minutes

### CoachAgent
**Input:** Learning path + user progress + time of day
**Job:** Pick the right portion → Generate a friendly nudge → Adapt schedule if user skips or rushes → Create recap quiz after each session
**Output:** Daily personalized learning message

### ProgressAgent
**Input:** Quiz results + completion data + time spent
**Job:** Track mastery per topic → Identify weak spots → Visualize progress → Feed insights back to CoachAgent
**Output:** Progress dashboard + adaptive recommendations

---

## 👤 User Flow (MVP)

### Step 1: Upload
User drops files into the system — PDFs, markdown notes, links to articles.

### Step 2: Plan Generation
CourseGen Agent processes everything and presents:
- "I found **8 topics** in your materials"
- "Suggested plan: **12 days**, ~15 min/day"
- "Want to adjust the pace?"

### Step 3: Daily Learning
Each day, CoachAgent delivers a micro-session:
- Short summary of today's topic
- Key concepts extracted from *your* materials
- 2-3 reflection questions or a quick quiz

### Step 4: Adapt & Progress
- Missed yesterday? CoachAgent adjusts — shorter portion today, no guilt
- Aced the quiz? Move faster
- Struggling with a topic? Extra practice, different angle

### Step 5: Completion
- Visual progress map
- Weak spots highlighted for review
- Certificate or summary of what was covered

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│          MuckeligAgent LMS Platform         │
│           (Kubernetes / kagent.dev)          │
└──────────────────┬──────────────────────────┘
                   │
     ┌─────────────┼─────────────┐
     │             │             │
┌────▼─────┐ ┌────▼─────┐ ┌────▼──────┐
│CourseGen  │ │ Coach    │ │ Progress  │
│ Agent    │ │ Agent    │ │ Agent     │
│          │ │          │ │           │
│ Analyze  │ │ Nudge    │ │ Track     │
│ Structure│ │ Adapt    │ │ Visualize │
│ Split    │ │ Quiz     │ │ Recommend │
└──────────┘ └──────────┘ └───────────┘
     │             │             │
     └─────────────┼─────────────┘
                   │
         ┌─────────▼──────────┐
         │   Core Services    │
         │  • Content Store   │
         │  • User Profiles   │
         │  • xAPI LRS        │
         │  • Notification    │
         └────────────────────┘
```

### Tech Stack

- **Orchestration:** kagent.dev, kgateway.dev
- **Infrastructure:** Kubernetes
- **AI:** LLM-powered agents via MCP servers
- **Learning Standard:** xAPI 2.0 (built-in LRS)
- **Backend / Frontend:** TBD

---

## 🗺️ Roadmap

### Phase 1: MVP (Hackathon) ← we are here
- [ ] CourseGen Agent — upload PDF → get structured micro-course
- [ ] CoachAgent — daily nudge with today's portion
- [ ] ProgressAgent — basic progress tracking dashboard
- [ ] Single-user self-learning mode
- [ ] xAPI statement logging

### Phase 2: Teams & Corporate
- [ ] Multi-user support with roles (HR manager, learner)
- [ ] HR uploads materials → assigns to team → tracks progress
- [ ] Compliance tracking & reporting
- [ ] Slack / Teams integration for nudges

### Phase 3: Full LMS
- [ ] Teacher ↔ Student mode
- [ ] Collaborative learning (forums, peer review)
- [ ] External content integration (LinkedIn Learning, Coursera)
- [ ] Advanced analytics & predictive insights
- [ ] Multiple dashboard views (executive, manager, learner, admin)

---

## 🚀 Quick Start

> TODO — will be added during hackathon development

---

## 🏆 Built For

**Bringing Agentic AI to Cloud Native** hackathon

### Powered By
- [kagent.dev](https://kagent.dev) — Agent orchestration framework
- [kgateway.dev](https://kgateway.dev) — Cloud-Native API & AI Gateway

---

## 📄 License

Apache 2.0 — see [LICENSE](LICENSE)

## 🤝 Contributing

Contributions welcome! Please submit a Pull Request.
