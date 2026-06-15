###### Themen

Geschützte Routen

- Warum geschützte Routen benötigt werden
- Einfache Zugriffskontrolle für bestimmte Seiten
- Weiterleitung bei fehlender Anmeldung

Autorisierung im Routing

- Geschützte Bereiche im Route Tree aufbauen
- Einfache Prüfung von Login-Status vor dem Rendern (Guards)
- Unterschied zwischen öffentlicher und geschützter Route

# 🔒 Geschützte Routen

Geschützte Routen sind Seiten oder ganze Bereiche deiner React-Anwendung, die nur dann erreichbar sein sollen, wenn bestimmte Bedingungen erfüllt sind. Meistens ist diese Bedingung: *Der Benutzer ist angemeldet*. In manchen Fällen kommt noch mehr dazu, zum Beispiel: *Der Benutzer ist angemeldet und hat die Rolle „Admin“*.

In React 19 ist das Grundprinzip dabei nicht anders als in früheren React-Versionen: React selbst bringt kein eingebautes Routing-System mit, deshalb wird Routing in der Praxis typischerweise mit einer Bibliothek wie React Router umgesetzt. Geschützte Routen sind dabei kein magischer Spezialmechanismus, sondern ein Muster aus bedingtem Rendern, Kontext für den Auth-Status und Weiterleitungen.

Wichtig ist gleich am Anfang ein sehr zentraler Punkt: Geschützte Routen im Frontend sind **keine echte Sicherheitsgrenze**. Sie verbessern die Benutzerführung und verhindern, dass unangemeldete Benutzer geschützte Bereiche der Oberfläche sehen. Aber echte Sicherheit entsteht erst dann, wenn auch dein Server oder deine API jeden Zugriff korrekt prüft. Wenn ein Backend sensible Daten ohne Prüfung ausliefert, dann nützt dir auch die schönste geschützte Route im React-Frontend nichts ([OWASP Top 10: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)).



<br><br><br>
## 🤔 Warum geschützte Routen benötigt werden

Geschützte Routen brauchst du immer dann, wenn nicht jeder Besucher alles sehen oder benutzen darf. Das ist in fast jeder realen Anwendung so.

Typische Beispiele sind Benutzerprofile, Bestellhistorien, Kontoeinstellungen, Dashboards, Admin-Bereiche oder interne Seiten für Mitarbeiter. Es wäre unlogisch und oft auch gefährlich, wenn jeder Besucher diese Seiten direkt über die URL öffnen könnte.

Der Zweck geschützter Routen ist also vor allem:

- bestimmte Seiten nur nach Anmeldung zugänglich machen,
- Benutzer sauber zu einer Login-Seite umleiten,
- geschützte Bereiche im Routing klar strukturieren,
- und die Oberfläche so aufbauen, dass sie sich passend zum Anmeldestatus verhält.

Dabei geht es nicht nur um „verstecken“, sondern um eine klare Regel: **Wenn Bedingung erfüllt, dann Seite anzeigen. Wenn nicht, dann umleiten oder blockieren.**

Ein weiterer Grund ist die Benutzererfahrung. Ohne geschützte Routen kann es passieren, dass ein Benutzer erst eine Seite sieht, dann dort eine Fehlermeldung bekommt oder erst nachträglich aus einem Bereich herausgeworfen wird. Mit sauberem Routing passiert die Prüfung früh und die Anwendung verhält sich vorhersehbar.

Außerdem machen geschützte Routen deine Anwendung wartbarer. Wenn du nicht auf jeder einzelnen Seite dieselbe Login-Prüfung wiederholst, sondern den Schutz zentral im Routing definierst, bleibt dein Code übersichtlicher. Gerade bei größeren Anwendungen ist das enorm wichtig.



<br><br><br>
## 🚪 Einfache Zugriffskontrolle für bestimmte Seiten

