Welcome to the Handyhire-app wiki!
# Welcome to the HandyHire Wiki!

This Wiki provides comprehensive documentation for the HandyHire project, covering its architecture, development guidelines, deployment procedures, and more. HandyHire is a multi-role application connecting homeowners with skilled tradespeople for various home services, and providing administrative oversight.

---

## Table of Contents

* [Getting Started](#getting-started)
* [Project Architecture](#project-architecture)
* [Core Features](#core-features)
* [Development Guidelines](#development-guidelines)
* [Testing](#testing)
* [Deployment](#deployment)
* [Troubleshooting](#troubleshooting)
* [Future Enhancements](#future-enhancements)

---

## Getting Started

If you're new to the project, start by following the **installation instructions in the README**. This will help you get the development environment set up quickly.

---

## Project Architecture

### High-Level Overview

HandyHire is a Django-based web application with a clear separation of concerns, managing user roles, job postings, quotes, and administrative functions. It leverages Django's ORM for database interactions and serves dynamic content via its template engine, styled with Tailwind CSS.

### Key Django Apps

The application is structured into several core Django apps:

* **`users`**: Manages the custom user model (`CustomUser`) which includes the `role` field (homeowner, tradesperson, admin), along with authentication and profile management.
* **`jobs`**: Handles all aspects of job postings by homeowners, including job details, attached media, and their lifecycle (posting, status updates).
* **`quotes`**: Manages quotes submitted by tradespeople in response to job postings, including their status (pending, accepted, declined).
* **`reviews`**: Manages ratings and comments submitted by homeowners for completed jobs, and displaying received reviews for tradespeople.
* **`profiles`**: Dedicated to tradesperson profiles, allowing them to manage their bio, skills, and portfolio of past work.
* **`admin_dashboard`**: Provides the backend interface and logic for administrative oversight of users, jobs, and platform settings.
* **`core`**: Contains foundational elements like base templates, static files setup, and potentially shared utilities.

### Database Schema Highlights

The application's data model revolves around several interconnected entities:

* **`CustomUser`**: The central user entity, linked to specific roles.
* **`Job`**: Represents a homeowner's service request, linked to the `CustomUser` (homeowner).
* **`JobMedia`**: Stores images/videos related to a `Job`.
* **`Quote`**: Represents a tradesperson's offer on a `Job`, linking `Job` and `CustomUser` (tradesperson).
* **`RatingAndComment`**: Captures feedback on `Job` completion, linking `Job`, reviewer (`CustomUser`), and reviewee (`CustomUser`).
* **`TradespersonProfile`**: Extends `CustomUser` for tradesperson-specific attributes.
* **`PastWork`**: A portfolio item for a `TradespersonProfile`.

---

## Core Features

HandyHire provides a tailored experience for each user role:

* **Homeowner Features:**
    * **Job Posting:** Easily post new service requests with detailed descriptions, categories, budget, timeline, and media uploads.
    * **Job Management:** Track the status of posted jobs, view received quotes, and accept/decline offers.
    * **Payments (Simulated):** Manage job payment stages (e.g., initial, final, fully paid).
    * **Ratings & Reviews:** Rate and comment on completed jobs to provide feedback on tradespeople.
    * **Communication:** Placeholder for direct chat with tradespeople.

* **Tradesperson Features:**
    * **Job Lead Discovery:** Browse and apply for available job leads matching their skills.
    * **Quote Management:** View and manage all submitted quotes (bids).
    * **Active Job Tracking:** Oversee ongoing projects.
    * **Earnings Overview:** Track completed jobs and earnings.
    * **Profile & Portfolio:** Create and maintain a professional profile and showcase past work with images.
    * **Ratings & Comments Received:** View feedback from homeowners.

* **Admin Features:**
    * **Platform Dashboard:** Get an overview of platform activity, including user and job statistics.
    * **User Management:** Manage all user accounts (homeowners, tradespeople, admins).
    * **Job Oversight:** Monitor all job postings and their progress, and intervene if necessary.
    * **Verification Center:** Simulate verification of tradesperson credentials.

---

## Development Guidelines

### Coding Standards

* **Python:** Adhere to **PEP 8** for code style. We recommend using **Black** for automated code formatting.
* **Django:** Follow Django's best practices for app structure, model definitions, and view logic.
* **JavaScript:** [If you add custom JS, mention a linter like ESLint].
* **HTML/CSS:** Prioritize **Tailwind CSS** utility classes. For custom components or non-Tailwind elements, define styles in `static/css/main.css`.

### Branching Strategy

We follow a **GitHub Flow**-like branching strategy:

* **`main`**: This branch holds the stable, production-ready code. All new features and bug fixes are merged into `main` via Pull Requests.
* **Feature Branches**: For any new feature or significant bug fix, create a new branch off `main` (e.g., `feature/add-job-media-upload` or `bugfix/fix-quote-status`).
* **Pull Requests (PRs)**: All changes must go through a PR process. Ensure your PR description is clear, referencing any related issues.

### Commit Messages

Please write clear and concise **commit messages** that explain *what* the commit does and *why*. A good practice is to start with a type (e.g., `feat:`, `fix:`, `docs:`, `chore:`) followed by a brief description.

Example: `feat: implement homeowner job posting form`

### Running Tests Locally

To ensure code quality and prevent regressions, run the test suite frequently.
```bash
python manage.py test