# LearnAI 🤖
Further Improving the LLM-Enhanced Learning Assistant Android application — SIT708 Task 10.1 at Deakin University.

## Overview
Task 10.1 extends the LearnAI app from Task 6.1D with three new screens and feature areas: a **Profile screen** with AI-generated performance summaries, a **History screen** showing all past quiz attempts with expandable per-question detail, and an **Upgrade screen** with Google Pay integration for three subscription tiers. A native Android **Share Profile** feature is also added, allowing users to share their stats via any installed app.

---

## New Features (Task 10.1)

- **Profile Screen**
  - Displays username, email, and current subscription tier
  - Aggregated stats card: Total Questions, Correct Answers, Incorrect Answers — loaded asynchronously from Room DB via ExecutorService
  - **LLM Utility 3 — AI Performance Summary:** Gemini generates a personalised 3–4 sentence summary based on the student's stats; displayed with a fade-in animation
  - Navigation to History and Upgrade screens
  - Share Profile button launching Android native share sheet

- **History Screen**
  - Lists all past quiz attempts for the logged-in user, newest first
  - Each attempt card shows topic, date/time, and score
  - Tap to expand: reveals per-question detail with student answer (✓/✗) and correct answer, injected dynamically as TextViews
  - Empty state message when no attempts exist

- **Upgrade / Purchasing Screen**
  - Three subscription tiers: Starter (AUD $4.99/mo), Intermediate (AUD $9.99/mo — Best Seller), Advanced (AUD $19.99/mo)
  - Google Pay integration (`ENVIRONMENT_TEST`) via `play-services-wallet`
  - On successful payment, tier is persisted to Room DB and SharedPreferences
  - Profile screen reflects updated tier immediately on return

- **Share Profile**
  - Android `Intent.ACTION_SEND` share sheet
  - Shares formatted profile text (username, email, stats, tier) with emoji formatting to any installed app

---

## Features Carried Over from Task 6.1D

- User registration, login, and session management via Room + SharedPreferences
- Chip-based interest selector (up to 10 topics from 15)
- AI-generated quiz tasks via Flask backend (Gemini 2.5 Flash)
- **LLM Utility 1 — Get Hint:** contextual hint per question without revealing the answer
- **LLM Utility 2 — Answer Explanation:** auto-loaded AI explanation per result card
- Graceful fallback to offline questions when backend is unavailable
- Material Design UI with animated RecyclerView transitions

---

## LLM Integration

All prompts are displayed in the app UI alongside the AI response so LLM integration is fully transparent and verifiable.

### Utility 1 — Generate Hint (carried from 6.1D)
```
You are a helpful tutor. A student is answering a quiz question about [topic].
Give a concise hint (2-3 sentences max) to help them think through the answer
WITHOUT revealing it directly. Question: [question text]
```

### Utility 2 — Explain Answer (carried from 6.1D)
```
You are a helpful tutor explaining quiz results about [topic].
Question: [question]. Student answered: [selected answer] (which is [correct/incorrect]).
Correct answer: [correct answer]. Provide a clear, encouraging explanation (3-4 sentences)
of why the correct answer is right and what the student should understand.
```

### Utility 3 — AI Performance Summary (NEW in Task 10.1)
```
A student named [username] has completed quizzes with these stats:
Total questions attempted: [n], Correct answers: [n], Incorrect answers: [n].
Write a brief (3-4 sentence) personalised performance summary,
highlight their strengths, and suggest one area to focus on next.
```

---

## Tech Stack

| Component | Technology |
|---|---|
| Language | Java |
| UI | XML Layouts, Material Design 3 Components |
| Navigation | Activity-based navigation |
| Database | Android Room v2 (User + QuizAttempt entities) |
| Session | SharedPreferences (SessionManager) |
| HTTP Client | OkHttp 4.12 |
| LLM Provider | Google Gemini 2.5 Flash |
| Payment | Google Pay (play-services-wallet 19.4.0, TEST mode) |
| Sharing | Android Intent.ACTION_SEND |
| Backend | Python Flask 3.1 |
| Min SDK | API 26 |
| Target SDK | API 35 |

---

## Project Structure

