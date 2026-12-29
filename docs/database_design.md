# Daily Worker Portal - Database Design

## Database
MySQL Server 9.3

## Core Tables

1. users
2. worker_profiles
3. employer_profiles
4. job_categories
5. jobs
6. applications
7. saved_jobs
8. skills
9. worker_skills
10. job_skills

## User Relationships

- One user can have one worker profile.
- One user can have one employer profile.
- One user can have both profiles.
- One employer can post multiple jobs.
- One job can receive multiple applications.
- One worker can apply for multiple jobs.
- Workers can save multiple jobs.
- Workers and jobs can have multiple skills.

## Application Status

- Pending
- Viewed
- Shortlisted
- Accepted
- Rejected
- Withdrawn
- Completed

## Job Status

- Draft
- Open
- Closed
- Filled
- Cancelled

## Geographical Scope

Pune city and nearby areas.

Store city and locality separately.