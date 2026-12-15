# Phase III: Usability Evaluation

## Introduction

In Phase II we turned feedback from the class demos and two cognitive walkthroughs into a full set of wireframes. The walkthroughs showed that people could add a skill without trouble but got lost when they tried to set reminders, share progress, or look at a friend's activity. For Phase III we built those wireframes into a clickable Figma prototype and tested it with real participants for the first time. We wanted to know whether the Phase II changes fixed those problems and which parts of the design still slow people down.

- **Prototype:** [SkillStreak Figma prototype](https://www.figma.com/proto/Md49c7g8en0xlQWyt58tPp/Prototype?node-id=2003-326&starting-point-node-id=2003-326) (see the [Prototype](Prototype) page for a screen-by-screen guide)
- **Protocol:** [Usability test protocol (PDF)](https://raw.githubusercontent.com/wiki/ChicoState/skillstreak/Skill_Streak_Protocol.pdf)
- **Data:** [Data collection spreadsheet](https://docs.google.com/spreadsheets/d/1mH36uHQ-f4hWGIloPIYRnDTcAUeFiUpx8D941CPJxxg/edit?usp=sharing) (no personally identifying information)
- **Printable version:** [Phase III full report (PDF)](https://raw.githubusercontent.com/wiki/ChicoState/skillstreak/Phase_3_Full_Report.pdf)

## Methods

### Approach

We ran a formative usability test. The prototype is still being designed, so our goal was to find problems we could fix before the SE team builds these screens, not to measure final performance against a benchmark. Each session was a moderated think-aloud test. A team member read each task aloud, and the participant worked through the prototype while saying what they were looking for and what they expected to happen. Thinking aloud let us see where participants hesitated and why, which a completion score alone would not show.

We collected both qualitative and quantitative data. The qualitative data consists of think-aloud comments, the reason behind each rating, and answers to the debrief questions. The quantitative data consists of task completion (complete, partial, or not complete) and two 1–5 ratings per task.

### Participants

Six people took part (n=6). Logan moderated the sessions with P1 and P2, Erik moderated P3 and P4, and Branson moderated P5 and P6. All participants were students recruited from the Usability Engineering class. The sessions took place on December 8, 2026, in focus rooms over a two-hour period. Two participants had used a streak or habit app before: P3 had used I Am Sober, and P6 had used Duolingo. The other four had never used a skill tracker. Every participant signed an informed consent form before the session started, and the data spreadsheet identifies people only by participant number.

### Materials and Procedure

The only stimulus was our Figma prototype, shown in presentation mode. It contains the dashboard, the skill library, the custom skill form, skill details and progress, the social tab with a friends list and profiles, a skill leaderboard, and reminder settings. We shared the prototype link with participants, and each participant used their own device. Each session started on the prototype's dashboard and took about ten minutes.

All six sessions followed the [protocol](https://raw.githubusercontent.com/wiki/ChicoState/skillstreak/Skill_Streak_Protocol.pdf). The moderator read the introduction and asked four background questions about the participant's experience with skill trackers. The moderator then read the seven tasks in the same order for everyone. Moderators gave no hints. If a participant asked how to do something, the moderator asked what they would try.

A task counted as **complete** when the participant reached the correct page and clicked the correct buttons, no matter which path they took. It counted as **partial** when the participant got close but did not finish, and as **not complete** when they gave up. After each task, the moderator recorded completion and asked both rating questions. After the last task, the moderator asked seven debrief questions. Logan and Erik took notes in a copy of the protocol and then moved the results into the spreadsheet. Branson read the same script but typed answers directly into the spreadsheet.

To replicate this study, a researcher needs the prototype link, the protocol PDF, a consent form, and a copy of the data spreadsheet template. The protocol contains the introduction script, the background questions, the exact wording of each task scenario, the rating questions with space for notes, and the debrief questions.

### Tasks and What Each One Tests

| Task | Scenario read to the participant | UX component it reveals |
|---|---|---|
| 1 | You have just completed your skill 3. Your goal is to mark it as complete in your dashboard. | Efficiency and feedback |
| 2 | You have decided that you want to learn music. Find the skill in the skill library and add it to your dashboard. Mark it as complete. | Learnability and navigation |
| 3 | You've been challenged by a friend to start a new streak and make it daily. Make a custom skill and add it to your dashboard. | Discoverability and flexibility |
| 4 | You've been making decent progress on your skills and want to share one with a friend. Check your skill's progress and share it with a friend. | Discoverability and feedback |
| 5 | You are curious about your friend's progress on their skills. Navigate to their profile (User2) and find their most progressed skill. | Navigation and information clarity |
| 6 | You're curious how you stack up against other people's streaks. Find out where you rank. | Navigation and information clarity |
| 7 | You need to check how often a skill is occurring and whether your reminders are on the days you want. | Discoverability and match with mental models |

**Task 1** covers the action users will repeat every day, so it has to be immediately obvious. It tests whether the complete button can be found without searching and whether the participant can tell that the check-in worked.

**Task 2** tests navigation and learnability. We wanted to see whether participants could find the skill library from the sidebar and understand how a skill they add shows up on their dashboard.

**Task 3** responds to the Phase II demo audience, who asked for more flexible goals. We added a custom skill form with frequency options. This task tests whether people can find the custom option, which is separate from the preset library, and whether the frequency settings make sense.

**Task 4** responds to Alex's Phase II walkthrough, which had no way to share progress with his therapist. We added share codes in response. This task tests whether sharing is discoverable and whether participants get clear feedback that sharing worked.

**Task 5** tests the social navigation and how clearly a friend's progress is presented. It addresses the Phase II finding that social features gave too little information about what other people could see.

**Task 6** follows up on the Phase II walkthroughs, which found that the leaderboard was hard to find and its purpose was unclear. This task tests whether participants can reach it from the social tab and read their own position. A participant succeeded when they opened the guitar leaderboard and stated their position.

**Task 7** targets the biggest problem from Phase II, where neither evaluator could reach reminders. We redesigned access so reminders open from each skill's options menu. This task tests whether that change solved the problem.

### Questions and What They Measure

The four **background questions** ask whether the participant has used a skill tracker, which ones, what they liked, and what they would improve. These questions tell us what expectations and mental models each person brings, which helps explain differences between participants.

After each task, the **ease rating** (1 = Very Difficult, 5 = Very Easy) measures perceived usability, meaning how much effort the task took from the participant's point of view. The **satisfaction rating** (1 = Very Dissatisfied, 5 = Very Satisfied) measures how the interaction felt, which can differ from ease. A participant can complete a task easily and still be unhappy with how it was designed. We asked for a reason after each rating so we could tie every number to a specific part of the design.

The seven **debrief questions** cover the whole experience:

| Debrief question | What it tells us |
|---|---|
| How easy was the website to use overall? | Overall usability across tasks |
| What was confusing or difficult? | Specific usability problems |
| Which features did you like most? | Design elements worth keeping |
| Was anything missing that you expected? | Gaps in usefulness |
| What would you change or improve? | Participant-suggested fixes |
| Would you use SkillStreak? Why or why not? | Early signal of adoption and perceived value |
| Do you have any other feedback? | Anything the other questions missed |

## Findings

### Task Completion and Ratings

Participants fully completed 41 of 42 task attempts. The one partial completion was P4 on Task 7. P4 reached the right area but looked for reminders on the dashboard's day circles instead of in the options menu.

| Task | Completed | Avg. ease (1–5) | Avg. satisfaction (1–5) |
|---|---|---|---|
| 1. Mark a skill complete | 6/6 | 5.00* | 4.50 |
| 2. Add a skill from the library | 6/6 | 5.00 | 4.83 |
| 3. Create a custom daily skill | 6/6 | 4.67 | 4.83 |
| 4. Share a skill's progress | 6/6 | 4.00 | 4.17 |
| 5. Find a friend's top skill | 6/6 | 4.83 | 4.50 |
| 6. Find your leaderboard rank | 6/6 | 4.83 | 4.67 |
| 7. Check reminders and frequency | 5/6 (1 partial) | 3.83 | 4.33 |
| **All tasks** | **41/42** | **4.59** | **4.55** |

\*P5's Task 1 ease rating was not recorded, so this average uses five participants.

Ratings were high overall. Of the 83 ratings we collected, 56 (67%) were a 5, and only 7 were a 3 or lower. Tasks 1, 2, 3, 5, and 6 all averaged above 4.6 for ease, which suggests the main navigation (the sidebar, the skill library, and the social tab) is easy to learn. The two tasks that scored lower, Task 4 and Task 7, are both actions that sit behind a skill's options menu instead of on the dashboard.

### Breakdown by Participant

| Participant | Prior tracker | Moderator | Avg. ease | Avg. satisfaction | Lowest-rated task |
|---|---|---|---|---|---|
| P1 | None | Logan | 4.86 | 4.86 | Task 7 |
| P2 | None | Logan | 4.29 | 3.57 | Task 7 (ease), Task 4 (satisfaction) |
| P3 | I Am Sober | Erik | 4.57 | 4.57 | Task 5 (satisfaction) |
| P4 | None | Erik | 4.43 | 4.86 | Task 7 |
| P5 | None | Branson | 4.83 | 4.86 | Task 4 |
| P6 | Duolingo | Branson | 4.57 | 4.57 | Tasks 4, 5, and 6 |

P2 was the most critical participant and gave five of the seven ratings of 3 or lower. Prior experience did not change the results much. The two experienced participants (P3 and P6) averaged 4.57 for both ease and satisfaction, and the four new users averaged 4.59 for ease and 4.54 for satisfaction. Results were also similar across moderators, with average ease ranging from 4.50 to 4.69.

### Reminders Are Still Hard to Find

Task 7 had the lowest ease score (3.83) and the only partial completion. P2 rated it 2 out of 5 for ease and said there was no key explaining what each reminder symbol means. Four of the six participants (P1, P3, P4, and P5) brought up the three-dot options menu, saying either that it was hard to find or that it should appear on every skill. In the prototype, only one skill card had this menu, which made the task harder than it would be in a finished product. Still, P4's comment points to a separate problem. He expected to change his schedule by clicking the day circles on the dashboard and said the menu "didn't match [his] mental model." Branson's two participants (P5 and P6) both rated Task 7 a 5, so the difficulty was not universal, but P5 still recommended adding the menu to every skill.

### Sharing Is Buried

Task 4 had the lowest satisfaction score of any task (4.17) and the second-lowest ease score (4.00). P2 gave it a 2 for satisfaction because it was hard to pick the skill to share and there was no share button on the skill itself. P4 and P6 made the same point independently, saying a share button should be on the skill in the dashboard instead of hidden in a menu. P3 finished the task but called the path "a little convoluted" because he first tried View Details. Once participants found the share code, they liked it. P3 joked that the code "can be sent by pigeon," and P1 said he liked the social side of sharing.

### Friend Profiles Need Clearer Information

Every participant found User2's profile, and Task 5 averaged 4.83 for ease. The lower satisfaction ratings came from what the profile shows once a participant reaches it. P3 expected a list of all of a friend's skills, not just the ones they share. P1 said a friend's skill level should be larger and that it was hard to tell what they had worked on recently. P6 suggested attaching friends to the user's profile.

### What Participants Liked

The skill library was the feature participants praised most, and P3 and P4 both named it in the debrief. P4 also said it was easy to find because it sits right in the sidebar. Participants also liked the custom skill form and its options (P2 and P3), the social features (P1 and P6), the leaderboard (P6), and recurring schedules for skills (P5). P1 noticed the absence of pop-ups and said nothing got in the way of finishing a task. When asked whether they would use SkillStreak, P3 and P6 said yes. P1 and P2 said they would use it if it were a mobile app instead of a website, and P4 said maybe because he does not usually track goals.

### Missing Features

Participants asked for a few things the prototype does not have. P3 wanted a chart or long-term view of progress, P1 wanted skill suggestions based on the skills they already have, and P2 wanted links to resources for practicing a skill. P3 also asked for the option to use the app without an account and suggested a mascot that gains accessories as the user levels up. Each of these requests came from a single participant, so we treat them as ideas to consider and not as confirmed needs.

## Conclusions

### (A) Recommended Changes

**1. Put the options menu on every skill card, and let users reach reminders from the skill itself.** This is the most important change because reminders were also the biggest failure in Phase II. Four of six participants mentioned the menu, and Task 7 had the lowest ease score. Adding the menu to every card fixes the prototype's inconsistency. We also recommend letting users tap a skill's day circles to edit its schedule, since that is where P4 expected it to be.

**2. Add a key or labels for the reminder symbols.** P2's lowest ratings came from not knowing what the reminder icons meant. Short text labels or a legend on the reminder screen would fix this.

**3. Add a share button directly on each skill.** Three participants independently asked for this, and Task 4 had the lowest satisfaction. Moving the share action out of the menu and onto the skill card or skill detail page matches what participants expected.

**4. Show a friend's full skill list and make skill levels more visible.** Task 5 was easy to complete, but P1 and P3 had trouble reading what they found. Profiles should list all of a friend's skills, show levels more prominently, and indicate recent activity.

**5. Explore a mobile version.** Two of six participants said they would only use SkillStreak as a phone app. A mobile version fits a habit tracker that people check daily, and it is worth raising with the SE team for future work.

### (B) Aspects to Keep As-Is

**Keep the dashboard's complete button.** Task 1 averaged 5.0 for ease, and participants described the button as "right there" and "labeled correctly." P2 rated satisfaction a 3 because it "doesn't have the right vibe," but no one had trouble using it.

**Keep the skill library and its place in the sidebar.** Task 2 averaged 5.0 for ease, and the library was the most-praised feature in the debriefs.

**Keep the custom skill flow.** Task 3 averaged 4.67 for ease and 4.83 for satisfaction, and participants liked the options when creating a skill. P4 noted that the button was small, but everyone found it.

**Keep the social tab and leaderboard.** Tasks 5 and 6 both averaged 4.83 for ease. The leaderboard was hard to find and unclear in Phase II, and moving it under the social tab solved that problem.

**Keep the interface free of pop-ups.** Our Phase I research found that upsells and guilt-driven prompts push users away. P1 specifically mentioned that nothing interrupted him, which supports keeping that rule.

## Caveats

**The sample was small.** Six participants are enough to find the most common usability problems in a formative test, but not enough to treat the averages as precise. A single rating can move a task's average by almost a full point.

**Prototype fidelity affected some tasks.** The three-dot menu was on only one skill card, so part of the difficulty in Tasks 4 and 7 came from the prototype being incomplete, not just from the design. A fully built prototype might score higher on those tasks.

**Some task wording gave hints.** Task 2 told participants to use the "skill library," and Task 5 named "User2," which pointed them toward the right place. Ease scores for those tasks may be higher than they would be if users had to find these features on their own.

**The task order was fixed.** All participants did the tasks in the same order, so later tasks may have been easier because participants had already learned the layout.

**Ratings may be inflated.** Participants gave their ratings out loud to a moderator they likely knew, which can push scores up. Several comments describe a problem next to a rating of 4 or 5. Most participants also had no experience with skill trackers, so they had little to compare our design against.

**Our notes were uneven.** P5 and P6's sessions were recorded directly in the spreadsheet, so we have their ratings and debrief answers but not their think-aloud observations. P5's Task 1 ease rating is missing. We did not record task times or count errors, so our efficiency data is limited to participants' own ratings and comments.

**Participants may not represent all of our users.** All six participants were college students in a usability course, and they likely know more about interface design than a typical user. Our personas also include a commuter and a retiree, and those groups may have different expectations and comfort levels with technology. Future rounds of testing should include participants outside the class and outside the university, and they should test the design on phones as well as computers.
