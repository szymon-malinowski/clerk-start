# Individuelle Learning Phase: Geschützte Routen und Autorisierung im React-Routing

## Dein Ziel 

Du baust in einer React-19-Anwendung öffentliche und geschützte Routen auf. Dabei setzt du eine einfache Zugriffskontrolle um, prüfst den Login-Status vor dem Rendern und leitest bei fehlender Anmeldung automatisch weiter. Am Ende hast du einen kleinen Route Tree mit klar getrennten öffentlichen und geschützten Bereichen.

## Das brauchst du 

- Eine lauffähige React-19-Umgebung
- `react-router-dom` in einer aktuellen Version
- Einen Editor
- Einen Browser zum Testen
- Optional: ein bestehendes kleines React-Projekt als Ausgangsbasis  
  oder ein neues Projekt mit folgenden Seiten:
  - Startseite
  - Login
  - Dashboard
  - Profil
  - NotFound-Seite

## Zeitplanung 

- 10 Minuten: Projekt prüfen oder Grundstruktur anlegen
- 20 Minuten: Öffentliche und geschützte Seiten erstellen
- 25 Minuten: Login-Status und einfache Authentifizierung umsetzen
- 25 Minuten: Guard-Komponente und Weiterleitung einbauen
- 20 Minuten: Geschützten Bereich im Route Tree strukturieren
- 10 Minuten: Testen, Fehler beheben und Verhalten dokumentieren
- 10 Minuten: Erweiterung oder Reflexion

## Basis-Aufgaben 



### Aufgabe 1: 

Projektgrundlage und Seitenstruktur aufbauen **Ziel:** Du bereitest eine kleine React-Anwendung mit Routing und klaren Seiten für öffentliche und geschützte Bereiche vor. 

**Arbeitsauftrag:** Lege eine Anwendung mit Routing an oder erweitere dein bestehendes Projekt. Erstelle mindestens diese Seiten-Komponenten: `Home`, `Login`, `Dashboard`, `Profile`, `NotFound`. Richte passende Routen ein. Markiere `Home` und `Login` als öffentliche Seiten. Plane `Dashboard` und `Profile` als geschützte Seiten ein, auch wenn der Schutz zunächst noch nicht aktiv ist. Füge auf allen Seiten eine einfache Navigation hinzu. 

**Erwartetes Ergebnis / Soll-Zustand:** Deine Anwendung läuft im Browser. Du kannst zwischen allen Seiten navigieren. Öffentliche und später geschützte Seiten sind in der Struktur bereits erkennbar.



### Aufgabe 2: 

Einfachen Login-Status verwalten **Ziel:** Du richtest eine einfache Authentifizierungslogik ein, mit der du den angemeldeten Zustand zentral verwalten kannst. 

**Arbeitsauftrag:** Erstelle eine einfache Auth-Verwaltung, zum Beispiel mit Context und State. Speichere darin mindestens:
- `isAuthenticated`
- eine Funktion zum Anmelden
- eine Funktion zum Abmelden

Baue auf der Login-Seite einen einfachen Login-Button oder ein kleines Formular, das den Login-Status auf angemeldet setzt. Ergänze in der Navigation einen Logout-Button, der nur sichtbar ist, wenn du angemeldet bist. Optional kannst du den Login-Status in `localStorage` sichern, damit ein Neuladen der Seite den Zustand beibehält. 

**Erwartetes Ergebnis / Soll-Zustand:** Du kannst dich in der Anwendung anmelden und wieder abmelden. Der Login-Status ist zentral verfügbar und kann von anderen Komponenten genutzt werden.



### Aufgabe 3: 

Route Guard für geschützte Seiten erstellen **Ziel:** Du prüfst vor dem Rendern, ob eine geschützte Route geöffnet werden darf. 

**Arbeitsauftrag:** Erstelle eine Guard-Komponente, zum Beispiel `ProtectedRoute`. Diese Komponente soll prüfen, ob `isAuthenticated` wahr ist. Falls du nicht angemeldet bist, sollst du automatisch zur Login-Seite weitergeleitet werden. Falls du angemeldet bist, soll die gewünschte Seite gerendert werden. Setze diese Guard zunächst für `Dashboard` und `Profile` ein. 

**Erwartetes Ergebnis / Soll-Zustand:** Wenn du nicht angemeldet bist, kannst du `Dashboard` und `Profile` nicht direkt aufrufen. Stattdessen landest du auf der Login-Seite. Nach dem Anmelden sind beide Seiten erreichbar.



### Aufgabe 4: 

Geschützten Bereich im Route Tree strukturieren **Ziel:** Du trennst öffentliche und geschützte Routen sauber im Routing-Aufbau. 

**Arbeitsauftrag:** Baue deinen Route Tree so um, dass geschützte Seiten unter einem gemeinsamen geschützten Bereich liegen. Nutze dafür eine übergeordnete Route mit Guard und darin verschachtelte Unterrouten, zum Beispiel:
- öffentliche Routen: `/`, `/login`
- geschützter Bereich: `/app/dashboard`, `/app/profile`

Erstelle für den geschützten Bereich optional ein eigenes Layout mit gemeinsamer Navigation oder Überschrift. 

