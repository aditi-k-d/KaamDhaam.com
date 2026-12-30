# KaamDhaam.com - API Design

## API Base URL

/api/

## Authentication

- POST /auth/register/
- POST /auth/login/
- POST /auth/logout/
- GET /auth/me/
- PATCH /auth/me/
- POST /auth/password/change/

## Worker Profiles

- GET /profiles/worker/me/
- POST /profiles/worker/
- PATCH /profiles/worker/me/
- GET /profiles/worker/skills/
- POST /profiles/worker/skills/
- DELETE /profiles/worker/skills/{id}/

## Employer Profiles

- GET /profiles/employer/me/
- POST /profiles/employer/
- PATCH /profiles/employer/me/

## Jobs

- GET /jobs/
- POST /jobs/
- GET /jobs/{id}/
- PATCH /jobs/{id}/
- DELETE /jobs/{id}/
- GET /jobs/categories/
- GET /jobs/my/

Supported filters:
- city
- locality
- category
- salary_min
- salary_max
- job_type
- search
- ordering

## Applications

- POST /applications/
- GET /applications/my/
- GET /applications/{id}/
- PATCH /applications/{id}/status/
- DELETE /applications/{id}/
- GET /applications/job/{job_id}/

## Saved Jobs

- GET /saved-jobs/
- POST /saved-jobs/
- DELETE /saved-jobs/{id}/

## Skills

- GET /skills/
- GET /skills/{id}/

## Dashboards

- GET /dashboard/worker/
- GET /dashboard/employer/
- GET /dashboard/admin/

## Authentication Method

Django session authentication with secure
cookies and CSRF protection.

## API Format

JSON request and response format.

## Security

- Authentication required for protected endpoints.
- Role and ownership-based permissions.
- Backend input validation.
- Duplicate application prevention.
- Pagination for job listings.