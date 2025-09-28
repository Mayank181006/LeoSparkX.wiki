Welcome to the LeoSparkX wiki!...


<img width="768" height="413" alt="time_management_context" src="https://github.com/user-attachments/assets/0dc2f01d-1bfd-4d7c-a2ec-d8aa92012a6e" />



# Time Management WebApp – DFD Level-1 (Text/Markdown)

## External Entities

* **User**: Registers, logs in, manages tasks, goals, habits, notes, timers.

## Processes

1. **Authentication Service**

   * Signup / Login
   * Token generation & verification

2. **Task Management**

   * CRUD tasks (Create, Read, Update, Delete)
   * Task prioritization & deadlines

3. **Goal & Reminder Management**

   * Set/track goals
   * Send reminders

4. **Habit Tracker**

   * CRUD habits
   * Track daily/weekly streaks

5. **Notes / Diary**

   * Create / Update / Delete notes
   * Upload attachments
   * Categorize notes

6. **Timer / Pomodoro Service**

   * Start / Pause / Reset timers
   * Log completed sessions

7. **History / Logs**

   * Store user activity history
   * Track task completions, goal progress, habit streaks

## Data Stores

* **Database** (MongoDB / SQL)

  * `Users` (Auth info, profile)
  * `Tasks` (Task details, deadlines)
  * `Goals` (Goals & reminders)
  * `Habits` (Habit entries, streaks)
  * `Notes` (Text + attachments)
  * `Timers` (Timer sessions, timestamps)
  * `Logs` (User activity history)

## Data Flows

* **User → Auth Service**: Signup/Login data
* **Auth Service → User**: Auth token / session info
* **User → Task Management**: Task creation / updates
* **Task Management → Database**: Store task info
* **Database → Task Management**: Fetch task info
* **User → Goal Management**: Goal setting & reminder input
* **Goal Management → Database**: Store goals & reminders
* **Database → Goal Management → User**: Reminders / goal status
* **User → Habit Tracker**: Habit actions (add/update)
* **Habit Tracker → Database**: Store habit entries
* **Database → Habit Tracker → User**: Habit streak updates
* **User → Notes**: Create / Upload / Delete notes
* **Notes → Database**: Store notes & attachments
* **Database → Notes → User**: Retrieve notes
* **User → Timer**: Start / Stop timer
* **Timer → Database**: Log timer sessions
* **Database → Timer → User**: Timer history / completion feedback
* **Database → History/Logs → User**: Activity reports, progress dashboards

---





<html>
<body>
<!--StartFragment--><html><head></head><body><p>
<hr>
<h1>🕒 LeoSparkX – Time Management WebApp Wiki</h1>
<h2>Overview</h2>
<p><strong>LeoSparkX</strong> is a modern <strong>web-based time management application</strong> designed to help users <strong>organize tasks, track habits, set goals, manage notes, and efficiently use timers</strong> for productivity. It integrates <strong>frontend, backend, and database layers</strong>, providing a smooth experience with real-time updates and activity tracking.</p>
<hr>
<h2>Features</h2>
<h3>1. <strong>User Authentication</strong></h3>
<ul>
<li>
<p>Signup and login system.</p>
</li>
<li>
<p>JWT-based secure session management.</p>
</li>
<li>
<p>Profile management.</p>
</li>
</ul>
<h3>2. <strong>Task Management</strong></h3>
<ul>
<li>
<p>Add, update, delete, and view tasks.</p>
</li>
<li>
<p>Organize tasks by <strong>priority, deadlines, and categories</strong>.</p>
</li>
<li>
<p>Mark tasks as complete or pending.</p>
</li>
<li>
<p>Task history and activity logs.</p>
</li>
</ul>
<h3>3. <strong>Goal &amp; Reminder Management</strong></h3>
<ul>
<li>
<p>Set personal and professional goals.</p>
</li>
<li>
<p>Configure reminders and notifications.</p>
</li>
<li>
<p>Track progress through goal completion stats.</p>
</li>
</ul>
<h3>4. <strong>Habit Tracker</strong></h3>
<ul>
<li>
<p>Create, edit, or delete habits.</p>
</li>
<li>
<p>Track <strong>daily and weekly streaks</strong>.</p>
</li>
<li>
<p>Visual insights of habit completion trends.</p>
</li>
</ul>
<h3>5. <strong>Notes &amp; Diary</strong></h3>
<ul>
<li>
<p>Create text notes and upload attachments.</p>
</li>
<li>
<p>Organize notes by categories and tags.</p>
</li>
<li>
<p>Edit, delete, or archive notes.</p>
</li>
<li>
<p>Rich-text editor support.</p>
</li>
</ul>
<h3>6. <strong>Timer &amp; Pomodoro</strong></h3>
<ul>
<li>
<p>Start, pause, reset, and log timer sessions.</p>
</li>
<li>
<p>Pomodoro session support for focused work.</p>
</li>
<li>
<p>Timer history and productivity reports.</p>
</li>
</ul>
<h3>7. <strong>History &amp; Analytics</strong></h3>
<ul>
<li>
<p>Activity logs for tasks, goals, and habits.</p>
</li>
<li>
<p>Analytics dashboards for productivity insights.</p>
</li>
</ul>
<hr>

