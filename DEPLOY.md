# Week 17–18: Workflow & Deployment

## Project deployment record

**Hosting platform:** TechXP  
**Control panel:** https://app.techxp.me/  
**Site domain shown in TechXP:** `2450114.techxp.me`  
**GitHub repository:** https://github.com/geahid/WST-WEEK16-LAB

## Task 1 — Version-control a project

**Status: Completed**

- Git repository initialized and project changes committed.
- `.gitignore` configured to exclude the private `config.php` file.
- Clear commit messages used to record project changes.
- Git history checked.

## Task 2 — Branch, merge, and push

**Status: Completed**

- Created the `feature/week17-deployment` branch.
- Added `deployment-info.php`.
- Committed the feature and merged it into `main`.
- Successfully pushed the updated `main` branch to GitHub.
- Updated the deployment clone from the remote repository.

## Task 3 — Deploy and document differences

**Status: In progress — final verification required**

### TechXP hosting inspection

- Opened the TechXP hosting control panel at `app.techxp.me`.
- Confirmed the site domain shown in the panel is `2450114.techxp.me`.
- Opened the TechXP phpMyAdmin database.
- Inspected the `wst_school__users` table and confirmed these columns:
  `id`, `email`, `name`, `password_hash`, `created_at`, `failed_attempts`, and `locked_until`.
- Inspected the `wst_school__students` table and confirmed these columns:
  `id`, `name`, `email`, `year_level`, and `user_id`.
- No database tables or records were changed during the inspection.

### Deployment verification still required

The following items must be completed and tested before Task 3 can be marked complete:

- Confirm that the Week 16 application files are uploaded and served from the TechXP site.
- Configure the application to use the correct TechXP database and table names.
- Keep `config.php` private and outside version control.
- Verify registration, login, logout, dashboard, and owner-scoped student-record access on the live site.
- Confirm the live site uses HTTPS and that HTTP redirects to HTTPS.
- Run the deployment smoke test from a phone.
- Record the actual differences between the development environment and TechXP, with a cause for each difference.
- Commit this deployment documentation and any final deployment changes to GitHub.

## A-vs-B / environment differences

This project is being prepared for the TechXP-hosted environment. Do not record guessed differences: add each difference only after testing it, and include its observed cause.

| Area | Observed result | Cause |
|---|---|---|
| Hosting | TechXP control panel and site domain are available | Hosting is managed through TechXP |
| Database naming | Existing tables use the `wst_school__` prefix | The hosted database uses prefixed table names |
| Application compatibility | Not yet verified end-to-end | Live application smoke test is still required |

## Completion note

Tasks 1 and 2 are completed. The TechXP database structures have been inspected without modifying existing coursework data. Task 3 must remain **in progress** until the live application, HTTPS, and smoke tests have been verified and the A-vs-B differences have been documented.
