# SkillStreak
 
SkillStreak is a web app that helps people practice any skill consistently by tracking streaks and weekly progress, and making it easy to get back on track after a missed day.

**[Try the published prototype](https://www.figma.com/proto/Md49c7g8en0xlQWyt58tPp/Prototype?node-id=2003-326&starting-point-node-id=2003-326)**
 
## UX Team
 
All three members contributed equally across all three phases.
 
| Member | Phase I | Phase II | Phase III |
|---|---|---|---|
| **Erik Flores-Siemsen** | Competitive analysis, heuristic evaluation of Duolingo, Phase I report | Cognitive walkthrough planning, wireframes, Phase II report | Wrote the usability test protocol, built prototype screens, moderated sessions with P3 and P4 |
| **Logan Roche** | Competitive analysis, personas and scenarios, paper sketches | Demo Q&A, wireframes, Phase II report | Built prototype screens, co-wrote the informed consent form, moderated sessions with P1 and P2 |
| **Branson Bergmann** | Personas and scenarios, paper sketches | Cognitive walkthrough, wireframes, Phase II report | Built prototype screens, planned the sprint, co-wrote the informed consent form, moderated sessions with P5 and P6 |

## User-Centered Design Artifacts
 
- [Personas and Scenarios](Personas-&-Scenarios)
- [Sketches and Design](Sketches-and-Design)
- [Wireframes](WireFrames)
- [Prototype](Prototype)
 
## Phase I: Analyzing Users, Competitors, and Initial Designs
 
**Executive Summary**
 
- **Who we're designing for:** We are designing for people who want to build a habit but fall off after a busy week, such as a college student juggling exams, a commuter who wants to surf before work, and a retiree doing therapy exercises.
- **What we studied:** We compared three competitors (Habitify, Duolingo, Cohorty) and ran a heuristic evaluation of Duolingo, the best-known streak-based app, against Nielsen's 10 usability heuristics (7.67/10 overall).
- **What we learned:** Always-visible progress keeps people coming back, but all-or-nothing streaks and guilt-driven prompts push them away once they slip. Upsells and buried account settings add friction.
- **What it means for SkillStreak:** We should show progress right after sign-in, measure consistency against a weekly target instead of only an unbroken streak, keep screens free of pop-ups, and keep account controls one click away.
- **Where we ended up:** We produced personas, scenarios, paper sketches of five core screens, and a first coded prototype of sign-in and the dashboard.
- **Biggest open question:** We still need to learn whether weekly targets and friendly competition actually keep people coming back after a missed day. Phase I relied on personas, not real users.
 
[Full Phase I report](Phase-1)
 
## Phase II: Refining Interaction and Designing Wireframes
 
**Executive Summary**
 
- **Demo Q&A:** About 30 CSCI 430 students most wanted social features built around people they already know, plus friendly competition and rewards for staying consistent. They also asked for more flexible goals, such as reducing a bad habit or checking in several times a day.
- **Cognitive walkthrough:** Both evaluators added a skill without trouble but could not reach Reminders, since nothing in the navigation or on a skill links to it. Alex's evaluator also found no way to share progress with a therapist or review growth over time.
- **How the design changed:** Weekly-target progress became the main metric on the dashboard; we added a skill detail/recap screen, reminder times, confirmation messages, a delete confirmation, and error and empty states; and we made navigation and wording consistent across every screen.
- **Personas and scenarios:** We made no changes. The walkthroughs and demo feedback supported the goals already in our personas.
 
[Full Phase II report](Phase-2)
 
## Phase III: Usability Evaluation
 
**Executive Summary**
 
**Deliverables:** [Published prototype](https://www.figma.com/proto/Md49c7g8en0xlQWyt58tPp/Prototype?node-id=2003-326&starting-point-node-id=2003-326) · [Usability test protocol (PDF)](https://raw.githubusercontent.com/wiki/ChicoState/skillstreak/Skill_Streak_Protocol.pdf) · [Data spreadsheet](https://docs.google.com/spreadsheets/d/1mH36uHQ-f4hWGIloPIYRnDTcAUeFiUpx8D941CPJxxg/edit?usp=sharing)
 
For this sprint we finished an interactive Figma prototype of SkillStreak and ran a formative usability test with six participants. Each participant thought aloud while completing seven tasks covering the dashboard, the skill library, custom skills, sharing, friends' profiles, the leaderboard, and reminders. After each task they rated how easy it was and how satisfied they were on a 1–5 scale.
 
The core of the app works. Participants fully completed 41 of 42 task attempts, with one partial completion on Task 7. Marking a skill complete and adding a skill from the library both averaged a 5 for ease, and creating a custom skill, viewing a friend's profile, and finding a leaderboard rank all averaged above 4.6. When we asked what they liked, participants most often named the skill library and the social features.
 
Reminders are still the weakest part of the design, which is the same problem our Phase II walkthroughs found. Task 7 (checking a skill's schedule and reminders) had the lowest average ease at 3.83, and four of the six participants said the options menu (the three dots) was hard to find or should be on every skill. Part of this comes from the prototype, which only had that menu on one skill, but participants also expected to reach reminders from the skill card itself. Sharing progress was the other weak spot. It had an average ease of 4.0 and the lowest satisfaction of any task (4.17). Three participants said a share button belongs on the skill or the dashboard instead of behind a menu.
 
Our main recommendations are to put the options menu on every skill card, add a visible share button to each skill, explain the reminder symbols, and make a friend's skill levels and full skill list easier to read. The skill library, the custom-skill flow, the social tab, and the leaderboard tested well, and we recommend keeping them as they are. Two participants also said they would be more likely to use SkillStreak as a mobile app than as a website.
 
[Full Phase III report](Phase-3)