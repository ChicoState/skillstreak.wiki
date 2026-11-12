
# Phase II: Refining Interaction and Designing Wireframes

## Introduction

Phase I helped us identify who SkillStreak is designed for and some of the problems with existing habit-tracking applications. These included all-or-nothing streaks, guilt-driven reminders, and account settings that were difficult to find. Since then, the SE team has built and deployed a working MVP. For this phase, we focused on getting feedback from people outside our team, identifying areas that needed improvement, and using those findings to develop our wireframes.

We gathered informal feedback from approximately 30 software engineering students during two live demonstrations. We also had two external UX evaluators complete cognitive walkthroughs of the MVP using our existing personas. We used the feedback from both activities to identify problems with the current design and determine what needed to change. From there, we developed wireframes covering the different interactions throughout the application, including error, empty, and confirmation states that were missing from the MVP.

## Methods

### Cognitive Walkthrough

**Purpose:** Identify areas where a first-time user might have trouble understanding what to do next or knowing whether an action was completed successfully. The goal was to find navigation and feedback problems before moving further into the design process.

**Process:**

1. Two external UX evaluators (classmates outside the SkillStreak team) each completed one cognitive walkthrough.
2. Each evaluator was given a persona and scenario from our [Personas and Scenarios](Personas-&-Scenarios) page:
   - **Elijah Coleman: Alex** (62, retiree doing knitting as physical therapy). His goals were to share weekly or monthly progress with his therapist, receive reminders for his exercises, and keep records of his progress over time.
   - **Erick Carrillo: Ricky** (24, wants to surf before work). His scenario focused on receiving reminders about his goals and finding motivation when he wakes up.
3. Evaluators worked through the MVP web application as their assigned persona, using the version available in mid-October 2026. Both started from the dashboard.
   - **Q1:** Will the user know what to do at this step?
   - **Q2:** If the user completes the correct action, will they know it worked and that they are making progress toward their goal?
4. Each evaluator submitted a PDF containing a step-by-step walkthrough, their answers to both questions, and a summary of any issues they encountered (for Alex). See [Alex walkthrough](LINK) and [Ricky walkthrough](LINK).

### Demo Q&A (Informal Feedback)

**Purpose:** Get early feedback from people outside the team and see how potential users responded to the working MVP. We wanted to make sure our design direction was actually addressing what users wanted before finishing the wireframes.

**Process:**

1. The SE team presented two live demonstrations of the SkillStreak web application to approximately 30 undergraduate software engineering students in CSCI 430.
2. Before the first demonstration, the UX team prepared three questions for the SE team to ask during the Q&A:
   - What would you like to see included in the social tab?
   - What other features do you think would be useful?
   - What do you think of the current page design?
3. During the second demonstration, the SE team asked one additional question: *What would motivate you to use the app?*
4. Students shared their responses verbally. The SE team recorded the feedback and shared it with the UX team through Slack and a feedback document (see [Demo Feedback](LINK_TO_DOCX_OR_PDF)).
5. We also collected suggestions from the SE team through the project Slack channel. These are listed separately below because they represent feedback from developers rather than potential users.

## Findings

### Cognitive Walkthrough

**Alex (evaluated by Elijah Coleman)**

| Step | Q1: Know what to do? | Q2: Know it worked? |
|---|---|---|
| 1. Open the app and view the dashboard | Yes. Skills and longest streak are visible. | Yes. Progress and streak information confirm he is in the right place. |
| 2. Click "Add skill" | Yes. The button is easy to find. | Yes. A new page opens. |
| 3. Enter skill name (knitting) and frequency | Yes. The fields are clear. | Yes. The screen updates as information is entered. |
| 4. Add his therapist as a friend in Social | Yes. The friend feature is easy to find. | No. Nothing explains what happens after sending the request. |
| 5. Share his progress with his therapist | No. It is unclear how she would see his progress. The Leaderboard is not on the dashboard. | No. The Leaderboard does not explain what information is shared or who can see it. |
| 6. Find the Reminders page | No. There is no navigation link to the page. | N/A. He may never find it. |
| 7. Set a reminder (time, days, push/email) | Yes. The available options are easy to understand. | Yes. The screen updates as information is entered. |
| 8. Store data to track his growth | No. There is no option beyond checking in. | No. There is nothing showing his progress over time. |

**Ricky (evaluated by Erick Carrillo)**

| Step | Q1: Know what to do? | Q2: Know it worked? |
|---|---|---|
| 1. Click "Add skill" | Yes. The label matches what he wants to do. | Yes. A pop-up titled "Add a skill" appears with instructions. |
| 2. Click "View all" in the skills section to find where to add a reminder | Unsure. There is no reminder button on the dashboard, so he has to guess where to go. | Yes. The page displays all of his skills. |
| 3. Click the skill he just added | Yes. It seems like the right place to look. | No. There is no link between an individual skill and its reminders. |
| 4. Set a reminder | No. There is no clear way to reach the Reminders page, so he gives up and returns to the dashboard. | No. The task is never completed. |

