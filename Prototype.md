# Prototype

**[Open the published SkillStreak prototype in Figma](https://www.figma.com/proto/Md49c7g8en0xlQWyt58tPp/Prototype?node-id=2003-326&starting-point-node-id=2003-326)**

This is the clickable prototype we used in our [Phase III usability evaluation](Phase-3). We built it in Figma from our Phase II [wireframes](WireFrames). It has 27 connected screens and about 190 interactions, so a participant can move through every flow in our test without help from the moderator. The prototype opens on the sign-in screen. Click **Sign in** to reach the dashboard, which is where every usability session started.

The screens stay low-fidelity on purpose. The grayscale layout keeps testers focused on navigation and wording instead of colors and branding, which is what a formative test needs to measure.

## What You Can Do in the Prototype

| Flow | Screens | What works |
|---|---|---|
| Sign in and account creation | Sign in, sign in error, create account, create account error | Signing in leads to the dashboard, and creating an account leads to the new-user dashboard. |
| Dashboard | Dashboard, new user, profile menu, skill menu, practice logged, bulk select, bulk delete | Users can mark any skill complete and watch the card and XP bar update, open the skill options menu, and select several skills to archive or delete. |
| Skill detail and sharing | Skill detail, share skill, share copied | Users can review a skill's progress, open the share dialog, and copy a share code with a confirmation. |
| Reminders | Manage reminders | Users can open reminders from the skill options menu and save a schedule. |
| Skill library | Library, no results, archived skills | Users can browse preset skills, add one to the dashboard, search, and view archived skills. |
| Add and edit skills | Add skill, validation, edit skill, delete confirm | Users can create a custom skill, choose how often it repeats, see form errors, and edit or delete a skill. |
| Social | Friends, add friend, friend profile, leaderboard | Users can view friends, open a friend's profile, send a friend request, and check their leaderboard rank. |
| Profile and settings | Profile & settings | Users can reach account settings from the menu under their email. |

## Key Screens

### Dashboard
<img width="720" alt="Dashboard" src="https://github.com/user-attachments/assets/d3e9b6f2-56de-49c9-983e-385aa70391c3" />

The dashboard shows each skill's weekly progress, day indicators, and a streak. The **Mark complete** button logs practice for the day (Task 1 in our test).

### Skill Options Menu
<img width="720" alt="Dashboard – skill menu open" src="https://github.com/user-attachments/assets/46358e66-18ea-4372-8357-7339fb89d4d3" />

The "⋯" menu leads to Edit skill, View progress, and Manage reminders (Tasks 4 and 7). In the tested version, only one skill card had this menu. Our usability test found that this made reminders and sharing harder to find, and we recommend adding the menu to every card.

### Skill Library
<img width="720" alt="Skill library" src="https://github.com/user-attachments/assets/7ffb3c68-99df-4c2a-9750-37ed40c823a6" />

The library lists preset skills by category and links to the custom skill form (Tasks 2 and 3).

### Skill Detail and Sharing
<img width="720" alt="Skill detail – Gym workout" src="https://github.com/user-attachments/assets/28f98902-b415-4cb9-bb2c-817420604700" />
<img width="360" alt="Share skill" src="https://github.com/user-attachments/assets/066cf1a0-a848-4210-9e83-8a2a205eb537" />

The skill detail page shows progress over time. The share dialog gives a code that a friend or therapist can use to follow the skill (Task 4).

### Manage Reminders
<img width="720" alt="Manage reminders" src="https://github.com/user-attachments/assets/56587947-d15e-4ca6-9b22-fec7f7011efc" />

Users choose which days a skill repeats and when they get a reminder (Task 7).

### Social: Friend Profile and Leaderboard
<img width="720" alt="Social – friend profile" src="https://github.com/user-attachments/assets/71fa89a5-6c83-47c5-8fae-59d93dd44327" />
<img width="720" alt="Social – leaderboard" src="https://github.com/user-attachments/assets/dabb4bce-f99d-4ed9-bc01-5a1b35f96cca" />

A friend's profile shows the skills they share and their progress (Task 5). The leaderboard ranks users who practice the same skill (Task 6).

## Earlier Prototype

In Phase I, we also coded a first version of the sign-in screen and the dashboard. Those screenshots are on the [Sketches and Design](Sketches-and-Design) page.