**Erwartetes Ergebnis / Soll-Zustand:** Öffentliche und geschützte Routen sind im Routing klar getrennt. Der Schutz wird nicht mehr pro Seite unstrukturiert verteilt, sondern zentral über den geschützten Bereich organisiert.



### Aufgabe 5: 

Weiterleitung und Verhalten vollständig testen **Ziel:** Du prüfst typische Zugriffsszenarien und stellst ein konsistentes Verhalten sicher. 

**Arbeitsauftrag:** Teste mindestens diese Fälle systematisch:
- Du öffnest eine öffentliche Route ohne Anmeldung.
- Du öffnest eine geschützte Route ohne Anmeldung.
- Du meldest dich an und öffnest eine geschützte Route.
- Du meldest dich ab und versuchst erneut, eine geschützte Route zu öffnen.
- Du gibst eine nicht vorhandene URL ein.

Halte kurz in Kommentaren oder in einer kleinen Markdown-Datei fest, welches Verhalten du erwartest und welches Verhalten tatsächlich eintritt. Korrigiere Abweichungen direkt im Code. 

**Erwartetes Ergebnis / Soll-Zustand:** Alle getesteten Fälle verhalten sich nachvollziehbar. Nicht angemeldete Zugriffe auf geschützte Seiten werden umgeleitet. Nicht vorhandene Routen landen auf einer NotFound-Seite.

## Erweiterungsaufgaben 



### Erweiterungsaufgabe 1: Geplante Zielseite nach Login wieder öffnen 

**Ziel:** Du verbesserst die Nutzerführung nach einer Weiterleitung zur Login-Seite. 

**Arbeitsauftrag:** Sorge dafür, dass beim Zugriff auf eine geschützte Route ohne Anmeldung die ursprünglich gewünschte URL gemerkt wird. Nach erfolgreichem Login sollst du automatisch genau dorthin weitergeleitet werden, statt immer auf dieselbe Standardseite. 

**Erwartetes Ergebnis / Soll-Zustand:** Wenn du z. B. `/app/profile` ohne Anmeldung öffnest, wirst du zur Login-Seite weitergeleitet und landest nach dem Login automatisch wieder auf `/app/profile`.



### Erweiterungsaufgabe 2: Öffentliche und geschützte Navigation sichtbar unterscheiden 

**Ziel:** Du machst den Unterschied zwischen öffentlichen und geschützten Bereichen in der Oberfläche klar erkennbar. 

**Arbeitsauftrag:** Passe deine Navigation so an, dass du je nach Login-Status unterschiedliche Links siehst. Zeige öffentliche Links immer an. Zeige Links in den geschützten Bereich nur im angemeldeten Zustand oder markiere sie sichtbar als geschützt. Ergänze auf geschützten Seiten einen gut erkennbaren Hinweis, dass dieser Bereich nur nach Anmeldung erreichbar ist. 

**Erwartetes Ergebnis / Soll-Zustand:** Die Navigation macht den Unterschied zwischen öffentlichen und geschützten Routen sofort verständlich. Der aktuelle Status der Anwendung ist in der Oberfläche klar sichtbar.



### Erweiterungsaufgabe 3: Einfache Rollenprüfung ergänzen 

**Ziel:** Du erweiterst die Zugriffskontrolle über den reinen Login-Status hinaus. 

**Arbeitsauftrag:** Ergänze in deinem Auth-Status zusätzlich eine einfache Rolle, zum Beispiel `user` oder `admin`. Erstelle eine weitere geschützte Route, z. B. `/app/admin`. Diese Route darf nur mit der Rolle `admin` angezeigt werden. Wenn du angemeldet bist, aber nicht die passende Rolle hast, sollst du auf eine geeignete Seite umgeleitet werden, zum Beispiel auf das Dashboard oder auf eine Seite „Kein Zugriff“. 

**Erwartetes Ergebnis / Soll-Zustand:** Nicht nur der Login-Status, sondern auch eine einfache Autorisierung wird im Routing berücksichtigt. Bestimmte Seiten sind nur für passende Rollen erreichbar.

## Wichtige Hinweise 

- Arbeite schrittweise und teste nach jeder Aufgabe direkt im Browser.
- Halte die Authentifizierung bewusst einfach. Ein simuliertes Login reicht aus.
- Achte darauf, dass die Guard-Logik nicht in jeder Seite dupliziert wird.
- Benenne Komponenten und Routen verständlich, damit der Unterschied zwischen öffentlich und geschützt direkt erkennbar ist.
- Wenn du `localStorage` nutzt, prüfe auch das Verhalten nach einem Seiten-Reload.
- Wenn ein Teil nicht sofort funktioniert, reduziere die Komplexität und teste zuerst nur eine geschützte Route.

## Reflexionsfragen 

- Woran erkennst du in deinem Projekt klar den Unterschied zwischen öffentlicher und geschützter Route?
- An welcher Stelle prüfst du den Login-Status vor dem Rendern?
- Warum ist ein zentraler Guard meist sinnvoller als viele Einzelprüfungen in Seiten-Komponenten?
- Wie verhält sich deine Anwendung bei direktem Aufruf einer geschützten URL ohne Anmeldung?
- Was würdest du an deiner Lösung als Nächstes verbessern, wenn daraus eine echte Produktionsanwendung werden soll?

---