```
app/src/main/java/com/sit708/learningassistant/
├── activities/
│   ├── SplashActivity.java        — Splash screen with auto-navigation
│   ├── LoginActivity.java         — Login with Room credential check
│   ├── RegisterActivity.java      — Registration with full validation
│   ├── InterestsActivity.java     — Chip-based interest selector
│   ├── MainActivity.java          — Dashboard + Profile button (updated 10.1)
│   ├── QuizActivity.java          — AI quiz with hint utility + loading states
│   ├── ResultsActivity.java       — Results + AI explanation + attempt save (updated 10.1)
│   ├── ProfileActivity.java       — Profile stats + AI summary + share (NEW 10.1)
│   ├── HistoryActivity.java       — Quiz attempt history list (NEW 10.1)
│   └── UpgradeActivity.java       — Google Pay purchasing screen (NEW 10.1)
├── adapters/
│   ├── TaskAdapter.java           — RecyclerView adapter for task cards
│   ├── QuestionAdapter.java       — RecyclerView adapter for quiz questions + hints
│   ├── ResultAdapter.java         — RecyclerView adapter for results + explanations
│   └── HistoryAdapter.java        — Expandable RecyclerView adapter for history (NEW 10.1)
├── models/
│   ├── User.java                  — Room entity (updated: tier field added)
│   ├── QuizAttempt.java           — Room entity for quiz history (NEW 10.1)
│   ├── LearningTask.java          — Model for dashboard task cards
│   ├── Question.java              — Model for quiz questions
│   └── QuizResponse.java          — Retrofit response model for backend API
├── network/
│   ├── GeminiService.java         — Gemini hint, explanation + summary (updated 10.1)
│   └── BackendApiService.java     — Retrofit client for Flask /getQuiz endpoint
├── database/ (models package)
│   ├── UserDao.java               — DAO: user insert, login, tier update (updated 10.1)
│   ├── AttemptDao.java            — DAO: attempt insert + aggregate queries (NEW 10.1)
│   └── AppDatabase.java           — Room DB singleton v2 (updated 10.1)
└── utils/
    ├── SessionManager.java        — SharedPreferences helper + tier support (updated 10.1)
    └── DummyDataProvider.java     — Offline fallback task and question data
```

---

## How to Run

### Prerequisites
- Android Studio (Hedgehog or later recommended)
- Android device or emulator running **API 26 or higher**

### 1. Start the Flask Backend

```bash
git clone https://github.com/sit3057882024/T-6.1D.git
cd T-6.1D
python3 -m venv pyEnv
source pyEnv/bin/activate
pip install -r pip_install_commands.txt
python3 main.py
```

The server runs on `http://localhost:5000`. On macOS, disable AirPlay Receiver in System Settings → General → AirDrop & Handoff if port 5000 is in use.

### 2. Add Gemini API Key

Open `app/src/main/java/com/sit708/learningassistant/network/GeminiService.java` and replace:
```java
private static final String API_KEY = "API KEY";
```
with your actual key. Get a free key at: https://aistudio.google.com/app/apikey

### 3. Open in Android Studio

```bash
git clone https://github.com/BikuDas-Deakin/LearningAssistant.git
```

- Open Android Studio → File → Open → select the cloned folder
- Wait for Gradle sync to complete
- Run on an emulator or device with **API 26 or higher**
- Ensure the Flask backend is running before testing quiz generation

> **Note on Google Pay:** The Upgrade screen uses `ENVIRONMENT_TEST`. On a standard emulator, Google Pay may show as unavailable — this is expected. On a physical device with Google Pay configured, the payment sheet will launch correctly in test mode.

---

## YouTube Demonstration

Watch the full demonstration here:
**[https://youtu.be/Iztk1stchBg](https://youtu.be/Iztk1stchBg)**

The video covers:
- App launch, Profile, History, and Upgrade screen navigation and UI overview
- Live demonstration of quiz attempt storage and History screen expansion
- Google Pay purchase flow and tier update on Profile screen
- Share Profile via Android native share sheet
- AI performance summary generation via Gemini on Profile screen
- Code walkthrough: QuizAttempt, HistoryAdapter, ProfileActivity, UpgradeActivity, GeminiService

---

## AI Assistance Declaration

This project was completed with supplementary assistance from **Claude (Anthropic)**. The AI tool was used to assist with the following specific areas:

- Designing the QuizAttempt Room entity and AttemptDao interface for persisting quiz history
- Migrating AppDatabase from version 1 to version 2 with `fallbackToDestructiveMigration`
- Structuring ProfileActivity to load aggregate stats from Room on a background ExecutorService thread
- Building the expandable HistoryAdapter with dynamic TextView injection for per-question detail
- Integrating the Google Pay API in test mode within UpgradeActivity using PaymentsClient and ActivityResultLauncher
- Implementing the Android native share sheet via `Intent.ACTION_SEND` in ProfileActivity
- Adding the `generateSummary` LLM utility to GeminiService for the Profile screen AI summary feature
- Assisting with documentation including this README

All final decisions, testing, and submission were carried out by the student. See the full LLM Declaration Statement and annotated prompt log in the submission document.

---

## Author

**Bisheshwar Das (Biku)** — S225010182
SIT708 Mobile Application Development, Deakin University, T1 2026
