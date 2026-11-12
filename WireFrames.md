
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

ADD-IMAGE

Returning users can sign in using their @csuchico.edu email. Users who do not have an account can select "Create an account" to move to the registration page.

### Sign In – Error

ADD-IMAGE

If sign-in fails, the message explains what went wrong. The email remains filled in, the password field is highlighted, and users are given the option to select "Forgot password?"

*Addresses Phase I finding: vague error messages.*

### Create Account

ADD-IMAGE

A simple three-field registration form restricted to campus email addresses.

### Create Account – Error

ADD-IMAGE

Field-level error messages explain exactly what needs to be corrected, such as an email address that already has an account.

## 2. Dashboard

### Dashboard

ADD-IMAGE

The main screen users see after signing in. The XP bar shows overall progress, while each skill card displays weekly progress toward its target, day indicators, a streak pill, and options to "Mark complete" or "View details".

Missed days use supportive language rather than warnings, allowing users to see their progress without feeling discouraged.

*Addresses Phase I weekly-target finding and demo feedback on gamification.*

### Dashboard – New User

ADD-IMAGE

An empty state for users who have just created an account. It provides two clear options to get started: browse the skill library or create a custom skill.

### Dashboard – Timezone Setup

ADD-IMAGE

A one-time prompt shown during the user's first visit. This makes sure scheduled reminders and check-ins match the user's local day.

### Dashboard – Profile Menu Open

ADD-IMAGE

Selecting the email menu in the top-right corner opens the options for Profile & settings and Log out.

*Addresses Phase I finding: account controls should be easy to access.*

### Dashboard – Skill Menu Open

ADD-IMAGE

The "⋯" menu on each skill card provides access to Edit skill, View progress, Manage reminders, Pause practice, and Archive skill.

*Addresses cognitive walkthrough finding: users had no clear way to access reminders from an individual skill.*

### Dashboard – Practice Logged

ADD-IMAGE

After selecting "Mark complete", the skill card updates to show "Completed today — undo". A confirmation message also displays the XP earned.

*Addresses cognitive walkthrough finding: users could not always tell whether their actions were successful.*

### Dashboard – Bulk Select

ADD-IMAGE

Checkboxes allow users to select multiple skills and archive or delete them together rather than managing each one individually.

*Addresses demo feedback: bulk deletion.*

### Dashboard – Bulk Delete Confirm

ADD-IMAGE

Permanent deletion requires confirmation before continuing. Users are also given the option to archive their skills instead, allowing them to keep their progress history.

## 3. Skill Detail

### Skill Detail – Gym Workout

ADD-IMAGE

A detailed view of an individual skill, including overall statistics, an 8-week progress recap against the weekly target, a monthly calendar, and practice history.

The "Share recap" and "Mark complete for today" buttons remain accessible at the bottom of the page.

*Addresses cognitive walkthrough finding: users had no clear way to review their progress over time or share it with someone else, such as a therapist.*

### Manage Reminders

ADD-IMAGE

Users can manage reminders for an individual skill. Options include turning reminders on or off, selecting a time and specific days, and previewing the reminder message.

*Addresses cognitive walkthrough finding: both evaluators had trouble accessing the Reminders page.*

### Share Skill

ADD-IMAGE

Generates a share code that another user can enter to add the same skill to their own account. Only the skill and its goal are shared, not the user's practice history.

### Share Skill – Copied

ADD-IMAGE

A confirmation message appears after the share code has been copied.

*Addresses demo feedback: users wanted an easy way to share skills with friends.*

## 4. Skill Library

### Skill Library

ADD-IMAGE

Users can browse, search, and filter available skills by tag. Selecting "Add skill" adds an existing library skill to their routine, while "Create custom skill" allows them to make their own.

Skills created by the user display a "My skill" label, along with options to Edit or Archive them.

### Skill Library – No Results

ADD-IMAGE

An empty search state explains that no matching skills were found. Users can clear their search or create the skill themselves as a custom skill.

### Skill Library – Archived

ADD-IMAGE

Archived skills remain available along with their previous progress history. Users can restore an archived skill with one click.

## 5. Add and Edit Skills

### Add Skill – Daily

ADD-IMAGE

The default skill creation form. When Daily is selected, the target field is hidden because the goal is to complete the activity every day.

### Add Skill – Monthly

ADD-IMAGE

When Monthly is selected, the target field changes to "days per month (1–31)", allowing users to set a specific monthly goal.

### Add Skill – Multiple Per Day

ADD-IMAGE

Allows users to create habits that need to be completed more than once per day. The target field changes to "times per day" to account for the additional frequency.

*Addresses demo feedback: users wanted more flexibility in goal frequency.*

### Add Skill – Reduce Habit

ADD-IMAGE

The "Reduce a habit" option allows users to create a goal that gradually decreases over time. A preview of the schedule shows how the target changes, such as Week 1: 5 → Week 4: 2.

*Addresses demo feedback: users wanted the ability to gradually reduce unwanted habits.*

### Add Skill – Validation

ADD-IMAGE

If a required field is missing, a summary alert appears along with an error message next to the field that needs attention.

### Edit Skill

ADD-IMAGE

Uses the same form as Add Skill, but with the existing information already filled in. The "Delete skill" option is separated from the main actions to help prevent accidental deletion.

### Edit Skill – Delete Confirm

ADD-IMAGE

A confirmation message explains that deleting a skill is permanent and gives users the option to archive it instead.

*Addresses MVP review finding: "Delete" and "Archive" were used inconsistently.*

## 6. Profile and Settings

### Profile & Settings

ADD-IMAGE

The settings page allows users to manage their missed-skills digest, timezone, reminder times and days, and application color palette. Users can choose between green, blue, and purple.

*Addresses cognitive walkthrough finding: users had no clear way to access reminder settings.*

### Profile & Settings – Saved

ADD-IMAGE

A "Settings saved" confirmation message appears after the user makes and saves changes.

## 7. Social

### Social – Friends

ADD-IMAGE

Displays the user's friends, their levels, and the skills they share. A side panel also gives users an option to share one of their own skills.

### Social – Add Friend

ADD-IMAGE

Users can search for other people by username. Search results display shared skills and provide an "+ Add" button to send a friend request.

### Social – Request Sent

ADD-IMAGE

After sending a friend request, the button changes to "Request sent". A confirmation message explains that the friend will appear in the user's friends list once they accept.

*Addresses cognitive walkthrough finding: users received no feedback after sending a friend request.*

### Social – Friend Profile

ADD-IMAGE

Displays a friend's level, the skills shared between both users, and their weekly progress.

### Social – Leaderboard

ADD-IMAGE

Displays weekly community rankings for individual skills. The current user's position is highlighted, with an explanation of how points are calculated underneath.

The leaderboard is designed to encourage friendly competition and resets every Monday.

*Addresses demo feedback: interest in challenges and leaderboards; cognitive walkthrough finding: the original leaderboard did not clearly explain what it displayed.*
