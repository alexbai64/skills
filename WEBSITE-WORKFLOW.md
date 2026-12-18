# So baue ich eine Webseite mit deinen Skills

Dieser Ablauf nutzt alles, was in diesem Repo und deiner Cloud-Umgebung eingerichtet ist:

- die Design- und Animations-Skills von Emil Kowalski (`skills/`, Plugin `emil`)
- die Engineering-Skills von Addy Osmani (`.claude/skills/`)
- das Plugin Impeccable
- die Konnektoren 21st.dev, Pexels und Higgsfield
- RTK, das im Hintergrund Tokens spart

Jede Phase endet mit einem klaren Ergebnis, bevor die nächste beginnt.

---

## 1. Verstehen: Was soll die Seite leisten?

| Skill | Wozu |
|---|---|
| `interview-me` | Fragt einzeln, bis klar ist, für wen die Seite ist, wozu sie da ist und woran man Erfolg misst. |
| `idea-refine` | Schärft eine vage Idee, falls nötig. |
| `spec-driven-development` | Schreibt das Ergebnis als kurze Spezifikation auf: Seiten, Inhalte, Ziele, was nicht dazugehört. |

**Ergebnis:** eine bestätigte Spezifikation.

## 2. Richtung finden: Wie soll sie aussehen?

| Skill / Werkzeug | Wozu |
|---|---|
| `/impeccable init` | Legt `PRODUCT.md` an: Zielgruppe, Ton, Grenzen. Alle späteren Impeccable-Befehle lesen diese Datei. |
| `ui-research` | Zeigt, wie die besten Seiten das gleiche Problem lösen, mit konkreten Werten. |
| 21st.dev (`find`, `show`) | Sucht echte Landingpage-Abschnitte und Komponenten und zeigt dir eine Auswahl zum Aussuchen. |
| `design-taste-frontend`, `frontend-design` | Legen eine eigenständige Gestaltung fest: Schrift, Farben, Raster. So vermeiden wir den Standard-KI-Look. |
| `prototype` | Baut bei Unsicherheit 2–3 Varianten, zwischen denen du live umschalten kannst. |

**Ergebnis:** eine von dir gewählte Designrichtung.

## 3. Planen

| Skill | Wozu |
|---|---|
| `planning-and-task-breakdown` | Zerlegt die Seite in kleine Aufgaben, zum Beispiel Hero, Features, Preise, Footer. |
| `constraint-driven-development` | Legt einen Qualitätsmaßstab fest: Barrierefreiheit, Ladezeit, Layout-Stabilität. |
| `pick-ui-library` | Wählt passende Bibliotheken, etwa für Animation, Toasts oder Formulare. |

## 4. Bauen, Abschnitt für Abschnitt

| Skill / Werkzeug | Wozu |
|---|---|
| `incremental-implementation` | Baut einen Abschnitt nach dem anderen. Nach jedem Schritt wird geprüft. |
| `frontend-ui-engineering` | Saubere, responsive und zugängliche Komponenten. |
| 21st.dev (`find` mit id) | Holt den Code gewählter Komponenten. Struktur und Verhalten werden übernommen, der Stil bleibt deiner. |
| `source-driven-development` | Hält sich an die aktuelle offizielle Doku der verwendeten Frameworks. |
| Pexels / Unsplash | Kostenlose Fotos. |
| Higgsfield | Eigene KI-Bilder und Videos, zum Beispiel für den Hero. |

## 5. Bewegung und Feinschliff

| Skill | Wozu |
|---|---|
| `find-animation-opportunities` | Wo Bewegung wirklich hilft, und wo nicht. |
| `animate`, `choreograph` | Einzelne Animationen und abgestimmte Gruppen, etwa Hero-Einstieg oder versetzte Listen. |
| `gestures`, `apple-design` | Wischen, Sheets, Federbewegungen. |
| `emil-design-eng` | Die kleinen Details: Hover- und Klickzustände, Tooltips, Übergänge. |
| `mobile-native` | Damit sich die Seite auf dem Handy wie eine App anfühlt. |
| `/impeccable polish` | Entfernt den typischen KI-Look. |

## 6. Prüfen: absichtlich versuchen, die Seite kaputt zu machen

| Skill / Werkzeug | Wozu |
|---|---|
| `break-ui` | Extreme Inhalte: lange Namen, leere Listen, Emojis. |
| `fix-layout-shift` | Inhalte, die beim Laden springen. |
| `interrupt-ui`, `review-animations` | Animationen, die hängen oder sich falsch anfühlen. |
| `remove-animations`, `animation-performance` | Zu viel oder ruckelnde Bewegung. |
| `accessibility-engineering` | Prüfung nach WCAG 2.2 AA. |
| `performance-optimization` | Ladezeit und Core Web Vitals. |
| `web-design-guidelines`, `/impeccable audit`, 21st `check` | Abgleich mit festen Designregeln. |
| `browser-testing-with-devtools` / Playwright | Echte Screenshots auf Handy- und Desktopbreite. |

## 7. Review und Veröffentlichen

| Skill | Wozu |
|---|---|
| `code-review-and-quality` | Abschließendes Code-Review. |
| `security-and-hardening` | Formulare, Eingaben und Abhängigkeiten absichern. |
| `git-workflow-and-versioning` | Saubere Commits und ein Pull Request. |
| `shipping-and-launch` | Checkliste vor dem Livegang. Veröffentlicht wird danach zum Beispiel über Higgsfield-Websites oder eine eigene Plattform. |

---

## Kurz gesagt

1. **Erst fragen, dann bauen**, mit `interview-me` und einer Spezifikation.
2. **Erst Vorbilder, dann Code**, mit 21st.dev, `ui-research` und Impeccable.
3. **Klein bauen, sofort prüfen**, mit `incremental-implementation`.
4. **Bewegung nur mit Zweck**, nach den Skills von Emil.
5. **Vor dem Livegang alles brechen**, mit `break-ui`, Barrierefreiheit und Performance.
