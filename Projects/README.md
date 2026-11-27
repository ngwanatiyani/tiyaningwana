# <img src="https://cdn.simpleicons.org/github/181717" alt="GitHub" width="28" height="28"> Selected Project Evidence

This section presents two software projects that demonstrate my experience with user-interface development, browser-based state management, API integration, data visualisation and application deployment.

---

<a id="lulasearch"></a>

## 1. <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg" alt="JavaScript" width="22" height="22"> LulaSearch

<p align="left">
  <img src="Images/LulaSearch-Home.png" alt="LulaSearch landing page showing job-vacancy navigation and work-type filters" width="720">
</p>

### 1.1 Project Overview

LulaSearch is a browser-based job-search platform focused on South African employment opportunities. It helps job seekers search for vacancies, review market information, maintain a candidate profile and save useful listings for later access.

### 1.2 Purpose

The project addresses the difficulty of searching across large numbers of vacancies by bringing job discovery and basic career information into one interface. Users can search using a job title, location and minimum salary, then review results relevant to their criteria.

### 1.3 Main Features

1. **Job searching:** Searches for vacancies by title, location and minimum salary.
2. **South African vacancy data:** Retrieves current listings through the Adzuna jobs API.
3. **Candidate profiles:** Allows users to record qualifications, location and other profile information.
4. **Saved jobs:** Stores selected vacancy IDs, titles and links for later review.
5. **Job previews:** Presents key vacancy details before the user follows the external application link.
6. **Market insights:** Calculates summary salary and regional-demand information from returned vacancies.
7. **Match indication:** Uses the search terms and job title to provide a simple client-side match score.
8. **Responsive navigation:** Supports desktop and mobile interaction across the landing, registration, login and dashboard pages.

### 1.4 Technologies Used

| Technology | Use in the project |
|---|---|
| **HTML5** | Structures the landing page, authentication pages and dashboard. |
| **CSS and Tailwind CSS** | Provides responsive layouts, typography, colours and reusable interface styling. |
| **Vanilla JavaScript** | Handles authentication flow, navigation, searches, result rendering, saved jobs and profile updates. |
| **Adzuna REST API** | Supplies South African vacancy information. |
| **Logo.dev** | Provides company-logo images for vacancy cards. |
| **Browser localStorage** | Stores demo user accounts, sessions, profiles and saved-job information in the browser. |
| **Netlify** | Hosts the deployed web application. |

### 1.5 Application Structure

The application uses a static multi-page structure. `home.html` presents the public landing page, while the registration and login pages manage browser-based access. The dashboard contains the job-search workspace, profile information, market insights and saved vacancies. JavaScript services coordinate the Adzuna API requests and local browser data.

### 1.6 Project Links

- **Live website:** [lulasearch.netlify.app/home.html](https://lulasearch.netlify.app/home.html)
- **Source repository:** [github.com/ngwanatiyani/lulasearch_updated](https://github.com/ngwanatiyani/lulasearch_updated)

---

<a id="moduletracker"></a>

## 2. <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" alt="React" width="22" height="22"> ModuleTracker

<p align="left">
  <img src="Images/ModuleTracker-Home.png" alt="ModuleTracker landing page showing the Academic Success Hub interface" width="720">
</p>

### 2.1 Project Overview

ModuleTracker is an academic progress application designed for second-year CPUT Applications Development students. It helps students organise module assessments, calculate progress and identify the marks required to reach academic targets.

### 2.2 Purpose

The project gives students a central dashboard for monitoring performance across modules and terms. It turns assessment marks and weightings into understandable averages, target projections and visual progress information.

### 2.3 Main Features

1. **Module and term tracking:** Provides predefined modules with assessment information organised by academic term.
2. **Assessment management:** Allows users to add or edit assessment names, marks and weightings.
3. **Grade validation:** Checks that marks remain between 0 and 100 and that assessment weightings use valid values.
4. **Weighted calculations:** Calculates term averages and overall academic performance from assessment weights.
5. **Target projections:** Estimates the marks required to achieve a 50% pass or 75% distinction target.
6. **Performance dashboard:** Displays statistics, progress cards and visual summaries.
7. **Study support:** Includes study tips and actions for academic assistance.
8. **Tutoring booking:** Validates tutoring requests and stores pending bookings for the demo.
9. **Protected dashboard:** Uses a browser-based authentication context to control access to the student dashboard.
10. **Chat support:** Embeds a Dialogflow messenger widget for user assistance.
11. **Responsive interface:** Adapts the landing page, navigation and dashboard to different screen sizes.

### 2.4 Technologies Used

| Technology | Use in the project |
|---|---|
| **React 18 and TypeScript** | Build the component-based user interface with typed application data. |
| **Vite** | Provides the development and production build tooling. |
| **Tailwind CSS** | Controls responsive layouts and visual styling. |
| **shadcn/ui and Radix UI** | Supply accessible interface components, dialogs, tooltips and form controls. |
| **React Router** | Manages public, authentication and protected dashboard routes. |
| **TanStack Query** | Provides client-side query infrastructure. |
| **Recharts** | Displays academic and performance data visually. |
| **React Hook Form and Zod** | Manage form state and validation for features such as tutoring requests. |
| **Lucide Icons and Sonner** | Provide icons and toast notifications. |
| **Dialogflow Messenger** | Provides the embedded support chatbot interface. |
| **Browser localStorage** | Stores the current demo authentication session and tutoring bookings. |
| **Supabase scaffolding** | Provides database and profile schema groundwork for future persistent storage. |
| **Vercel** | Hosts the deployed frontend application. |

### 2.5 Application Structure

The application is a Vite-powered React single-page application. React Router separates the landing, signup, login and protected dashboard routes. The authentication context manages the current demo session, while dashboard hooks maintain module and assessment state. Reusable dashboard components present statistics, module selection, assessment editing, analytics, study support and tutoring functions.

### 2.6 Project Links

- **Live website:** [moduletracker.vercel.app](https://moduletracker.vercel.app/)
- **Source repository:** [github.com/ngwanatiyani/moduletracker2.0](https://github.com/ngwanatiyani/moduletracker2.0)

---

[Back To The Main Portfolio](../README.md)