**Key Findings**

1. **Reminders are difficult to find.** Both evaluators had trouble reaching the Reminders page. There is no link in the sidebar and no way to access reminders directly from a skill. This prevents Ricky from completing his entire scenario and keeps Alex from accomplishing one of his main goals.
2. **Progress is difficult to share and review.** Alex had no clear way to show his therapist a summary of his progress. There was also no way to see how his skills improved over time.
3. **Social features need better feedback.** After sending a friend request, users are not told whether the request was successful or what happens next.
4. **The purpose of the leaderboard is unclear.** The feature is difficult to find, and it does not explain what information is being shared or who can see it.
5. **Adding a skill works well.** Both evaluators were able to complete this process without difficulty. The instructions and feedback were clear throughout.

### Demo Q&A

**Demo 1: Social Tab, Features, and Page Design**

1. **Social features should focus on people users already know.** Students wanted the ability to connect with friends, family, and people in their local area rather than being limited to interacting with strangers.

   *User need:* A way to stay accountable with people they already have a connection with.

2. **Users are interested in friendly competition.** Social challenges and leaderboards came up multiple times, both as ideas for the social tab and as standalone feature requests. Students liked the idea of competing with friends or people in their area.

   *User need:* A way to compare progress and motivate each other.

3. **Not every goal is about doing more.** Students suggested adding goals that gradually reduce an unwanted habit. They also wanted the ability to complete certain goals multiple times throughout the day instead of being limited to one daily check-in.

   *User need:* More flexibility in how goals are created and tracked.

4. **Progress should feel rewarding.** Students suggested adding more game-like features, including rewards for completing tasks that could be spent on other items within the application, similar to a gacha system.

   *User need:* A more tangible reward for staying consistent.

5. **The application needs more visual appeal.** Students felt the current interface was not particularly exciting. Some pointed to the I Am Sober application as an example of a design they liked. The SE team also relayed suggestions for making the application feel more like a game, similar to Duolingo.

   *User need:* An interface that feels engaging and motivating rather than purely functional.

6. **Managing skills should be easier.** One student suggested adding the ability to delete multiple skills at once instead of having to remove them individually.

**Key Themes:** Social connection, flexible habit tracking, and motivation through rewards.

**Demo 2: Motivation**

1. **Social interaction is a major motivator.** When asked what would encourage them to use the application, students frequently brought up the social features first.

   *User need:* A reason to return to the application that involves interacting with other people.

2. **Personalization gives users a sense of ownership.** Students suggested adding a customizable character or avatar, similar to Reddit's avatar system.

   *User need:* A way to give the application more personality and make it feel like their own.

3. **Skills should be easy to share.** Students suggested using share codes that would allow friends to add a skill that someone else had already created.

   *User need:* An easier way for friends to participate in the same activities and goals.

4. **Basic account settings should be accessible.** Students asked for the ability to change their password through the profile settings.

   *User need:* Account management features that are easy to find. This also supports our Phase I finding that account settings should not be buried within the application.

**SE Team Suggestions (Not User Feedback)**

The SE team also provided several ideas during development discussions:

- Add XP to individual skills with default values, along with challenges between users and optional XP wagers.
- Allow users to search for friends by username, view a friends list, and select individual friends to see their levels and shared skills.
- Add community leaderboards for individual skills. Each completed day would contribute points toward that skill, while total XP would combine progress across all skills.
- One developer expected the application's primary brand color to be blue rather than green.

## Conclusions

### What We Learned

**1. Users can get started, but have trouble completing their goals.**

Both evaluators were able to add a skill without much difficulty. However, most of the problems appeared after that point. Setting reminders, sharing progress, and reviewing growth over time were all difficult or impossible to complete.

These features are important because they give users a reason to continue using SkillStreak beyond simply creating a goal. The application needs to support users throughout the process, especially when they miss a day or have trouble maintaining their routine. This is one of the main problems we set out to address in Phase I.

**2. Users need confirmation when they interact with the application.**

The walkthroughs showed that users were not always sure whether an action had been completed successfully. For example, there was no clear feedback after sending a friend request or an explanation of what the other person would be able to see.

The MVP also lacks confirmation messages for actions such as adding, editing, or completing a skill. This is important because our Phase I research showed that users want to know their progress has been saved. Without that confirmation, it is difficult to trust that the application is working as expected.

**3. Users want motivation, not just a place to track their habits.**

The demo feedback showed consistent interest in social features, rewards, and a more engaging interface. Students wanted the application to feel more like a game and give them reasons to return.

