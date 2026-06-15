###### Topics

Protected Routes

- Why protected routes are needed
- Simple access control for certain pages
- Redirecting when not logged in

Authorization in Routing

- Structuring protected areas in the route tree
- Simple login status check before rendering (guards)
- Difference between public and protected route

# 🔒 Protected Routes

Protected routes are pages or entire sections of your React application that should only be accessible when certain conditions are met. Most often, this condition is: *The user is logged in*. In some cases, there is an additional requirement, for example: *The user is logged in and has the role "Admin"*.

In React 19, the basic principle is no different from earlier versions of React: React itself does not provide a built-in routing system, so in practice, routing is typically implemented using a library like React Router. Protected routes are not a magical mechanism, but a pattern consisting of conditional rendering, context for auth status, and redirections.

A very central point must be mentioned right away: Protected routes in the frontend are **not a true security barrier**. They improve user experience and prevent unauthenticated users from seeing protected areas of the UI. But real security is only achieved if your server or API also correctly checks every access. If a backend serves sensitive data without checking, no matter how nice your protected route in React is, it won’t help you either ([OWASP Top 10: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)).

<br><br><br>
## 🤔 Why Protected Routes Are Needed

You need protected routes whenever not every visitor should be able to see or use everything. This is the case in almost every real-world application.

Typical examples are user profiles, order histories, account settings, dashboards, admin areas, or internal pages for employees. It would be illogical and often dangerous if any user could open these pages directly by entering the URL.

So, the purpose of protected routes is mainly to:

- make certain pages accessible only after login,
- cleanly redirect users to a login page,
- clearly structure protected areas in the routing,
- and build the UI so that it behaves appropriately according to the login status.

It’s not just about "hiding", but about a clear rule: **If the condition is met, show the page. If not, redirect or block.**

Another reason is the user experience. Without protected routes, a user may see a page, then encounter an error message or be thrown out of an area after the fact. With clean routing, the check happens early and the application behaves predictably.

Protected routes also make your app more maintainable. If you don’t repeat the same login check on every single page but define protection centrally in routing, your code stays more organized. This is especially important in larger applications.

<br><br><br>
## 🚪 Simple Access Control for Certain Pages

