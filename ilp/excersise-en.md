# Individual Learning Phase: Protected Routes and Authorization in React Routing

## Your Goal

You will build public and protected routes in a React 19 application. You will implement simple access control, check the login status before rendering, and automatically redirect if not logged in. In the end, you will have a small route tree with clearly separated public and protected areas.

## What you need

- A running React 19 environment
- `react-router-dom` in a current version
- An editor
- A browser for testing
- Optional: an existing small React project as a starting point
  or a new project with the following pages:
  - Home page
  - Login
  - Dashboard
  - Profile
  - NotFound page

## Time Plan

- 10 minutes: Review project or create basic structure
- 20 minutes: Create public and protected pages
- 25 minutes: Implement login status and simple authentication
- 25 minutes: Integrate Guard component and redirection
- 20 minutes: Structure the protected area in the route tree
- 10 minutes: Test, debug, and document behavior
- 10 minutes: Extension or reflection

## Basic Tasks

### Task 1:

Set up project foundation and page structure **Goal:** You will prepare a small React application with routing and clear pages for public and protected areas.

**Assignment:** Create an application with routing or extend your existing project. Create at least these page components: `Home`, `Login`, `Dashboard`, `Profile`, `NotFound`. Set up appropriate routes. Mark `Home` and `Login` as public pages. Plan `Dashboard` and `Profile` as protected pages, even if protection is not yet active. Add simple navigation to all pages.

**Expected Result / Target State:** Your application runs in the browser. You can navigate between all pages. Public and later protected pages are already recognizable in the structure.

### Task 2:

Manage simple login status **Goal:** You will set up a simple authentication logic to centrally manage the logged-in state.

**Assignment:** Create a simple Auth management, for example, using Context and State. Store at least:
- `isAuthenticated`
- a function to log in
- a function to log out

On the login page, build a simple login button or a small form that sets the login status to logged in. Add a logout button to the navigation that is only visible when you are logged in. Optionally, you can save the login status in `localStorage` so that reloading the page retains the state.

**Expected Result / Target State:** You can log in and log out of the application. The login status is centrally available and can be used by other components.

### Task 3:

Create Route Guard for protected pages **Goal:** You will check before rendering whether a protected route may be opened.

**Assignment:** Create a Guard component, for example, `ProtectedRoute`. This component should check if `isAuthenticated` is true. If you are not logged in, you should be automatically redirected to the login page. If you are logged in, the desired page should be rendered. Initially, apply this Guard to `Dashboard` and `Profile`.

**Expected Result / Target State:** If you are not logged in, you cannot directly access `Dashboard` and `Profile`. Instead, you will land on the login page. After logging in, both pages are accessible.

### Task 4:

Structure the protected area in the Route Tree **Goal:** You will cleanly separate public and protected routes in the routing setup.

**Assignment:** Refactor your Route Tree so that protected pages are under a common protected area. Use a parent route with a Guard and nested sub-routes within it, for example:
- public routes: `/`, `/login`
- protected area: `/app/dashboard`, `/app/profile`

Optionally, create a dedicated layout for the protected area with common navigation or a heading.

**Expected Result / Target State:** Public and protected routes are clearly separated in the routing. Protection is no longer unstructured and distributed per page, but organized centrally via the protected area.

### Task 5:

Fully test redirection and behavior **Goal:** You will test typical access scenarios and ensure consistent behavior.

**Assignment:** Systematically test at least these cases:
- You open a public route without logging in.
- You open a protected route without logging in.
- You log in and open a protected route.
- You log out and try to open a protected route again.
- You enter a non-existent URL.

Briefly document in comments or a small Markdown file what behavior you expect and what behavior actually occurs. Correct any discrepancies directly in the code.

**Expected Result / Target State:** All tested cases behave predictably. Unauthenticated accesses to protected pages are redirected. Non-existent routes land on a NotFound page.

## Extension Tasks

### Extension Task 1: Reopen planned target page after login

**Goal:** You will improve user guidance after being redirected to the login page.

**Assignment:** Ensure that when accessing a protected route without logging in, the originally desired URL is remembered. After successful login, you should be automatically redirected to that exact page, instead of always to the same default page.

**Expected Result / Target State:** For example, if you open `/app/profile` without logging in, you will be redirected to the login page and, after logging in, automatically land back on `/app/profile`.

### Extension Task 2: Visibly distinguish public and protected navigation

**Goal:** You will make the difference between public and protected areas clearly recognizable in the UI.

**Assignment:** Adjust your navigation so that you see different links depending on the login status. Always show public links. Only show links to the protected area when logged in, or visibly mark them as protected. On protected pages, add a clearly visible hint that this area is only accessible after logging in.

**Expected Result / Target State:** The navigation makes the difference between public and protected routes immediately understandable. The current application status is clearly visible in the UI.

### Extension Task 3: Add simple role check

**Goal:** You will extend access control beyond mere login status.

**Assignment:** Add a simple role to your Auth status, for example, `user` or `admin`. Create another protected route, e.g., `/app/admin`. This route should only be displayed to users with the `admin` role. If you are logged in but do not have the appropriate role, you should be redirected to a suitable page, for example, the Dashboard or an "Access Denied" page.

**Expected Result / Target State:** Not only the login status but also simple authorization is considered in routing. Certain pages are only accessible to appropriate roles.

## Important Notes

- Work step-by-step and test directly in the browser after each task.
- Keep authentication deliberately simple. A simulated login is sufficient.
- Ensure that the Guard logic is not duplicated on every page.
- Name components and routes clearly so that the distinction between public and protected is immediately recognizable.
- If you use `localStorage`, also check the behavior after a page reload.
- If a part doesn't work immediately, reduce complexity and first test only one protected route.

## Reflection Questions

- How do you clearly distinguish between public and protected routes in your project?
- Where do you check the login status before rendering?
- Why is a central Guard usually more sensible than many individual checks in page components?
- How does your application behave when directly accessing a protected URL without logging in?
- What would you improve next in your solution if it were to become a real production application?