
# Wireframes

These 33 wireframes cover the different interactions throughout SkillStreak, including error, empty, and confirmation states. They are organized into seven main flows. The first frame in each flow shows the default screen, while the remaining frames show the different states a user can reach from it.

All wireframes use the same demo user (Tom Reyes, from our [Personas and Scenarios](Personas-&-Scenarios) page) and the same date. This allows the screens to be viewed as one continuous session rather than separate examples. The wireframes are intentionally low-fidelity (grayscale, placeholder images, and lorem ipsum) so reviewers focus on layout and flow rather than visual style. Visual design will be applied in a later phase.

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
<img width="1440" height="960" alt="Sign in" src="https://github.com/user-attachments/assets/05d8369b-471a-4f7a-8426-21f678e6cb66" />


Returning users can sign in using their @csuchico.edu email. Users who do not have an account can select "Create an account" to move to the registration page.


### Sign In – Error
<img width="1440" height="960" alt="Sign in – error" src="https://github.com/user-attachments/assets/1fd82915-5f8e-42a3-a5cb-5e93a216566d" />

If sign-in fails, the message explains what went wrong. The email remains filled in, the password field is highlighted, and users are given the option to select "Forgot password?"

*Addresses Phase I finding: vague error messages.*

### Create Account
<img width="1440" height="960" alt="Create account" src="https://github.com/user-attachments/assets/1637ce1d-1820-4e50-b773-9ab95e4a27e9" />

A simple three-field registration form restricted to campus email addresses.

### Create Account – Error
<img width="1440" height="960" alt="Create account – error" src="https://github.com/user-attachments/assets/770f65c2-6def-4cdb-a788-51cdb4b317c8" />

Field-level error messages explain exactly what needs to be corrected, such as an email address that already has an account.

## 2. Dashboard

### Dashboard
<img width="1440" height="1259" alt="Dashboard" src="https://github.com/user-attachments/assets/d3e9b6f2-56de-49c9-983e-385aa70391c3" />

The main screen users see after signing in. The XP bar shows overall progress, while each skill card displays weekly progress toward its target, day indicators, a streak pill, and options to "Mark complete" or "View details".

Missed days use supportive language rather than warnings, allowing users to see their progress without feeling discouraged.

*Addresses Phase I weekly-target finding and demo feedback on gamification.*

### Dashboard – New User
<img width="1440" height="960" alt="Dashboard – new user" src="https://github.com/user-attachments/assets/67506ed7-f93d-4481-b664-11e49e5c86a4" />

An empty state for users who have just created an account. It provides two clear options to get started: browse the skill library or create a custom skill.

### Dashboard – Profile Menu Open
<img width="1440" height="1259" alt="Dashboard – profile menu open" src="https://github.com/user-attachments/assets/c04aafcc-d2f3-4bb4-b2e3-84b396971c61" />


Selecting the email menu in the top-right corner opens the options for Profile & settings and Log out.

*Addresses Phase I finding: account controls should be easy to access.*

### Dashboard – Skill Menu Open
<img width="1440" height="1259" alt="Dashboard – skill menu open" src="https://github.com/user-attachments/assets/46358e66-18ea-4372-8357-7339fb89d4d3" />


The "⋯" menu on each skill card provides access to Edit skill, View progress, Manage reminders, Pause practice, and Archive skill.

*Addresses cognitive walkthrough finding: users had no clear way to access reminders from an individual skill.*

### Dashboard – Practice Logged
<img width="1440" height="987" alt="Dashboard – practice logged" src="https://github.com/user-attachments/assets/90a54190-a1b0-4cff-8ecb-193b942b7bb1" />


After selecting "Mark complete", the skill card updates to show "Completed today — undo". A confirmation message also displays the XP earned.

*Addresses cognitive walkthrough finding: users could not always tell whether their actions were successful.*

### Dashboard – Bulk Select
<img width="1440" height="1359" alt="Dashboard – bulk select" src="https://github.com/user-attachments/assets/6b3a854d-df7f-49f1-8e3f-e0475d05d2ca" />


Checkboxes allow users to select multiple skills and archive or delete them together rather than managing each one individually.

*Addresses demo feedback: bulk deletion.*

### Dashboard – Bulk Delete Confirm
<img width="1440" height="1359" alt="Dashboard – bulk delete confirm" src="https://github.com/user-attachments/assets/ccfc215e-5d8c-43f3-9124-19010a907fd4" />


Permanent deletion requires confirmation before continuing. Users are also given the option to archive their skills instead, allowing them to keep their progress history.

## 3. Skill Detail

### Skill Detail – Gym Workout
<img width="1440" height="1223" alt="Skill detail – Gym workout" src="https://github.com/user-attachments/assets/28f98902-b415-4cb9-bb2c-817420604700" />


A detailed view of an individual skill, including overall statistics, an 8-week progress recap against the weekly target, a monthly calendar, and practice history.

The "Share recap" and "Mark complete for today" buttons remain accessible at the bottom of the page.

*Addresses cognitive walkthrough finding: users had no clear way to review their progress over time or share it with someone else, such as a therapist.*

