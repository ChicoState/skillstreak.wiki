
# Wireframes

These 33 wireframes cover the different interactions throughout SkillStreak, including error, empty, and confirmation states. They are organized into seven main flows. The first frame in each flow shows the default screen, while the remaining frames show the different states a user can reach from it.

All wireframes use the same demo user (Tom Reyes, from our [Personas and Scenarios](Personas-&-Scenarios) page) and the same date. This allows the screens to be viewed as one continuous session rather than separate examples. The designs follow our established design system, using a warm and calm color palette with green for primary actions and amber for areas that need attention.

## How the Screens Connect

```mermaid
flowchart LR
    SI[Sign in] --> D[Dashboard]
    CA[Create account] --> D
    SI <--> CA
    D --> SD[Skill detail]
    D --> L[Skill library]
    D --> S[Social]
    D --> P[Profile & settings]
    L --> A[Add / Edit skill]
    D -- skill menu --> A
    D -- skill menu --> R[Manage reminders]
    SD --> SH[Share skill]
    A --> D
```

The left sidebar (Dashboard, Skill library, and Social) appears throughout the main application, giving users quick access to the primary sections. Profile & settings and Log out are available through the menu under the user's email in the top-right corner.

The Add and Edit pages use a more focused layout, with a single "← Dashboard" link to return to the main screen.

## Scenario Walkthrough: Tom Falls Off Track

*Tom realizes on Thursday that he hasn't been to the gym since Sunday. He wants a simple way to see how far behind he is and get back into his routine without feeling pressured.*

1. **Sign in.** Tom enters his campus email and password. If he enters something incorrectly, the error message explains what went wrong while keeping his email filled in (*Sign in – error*).

2. **Check the dashboard.** Each skill card shows weekly progress (such as "2 of 4 this week") along with day indicators instead of relying entirely on streaks. His gym workout card says "2 days left to stay on pace" rather than displaying a warning. This follows our Phase I finding that all-or-nothing streaks can discourage users.

3. **Open the skill.** Tom selects "View details" to open *Skill detail – Gym workout*. Here he can see the skill's start date, completed and missed days, an 8-week progress recap, a calendar, and his practice history. He can see that although he had one slow week, he has still made progress throughout the month.

4. **Get back on track.** He selects "Mark complete for today". The dashboard updates, and a confirmation message shows "+10 XP · 250 / 400 to Level 4" (*Dashboard – practice logged*).

5. **Set a reminder.** From the "⋯" menu on his skill card, Tom opens *Manage reminders* and sets a 5:30 AM reminder for his gym days.

6. **Bring in his roommate.** Tom opens *Social – add friend*, searches for Jake's username, and sends a friend request. A confirmation message explains what happens next (*Social – request sent*). He can then open *Social – leaderboard* to compare their weekly progress.

**Other Scenarios Supported by the Wireframes:**

- **Alex (therapist recap):** From Skill detail, the "Share recap" option allows him to share a weekly or monthly summary with his therapist.
- **Ricky (morning reminder):** From Add skill, Ricky can open the skill menu and select Manage reminders. Reminders are now accessible in two clicks, addressing an issue found during our cognitive walkthroughs that made this task impossible in the MVP.

---

## 1. Sign In and Account Creation

### Sign In
<img width="1440" height="960" alt="Sign in" src="https://github.com/user-attachments/assets/27634be1-47f0-4868-92c2-783d6f7225e7" />

Returning users can sign in using their @csuchico.edu email. Users who do not have an account can select "Create an account" to move to the registration page.


### Sign In – Error
<img width="1440" height="960" alt="Sign in – error" src="https://github.com/user-attachments/assets/42322fbc-6719-45dd-8a1d-3b80401fe4a8" />

If sign-in fails, the message explains what went wrong. The email remains filled in, the password field is highlighted, and users are given the option to select "Forgot password?"

*Addresses Phase I finding: vague error messages.*

### Create Account
<img width="1440" height="960" alt="Create account" src="https://github.com/user-attachments/assets/ae0f4e76-1cb2-483b-a260-1d18b2df3e4e" />

A simple three-field registration form restricted to campus email addresses.

### Create Account – Error
<img width="1440" height="960" alt="Create account – error" src="https://github.com/user-attachments/assets/96aa15c3-8271-46f8-89fc-50a280947d07" />

Field-level error messages explain exactly what needs to be corrected, such as an email address that already has an account.

## 2. Dashboard

### Dashboard
<img width="1440" height="1259" alt="Dashboard" src="https://github.com/user-attachments/assets/f7c6a25c-6b61-4f99-a6fa-eed2dd6414fb" />

The main screen users see after signing in. The XP bar shows overall progress, while each skill card displays weekly progress toward its target, day indicators, a streak pill, and options to "Mark complete" or "View details".

Missed days use supportive language rather than warnings, allowing users to see their progress without feeling discouraged.

*Addresses Phase I weekly-target finding and demo feedback on gamification.*

### Dashboard – New User
<img width="1440" height="960" alt="Dashboard – new user" src="https://github.com/user-attachments/assets/59b792bf-575d-4744-8187-04252d2660c7" />

