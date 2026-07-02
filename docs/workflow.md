# Devnity - Workflow Documentation

## Version

MVP (Version 1)

---

# Visitor Workflow

1. Visitor opens Devnity.
2. Browse the homepage.
3. Explore featured projects.
4. Read AI Weekly articles.
5. Search for projects, contributors, or technologies.
6. Open project details.
7. Sign in to become a contributor.

---

# User Authentication Workflow

1. User clicks "Sign in".
2. Authenticate using Google.
3. If the user is new, create a profile automatically.
4. Redirect the user to the dashboard.
5. Maintain secure login session.

---

# User Dashboard Workflow

1. Login successfully.
2. View personal profile.
3. View submitted projects.
4. Check submission status.
5. Submit a new project.
6. Receive notifications.

---

# Project Submission Workflow

1. User clicks "Submit Project".
2. Fill in the submission form.
3. Provide:
   - Project Title
   - Description
   - Tech Stack
   - Tags
   - GitHub Repository (Optional)
   - Demo Images (Optional)
   - Proof of Ownership
4. Submit the project.
5. Store submission with status = Pending Review.
6. Notify administrator.
7. Wait for admin review.

---

# Admin Authentication Workflow

1. Administrator opens Admin Login.
2. Login using administrator credentials.
3. Verify administrator role.
4. Redirect to Admin Dashboard.

---

# Admin Review Workflow

1. Open Pending Submissions.
2. Review project details.
3. Verify originality.
4. Choose one action:
   - Approve
   - Reject
   - Request Changes
5. Notify contributor about the decision.
6. If approved, publish the project.

---

# Project Publishing Workflow

1. Approved project moves to Published Projects.
2. Project becomes visible on Homepage.
3. Project appears in Search.
4. Project appears in Contributor Profile.

---

# Project Viewing Workflow

1. Visitor opens Projects page.
2. Search or filter projects.
3. Open project details.
4. View:
   - Description
   - Architecture
   - Tech Stack
   - Screenshots
   - GitHub Repository
   - Contributor Information
5. Leave a comment if logged in.

---

# Comment Workflow

1. User logs in.
2. Open a project.
3. Write a comment.
4. Publish comment.
5. User can:
   - Edit own comment.
   - Delete own comment.
6. Administrator can remove any comment.

---

# AI Weekly Workflow

1. Administrator logs in.
2. Open AI Weekly Manager.
3. Create a new article.
4. Save draft.
5. Publish article.
6. Article appears on Homepage.
7. Users read the published article.

---

# Search Workflow

Users can search by:
- Project Name
- Contributor
- Tags
- Technology Stack
- AI Weekly Articles

Search results display matching content instantly.

---

# Notification Workflow

Users receive notifications when:
- Submission received.
- Submission approved.
- Submission rejected.
- Project published.

Administrator receives notifications when:
- New project submitted.

---

# Logout Workflow

1. User clicks Logout.
2. Session ends securely.
3. Redirect to Homepage.

---

# Complete User Journey

Visitor

↓

Browse Devnity

↓

Sign in with Google

↓

Complete Profile

↓

Submit Project

↓

Pending Review

↓

Administrator Review

↓

Approved

↓

Project Published

↓

Community Engagement

↓

Future Contributions

---

# Administrator Journey

Administrator Login

↓

Dashboard

↓

Review Pending Submissions

↓

Approve / Reject / Request Changes

↓

Publish Project

↓

Create AI Weekly

↓

Manage Users

↓

Moderate Comments

↓

View Analytics

---

# MVP Workflow Summary

- Homepage
- Google Authentication
- User Dashboard
- Project Submission
- Admin Dashboard
- Project Moderation
- AI Weekly Management
- Comments
- Notifications
- Search
- Responsive Design
- Deployment