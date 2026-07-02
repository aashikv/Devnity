# Devnity - Product Requirements Document (PRD)

## Project Name

Devnity – A Community for Developers

---

# Vision

Devnity is a curated developer community platform where software projects are showcased with proper credit to their original creators. The platform focuses on explaining the complete idea, architecture, execution, and implementation of projects rather than only displaying source code.

In addition to project showcases, Devnity publishes a weekly editorial called **AI Weekly**, keeping developers updated with the latest developments in Artificial Intelligence.

---

# Mission

To create a trusted platform where developers gain recognition for their work while helping others learn from real engineering projects and stay informed about AI innovations.

---

# Target Audience

* Students
* Developers
* Recruiters
* Tech Enthusiasts
* Software Engineers
* Anyone interested in technology and AI

---

# Core Objectives

* Showcase quality engineering projects.
* Give proper credit to original creators.
* Help developers build credibility.
* Publish curated AI Weekly articles.
* Build a trusted developer community.
* Maintain high editorial standards through admin moderation.

---

# User Roles

## Guest

Can:

* Browse projects
* Read AI Weekly
* View contributor profiles
* Search projects

Cannot:

* Comment
* Submit projects

---

## User

Can:

* Login using Google
* Maintain profile
* Submit projects
* Comment on projects
* Edit/Delete own comments
* Receive notifications

---

## Administrator

Administrator has complete control over the platform.

Can:

* Review submissions
* Approve projects
* Reject projects
* Request changes
* Publish projects
* Create AI Weekly
* Edit AI Weekly
* Delete AI Weekly
* Moderate comments
* Manage users
* View analytics

---

# Project Submission Requirements

Every submission should contain:

* Project Title
* Description
* Tech Stack
* Tags
* Project Status
* GitHub Repository (Optional)
* Demo Images (Optional)
* Proof of Ownership
* Author Details

Projects are never published automatically.

Every submission requires administrator approval.

---

# AI Weekly

Only the administrator can:

* Create articles
* Edit articles
* Publish articles
* Delete articles

Every AI Weekly article should contain:

* Title
* Week Number
* Summary
* Top AI News
* Why It Matters
* References

---

# Community

Users can:

* Comment
* Reply to comments
* Edit their own comments
* Delete their own comments

Administrator can:

* Delete any comment
* Moderate inappropriate content

---

# Search

Search should support:

* Projects
* AI Weekly
* Contributors
* Tags
* Tech Stack

---

# Notifications

Notify users when:

* Submission received
* Submission approved
* Submission rejected
* Project published

Notify administrator when:

* New project submitted

---

# Non Functional Requirements

The application should be:

* Responsive
* Fast
* Secure
* Accessible
* SEO friendly
* Mobile compatible
* Production ready

---

# Technology Stack

Frontend:

* React
* Vite
* Tailwind CSS

Backend:

* Express.js

Database:

* PostgreSQL (Supabase)

Authentication:

* Supabase Auth (Google)

Storage:

* Supabase Storage

Hosting:

* Vercel

Version Control:

* GitHub

---

# MVP Scope

Version 1 includes:

* Homepage
* Projects
* AI Weekly
* User Authentication
* User Profile
* Project Submission
* Admin Dashboard
* Project Moderation
* Comments
* Notifications
* Responsive UI

Everything else will be implemented in future versions.
