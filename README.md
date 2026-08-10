# MiniTrack_ST10470282

MiniTrack is a small attendance tracking system for a university coding club. Admins can
create sessions and record attendance; Members can register, log in, and check in to
sessions they attend.

## Roles

- **Admin**: creates and manages Sessions, registers users, views all Attendance records.
- **Member**: registers, logs in, checks in to Sessions, and views their own Attendance history.

## Planning Documents

All planning artifacts are in the `/docs` folder:
- `MiniTrack_ERD.png` - Entity Relationship Diagram
- `MiniTrack_EndpointPlan.md` - API endpoint specification
- `MiniTrack_Schema.sql` - Database creation and seed script

## CI/CD

A GitHub Actions workflow validates that the `/docs` folder contains all required files
on every push.