### Manage Reminders
<img width="1440" height="1080" alt="Manage reminders" src="https://github.com/user-attachments/assets/56587947-d15e-4ca6-9b22-fec7f7011efc" />


Users can manage reminders for an individual skill. Options include turning reminders on or off, selecting a time and specific days, and previewing the reminder message.

*Addresses cognitive walkthrough finding: both evaluators had trouble accessing the Reminders page.*

### Share Skill
<img width="560" height="461" alt="Share skill" src="https://github.com/user-attachments/assets/066cf1a0-a848-4210-9e83-8a2a205eb537" />


Generates a share code that another user can enter to add the same skill to their own account. Only the skill and its goal are shared, not the user's practice history.

### Share Skill – Copied
<img width="560" height="461" alt="Share skill – copied" src="https://github.com/user-attachments/assets/c526be10-343b-40ae-9684-daf11168f53b" />


A confirmation message appears after the share code has been copied.

*Addresses demo feedback: users wanted an easy way to share skills with friends.*

## 4. Skill Library

### Skill Library
<img width="1440" height="1010" alt="Skill library" src="https://github.com/user-attachments/assets/7ffb3c68-99df-4c2a-9750-37ed40c823a6" />


Users can browse, search, and filter available skills by tag. Selecting "Add skill" adds an existing library skill to their routine, while "Create custom skill" allows them to make their own.

Skills created by the user display a "My skill" label, along with options to Edit or Archive them.

### Skill Library – No Results
<img width="1440" height="1010" alt="Skill library – no results" src="https://github.com/user-attachments/assets/9af0ea50-5ce7-4cab-9048-610dd0179296" />


An empty search state explains that no matching skills were found. Users can clear their search or create the skill themselves as a custom skill.

### Skill Library – Archived
<img width="1440" height="1253" alt="Skill library – archived" src="https://github.com/user-attachments/assets/bc5349f7-ef37-4e7c-b633-c9725733606b" />


Archived skills remain available along with their previous progress history. Users can restore an archived skill with one click.

## 5. Add and Edit Skills

### Add Skill – Daily
<img width="1200" height="1120" alt="Add skill – daily" src="https://github.com/user-attachments/assets/b07aaf57-48c8-4353-975d-df34f0680cd3" />


The default skill creation form. When Daily is selected, the target field is hidden because the goal is to complete the activity every day.


### Add Skill – Validation
<img width="1200" height="1182" alt="Add skill – validation" src="https://github.com/user-attachments/assets/52601cb0-50ab-44de-8978-1f5d78b326c5" />


If a required field is missing, a summary alert appears along with an error message next to the field that needs attention.

### Edit Skill
<img width="1200" height="1194" alt="Edit skill" src="https://github.com/user-attachments/assets/07271a35-b28e-4e4d-87db-f91d1c336a47" />


Uses the same form as Add Skill, but with the existing information already filled in. The "Delete skill" option is separated from the main actions to help prevent accidental deletion.

### Edit Skill – Delete Confirm
<img width="1200" height="1120" alt="Edit skill – delete confirm" src="https://github.com/user-attachments/assets/1a63e3f9-e0a7-475d-941f-dbc2ae9944ae" />


A confirmation message explains that deleting a skill is permanent and gives users the option to archive it instead.

*Addresses MVP review finding: "Delete" and "Archive" were used inconsistently.*

## 6. Profile and Settings

### Profile & Settings
<img width="1440" height="1341" alt="Profile   settings" src="https://github.com/user-attachments/assets/dbeecd8b-482c-4ff4-b6c0-5ab0fd2bc3f3" />


The settings page allows users to manage their missed-skills digest, timezone, reminder times and days, and application color palette.

*Addresses cognitive walkthrough finding: users had no clear way to access reminder settings.*

## 7. Social

### Social – Friends
<img width="1440" height="1000" alt="Social – friends" src="https://github.com/user-attachments/assets/728e2a1c-3a26-486c-9f6e-d5ab219edfa3" />


Displays the user's friends, their levels, and the skills they share. A side panel also gives users an option to share one of their own skills.

### Social – Add Friend
<img width="1440" height="1000" alt="Social – add friend" src="https://github.com/user-attachments/assets/38a74fcf-e1d3-4e20-91e4-046c3f19bf59" />


Users can search for other people by username. Search results display shared skills and provide an "+ Add" button to send a friend request.

### Social – Friend Profile
<img width="1440" height="1000" alt="Social – friend profile" src="https://github.com/user-attachments/assets/71fa89a5-6c83-47c5-8fae-59d93dd44327" />


Displays a friend's level, the skills shared between both users, and their weekly progress.

### Social – Leaderboard
<img width="1440" height="1000" alt="Social – leaderboard" src="https://github.com/user-attachments/assets/dabb4bce-f99d-4ed9-bc01-5a1b35f96cca" />


Displays weekly community rankings for individual skills. The current user's position is highlighted, with an explanation of how points are calculated underneath.

The leaderboard is designed to encourage friendly competition and resets every Monday.

*Addresses demo feedback: interest in challenges and leaderboards; cognitive walkthrough finding: the original leaderboard did not clearly explain what it displayed.*
