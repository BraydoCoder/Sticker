# Product Requirements Document (PRD): Gamified Site Status & XP System

## Purpose

Build a fun, engaging web update featuring:
- A glowing banner showing the live site’s current status
- A gamified XP/Badge system for users
- Automated CI tests that check if these features work correctly (XP increments and banner visibility)
- Safe and fast deployment to the live site

## Goals

- Increase user engagement by providing real-time status and gamification (XP/Badges)
- Ensure new features are reliable, visible, and error-free before reaching users
- Streamline and automate test and deployment processes

## Users and Stakeholders

- End users: Website visitors who will see the glowing banner and participate in XP/Badge gamification
- Developers: Building, testing, and deploying the features
- Product/QA: Setting acceptance standards and review

## Features

### 1. Glowing Status Banner

- Clearly visible component at the top of each page
- Shows live status of the site (e.g. “Operational”, “Issues Detected”)
- Has a glowing animated effect to catch attention
- Updates status dynamically if possible (via backend API or config)
- Accessible on all supported devices

### 2. XP/Badge System

- Tracks user actions and awards XP for predefined triggers (e.g., logging in, completing a task)
- Shows XP progress on user profile/dashboard
- Badges unlocked at set XP milestones (e.g., 100 XP = “Rookie”, 500 XP = “Expert”)
- Badge and XP count shown visually and updated instantly

### 3. Continuous Integration (CI) Tests

- Automated test suite to confirm:
  - XP correctly increments after user actions
  - The glowing banner is rendered and visible with correct status text
- Tests to run on each pull request and before deployment

### 4. Deployment

- CI/CD pipeline to deploy code securely and automatically to the live site after passing tests
- Rollback plan for quick recovery from deployment errors

## Acceptance Criteria

| Feature               | Acceptance Tests                                      |
|-----------------------|------------------------------------------------------|
| Banner visibility     | Banner always shows on all pages, correct status     |
| Banner appearance     | Animation and color glow easily noticeable           |
| XP increment          | XP increases by the right amount after each action   |
| Badge unlocking       | Badges unlock exactly at milestone XP values         |
| Tests on CI           | All above checks must pass in CI pipeline            |
| Deployment            | Success message after deploy; site live with features|

## Milestones & Timeline

1. Design wireframes and UX of banner, XP, and badges
2. Implement glowing banner
3. Build backend and frontend for XP/Badge logic
4. Configure CI tests to check XP and banner
5. Deploy to staging → QA check → Deploy live

## Assumptions

- Site supports persistent user login (for tracking XP)
- Banner status can be pulled from a simple API
- CI/CD pipeline is already set up (or can be set up quickly)

## Out of Scope

- Banner customization by users (non-admins)
- Complex XP formulas or in-depth badge customization
- Mobile push notifications

## What You Probably Want

- Something engaging, easy to use, and always working
- Features that don’t break existing site or annoy users
- XP/badges that are simple yet rewarding to beginners and returning users
- Automated testing and deployment for peace of mind