An empty state for users who have just created an account. It provides two clear options to get started: browse the skill library or create a custom skill.

### Dashboard – Timezone Setup
<img width="1440" height="1479" alt="Dashboard – timezone setup" src="https://github.com/user-attachments/assets/b148a6bf-8758-412e-a5bb-43e17efbc855" />

A one-time prompt shown during the user's first visit. This makes sure scheduled reminders and check-ins match the user's local day.

### Dashboard – Profile Menu Open
<img width="1440" height="1259" alt="Dashboard – profile menu open" src="https://github.com/user-attachments/assets/39c46837-b445-4f9f-ba2b-d9d5b1915e7b" />


Selecting the email menu in the top-right corner opens the options for Profile & settings and Log out.

*Addresses Phase I finding: account controls should be easy to access.*

### Dashboard – Skill Menu Open
<img width="1440" height="1259" alt="Dashboard – skill menu open" src="https://github.com/user-attachments/assets/fb495e16-e972-42ba-87d1-9817e4e96b7a" />


The "⋯" menu on each skill card provides access to Edit skill, View progress, Manage reminders, Pause practice, and Archive skill.

*Addresses cognitive walkthrough finding: users had no clear way to access reminders from an individual skill.*

### Dashboard – Practice Logged
<img width="1440" height="987" alt="Dashboard – practice logged" src="https://github.com/user-attachments/assets/f3ca6673-13f4-4162-bd1a-6f9588cbabc0" />


After selecting "Mark complete", the skill card updates to show "Completed today — undo". A confirmation message also displays the XP earned.

*Addresses cognitive walkthrough finding: users could not always tell whether their actions were successful.*

### Dashboard – Bulk Select
<img width="1440" height="1359" alt="Dashboard – bulk select" src="https://github.com/user-attachments/assets/77709eaa-a897-4a88-b0a7-2e005b3111db" />


Checkboxes allow users to select multiple skills and archive or delete them together rather than managing each one individually.

*Addresses demo feedback: bulk deletion.*

### Dashboard – Bulk Delete Confirm
<img width="1440" height="1359" alt="Dashboard – bulk delete confirm" src="https://github.com/user-attachments/assets/8bc8b409-d8e0-442d-a117-f840d34ee6a1" />


Permanent deletion requires confirmation before continuing. Users are also given the option to archive their skills instead, allowing them to keep their progress history.

## 3. Skill Detail

### Skill Detail – Gym Workout
<img width="1440" height="1223" alt="Skill detail – Gym workout" src="https://github.com/user-attachments/assets/7adee324-ae9b-4f2d-83d4-4ae1ec50f990" />


A detailed view of an individual skill, including overall statistics, an 8-week progress recap against the weekly target, a monthly calendar, and practice history.

The "Share recap" and "Mark complete for today" buttons remain accessible at the bottom of the page.

*Addresses cognitive walkthrough finding: users had no clear way to review their progress over time or share it with someone else, such as a therapist.*

### Manage Reminders
<img width="1440" height="1080" alt="Manage reminders" src="https://github.com/user-attachments/assets/ba4eccb0-cad3-4bc5-b243-9c09f2977540" />


Users can manage reminders for an individual skill. Options include turning reminders on or off, selecting a time and specific days, and previewing the reminder message.

*Addresses cognitive walkthrough finding: both evaluators had trouble accessing the Reminders page.*

### Share Skill
<img width="560" height="461" alt="Share skill" src="https://github.com/user-attachments/assets/b1d626c3-2720-41da-835c-4f92893b4422" />

Generates a share code that another user can enter to add the same skill to their own account. Only the skill and its goal are shared, not the user's practice history.

### Share Skill – Copied
<img width="560" height="461" alt="Share skill – copied" src="https://github.com/user-attachments/assets/f40892ae-5add-4912-ad34-bba59009d402" />


A confirmation message appears after the share code has been copied.

*Addresses demo feedback: users wanted an easy way to share skills with friends.*

## 4. Skill Library

### Skill Library
<img width="1440" height="1010" alt="Skill library" src="https://github.com/user-attachments/assets/9a1ad846-dac1-4c13-9aa0-f99a66cb2a81" />


Users can browse, search, and filter available skills by tag. Selecting "Add skill" adds an existing library skill to their routine, while "Create custom skill" allows them to make their own.

Skills created by the user display a "My skill" label, along with options to Edit or Archive them.

### Skill Library – No Results
<img width="1440" height="1010" alt="Skill library – no results" src="https://github.com/user-attachments/assets/8d206f58-9fbd-4dd3-9202-9ee3fa7528fb" />


An empty search state explains that no matching skills were found. Users can clear their search or create the skill themselves as a custom skill.

### Skill Library – Archived
<img width="1440" height="1253" alt="Skill library – archived" src="https://github.com/user-attachments/assets/70c6f8f0-10f9-4e8d-8f67-579dd506d3c7" />


Archived skills remain available along with their previous progress history. Users can restore an archived skill with one click.

