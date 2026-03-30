# RecoverAI: Project Documentation & Architecture

RecoverAI is a personalized patient recovery management system that leverages an agent-based architecture to provide real-time health monitoring, risk assessment, and explainable AI insights.

## 📂 Project Structure

```text
RecoverAI/
├── ABC/
│   ├── public/             # Static assets
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   │   ├── AdherenceCard.jsx
│   │   │   ├── ChatBot.jsx
│   │   │   ├── DailyChecklist.jsx
│   │   │   ├── DietRecommendationPanel.jsx
│   │   │   ├── Header.jsx
│   │   │   ├── Navigation.jsx
│   │   │   ├── RecoveryScoreCard.jsx
│   │   │   ├── RiskLevelCard.jsx
│   │   │   ├── SmartPrescriptionPanel.jsx
│   │   │   └── SymptomInputPanel.jsx
│   │   ├── data/           # Application data & constants
│   │   │   └── conditionData.js
│   │   ├── pages/          # Main application screens
│   │   │   ├── LandingPage.jsx
│   │   │   ├── OnboardingPage.jsx
│   │   │   ├── PatientDashboard.jsx
│   │   │   ├── XAIPage.jsx
│   │   │   └── CalendarPage.jsx
│   │   ├── utils/          # Core Logic & AI Agents
│   │   │   ├── adherenceAgent.js
│   │   │   ├── recommendationAgent.js
│   │   │   ├── recoveryScoreAgent.js
│   │   │   ├── riskDetectionAgent.js
│   │   │   ├── symptomAnalysisAgent.js
│   │   │   └── xaiAgent.js
│   │   ├── App.jsx         # Root component & Routing
│   │   ├── main.jsx        # Entry point
│   │   └── index.css       # Global styles (Tailwind + Custom)
│   ├── tailwind.config.js  # UI Framework configuration
│   └── package.json        # Dependencies & Scripts
```

---

## 🛣️ Routing System

The application uses `react-router-dom` for navigation:

| Path | Component | Purpose |
| :--- | :--- | :--- |
| `/` | `LandingPage` | Project overview and value proposition |
| `/onboarding` | `OnboardingPage` | User profile setup and condition selection |
| `/dashboard` | `PatientDashboard` | Real-time monitoring and recovery dashboard |
| `/xai` | `XAIPage` | Explainable AI terminal for transparency |
| `/calendar` | `CalendarPage` | Recovery timeline and follow-up tracker |

---

## 🚀 Key Features

1.  **Intelligent Onboarding**: Captures patient data (name, surgery/condition type, recovery start date) to initialize a personalized plan.
2.  **Real-Time Symptom Tracking**: Interactive sliders for pain, temperature, and fatigue levels.
3.  **Dynamic Recovery Scoring**: A live "Recovery Score" calculated using weighted multi-factor analysis.
4.  **Risk Detection & Alerting**: Automatic identification of health risks (LOW/MEDIUM/HIGH) based on symptom patterns.
5.  **Smart Recommendations**: Context-aware dietary and medication adjustments based on the current recovery phase.
6.  **Explainable AI (XAI)**: A dedicated dashboard that breaks down the *why* behind AI decisions, showing factor contributions and decision trees.
7.  **Medication Adherence**: Tracking system for prescribed tasks and medicine intake.

---

## 🧠 Core Logic (The Agents)

The project stands out due to its modular **Agent Logic** located in `src/utils/`:

-   **`adherenceAgent.js`**: Calculates a percentage based on completed checklist items and medication status.
-   **`riskDetectionAgent.js`**: Analyzes symptoms (e.g., high fever + high pain) to determine if medical intervention is needed.
-   **`symptomAnalysisAgent.js`**: Normalizes and evaluates the severity of raw input data.
-   **`recoveryScoreAgent.js`**: Main engine that combines adherence, symptoms, and progress-over-time to yield a final score.
-   **`recommendationAgent.js`**: Matches patient data against `conditionData.js` to provide tailored recovery steps.
-   **`xaiAgent.js`**: Generates human-readable narratives and quantitative "contribution" percentages for transparency.

---

## 📊 High-Definition Prompt for Recreating Logic & Structure

**Prompt Subject: Collaborative Patient Recovery Agent (Logic-First Architecture)**

"Develop a React-based web application named 'RecoverAI' that serves as a personalized patient recovery assistant. The goal is to build a system where the architecture is driven by modular 'Agents' (logic modules) rather than a monolithic state.

**1. Core Architecture & State Management:**
-   **Local Storage Persistence:** All patient data and recovery plans MUST be persisted in LocalStorage to maintain state across sessions.
-   **Modular Utility-Driven Logic:** Create a `utils/` folder containing standalone JavaScript modules (Agents) for:
    -   `RecoveryScoreAgent`: Input (symptoms, adherence, days passed) -> Output (0-100 score).
    -   `RiskDetectionAgent`: Analyzes threshold crossings (e.g., Temperature > 38.5°C) to return risk levels (LOW, MEDIUM, HIGH) and specific flags.
    -   `AdherenceAgent`: Calculates compliance rates based on a task checklist.
    -   `RecommendationAgent`: Returns diet and medication advice based on the patient's recovery phase (Early, Mid, Late).
    -   `XAIAgent`: Transforms raw score calculations into a "Main Narrative" and "Contribution Percentages" (e.g., 'Pain contributed 40% to your high-risk level').

**2. Data Structure:**
-   Implement a central `conditionData.js` object containing recovery guidelines for specific surgeries (e.g., Knee Surgery, Cardiac Recovery).
-   Each condition should define: `recommendedFoods`, `restrictedFoods`, `dailyActions`, and `precautions`.

**3. Application Flow:**
-   **Landing:** Minimalist page introducing the concept.
-   **Onboarding:** Form to collect Name, Health Condition (from a list), and Start Date.
-   **Dashboard:**
    -   **State Inputs:** Sliders for Pain (0-10), Temperature (35-42), and Fatigue (0-10).
    -   **Checklist:** Dynamic list of daily tasks to toggle.
    -   **Computed Metrics:** Real-time display of Recovery Score, Risk Level, and Adherence.
    -   **Tailored Advice:** Display current phase-specific recommendations.
-   **XAI Dashboard:** A separate view explaining the logic. Show:
    -   Narrative summaries of the AI's current assessment.
    -   Factor breakdown bars showing which symptom is affecting the score most.
    -   A multi-step 'Decision Process' timeline.

**4. Tech Requirements:**
-   **Frontend:** React (Vite) + Tailwind CSS (for structure/layout).
-   **Routing:** React Router (Routes: `/`, `/onboarding`, `/dashboard`, `/xai`).
-   **Logic:** Pure ES6 JavaScript for all agents (avoid heavy external libraries for logic).

**Focus exclusively on implementing the data flow, the inter-connected agents, and the state synchronization between the dashboard and the local storage.**"
