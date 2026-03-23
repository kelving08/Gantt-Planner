# Gantt Planner — Privacy Policy

**Last updated:** March 22, 2026

## 1. Introduction

Gantt Planner ("the App") is a Jira Forge application that provides Gantt chart scheduling and team management capabilities within Atlassian Jira. This privacy policy describes what data the App collects, how it is stored, and how it is used.

## 2. Data We Collect

The App collects and stores the following types of data:

### 2.1 Team Member Data
- **Atlassian Account IDs** and display names of team members added to the planner
- **Home address / location** (as entered by a project admin)
- **Seniority start date** (as entered by a project admin)
- **Skills** assigned to team members
- **Availability / PTO entries** (date ranges and labels)

### 2.2 Jira Issue Data
The App reads Jira issue data through the Jira REST API, including:
- Issue keys, summaries, and statuses
- Start dates, due dates, and end dates
- Assignees and request participants
- Custom fields: Work Location, Skills Needed, Min Number of Participants

This issue data is read in real-time from Jira and is **not** separately stored by the App.

### 2.3 User Preferences
- Filter selections (Gantt status filter, tray status filter, drop-back status) are stored in the user's browser via localStorage. These are not transmitted to any server.

## 3. How Data Is Stored

- **Team member data** (Section 2.1) is stored using **Atlassian Forge Storage**, a key-value store hosted and managed by Atlassian. Data is scoped to the specific Jira project and app installation.
- **User preferences** (Section 2.3) are stored in the user's browser localStorage and never leave the browser.
- The App does **not** maintain its own external databases, servers, or cloud infrastructure outside of Atlassian's platform.

## 4. How Data Is Used

All collected data is used solely to provide the App's functionality:
- Displaying team members on the Gantt chart
- Scheduling and assigning Jira issues
- Checking member availability and skills for scheduling decisions
- Filtering and displaying issues by status

## 5. Data Sharing

The App does **not**:
- Share data with any third parties
- Send data to external servers or APIs
- Use data for analytics, advertising, or tracking
- Transfer data outside of the Atlassian platform

## 6. Data Access

- Only users with access to the Jira project can view data managed by the App.
- Only project administrators can modify team member data (add/remove members, edit profiles, manage skills).

## 7. Data Retention and Deletion

- Team member data persists in Forge Storage for as long as the App is installed on the Jira site.
- **Uninstalling the App** removes all data stored in Forge Storage.
- User preferences in localStorage can be cleared by the user through their browser settings.
- Project administrators can manually remove individual team members and their associated profile data at any time through the App's interface.

## 8. Security

- All data transmission occurs over HTTPS within the Atlassian platform.
- The App runs in Atlassian's Forge runtime environment, which provides sandboxed execution.
- The App uses Atlassian's built-in authentication and authorization — no separate credentials are required.

## 9. Children's Privacy

The App is not intended for use by individuals under the age of 16 and does not knowingly collect data from children.

## 10. Changes to This Policy

We may update this privacy policy from time to time. Any changes will be reflected by updating the "Last updated" date at the top of this document.

## 11. Contact

If you have questions about this privacy policy or the App's data practices, please contact the App administrator within your organization.
