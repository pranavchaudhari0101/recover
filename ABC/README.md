# RecoverAI - Intelligent Post-Discharge Care Companion

RecoverAI is a production-quality healthcare application built with React and Vite that provides AI-powered recovery assistance and monitoring for post-discharge patients.

## Features

- **Intelligent Recovery Monitoring**: Real-time symptom tracking and analysis
- **Explainable AI (XAI)**: Transparent decision-making with detailed explanations
- **Smart Recommendations**: Personalized prescription and diet guidance
- **Patient Dashboard**: Comprehensive metrics and recovery progress tracking
- **Daily Checklist**: Adherence tracking for medication and health routines
- **AI Chatbot**: Rule-based conversational assistant
- **Calendar View**: Monthly recovery tracking and history
- **Responsive Design**: Healthcare-grade UI with soft colors and professional styling

## Project Structure

```
src/
├── components/          # Reusable UI components
├── pages/               # Page components (Landing, Onboarding, Dashboard, etc.)
├── utils/               # AI agents and business logic
├── data/                # Static data and condition information
└── App.jsx              # Main app router
```

## Running Locally

### Install Dependencies
```bash
npm install
```

### Development Server
```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for Production
```bash
npm run build
```

The build artifacts will be stored in the `dist/` directory.

## Technology Stack

- **Frontend**: React 18
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Routing**: React Router v6
- **State Management**: React Hooks (useState)

## Application Flow

1. **Landing Page** - Introduction and feature overview
2. **Onboarding** - Patient health condition and initial setup
3. **Patient Dashboard** - Main monitoring interface with symptoms, metrics, and recommendations
4. **XAI Page** - Explainable AI insights with contribution analysis
5. **Calendar** - Historical tracking and recovery progress
6. **Chatbot** - Floating AI assistant for quick questions

## AI Agents

The application includes several rule-based agents:

- **Symptom Analysis Agent** - Determines symptom severity
- **Recovery Score Agent** - Calculates recovery progress
- **Risk Detection Agent** - Identifies risk levels
- **Adherence Agent** - Tracks medication and checklist completion
- **Recommendation Agent** - Generates prescription and diet advice
- **XAI Agent** - Explains system reasoning

## Design System

- **Background**: Pure white (#FFFFFF)
- **Primary**: Soft Blue (#3B82F6)
- **Secondary**: Soft Green (#10B981)
- **Light**: Gray (#F3F4F6)
- **Professional healthcare aesthetic with subtle shadows and rounded corners**

## Author

Built as a production-quality healthcare prototype for RecoverAI.
