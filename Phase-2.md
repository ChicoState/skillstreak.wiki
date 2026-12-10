 
# Phase II: Refining Interaction and Designing Wireframes
 
## Introduction
 
Phase I helped us identify who SkillStreak is designed for and some of the problems with existing habit-tracking applications. These included all-or-nothing streaks, guilt-driven reminders, and account settings that were difficult to find. Since then, the SE team has built and deployed a working MVP. For this phase, we focused on getting feedback from people outside our team, identifying areas that needed improvement, and using those findings to develop our wireframes.
 
About 30 software engineering students gave informal feedback during two live demonstrations, and external UX evaluators (n=2) completed cognitive walkthroughs of the MVP using our existing personas. We used the feedback from both activities to identify problems with the current design and determine what needed to change. From there, we developed wireframes covering the different interactions throughout the application, including error, empty, and confirmation states that were missing from the MVP.
 
## Methods
 
### Cognitive Walkthrough
 
We used a cognitive walkthrough to find places where a first-time user might not know what to do next, or might not know whether an action worked. Two external UX evaluators, both classmates outside the SkillStreak team, each completed one walkthrough of the MVP web application as it was deployed in mid-October 2026. Each evaluator was assigned one persona and scenario from our [Personas and Scenarios](Personas-&-Scenarios) page. Elijah Coleman evaluated as Alex, a 62-year-old retiree who knits as physical therapy and wants to share weekly or monthly progress with his therapist, get reminders for his exercises, and keep a record of his progress over time. Erick Carrillo evaluated as Ricky, a 24-year-old who wants to surf before work, with a scenario focused on getting reminders and finding motivation when he wakes up.
 
Both evaluators started on the dashboard and worked through the steps of their scenario. At each step they answered two questions: whether the user would know what to do at that step (Q1), and whether, after taking the correct action, the user would know it worked and that they were making progress toward their goal (Q2). Each evaluator then submitted a PDF with their step-by-step walkthrough, their answers to both questions, and, for Alex, a summary of the issues they ran into.
 
### Demo Q&A (Informal Feedback)
 
We also wanted early reactions from people outside the team to check that our design direction matched what potential users wanted before we finished the wireframes. The SE team gave two live demonstrations of the SkillStreak web application to about 30 undergraduate software engineering students in CSCI 430. Before the first demo, the UX team wrote three questions for the SE team to ask during the Q&A: what students would like to see in the social tab, what other features would be useful, and what they thought of the current page design. During the second demo, the SE team asked one more question: what would motivate students to use the app. Students answered out loud, and the SE team recorded their responses and passed them to the UX team through Slack and a shared feedback document. We also collected suggestions from the SE team in the project Slack channel. We report those separately below because they come from the developers, not from potential users.
 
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
 
The clearest problem was reaching reminders. Neither evaluator could get to the Reminders page, because there is no link in the sidebar and no way to open reminders from a skill. For Ricky this blocked his whole scenario, and for Alex it blocked one of his three main goals. Progress was the second problem. Alex had no way to show his therapist a summary of his progress, and nothing in the MVP shows how a skill improves over time.
 
The social features also left the evaluators unsure what had happened. After sending a friend request, users get no message saying it went through or what happens next. The leaderboard was hard to find and did not explain what information is shared or who can see it. In contrast, adding a skill worked well. Both evaluators completed it without trouble, and the instructions and feedback were clear at every step.
 
### Demo Q&A
 
**Demo 1: Social Tab, Features, and Page Design**
 
Students wanted the social tab to connect them with people they already know, such as friends, family, and people in their area, instead of strangers. Friendly competition came up several times, both as an idea for the social tab and as a separate feature request, with students suggesting challenges and leaderboards against friends or local users. Together these point to a need for accountability and comparison with people users already have a connection to.
 
Students also asked for more flexible goals. Some suggested goals that gradually reduce an unwanted habit instead of building a new one, and others wanted to check in on a goal several times a day instead of once. Several students wanted progress to feel more rewarding and suggested game-like features, including rewards for finishing tasks that could be spent elsewhere in the app, similar to a gacha system. On page design, students said the interface was not very exciting. Some pointed to the I Am Sober app as a design they liked, and the SE team passed along suggestions to make SkillStreak feel more like a game, similar to Duolingo. One student also asked for a way to delete several skills at once instead of one at a time. Overall, Demo 1 centered on social connection, flexible habit tracking, and motivation through rewards.
 
**Demo 2: Motivation**
 
When asked what would motivate them to use the app, students most often brought up social features first, which suggests that interacting with other people is a main reason to come back. Students also suggested a customizable avatar, similar to Reddit's, to make the app feel like their own. Others suggested share codes so friends could add a skill someone else had already created. Finally, students asked to be able to change their password from their profile settings. This supports our Phase I finding that account settings should not be buried.
 
**SE Team Suggestions (Not User Feedback)**
 
During development discussions, the SE team suggested adding XP to individual skills with default values, along with challenges between users and optional XP wagers. They also proposed searching for friends by username, a friends list, and the ability to select a friend to see their levels and shared skills. Another idea was community leaderboards for each skill, where each completed day adds points to that skill and total XP combines progress across all skills. One developer also expected the app's main brand color to be blue instead of green.
 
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
 
Next, we plan to run usability tests on the new wireframes with people outside CSCI 430, ideally including older users who better represent personas such as Alex. We also want to test whether social features and XP actually bring users back after a missed day or just add distractions. Finally, we want to check the proposed "Reduce a habit" goal type with potential users before the SE team starts building it.
 
## Personas and Scenarios
 
No personas or scenarios were changed during this phase. The feedback we collected supported the goals and problems identified in our original personas rather than introducing entirely new user types.
 
Alex's need to share progress with his therapist, Ricky's need for morning reminders, and Tom's interest in competing with his roommate were all supported by the walkthroughs and demo feedback. These results reinforced that our existing personas still represent the types of users we want SkillStreak to support.
 
## Caveats
 
Our walkthrough sample was small. Only two evaluators took part, and each was assigned a single persona, so our third persona, Tom, was not evaluated. His scenarios, such as falling behind during midterms and competing with his roommate, have not been tested yet.
 
We also simplified the walkthrough questions. Evaluators answered two questions at each step instead of the standard four. We combined "will the user recognize the correct action" and "will the user know how to perform it" into one question about whether the user would know what to do.
 
Finally, the demo audience was not necessarily our target audience. The roughly 30 participants were computer science students, who are generally more comfortable with technology than some of our intended users, such as the 62-year-old Alex persona. Some of their suggestions may reflect what developers find interesting more than what all potential users need.
 