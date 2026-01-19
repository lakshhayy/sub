# Subject Allocator - Project Blueprint
## Faculty Subject Allotment System for CSE Department, MANIT Bhopal

---

## 1. PROJECT OVERVIEW

### Purpose
The Subject Allocator is a web-based application designed to streamline the process of allocating teaching subjects (both Theory and Lab) to faculty members in the Department of Computer Science and Engineering at MANIT Bhopal. It implements a seniority-based allocation algorithm inspired by JAC/JOSAA counseling.

### Key Features
- **Separate Theory & Lab Allocation**: Distinct workflows for allocating classroom theory subjects and practical lab sessions.
- **Counseling Rounds**: Multi-round allotment process with administrative controls to open/close rounds.
- **Ranked Preferences**: Faculty members can submit and rank their preferred subjects (min 3 selections).
- **Seniority-Based Algorithm**: Automated allotment engine that respects faculty seniority and workload quotas.
- **Lab-Theory Linking**: Capability to link Lab subjects to corresponding Theory subjects for automatic "Coordinator" assignment.
- **Admin Dashboard**: Comprehensive analytics, faculty management (seniority/quotas), and subject management.
- **Secure Authentication**: Role-based access control (Admin/Faculty) with session management.

---

## 2. TECHNOLOGY STACK

### Frontend
- **Framework**: React 19 with TypeScript
- **Build Tool**: Vite 7.1.9
- **Routing**: Wouter 3.3.5
- **UI Library**: Shadcn/UI + TailwindCSS 4
- **State Management**: React Query (TanStack)
- **Animations**: Framer Motion
- **Icons**: Lucide React

### Backend
- **Runtime**: Node.js 20
- **Framework**: Express.js 4.21.2
- **Database ORM**: Drizzle ORM 0.39.3
- **Authentication**: Passport.js (Local Strategy)
- **Session**: express-session with PostgreSQL store

### Database
- **Engine**: PostgreSQL (Neon/Cloud hosted)
- **Validation**: Zod (using drizzle-zod)

---

## 3. CORE ALLOTMENT LOGICS

### Theory Allotment Algorithm
1. **Seniority Sort**: All faculty are sorted by their defined seniority rank.
2. **Round Processing**: The system iterates through faculty members.
3. **Preference Matching**: For each faculty, the system checks their ranked preferences.
4. **Quota Check**: A subject is allotted if the faculty has not exceeded their `maxLoad` and the subject still has available sections.

### Lab Allotment Algorithm (3-Phase)
1. **Phase 1: Theory Linkage**: Faculty teaching a Theory subject are automatically assigned as "Coordinators" for the linked Lab.
2. **Phase 2: Workload Balancing**: Faculty with remaining `labLoad` quota are assigned as "Co-teachers" to fill vacancies.
3. **Phase 3: Preference Fallback**: Any remaining lab slots are filled based on faculty-submitted lab preferences following seniority.

---

## 4. DATABASE SCHEMA (LATEST)

### USERS
- `id`: UUID (Primary Key)
- `username`: Unique ID
- `seniority`: Integer (Lower = More Senior)
- `maxLoad`: Theory quota (default 2)
- `labLoad`: Lab quota (default 3)
- `role`: 'admin' or 'faculty'

### SUBJECTS
- `id`: UUID (Primary Key)
- `code`: Subject Code (Unique)
- `isLab`: Boolean flag
- `relatedTheoryId`: Link to Theory subject (for Labs)
- `sections`: Number of available slots

### ALLOCATIONS
- `id`: UUID
- `userId`: Link to Faculty
- `subjectId`: Link to Subject
- `role`: 'theory', 'coordinator', or 'co_teacher'

---

## 5. INTERVIEW QUESTIONS (TECHNICAL & ARCHITECTURAL)

### System Design & Logic
1. **Q: How does the system handle concurrent allotment requests?**
   - *A:* Allotment is handled as an administrative trigger that runs the algorithm server-side in a single-pass transaction-like logic, ensuring no race conditions during the matching process.

2. **Q: Explain the JAC/JOSAA style allotment used here.**
   - *A:* It's a preference-based matching system where the "Highest Priority" is given to the "Highest Seniority." If a senior's 1st choice is full, it moves to their 2nd, and so on, before moving to the next person in the seniority list.

3. **Q: Why did you separate Theory and Lab quotas?**
   - *A:* In academic departments, teaching a lab often counts differently towards total workload than a theory subject. Separate quotas allow admins to balance specific types of teaching loads independently.

### Technical Implementation
4. **Q: How does Drizzle ORM improve this project compared to raw SQL?**
   - *A:* Drizzle provides type-safety. Since we use TypeScript, the database schema and frontend types are always in sync. If a column name changes in `schema.ts`, the compiler catches errors in the UI.

5. **Q: What is the benefit of using React Query for the Admin Dashboard?**
   - *A:* It handles caching, background re-fetching, and "Loading/Error" states automatically. This makes the dashboard feel "real-time" as analytics update without manual page refreshes.

6. **Q: How do you handle session persistence across server restarts?**
   - *A:* We use `connect-pg-simple` to store sessions in the PostgreSQL database instead of server memory. This ensures users stay logged in even if the backend service restarts.

7. **Q: Describe the "Phase 1" of Lab Allotment.**
   - *A:* It implements "Academic Continuity." By checking the `relatedTheoryId`, the system ensures the person teaching the theory is the one coordinating the lab, which is a standard pedagogical requirement.

### Challenges & Problem Solving
8. **Q: What happens if a faculty member doesn't get any of their preferred subjects?**
   - *A:* The system marks them for "Round 2" or allows manual intervention. Administratively, unallocated subjects are highlighted in the dashboard for the HOD to review.

9. **Q: How did you fix the macOS `ENOTSUP` socket error during local development?**
   - *A:* By identifying that `reusePort: true` is not supported on all macOS network layers and switching the host from `0.0.0.0` to `127.0.0.1` for local loopback stability.
