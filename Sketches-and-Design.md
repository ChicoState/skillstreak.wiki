# Sketches

![Paper sketches of the core SkillStreak flows, screens A through E](paper_sketches.jpg)

This sheet maps the five main screens and how the user moves between them. Arrows show navigation, and the bracketed letters on screen A mark which control leads to which screen.

- **A – Dashboard.** The home screen after sign-in. Every skill the user tracks is listed with its start date, the date it was last done, and a small calendar of completed days. A persistent left sidebar holds the logo, Account, Social, and Settings so the user is never more than one click from the main areas. The **ADD** button opens screen B, each skill's gear icon opens menu C, the skill name opens screen D, and Social opens screen E.
- **B – Add a new skill.** A single short form: skill name, start date, target days (Sunday through Saturday toggles), and an optional description. Target days let the user set a realistic weekly goal instead of committing to every day.
- **C – Skill menu.** A small dropdown from the gear icon with **Modify** and **Remove**, keeping destructive actions out of the main view.
- **D – Skill detail.** One skill's full history: date started, days completed, days missed, and a link to its calendar history. This is the "recap" view a user could show someone else (for example, a physical therapist).
- **E – Social.** Tabs for Home, Add Friend, and Chat. Home lists friends. **Add Friend** opens a search popup with a + next to each result. **Chat** opens a message list, and selecting a user opens the conversation thread.

# Codex Prototype

![Early high-fidelity prototype: sign-in screen](mvp_login.png)

The first coded prototype of the sign-in screen. It is deliberately minimal (email, password, one primary button) so returning users can get to their progress quickly. The MVP currently uses a single demo account.

![Early high-fidelity prototype: dashboard](mvp_dashboard.png)

The first coded version of screen A. Compared with the paper sketch, it adds a greeting with today's date, a "Today's Focus" banner showing how many habits are on track, and per-skill cards that show progress toward the **weekly target** ("3 of 4 days") alongside the streak. A short message under each card ("One more run keeps your week on pace") tells the user what to do next. A month calendar at the bottom gives a low-pressure look back at completed days. Social is visible in the sidebar but marked "Soon," since it is outside the Sprint 1 scope.