The simplest form of access control is a login status check. You store somewhere centrally whether a user is currently logged in. In React, this is often accomplished with Context, because `useContext` lets components read a value from the closest matching context ([useContext](https://react.dev/reference/react/useContext)).

Imagine your auth system knows three states:

1. **Still loading** – you don’t yet know if the user is logged in.
2. **Logged in** – access allowed.
3. **Not logged in** – deny access or redirect.

The loading state is important. Many beginners only check `user ? ... : ...`. This seems simple at first, but often leads to unsound behavior: On the first load, the app doesn’t yet know the user, briefly shows the wrong page, and only then redirects. This brief, incorrect display is often called a "flicker". It’s cleaner to first load the auth status and only then decide.

A typical pattern would be:

```jsx
import { createContext, useContext } from "react";

const AuthContext = createContext(null);

export function useAuth() {
  return useContext(AuthContext);
}
```

The context itself might contain something like:

```jsx
const authValue = {
  user,            // null or user object
  isAuthenticated: !!user,
  isLoading,       // true while status is being checked
};
```

With this you can easily decide what to show in a protected route. React itself supports this principle with conditional rendering: You render different UI based on conditions ([Conditional Rendering](https://react.dev/learn/conditional-rendering)).

The simplest protection pattern is:

- If the auth status is still loading: show a loading indicator.
- If the user is logged in: render the target page.
- If the user is not logged in: redirect.

It’s conceptually very simple, but highly effective.

<br><br><br>
### 🧩 Simple Protection Pattern as a Component

A common solution is a custom component like `ProtectedRoute` or `RequireAuth`. It encapsulates the logic, so you don’t have to rewrite it everywhere.

```jsx
import { Navigate, useLocation } from "react-router-dom";
import { useAuth } from "./auth";

export default function ProtectedRoute({ children }) {
  const { isAuthenticated, isLoading } = useAuth();
  const location = useLocation();

  if (isLoading) {
    return <p>Checking login ...</p>;
  }

  if (!isAuthenticated) {
    return (
      <Navigate
        to="/login"
        replace
        state={{ from: location }}
      />
    );
  }

  return children;
}
```

This already contains almost everything a simple protected route needs:

- `isLoading` prevents incorrect rendering during checking.
- `isAuthenticated` decides on access or redirect.
- `<Navigate>` handles the redirection ([Navigate](https://reactrouter.com/api/components/Navigate)).
- `state={{ from: location }}` remembers where the user came from. This allows you to redirect them back after successful login.

Usage then looks like this:

```jsx
import { Routes, Route } from "react-router-dom";
import ProtectedRoute from "./ProtectedRoute";
import DashboardPage from "./DashboardPage";
import LoginPage from "./LoginPage";
import HomePage from "./HomePage";

export default function AppRoutes() {
  return (
    <Routes>
      <Route path="/" element={<HomePage />} />
      <Route path="/login" element={<LoginPage />} />
      <Route
        path="/dashboard"
        element={
          <ProtectedRoute>
            <DashboardPage />
          </ProtectedRoute>
        }
      />
    </Routes>
  );
}
```

This is the simplest form of access control for individual pages. It works well if you only have a few protected routes. If you want to protect entire sections, a protected layout node is often cleaner.

<br><br><br>
## ↪️ Redirect When Not Logged In

Redirecting is the practical part of access control. It's not enough to say: “You can’t come in here.” The app should usefully send the user to another page, usually the login page.

In React Router, `<Navigate>` is often used for this. When this component is rendered, it changes the current route to the specified destination ([Navigate](https://reactrouter.com/api/components/Navigate)).

A classic redirect if not logged in would be:

```jsx
if (!isAuthenticated) {
  return <Navigate to="/login" replace />;
}
```

The `replace` is useful so that the restricted URL doesn’t end up in the browser history. Otherwise, after login, pressing “Back” would bring the user to a page they would immediately be redirected away from again.

Especially useful is combining with the original destination:

```jsx
if (!isAuthenticated) {
  return (
    <Navigate
      to="/login"
      replace
      state={{ from: location }}
    />
  );
}
```

Then the login page, after successful login, can check if there's a stored `from` and redirect the user to the originally desired location. This feels much more natural than a hardcoded redirect to `/dashboard`.

A simple example for the login page:

```jsx
import { useLocation, useNavigate } from "react-router-dom";
import { useAuth } from "./auth";

export default function LoginPage() {
  const location = useLocation();
  const navigate = useNavigate();
  const { login } = useAuth();

  async function handleLogin() {
    await login();

    const redirectTo = location.state?.from?.pathname || "/dashboard";
    navigate(redirectTo, { replace: true });
  }

  return <button onClick={handleLogin}>Log In</button>;
}
```

This is important because a good redirect is not just technically correct, but also greatly improves user guidance.

A common misconception, by the way, is: “If I redirect to the login page, the page is secure.” That's only true on the UI level. It’s only truly secure if data requests, API endpoints, and sensitive actions are also blocked server-side in the absence of a valid session ([OWASP Top 10: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)).

<br><br><br>
# 🛂 Authorization in Routing

Before we get into structure, an important conceptual note: Many people refer to “authorization” with protected routes, but actually they're only checking “authentication.”

The difference is:

- **Authentication** asks: *Who are you?* That is: Are you logged in?
- **Authorization** asks: *What are you allowed to do?* That is: Are you really allowed to see this area, e.g., only as admin?

In many simple React applications, you start with an authentication check in routing: *logged in or not*. Later you extend it to actual authorization: *logged in and role permitted*.

Routing is a good place for this, because you can centrally define which areas are public and which are not.

<br><br><br>
## 🌳 Structuring Protected Areas in the Route Tree

As soon as you want to protect multiple pages, it’s usually messy to wrap each route with its own `ProtectedRoute`. Better then is a protected area in the route tree.

A route tree is simply the hierarchical structure of your routes. React Router supports nested routes, and the rendered child element appears in the parent at the place of `<Outlet />` ([Outlet](https://reactrouter.com/api/components/Outlet)).

This means you can create a parent route node that does the login check first. Only if this check passes, does `<Outlet />` render the matching subpage.

This is very elegant, because you define the protection once and all child pages benefit automatically.

A typical logical setup looks like this:

```mermaid
graph TD
    A["/"] --> B["Public Pages"]
    A --> C["Protected Area"]
    B --> D["/"]
    B --> E["/login"]
    B --> F["/about"]
    C --> G["/dashboard"]
    C --> H["/settings"]
    C --> I["/orders"]
```

Here, it’s not every single page that's protected one by one, but the whole branch of the tree under the protected area.

This makes sense, especially when several pages share the same rules:

- only for logged in users,
- same layout structure,
- same navigation,
- same data dependencies,
- same role check.

<br><br><br>
### 🧱 Example of a Protected Layout Node

A very clean pattern is a layout with guard and `<Outlet />`:

```jsx
import { Navigate, Outlet, useLocation } from "react-router-dom";
import { useAuth } from "./auth";

export default function ProtectedLayout() {
  const { isAuthenticated, isLoading } = useAuth();
  const location = useLocation();

  if (isLoading) {
    return <p>Checking login ...</p>;
  }

  if (!isAuthenticated) {
    return (
      <Navigate
        to="/login"
        replace
        state={{ from: location }}
      />
    );
  }

  return (
    <div>
      <nav>Protected Navigation</nav>
      <main>
        <Outlet />
      </main>
    </div>
  );
}
```

The routes:

```jsx
import { Routes, Route } from "react-router-dom";
import ProtectedLayout from "./ProtectedLayout";
import HomePage from "./HomePage";
import LoginPage from "./LoginPage";
import DashboardPage from "./DashboardPage";
import SettingsPage from "./SettingsPage";
import OrdersPage from "./OrdersPage";

export default function AppRoutes() {
  return (
    <Routes>
      <Route path="/" element={<HomePage />} />
      <Route path="/login" element={<LoginPage />} />

      <Route element={<ProtectedLayout />}>
        <Route path="/dashboard" element={<DashboardPage />} />
        <Route path="/settings" element={<SettingsPage />} />
        <Route path="/orders" element={<OrdersPage />} />
      </Route>
    </Routes>
  );
}
```

Something very important happens here: The protection lies **one level higher** than the actual pages. That way you don't have to write the check three times.

If you want, you can further structure this protected area:

```jsx
<Route element={<ProtectedLayout />}>
  <Route path="/app" element={<AppShell />}>
    <Route path="dashboard" element={<DashboardPage />} />
    <Route path="settings" element={<SettingsPage />} />
    <Route path="orders" element={<OrdersPage />} />
  </Route>
</Route>
```

Then the URLs would be for example `/app/dashboard`, `/app/settings`, and `/app/orders`. This is very useful, because public and protected areas are clearly separated in the URL schema.

Especially for larger apps, this structure is much clearer than many individually protected routes.

<br><br><br>
## 🛡️ Simple Login Status Check Before Rendering (Guards)

“Guard” is not a special built-in keyword in React Router as it is in some other frameworks. In React, a guard is rather a **pattern**: Before rendering a route or an area, you check a condition and then decide what to display instead. This principle is based directly on conditional rendering in React ([Conditional Rendering](https://react.dev/learn/conditional-rendering)).

A simple guard usually only checks:

- Is the user logged in?
- Is the auth status already known?
- If not: where should we redirect?

The internal logic of a guard is something like:

```mermaid
flowchart TD
    A["Route is called"] --> B{"Auth status still pending?"}
    B -- Yes --> C["Render loading indicator"]
    B -- No --> D{"User logged in?"}
    D -- Yes --> E["Render protected page"]
    D -- No --> F["Redirect to login page"]
```

The crucial thing is the order. A clean guard does **not immediately** check only `user present or not`, but first whether the information has already loaded. Otherwise, unnecessary misdirects can occur.

A simple login guard can be easily extended later. For example for roles:

```jsx
export default function RequireRole({ role, children }) {
  const { user, isLoading } = useAuth();

  if (isLoading) {
    return <p>Checking permissions ...</p>;
  }

  if (!user) {
    return <Navigate to="/login" replace />;
  }

  if (user.role !== role) {
    return <Navigate to="/forbidden" replace />;
  }

  return children;
}
```

Here you see the transition from mere login to true authorization. The route is not just “protected” but bound to a specific permission.

Another important idea: Guards in the rendering process are simple and very understandable. But if you work with data-driven routing, a check **before actual rendering and data loading** can be even better. Then the user is not even rendered into a protected route. For getting started, and for many apps, the classic render guard is more than sufficient.

A guard also only protects the frontend. It never replaces a server-side permission check.

<br><br><br>
### 🧠 Why a Loading State in the Guard Is So Important

Suppose your app reads a token from `localStorage` or calls `/me` on the API at startup to determine the current user. For a brief period at that moment, the app doesn’t know whether a session is valid.

If your guard at this moment simply treats `!user` as “not logged in,” this often happens:

1. User opens `/dashboard`.
2. App doesn’t yet know the user.
3. Guard jumps too early to `/login`.
4. A moment later the user is recognized as valid.
5. App jumps back again.

This back-and-forth feels broken. That’s why `isLoading` is not an afterthought, but a crucial part of sound access control.

The correct pattern:

```jsx
if (isLoading) {
  return <FullPageSpinner />;
}

if (!isAuthenticated) {
  return <Navigate to="/login" replace />;
}

return <Outlet />;
```

This pattern seems small, but solves many typical routing problems in real-world apps.

<br><br><br>
## ⚖️ Difference Between Public and Protected Route

The difference between a public and a protected route is basically simple: A public route can be accessed by anyone, a protected route only by users who meet the requirement.

Still, a closer look is worthwhile, since this often structures the entire application.

| Aspect | Public Route | Protected Route |
|---|---|---|
| Access | Accessible to all visitors | Only accessible if condition(s) met |
| Typical Examples | Home page, login, register, legal notice | Dashboard, profile, settings, orders |
| Check needed | Usually none | Yes, e.g. login status or role |
| Behavior if access missing | Page displays normally | Redirects or “No Access” |
| Data context | Often general content | Often personal or sensitive content |
| Routing structure | Directly accessible | Often under protected layout or guard |

So a public route is the default. It needs no access control. That does not mean it's unimportant. In fact, pages like login or registration are often critical for the routing flow.

A protected route, in contrast, contains an upfront rule. This rule, in its simplest form, is:

> Check first, then render.

That's the key distinction.

In practice, you often have **three** types of routes:

1. **Public Routes**  
   Visible to everyone, e.g. home page or help.

2. **Protected Routes**  
   Only for logged-in users, e.g. account or dashboard.

3. **Guest-only Routes**  
   Actually public pages, but make no sense for already logged-in users, e.g. login or register.

The third type is often forgotten. If a user is already logged in, you should usually not let them remain on the login page, but send them straight to the app.

Such a "reverse guard" might look like this:

```jsx
import { Navigate } from "react-router-dom";
import { useAuth } from "./auth";

export default function GuestOnlyRoute({ children }) {
  const { isAuthenticated, isLoading } = useAuth();

  if (isLoading) {
    return <p>Checking status ...</p>;
  }

  if (isAuthenticated) {
    return <Navigate to="/dashboard" replace />;
  }

  return children;
}
```

This gives you a more complete routing model:

- public for everyone,
- protected for logged-in users,
- and guest-only for users not logged in.

If you separate this cleanly, your route tree becomes clearer, your navigation logic makes more sense, and your code is easier to maintain.

More important still is the distinction between “protected” and “really authorized”: A route may only be visible to logged-in users but still require extra roles or permissions. A regular member may be able to open `/dashboard` but not `/admin/users`. Then a login check is not sufficient; you need a role- or permission-based check.

That’s why in practice it’s often like this:

- **Public Route**: no check
- **Protected Route**: login required
- **Authorized Route**: login plus role or permission required

Example:

```jsx
<Route path="/admin" element={<RequireRole role="admin"><AdminPage /></RequireRole>} />
```

That’s more accurate than just calling everything a "protected route."

If you think of it as architecture, a public route is just a normal door. A protected route is a door with a login check. An authorized route is a door with a login check **and** an additional permission check. This mindset makes routing in React apps clear, transparent, and scalable.