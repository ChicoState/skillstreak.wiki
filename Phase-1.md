## Introduction

Most people who try to learn a new skill start strong and then fall off. A busy week or a missed day breaks the routine, and it's hard to get back into it. Existing apps help with parts of this. Habit trackers log daily actions, and apps like Duolingo use streaks and leaderboards to keep people coming back. But these tools are either built for one skill or treat progress as a solo activity.

SkillStreak is a web platform that helps users stay consistent while learning any skill. Users track daily practice, build streaks, and compete on leaderboards with others learning the same thing.

This phase focused on understanding the existing landscape before designing anything. We studied how current apps handle streaks, tracking, and competition, and where they fall short. These findings informed our first personas, scenarios, sketches, and wireframes.

## Methods

### Competitive Analysis

**Purpose:** Identify what similar products do well, where they fall short, and where SkillStreak can stand out.

**Process:**
1. We chose three competitors that overlap with SkillStreak's core idea:
   - **Habitify** – a general habit tracker focused on solo tracking
   - **Duolingo** – a language learning app built around daily streaks and weekly leaderboards
   - **Cohorty** – a social habit app built around group accountability, the closest match to our concept
2. We reviewed each product's website, pricing page, and public user reviews.
3. We compared all three in a grid using the same criteria: strengths, weaknesses, quality level, price, and platform.
4. We noted the gaps none of them covered well, which became SkillStreak's main differentiators.

### Heuristic Evaluation

**Purpose:** Get a detailed look at the usability of the competitor our users are most likely to already know. We chose Duolingo because it uses the same loop we're targeting (daily practice, a visible streak, and a leaderboard) and has over 100 million monthly users. Its patterns set the expectations users will bring to SkillStreak.

**Process:**
1. We used Nielsen's 10 usability heuristics as the evaluation framework.
2. We went through Duolingo's core flows: starting a lesson, completing it, viewing the streak, and checking the league leaderboard. [Add platform/device used, e.g. web on desktop]
3. We scored each heuristic from 1 to 10 and wrote a short explanation backing up each score.
4. We averaged the scores and summarized what SkillStreak should copy and what it should avoid.

## Findings

**Competitive Analysis**
1. Existing tools are either skill-specific or skill-agnostic but solo.
Duolingo’s streak and league system is very effective, but it only works for languages. Habitify works for any habit, but it’s a private checklist with no social element. Users who want to learn guitar, coding, or drawing have no app that combines flexible tracking with Duolingo-style motivation.
User need: Track progress on any skill, not just one domain.

2. Competition only motivates when it’s with the right people.
Duolingo leagues put you against random users at different levels and in different languages. Cohorty offers group accountability, but it centers on check-ins rather than measurable skill progress. Neither connects users with others learning the same thing.
User need: Compete and compare with peers working on the same skill.

3. Missing one day is punishing.
Across all three products, a broken streak resets visible progress. Duolingo’s recovery options (streak freezes) are tied to in-app currency or a paid tier. Reviews show this is where users quit: they miss a day, lose the streak, and don’t come back. This is the exact “fall off” problem from our introduction.
User need: A way to recover from a missed day without losing everything.

4. Logging has to be fast or it doesn’t happen.
The best-reviewed features in Habitify and Cohorty are one-tap check-ins. Friction in daily logging leads to skipped entries.
User need: Log daily practice in seconds.

Gap / differentiator: No competitor combines any-skill tracking, leaderboards with same-skill peers, and forgiving streak recovery. That combination is SkillStreak’s opportunity.

Heuristic Evaluation (Duolingo, overall 7.67/10)

1. Users expect to see their status instantly (Visibility: 9/10).
Duolingo always shows streak, XP, and progress, and users rely on it. However, it never confirms that progress synced across devices.
User need: See your streak and progress right after sign-in, with confirmation that it saved.

2. Users want control without penalties (User Control: 6/10).
Exiting a lesson loses progress, and the exit prompt guilt-trips the user. Checked answers can’t be undone, and skipping ahead requires a test.
User need: Leave, pause, or correct actions without being punished.

3. Interruptions hurt the experience (Aesthetic Design: 7/10).
Upsells, league pop-ups, and reward animations pile up after lessons and pull attention from the core task.
User need: Core screens, especially account and progress screens, free of clutter and pop-ups.

4. Help and account options are hard to find (Help: 6/10; Recognition: 8/10).
Settings, support, and account options are buried in menus or live outside the main flow.
User need: Easy access to password reset, sign-out, and account settings.

5. Consistency builds trust (Consistency: 8/10).
The fixed button placement and the green = right, red = wrong colors make Duolingo easy to learn. Feature differences between web and mobile undercut this.
User need: The same layout and features on desktop and mobile, which matches our Sprint 1 cross-device goal.
## Conclusions

We need to develop an app with similar effectiveness to that of Duolingo, with the flexibility of Habitify, along with the group accountability of Cohorty. How we can practically do this is by being specific with reminders and progress reports, also allowing members to connect with friends & specific people to help more effectively push one another on in a competitive fashion without leaving it too simple.

## Caveats

The first & obvious limitation of this is the fact that all of us are newer to the idea of UX design, and that may reflect itself in our use of tools. 

Another issue is the heavy use of Personas, without getting any real perspectives from real customers, so most of our stories & use cases are not from real customers who would be interacting with our project.

Something else is the lack of a tactile app or wireframes, only really having a few sketches to build our ideas off of and consider what the user experience may be like, we cannot practically click our way through a functional prototype, so a lot of feedback is theoretical in nature.