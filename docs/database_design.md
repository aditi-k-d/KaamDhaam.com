# KaamDhaam.com - Database Design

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

## Final ER Relationships

1. users to worker_profiles: One-to-one
2. users to employer_profiles: One-to-one
3. employer_profiles to jobs: One-to-many
4. job_categories to jobs: One-to-many
5. worker_profiles to applications: One-to-many
6. jobs to applications: One-to-many
7. worker_profiles to saved_jobs: One-to-many
8. jobs to saved_jobs: One-to-many
9. worker_profiles to worker_skills: One-to-many
10. skills to worker_skills: One-to-many
11. jobs to job_skills: One-to-many
12. skills to job_skills: One-to-many

## Foreign Key References

- worker_profiles.user_id references users.id
- employer_profiles.user_id references users.id
- jobs.employer_id references employer_profiles.id
- jobs.category_id references job_categories.id
- applications.worker_id references worker_profiles.id
- applications.job_id references jobs.id
- saved_jobs.worker_id references worker_profiles.id
- saved_jobs.job_id references jobs.id
- worker_skills.worker_id references worker_profiles.id
- worker_skills.skill_id references skills.id
- job_skills.job_id references jobs.id
- job_skills.skill_id references skills.id

## Unique Constraints

- users.email
- users.phone
- worker_profiles.user_id
- employer_profiles.user_id
- job_categories.name
- skills.name
- applications(job_id, worker_id)
- saved_jobs(worker_id, job_id)
- worker_skills(worker_id, skill_id)
- job_skills(job_id, skill_id)