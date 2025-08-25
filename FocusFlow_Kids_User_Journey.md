# FocusFlow Kids — End‑User Journey (Screen‑by‑Screen)

## 0. Entry & Geo/Locale Detection

- Launch → Splash → Geo/Locale negotiation (device locale, Accept‑Language, IP)
- If mismatch, prompt to confirm language; parent can override later in Settings

## 1. Parent Onboarding & Family Setup

1. Welcome
   - Buttons: [Get Started], [Log in]
2. Account Creation
   - Email/Password or SSO; ToS/Privacy links
3. Family Creation
   - Fields: Family name (optional), timezone; add co‑parent email (optional)
4. Child Profiles
   - Add Child: name/nickname, age, sensory preferences (quick switches)
   - Photo avatar (optional)
5. Permissions & Consent
   - COPPA/GDPR‑K consent; data practices summary

Outcome: Family, parent, and child records created; go to Parent Home

## 2. Parent Home (Dashboard)

- Cards per child: Today’s tasks, timers planned, rewards progress
- Buttons: [Assign Tasks], [Create Timer], [Rewards], [Insights], [Ask a Coach]

## 3. Task Assignment (Parent)

- Task Library + New Task
- Create Task
  - Fields: Title, icon, optional photo steps, micro‑steps, estimated time, time of day
  - Recurrence: daily/weekly; due window
  - Assign to: one/many children
- Actions: Save → shows on child’s schedule
- Expectations: Simple, visual setup; minimal text required
- AI Assist: "Suggest Steps" button proposes 3–6 micro‑steps (editable); shows disclaimer and provenance; ≤2s response target
- Help: [Ask a Coach] contextual CTA if parent is stuck crafting supports

## 4. Timers (Parent)

- Create ADHD Timer
  - Types: Focus, Break, Transition
  - Duration presets; colors; audio/haptic preferences
  - Optional body‑break suggestions
  - AI Assist: suggest body‑break activities based on age/time of day
- Actions: Save; schedule or quick‑start from child device

## 5. Rewards (Parent)

- Configure Rewards
  - Types: screen time, activities, small purchases, experiences
  - Points or sticker model; milestones
- Actions: Save; rewards appear in child app

## 6. Insights (Parent)

- Weekly Summary
  - Metrics: tasks completed, focus sessions, average time on task, most successful times, challenges
  - Recommendations: “Try shorter focus blocks in the evening” (AI-assisted, non-medical)
- Export PDF (for educators/clinicians; no medical advice)

## 6a. Ask a Coach (Parent)

- Compose: question (free text), topic, optional goal/context; pre-send disclaimer
- Submit → answer with 2–4 short, actionable suggestions; cites sources
- Safety: medication/crisis topics return safe guidance + resource links
- Actions: [Save tip], [Copy], [Thumbs up/down], [Ask follow-up]
- History: recent questions accessible; can export to PDF later

---

## 7. Child App — Home

- Greeting: “Hi Sam! Ready for Today?”
- Sections: Today’s 2–3 prioritized tasks; Friendly character prompt
- Buttons: [Start Task], [Take a Break], [See Rewards]
- Expectations: Calm visuals, high‑contrast icons, minimal reading

## 8. Child — Start Task Flow

1. Task Card
   - Shows title, icon, progress bar
   - Buttons: [Start], [See Steps]
2. Steps View (optional)
   - Photo/voice guidance; big [Done] button per step
   - [Need a hint?] offers a short AI-assisted tip; optional; no PII
3. Focus Timer (if attached)
   - Visual countdown (green→yellow→red)
   - Gentle audio/haptics per settings
   - Pause/Resume; “I need a break”
4. Completion
   - Celebration animation; micro‑reward (sticker); progress to larger reward

Outcomes: Task marked completed; metrics logged; parent notified (optional)

## 9. Child — Take a Break

- Break Timer
  - Choices: 3/5/10 min; suggested body‑breaks (stretch, water)
- Return to task prompt at end

## 10. Child — Rewards

- Visual progress to goals
- Browse unlocked stickers/badges
- Request reward redemption → sends approval to parent

## 11. Child — Settings (child‑safe)

- Audio on/off, color theme (limited), help
- No account/privacy controls accessible by child

---

## 12. Co‑Parent Experience

- Invitation email → accepts and joins family with co‑parent role
- Views: same parent dashboard; cannot delete family; respects permissions

## 13. Notifications

- Parent: task completion, reward requests, weekly insights
- Child: gentle reminders; start task/timer prompts

## 14. Empty/Edge States

- No Tasks Today: Suggest quick wins; parent CTA
- Overdue: Gentle prompt; parent notified optionally
- Offline: Core timers/tasks still run; sync on reconnect

---

# FocusFlow Kids — Admin & Ops (Screens)

## A1. Admin Login (Web)

- OIDC with admin roles

## A2. Dashboard

- Metrics: families, active children, timers/day, completion rates, retention
- Regional filters (language/country)

## A3. Family/User Management

- Search family/parent/child; view status
- Actions: suspend/restore; GDPR export/delete; consent records

## A4. Content Library

- Review/approve shared task templates and photo guides
- Localized content management

## A5. Safety & Compliance

- COPPA/GDPR‑K audits; data minimization checks
- Incident log; access reviews

## A6. Feature Flags / Config

- Enable/disable modules per region (e.g., voice guidance)
- Gradual rollout, experiments

## A7. Translations

- Namespace explorer; key overrides per locale; export/import

## A8. Observability

- Error rates by screen; performance dashboards; crash reports aggregation