<img width="2229" height="1472" alt="time_management_dfd_level1" src="https://github.com/user-attachments/assets/77dea41d-62fb-4b1d-b406-a9f114370a66" />



<h2>Technology Stack</h2>

Layer | Technology
-- | --
Frontend | Next.js, React, TailwindCSS, Framer Motion
Backend | Node.js, Express.js
Database | MongoDB Atlas
Authentication | JWT, bcrypt
Deployment | Vercel / AWS / Docker


<hr>
<h2>Architecture Overview</h2>
<h3><strong>1. Frontend</strong></h3>
<ul>
<li>
<p>Provides user interface for all modules.</p>
</li>
<li>
<p>Handles <strong>real-time updates</strong> from backend APIs.</p>
</li>
<li>
<p>Responsive design for <strong>desktop and mobile devices</strong>.</p>
</li>
</ul>
<h3><strong>2. Backend</strong></h3>
<ul>
<li>
<p>RESTful APIs to manage <strong>tasks, goals, habits, notes, and timers</strong>.</p>
</li>
<li>
<p>Handles <strong>authentication, session management, and data validation</strong>.</p>
</li>
<li>
<p>Interacts with the database for <strong>CRUD operations</strong>.</p>
</li>
</ul>
<h3><strong>3. Database</strong></h3>
<ul>
<li>
<p>Stores user data, tasks, habits, notes, goals, timers, and logs.</p>
</li>
<li>
<p>MongoDB collections:</p>
<ul>
<li>
<p><code inline="">Users</code></p>
</li>
<li>
<p><code inline="">Tasks</code></p>
</li>
<li>
<p><code inline="">Goals</code></p>
</li>
<li>
<p><code inline="">Habits</code></p>
</li>
<li>
<p><code inline="">Notes</code></p>
</li>
<li>
<p><code inline="">Timers</code></p>
</li>
<li>
<p><code inline="">Logs</code></p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>Data Flow (Level-1 DFD)</h2>
<p><strong>External Entity:</strong> User<br>
<strong>Processes:</strong> Auth, Tasks, Goals, Habits, Notes, Timer, History/Logs<br>
<strong>Data Store:</strong> MongoDB database</p>
<p><strong>Flow Highlights:</strong></p>
<ul>
<li>
<p>User interacts with frontend → sends requests to backend APIs.</p>
</li>
<li>
<p>Backend performs CRUD operations → stores/retrieves data from the database.</p>
</li>
<li>
<p>Backend responses → frontend → updates UI and notifications.</p>
</li>
</ul>
<hr>
<h2>Project Setup</h2>
<h3><strong>Clone Repository</strong></h3>
<pre><code class="language-bash">git clone https://github.com/yourusername/LeoSparkX.git
cd LeoSparkX
</code></pre>
<h3><strong>Install Dependencies</strong></h3>
<pre><code class="language-bash"># For frontend
cd client
npm install

# For backend
cd ../server
npm install
</code></pre>
<h3><strong>Run Development</strong></h3>
<pre><code class="language-bash"># Frontend
cd client
npm run dev