However, this needs to be balanced with what we learned in Phase I. Too much pressure or guilt-based gamification can discourage users rather than motivate them. Our approach is to make the application rewarding without making it demanding. Features such as XP, levels, and friendly competition can encourage consistency without penalizing users for missing a day or forcing them through unnecessary notifications.

**4. Goals need to support more than a daily schedule.**

Students brought up several situations that do not fit into a traditional daily, weekly, or monthly goal structure. These included gradually reducing a bad habit and completing an activity multiple times throughout the day.

This showed us that our current approach to goal tracking needs more flexibility. Users should be able to create goals that match what they are actually trying to accomplish rather than having to fit everything into the same format.

**5. Actions need consistent names and descriptions.**

While reviewing the MVP, we found that the application uses "Remove," "Delete," and "Archive" inconsistently for different actions. In some cases, the "Delete skill" button actually archives the skill instead of permanently removing it.

This creates confusion because users cannot easily predict what will happen to their information or whether their progress history will be preserved. Using consistent terminology will make these interactions easier to understand.

### Design Recommendations

| # | Recommendation | Based on | Wireframe Change |
|---|---|---|---|
| 1 | Make reminders accessible from every skill and through Settings. | CW: Both evaluators had trouble reaching Reminders. | Add reminder settings and a "Manage reminders" option within each skill's menu. |
| 2 | Make weekly progress the main measurement and allow users to see growth over time. | CW: Alex could not review his progress; Phase I weekly-target finding. | Show weekly progress on dashboard cards and add statistics, an 8-week chart, and a calendar to skill details. |
| 3 | Allow users to share progress with specific people. | CW: Alex could not share his progress with his therapist. | Add a "Share recap" option to individual skill pages. |
| 4 | Provide confirmation whenever an action changes user data. | CW: Missing feedback on social actions; Phase I synchronization finding. | Add confirmation messages for adding, editing, completing, and saving, with an Undo option where possible. |
| 5 | Build social features around existing connections and friendly competition. | Demo: Interest in local and family circles, challenges, leaderboards, and share codes. | Add a friends list, username search, individual skill leaderboards, and share codes. |
| 6 | Reward consistency without punishing missed days. | Demo: Requests for more game-like features; Phase I findings on guilt-driven design. | Add XP notifications for completed tasks and supportive messages when users miss a day. |
| 7 | Support more flexible goal types and frequencies. | Demo: Requests for reducing habits and completing activities multiple times per day. | Add a "Reduce a habit" goal type and a multiple-times-per-day frequency option. |
| 8 | Use consistent terminology for actions. | MVP review: Confusion between Remove, Delete, and Archive. | Use "Archive" for reversible actions and "Delete" for permanent actions, with confirmation for both. |
| 9 | Account for errors and empty states throughout the application. | Phase I error-handling findings and MVP review. | Design sign-in and form errors, new-user dashboards, empty search results, and archived skill views. |

### Future Work

- Conduct usability tests on the new wireframes with people outside of CSCI 430. We especially want to include older users who better represent personas such as Alex.
- Test whether social features and XP actually encourage users to return after missing a day, or whether they introduce unnecessary distractions.
- Validate the proposed "Reduce a habit" goal type with potential users before the SE team begins development.

## Personas and Scenarios

No personas or scenarios were changed during this phase. The feedback we collected supported the goals and problems identified in our original personas rather than introducing entirely new user types.

Alex's need to share progress with his therapist, Ricky's need for morning reminders, and Tom's interest in competing with his roommate were all supported by the walkthroughs and demo feedback. These results reinforced that our existing personas still represent the types of users we want SkillStreak to support.

## Caveats

- **Small walkthrough sample.** Only two evaluators completed cognitive walkthroughs, and each was assigned a single persona. Our third persona, Tom, was not evaluated. This means his scenarios, including falling behind during midterms and competing with his roommate, have not yet been tested.
- **Simplified walkthrough questions.** Evaluators answered two questions at each step rather than the standard four. We combined whether a user would recognize the correct action and understand how to perform it into a single question about whether they would know what to do.
- **The application changed after testing.** Evaluators used the mid-October MVP, which included Reminders and Leaderboard pages that have since changed or been removed from the current build. Some findings refer to features that may no longer work the same way.
- **Demo participants were not necessarily our target audience.** The approximately 30 participants were computer science students. They are generally more comfortable with technology than some of our intended users, such as the 62-year-old Alex persona. As a result, some suggestions may reflect what developers find interesting rather than what all potential users would need.
- **Feedback was collected secondhand.** The SE team recorded and summarized responses from the demonstrations before sharing them with the UX team. We do not have exact counts for how many students suggested each feature or how strongly they felt about individual ideas.
- **Wireframes are sometimes behind development.** The SE team has been implementing features before all wireframes are finalized. Because of this, some wireframes document screens that already exist rather than guiding their original development. Some of our recommendations may also come after related implementation decisions have already been made.