## 5. Add and Edit Skills

### Add Skill – Daily
<img width="1200" height="1120" alt="Add skill – daily" src="https://github.com/user-attachments/assets/ef1d24ec-4799-40d4-8e9e-c0482b012400" />


The default skill creation form. When Daily is selected, the target field is hidden because the goal is to complete the activity every day.

### Add Skill – Monthly
<img width="1200" height="1120" alt="Add skill – monthly" src="https://github.com/user-attachments/assets/b9284302-acc4-4402-95f9-d13709dc46ca" />


When Monthly is selected, the target field changes to "days per month (1–31)", allowing users to set a specific monthly goal.

### Add Skill – Multiple Per Day
<img width="1200" height="1120" alt="Add skill – multiple per day" src="https://github.com/user-attachments/assets/88bfa53c-de34-4132-ae24-93fb74a50860" />


Allows users to create habits that need to be completed more than once per day. The target field changes to "times per day" to account for the additional frequency.

*Addresses demo feedback: users wanted more flexibility in goal frequency.*

### Add Skill – Reduce Habit
<img width="1200" height="1131" alt="Add skill – reduce habit" src="https://github.com/user-attachments/assets/96c177e9-334c-4e99-b8b5-7ac7eba7d046" />


The "Reduce a habit" option allows users to create a goal that gradually decreases over time. A preview of the schedule shows how the target changes, such as Week 1: 5 → Week 4: 2.

*Addresses demo feedback: users wanted the ability to gradually reduce unwanted habits.*

### Add Skill – Validation
<img width="1200" height="1182" alt="Add skill – validation" src="https://github.com/user-attachments/assets/8192b4c1-ad6f-4275-93b0-22f10a2cb4d4" />


If a required field is missing, a summary alert appears along with an error message next to the field that needs attention.

### Edit Skill
<img width="1200" height="1194" alt="Edit skill" src="https://github.com/user-attachments/assets/3b15b9f0-2a1d-4afe-8a9b-8e609a6901c1" />


Uses the same form as Add Skill, but with the existing information already filled in. The "Delete skill" option is separated from the main actions to help prevent accidental deletion.

### Edit Skill – Delete Confirm
<img width="1200" height="1120" alt="Edit skill – delete confirm" src="https://github.com/user-attachments/assets/a7892b1a-7183-4fa3-aa59-2bd3f0ee4f06" />


A confirmation message explains that deleting a skill is permanent and gives users the option to archive it instead.

*Addresses MVP review finding: "Delete" and "Archive" were used inconsistently.*

## 6. Profile and Settings

### Profile & Settings
<img width="1440" height="1341" alt="Profile   settings" src="https://github.com/user-attachments/assets/a2e54d2e-f61b-4be4-a1eb-489fa0f58341" />


The settings page allows users to manage their missed-skills digest, timezone, reminder times and days, and application color palette. Users can choose between green, blue, and purple.

*Addresses cognitive walkthrough finding: users had no clear way to access reminder settings.*

### Profile & Settings – Saved
<img width="1440" height="1341" alt="Profile   settings – saved" src="https://github.com/user-attachments/assets/08bf2aa3-e9bf-4f9c-a7ab-33597630ef58" />


A "Settings saved" confirmation message appears after the user makes and saves changes.

## 7. Social

### Social – Friends
<img width="1440" height="1000" alt="Social – friends" src="https://github.com/user-attachments/assets/5f1046e6-8a1e-4ec4-b7f7-7f753d7659f7" />


Displays the user's friends, their levels, and the skills they share. A side panel also gives users an option to share one of their own skills.

### Social – Add Friend
<img width="1440" height="1000" alt="Social – add friend" src="https://github.com/user-attachments/assets/a2559e54-f5e0-4ad0-91e0-73dabfee1fad" />


Users can search for other people by username. Search results display shared skills and provide an "+ Add" button to send a friend request.

### Social – Request Sent
<img width="1440" height="1000" alt="Social – request sent" src="https://github.com/user-attachments/assets/ba142e1a-8b2a-4029-88b1-24799758541f" />


After sending a friend request, the button changes to "Request sent". A confirmation message explains that the friend will appear in the user's friends list once they accept.

*Addresses cognitive walkthrough finding: users received no feedback after sending a friend request.*

### Social – Friend Profile
<img width="1440" height="1000" alt="Social – friend profile" src="https://github.com/user-attachments/assets/938c539e-5144-4e54-ab8c-2cde173b2b75" />


Displays a friend's level, the skills shared between both users, and their weekly progress.

### Social – Leaderboard
<img width="1440" height="1000" alt="Social – leaderboard" src="https://github.com/user-attachments/assets/a3a28714-d94a-46e5-9e8a-cdfc1af77a29" />


Displays weekly community rankings for individual skills. The current user's position is highlighted, with an explanation of how points are calculated underneath.

The leaderboard is designed to encourage friendly competition and resets every Monday.

*Addresses demo feedback: interest in challenges and leaderboards; cognitive walkthrough finding: the original leaderboard did not clearly explain what it displayed.*
