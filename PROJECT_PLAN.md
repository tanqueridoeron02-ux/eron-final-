# Student Records System

Author or group: eron tanquerido
Section: bsit 3A WM

Problem: Student records need a simple searchable course-based list.

Users: Approved class operators only.

Features:
- Sign in
- List and search students
- Add, edit, and delete students
- Choose a course
- Show department
- Count students by course

Tables:
- department
- courses
- students

Relationships:
- department 1 to many courses
- courses 1 to many students

Scope: Synthetic records; shared operator access; email registration with instructor-approved records access.

Lookup maintenance: Department and course rows are managed in Supabase.

Tests: CRUD, relationships, constraints, report, trigger, denied access, and the same workflows on the deployed Vercel URL.
