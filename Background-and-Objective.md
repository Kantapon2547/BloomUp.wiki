## Background
**BloomUp** is a web-based platform created to help students build steady study and self-care habits. Many students struggle to keep good routines because of busy schedules, heavy workloads, and stress, which often lowers motivation. BloomUp is designed with students in mind. It combines clear habit tracking with motivational feedback and includes a special feature called the Gratitude Jar.
The purpose of BloomUp is to help students manage their personal habits more consistently by combining:
- Simple, structured habit tracking (e.g., daily study or health tasks).
- Gratitude Jar that lets students record positive moments and revisit them during hard times, helping them stay resilient and improve their well-being.
- Weekly or monthly reports that show progress trends and completion summaries.

## Objectives
- Increase study consistency and self-care adherence.
- Encourage reflection through a simple gratitude practice.
- Support friendly, privacy-respecting challenges for peers and classes.
- Ensure robust, secure, and reliable system management by developers/admins.

## Major Features
- **Habit Management**:
	 Students can create, track, and edit habits within predefined categories (e.g., Study, Health, Personal) or customize their own categories and tracking periods. The system calculates streaks to visualize consistency. A built-in task-synchronized timer supports focused work. The Timer page offers two modes—Pomodoro and Regular.

   - Pomodoro Mode: Automatically structures tasks into 25-minute focus sessions with short and long breaks. Tasks exceeding one session (e.g., 45 minutes of yoga) are automatically divided across multiple Pomodoro cycles.
   - Regular Mode: A continuous timer without breaks.

- **Mental Well-being Features**: The application features a Gratitude Jar and Mood Log, allowing users to record daily moods and save positive memories (including image uploads) to build resilience.

- **Analytics & Feedback** : BloomUp generates weekly and monthly recap reports with graphical visualizations. Automated motivational feedback is provided based on progress percentages. A Share feature allows users to share achievements and statistics externally.

## Relation to original proposal
The final software closely aligns with the original proposal submitted by our group Saiyuki. We successfully implemented the core objectives of combining productivity with mental health support.

- **Scope Adherence**: All proposed user stories were implemented, including the separation of the Guest, Student, and Admin roles. The "Gratitude Jar" and "Predefined Feedback" logic were developed exactly as described in the initial requirements.

- **Technology Stack**: We adhered to the proposed technical architecture, utilizing Next.js and React for the frontend, a FAST API for backend, and PostgreSQL for the database. The deployment strategy remained consistent with the use of Docker for containerization.

- **Feature Evolution**: The proposal mentioned file handling for tasks; this was implemented to allow students to upload related documents and images to their gratitude entries and tasks. The gamification elements (badges and social sharing), which were part of the Motivation epic, were successfully integrated to enhance user engagement.