Die einfachste Form der Zugriffskontrolle ist eine Prüfung des Login-Status. Dazu speicherst du irgendwo zentral, ob ein Benutzer aktuell angemeldet ist. In React macht man das sehr oft mit Context, weil `useContext` es Komponenten ermöglicht, einen Wert aus dem nächsten passenden Context zu lesen ([useContext](https://react.dev/reference/react/useContext)).

Stell dir vor, dein Auth-System kennt drei Zustände:

1. **Lädt noch** – du weißt noch nicht, ob der Benutzer eingeloggt ist.
2. **Angemeldet** – Zugriff erlaubt.
3. **Nicht angemeldet** – Zugriff verweigern oder weiterleiten.

Gerade der Ladezustand ist wichtig. Viele Anfänger prüfen nur `user ? ... : ...`. Das wirkt erst einmal einfach, führt aber oft zu einem unsauberen Verhalten: Beim ersten Laden kennt die App den Benutzer noch nicht, zeigt kurz die falsche Seite und leitet erst dann weiter. Dieses kurze falsche Anzeigen nennt man oft „Flicker“. Sauberer ist es, zuerst den Auth-Status zu laden und erst danach zu entscheiden.

Ein typisches Muster sieht so aus:

```jsx
import { createContext, useContext } from "react";

const AuthContext = createContext(null);

export function useAuth() {
  return useContext(AuthContext);
}
```

Der Context selbst enthält dann zum Beispiel so etwas:

```jsx
const authValue = {
  user,            // null oder Benutzerobjekt
  isAuthenticated: !!user,
  isLoading,       // true, solange der Status noch geprüft wird
};
```

Damit kannst du in einer geschützten Route sehr einfach entscheiden, was angezeigt werden soll. React selbst unterstützt genau dieses Prinzip über bedingtes Rendern: Du renderst je nach Bedingung unterschiedliche UI ([Conditional Rendering](https://react.dev/learn/conditional-rendering)).

Das einfachste Schutzmuster ist:

- Wenn der Auth-Status noch lädt: Ladeanzeige zeigen.
- Wenn der Benutzer angemeldet ist: Zielseite rendern.
- Wenn der Benutzer nicht angemeldet ist: umleiten.

Das ist konzeptionell sehr einfach, aber sehr wirkungsvoll.



<br><br><br>
### 🧩 Einfaches Schutzmuster als Komponente

Eine häufige Lösung ist eine eigene Komponente wie `ProtectedRoute` oder `RequireAuth`. Sie kapselt die Logik, damit du sie nicht überall neu schreiben musst.

```jsx
import { Navigate, useLocation } from "react-router-dom";
import { useAuth } from "./auth";

export default function ProtectedRoute({ children }) {
  const { isAuthenticated, isLoading } = useAuth();
  const location = useLocation();

  if (isLoading) {
    return <p>Anmeldung wird geprüft ...</p>;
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

Hier steckt schon fast alles drin, was eine einfache geschützte Route braucht:

- `isLoading` verhindert falsches Rendern während der Prüfung.
- `isAuthenticated` entscheidet über Zugriff oder Umleitung.
- `<Navigate>` übernimmt die Weiterleitung ([Navigate](https://reactrouter.com/api/components/Navigate)).
- `state={{ from: location }}` merkt sich, von welcher Seite der Benutzer kam. Dadurch kannst du ihn nach erfolgreichem Login wieder dorthin zurückschicken.

Die Benutzung sieht dann so aus:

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

Das ist die einfachste Form der Zugriffskontrolle für einzelne Seiten. Sie eignet sich gut, wenn du nur wenige geschützte Routen hast. Sobald du ganze Bereiche schützen willst, ist ein geschützter Layout-Knoten meist sauberer.



<br><br><br>
## ↪️ Weiterleitung bei fehlender Anmeldung

Die Weiterleitung ist der praktische Teil der Zugriffskontrolle. Es reicht ja nicht zu sagen: „Du darfst hier nicht rein.“ Die Anwendung soll den Benutzer stattdessen sinnvoll auf eine andere Seite führen, meistens zur Login-Seite.

In React Router wird dafür oft `<Navigate>` verwendet. Wenn diese Komponente gerendert wird, ändert sie die aktuelle Route zur angegebenen Zieladresse ([Navigate](https://reactrouter.com/api/components/Navigate)).

Ein klassischer Redirect bei fehlender Anmeldung sieht so aus:

```jsx
if (!isAuthenticated) {
  return <Navigate to="/login" replace />;
}
```

Das `replace` ist dabei sinnvoll, weil die gesperrte URL nicht zusätzlich in der Browser-Historie landen soll. Sonst drückt der Benutzer nach dem Login auf „Zurück“ und landet wieder auf der Seite, von der er ohnehin sofort wieder umgeleitet würde.

Besonders nützlich ist die Kombination mit dem ursprünglichen Ziel:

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

Dann kann die Login-Seite nach erfolgreicher Anmeldung prüfen, ob es ein gespeichertes `from` gibt, und den Benutzer an den ursprünglich gewünschten Ort zurückschicken. Das fühlt sich viel natürlicher an als ein starrer Redirect zu `/dashboard`.

Ein einfaches Beispiel für die Login-Seite:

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

  return <button onClick={handleLogin}>Einloggen</button>;
}
```

Das ist deshalb so wichtig, weil eine gute Weiterleitung nicht nur technisch korrekt ist, sondern auch die Benutzerführung deutlich verbessert.

Ein häufiger Denkfehler ist übrigens: „Wenn ich zur Login-Seite weiterleite, ist die Seite sicher.“ Das stimmt nur auf UI-Ebene. Wirklich sicher wird es erst dann, wenn auch Datenabrufe, API-Endpunkte und sensible Aktionen serverseitig blockiert werden, falls keine gültige Anmeldung vorliegt ([OWASP Top 10: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)).



<br><br><br>
# 🛂 Autorisierung im Routing

Bevor wir in die Struktur einsteigen, ist eine begriffliche Sache wichtig: Viele sagen bei geschützten Routen „Autorisierung“, obwohl sie eigentlich nur „Authentifizierung“ prüfen.

Der Unterschied ist:

- **Authentifizierung** fragt: *Wer bist du?* Also: Bist du eingeloggt?
- **Autorisierung** fragt: *Was darfst du?* Also: Darfst du diesen Bereich wirklich sehen, zum Beispiel nur als Admin?

In vielen einfachen React-Anwendungen beginnt man mit einer Authentifizierungsprüfung im Routing: *eingeloggt oder nicht*. Später erweitert man das zu echter Autorisierung: *eingeloggt und Rolle erlaubt*.

Das Routing ist dafür ein guter Ort, weil du dort zentral festlegen kannst, welche Bereiche öffentlich sind und welche nicht.



<br><br><br>
## 🌳 Geschützte Bereiche im Route-Tree aufbauen

Sobald mehrere Seiten geschützt werden sollen, ist es meistens unsauber, jede Route einzeln mit `ProtectedRoute` zu umwickeln. Besser ist dann ein geschützter Bereich im Route-Tree.

Ein Route-Tree ist einfach die hierarchische Struktur deiner Routen. React Router unterstützt verschachtelte Routen, und das gerenderte Kindelement erscheint im Parent an der Stelle von `<Outlet />` ([Outlet](https://reactrouter.com/api/components/Outlet)).

Das bedeutet: Du kannst einen übergeordneten Routen-Knoten anlegen, der zuerst die Login-Prüfung macht. Nur wenn diese Prüfung erfolgreich ist, wird über `<Outlet />` die passende Unterseite angezeigt.

Das ist sehr elegant, weil du den Schutz einmal definierst und alle untergeordneten Seiten automatisch davon profitieren.

Ein typischer Aufbau sieht logisch so aus:

```mermaid
graph TD
    A["/"] --> B["Öffentliche Seiten"]
    A --> C["Geschützter Bereich"]
    B --> D["/"]
    B --> E["/login"]
    B --> F["/about"]
    C --> G["/dashboard"]
    C --> H["/settings"]
    C --> I["/orders"]
```

Hier ist also nicht jede einzelne Seite separat abgesichert, sondern der ganze Ast des Baums unterhalb des geschützten Bereichs.

Das ist besonders sinnvoll, wenn mehrere Seiten dieselben Regeln teilen:

- nur für eingeloggte Benutzer,
- gleiche Layout-Struktur,
- gleiche Navigation,
- gleiche Datenabhängigkeiten,
- gleiche Rollenprüfung.



<br><br><br>
### 🧱 Beispiel für einen geschützten Layout-Knoten

Ein sehr sauberes Muster ist ein Layout mit Guard und `<Outlet />`:

```jsx
import { Navigate, Outlet, useLocation } from "react-router-dom";
import { useAuth } from "./auth";

export default function ProtectedLayout() {
  const { isAuthenticated, isLoading } = useAuth();
  const location = useLocation();

  if (isLoading) {
    return <p>Anmeldung wird geprüft ...</p>;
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
      <nav>Geschützte Navigation</nav>
      <main>
        <Outlet />
      </main>
    </div>
  );
}
```

Die Routen dazu:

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

Hier passiert etwas sehr Wichtiges: Der Schutz liegt **eine Ebene höher** als die eigentlichen Seiten. Dadurch musst du die Prüfung nicht dreimal schreiben.

Wenn du möchtest, kannst du diesen geschützten Bereich sogar noch weiter strukturieren:

```jsx
<Route element={<ProtectedLayout />}>
  <Route path="/app" element={<AppShell />}>
    <Route path="dashboard" element={<DashboardPage />} />
    <Route path="settings" element={<SettingsPage />} />
    <Route path="orders" element={<OrdersPage />} />
  </Route>
</Route>
```

Dann lägen die URLs zum Beispiel unter `/app/dashboard`, `/app/settings` und `/app/orders`. Das ist häufig sehr sinnvoll, weil öffentliche und geschützte Bereiche im URL-Schema klar getrennt sind.

Gerade bei größeren Anwendungen ist diese Struktur deutlich besser lesbar als viele einzeln geschützte Routen.



<br><br><br>
## 🛡️ Einfache Prüfung des Login-Status vor dem Rendern (Guards)

„Guard“ ist in React Router kein spezielles eingebautes Schlüsselwort wie in manchen anderen Frameworks. In React ist ein Guard eher ein **Muster**: Bevor du eine Route oder einen Bereich renderst, prüfst du eine Bedingung und entscheidest dann, was stattdessen angezeigt wird. Dieses Prinzip basiert direkt auf bedingtem Rendern in React ([Conditional Rendering](https://react.dev/learn/conditional-rendering)).

Ein einfacher Guard prüft meist nur:

- Ist der Benutzer eingeloggt?
- Ist der Auth-Status schon bekannt?
- Falls nein: wohin soll umgeleitet werden?

Die innere Logik eines Guards sieht gedanklich so aus:

```mermaid
flowchart TD
    A["Route wird aufgerufen"] --> B{"Auth-Status noch offen?"}
    B -- Ja --> C["Ladeanzeige rendern"]
    B -- Nein --> D{"Benutzer eingeloggt?"}
    D -- Ja --> E["Geschützte Seite rendern"]
    D -- Nein --> F["Zur Login-Seite weiterleiten"]
```

Das Entscheidende ist die Reihenfolge. Ein sauberer Guard prüft **nicht sofort** nur `user vorhanden oder nicht`, sondern zuerst, ob die Information überhaupt schon geladen wurde. Sonst entstehen unnötige Fehlleitungen.

Ein einfacher Guard für Login kann später leicht erweitert werden. Zum Beispiel auf Rollen:

```jsx
export default function RequireRole({ role, children }) {
  const { user, isLoading } = useAuth();

  if (isLoading) {
    return <p>Berechtigungen werden geprüft ...</p>;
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

Hier sieht man gut den Übergang von bloßer Anmeldung zu echter Autorisierung. Die Route ist dann nicht nur „geschützt“, sondern an eine bestimmte Berechtigung gebunden.

Ein weiterer wichtiger Gedanke: Guards im Renderprozess sind einfach und sehr verständlich. Wenn du aber mit datengetriebenem Routing arbeitest, kann eine Prüfung **vor dem eigentlichen Rendern und Datenladen** noch besser sein. Dann wird der Benutzer gar nicht erst in eine geschützte Route hineingerendert. Für den Einstieg und für viele Anwendungen reicht der klassische Render-Guard aber völlig aus.

Auch bei einem Guard gilt: Er schützt die Darstellung im Frontend. Er ersetzt niemals eine serverseitige Berechtigungsprüfung.



<br><br><br>
### 🧠 Warum ein Ladezustand im Guard so wichtig ist

Nehmen wir an, deine Anwendung liest beim Start ein Token aus `localStorage` oder ruft `/me` bei der API auf, um den aktuellen Benutzer zu ermitteln. In diesem Moment weiß die Anwendung für einen kurzen Zeitraum noch nicht, ob eine Anmeldung gültig ist.

Wenn dein Guard in genau diesem Moment einfach `!user` als „nicht eingeloggt“ interpretiert, passiert oft Folgendes:

1. Benutzer öffnet `/dashboard`.
2. App kennt den Benutzer noch nicht.
3. Guard leitet vorschnell zu `/login` weiter.
4. Kurz danach wird der Benutzer doch als gültig erkannt.
5. App springt wieder zurück.

Dieses Hin-und-her fühlt sich kaputt an. Deshalb ist `isLoading` keine Nebensache, sondern ein wesentlicher Teil sauberer Zugriffskontrolle.

Sauber ist:

```jsx
if (isLoading) {
  return <FullPageSpinner />;
}

if (!isAuthenticated) {
  return <Navigate to="/login" replace />;
}

return <Outlet />;
```

Dieses Muster wirkt klein, löst aber viele typische Routing-Probleme in echten Anwendungen.



<br><br><br>
## ⚖️ Unterschied zwischen öffentlicher und geschützter Route

Der Unterschied zwischen einer öffentlichen und einer geschützten Route ist im Kern einfach: Eine öffentliche Route darf jeder aufrufen, eine geschützte Route nur Benutzer mit passender Voraussetzung.

Trotzdem lohnt sich ein genauer Blick, weil sich daraus oft die gesamte Struktur einer Anwendung ergibt.

| Aspekt | Öffentliche Route | Geschützte Route |
|---|---|---|
| Zugriff | Für alle Besucher erreichbar | Nur mit erfüllter Bedingung erreichbar |
| Typische Beispiele | Startseite, Login, Registrierung, Impressum | Dashboard, Profil, Einstellungen, Bestellungen |
| Prüfung nötig | Meist keine | Ja, z. B. Login-Status oder Rolle |
| Verhalten bei fehlendem Zugriff | Seite wird normal angezeigt | Weiterleitung oder „Kein Zugriff“ |
| Datenbezug | Häufig allgemeine Inhalte | Häufig persönliche oder sensible Inhalte |
| Routing-Struktur | Direkt erreichbar | Oft unter geschütztem Layout oder Guard |

Eine öffentliche Route ist also der Normalfall. Sie braucht keine Zugangskontrolle. Das heißt aber nicht automatisch, dass sie bedeutungslos ist. Gerade Seiten wie Login oder Registrierung sind oft besonders wichtig für den Routing-Fluss.

Eine geschützte Route enthält dagegen eine vorgelagerte Regel. Diese Regel lautet in der einfachsten Form:

> Erst prüfen, dann rendern.

Das ist der entscheidende Unterschied.

In der Praxis gibt es oft sogar **drei** Arten von Routen:

1. **Öffentliche Routen**  
   Für alle sichtbar, etwa Startseite oder Hilfe.

2. **Geschützte Routen**  
   Nur für angemeldete Benutzer, etwa Konto oder Dashboard.

3. **Gast-only-Routen**  
   Eigentlich öffentliche Seiten, die aber für bereits eingeloggte Benutzer keinen Sinn mehr ergeben, zum Beispiel Login oder Registrierung.

Gerade der dritte Typ wird oft vergessen. Wenn ein Benutzer schon angemeldet ist, solltest du ihn meist nicht noch einmal auf der Login-Seite lassen, sondern direkt in die App schicken.

So ein „umgekehrter Guard“ kann so aussehen:

```jsx
import { Navigate } from "react-router-dom";
import { useAuth } from "./auth";

export default function GuestOnlyRoute({ children }) {
  const { isAuthenticated, isLoading } = useAuth();

  if (isLoading) {
    return <p>Status wird geprüft ...</p>;
  }

  if (isAuthenticated) {
    return <Navigate to="/dashboard" replace />;
  }

  return children;
}
```

Damit bekommst du ein vollständigeres Routing-Modell:

- öffentlich für alle,
- geschützt für angemeldete Benutzer,
- und gast-only für nicht angemeldete Benutzer.

Wenn du das sauber trennst, wird dein Route-Tree klarer, deine Navigation logischer und dein Code viel leichter wartbar.

Noch wichtiger ist aber der fachliche Unterschied zwischen „geschützt“ und „wirklich berechtigt“: Eine Route kann zwar nur für eingeloggte Benutzer sichtbar sein, aber trotzdem zusätzliche Rollen oder Rechte verlangen. Ein normales Mitglied darf vielleicht `/dashboard` öffnen, aber nicht `/admin/users`. Dann reicht ein Login-Check nicht mehr aus; du brauchst eine Berechtigungsprüfung auf Rollen- oder Rechtebasis.

Deshalb ist die Unterscheidung in der Praxis oft so:

- **Öffentliche Route**: keine Prüfung
- **Geschützte Route**: Anmeldung erforderlich
- **Autorisierte Route**: Anmeldung plus Rolle oder Berechtigung erforderlich

Ein Beispiel dafür:

```jsx
<Route path="/admin" element={<RequireRole role="admin"><AdminPage /></RequireRole>} />
```

Das ist fachlich sauberer als alles pauschal nur „geschützte Route“ zu nennen.

Wenn du dir das als Architektur vorstellst, ist eine öffentliche Route einfach eine normale Tür. Eine geschützte Route ist eine Tür mit Login-Kontrolle. Eine autorisierte Route ist eine Tür mit Login-Kontrolle **und** zusätzlicher Berechtigungsprüfung. Genau diese Denkweise macht Routing in React-Anwendungen klar, nachvollziehbar und skalierbar.