# Backend
cd server
npm run dev
</code></pre>
<hr>
<h2>Folder Structure</h2>
<pre><code>LeoSparkX/
│
├─ client/             # Frontend (Next.js)
│   ├─ pages/
│   ├─ components/
│   ├─ styles/
│   └─ public/
│
├─ server/             # Backend (Node.js + Express)
│   ├─ controllers/
│   ├─ models/
│   ├─ routes/
│   ├─ middleware/
│   └─ server.js
│
└─ README.md
</code></pre>
<hr>
<h2>Contribution Guidelines</h2>
<ul>
<li>
<p>Fork the repo and create a feature branch.</p>
</li>
<li>
<p>Follow the <strong>coding standards</strong> for JS, Node.js, and React.</p>
</li>
<li>
<p>Document APIs in <code inline="">/docs</code> folder if new endpoints are added.</p>
</li>
<li>
<p>Push and create a <strong>pull request</strong> for review.</p>
</li>
</ul>
<hr>
<h2>Future Enhancements</h2>
<ul>
<li>
<p>Real-time notifications via <strong>WebSocket</strong>.</p>
</li>
<li>
<p>Dark/Light theme support.</p>
</li>
<li>
<p>AI-based task prioritization.</p>
</li>
<li>
<p>Integration with Google Calendar and external task apps.</p>
</li>
</ul>
<hr>


</body>
</html>



<html>
<body>
<!--StartFragment--><h1 data-start="191" data-end="240">📊 Project Versioning &amp; DFD Mapping – LeoSparkX</h1>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Version | DFD Level | Features / Enhancements | Release Type | Notes
-- | -- | -- | -- | --
v1.0.0 | Level-1 | Core MVP: Auth, Tasks CRUD, Goals & Reminders, Timer, Notes/Diary, Habit Tracker | Original / Alpha | Minimal internal details, working MVP for early testing
v1.1.0-beta | Level-2 | Enhanced internal flows: Detailed CRUD operations, Pomodoro timer sessions, Note uploads with attachments, Activity logs | Beta | Internal mechanisms fully mapped, ready for feature testing
v1.1.1-beta | Level-2 | Minor bug fixes, UI improvements, timer edge-case fixes | Beta Patch | Backward-compatible fixes from v1.1.0-beta
v2.0.0 | Future DFD | Major features: AI suggestions, Real-time notifications, Calendar integrations, Analytics dashboards | Stable / Release | Fully tested production-ready version
v2.0.x | Future DFD | Patch updates: Bug fixes, performance optimizations, minor feature tweaks | Stable Patch | Keeps v2.0.0 stable with backward compatibility

</div></div>
<hr data-start="1307" data-end="1310">
<h2 data-start="1312" data-end="1334">💡 Versioning Notes</h2>
<ol data-start="1335" data-end="1864">
<li data-start="1335" data-end="1436">
<p data-start="1338" data-end="1436"><strong data-start="1338" data-end="1358">Alpha / Original</strong> → First working version with core features; may have limited documentation.</p>
</li>
<li data-start="1437" data-end="1546">
<p data-start="1440" data-end="1546"><strong data-start="1440" data-end="1448">Beta</strong> → Enhanced with more internal flows, features, and testing feedback; may still have minor bugs.</p>
</li>
<li data-start="1547" data-end="1649">
<p data-start="1550" data-end="1649"><strong data-start="1550" data-end="1570">Stable / Release</strong> → Fully tested, feature-complete, production-ready; suitable for deployment.</p>
</li>
<li data-start="1650" data-end="1748">
<p data-start="1653" data-end="1748"><strong data-start="1653" data-end="1671">Patch versions</strong> → Bug fixes or minor improvements that don’t break backward compatibility.</p>
</li>
<li data-start="1749" data-end="1864">
<p data-start="1752" data-end="1864"><strong data-start="1752" data-end="1781">Build Metadata (Optional)</strong> → Use GitHub release tags like <code data-start="1813" data-end="1828">v1.1.0-beta.1</code> to track incremental beta builds.</p></li></ol><!--EndFragment-->
</body>
</html>
