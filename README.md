## Hallo, ich bin Nils

Ich studiere Wirtschaftsinformatik an der WU Wien und baue mit Claude Code KI-Anwendungen, die im Alltag wirklich laufen. Für größere Projekte habe ich mir ein eigenes Entwicklerteam aus KI-Agenten gebaut: Fat Man.

Für KI und die Technik dahinter interessiere ich mich schon seit der Zeit vor den ersten Chat-Modellen. Im Studium lerne ich, Abläufe und Daten zu verstehen, bevor ich sie automatisiere.

---

### Fat Man · Entwicklerteams aus KI-Agenten

Ein einzelner Claude-Chat plant, programmiert und kontrolliert alles selbst und verliert über mehrere Sitzungen den Überblick. Fat Man verteilt die Arbeit deshalb auf ein Team mit festen Rollen: Ein Orchestrator plant, ein Taskmanager verteilt die Aufträge, mehrere Entwickler arbeiten parallel, und ein Prüfer kontrolliert jeden Schritt, den er nicht selbst gebaut hat. Jede Rolle läuft auf einem eigenen Konto bei Claude, ChatGPT mit Codex oder Gemini. Ziele und Entscheidungen stehen in Dateien statt im Chatverlauf, und über einen Leitstand im Browser gebe ich die Freigaben.

<p>
  <img src="bilder/fatman-team-terminal.png" alt="Fat-Man-Team im Ubuntu-Terminal: Orchestrator, Taskmanager, vier Entwickler und Prüfer" width="100%">
</p>
<p>
  <img src="bilder/fatman-leitstand-start.png" alt="Leitstand: Team starten und Anbieter je Rolle wählen" width="49%">
  <img src="bilder/fatman-leitstand-uebersicht.png" alt="Leitstand: Übersicht, das Team arbeitet" width="49%">
</p>

Gerade baut ein Fat-Man-Team eine Desktop-App für die Kursanmeldung an der WU. An einem Nachmittag hat es die automatischen Tests von 12 auf 157 erhöht, und der Prüfer hat bei der ersten Abnahme trotzdem Nacharbeit verlangt.

[Zum Repo](https://github.com/nilsvonchossy-arch/fat-man) · [Kursanmeldungs-App](https://github.com/nilsvonchossy-arch/lpis-bot)

---

### Lagebild · tägliches News-Update

Jeden Morgen wählt Claude Meldungen aus 59 Quellen aus, schreibt sie nur aus dem Quelltext und prüft jede Aussage noch einmal dagegen. Danach sprechen drei Stimmen die Folge mit Untertiteln ein, während sich ein Globus zur jeweiligen Meldung dreht. Läuft automatisch über GitHub Actions, für geschätzt 5 bis 10 Cent am Tag.

<img src="bilder/lagebild.jpg" alt="Lagebild: Startbildschirm einer Folge" width="100%">

[Demo-Folge ansehen](https://nilsvonchossy-arch.github.io/Lagebild/) · [Zum Repo](https://github.com/nilsvonchossy-arch/Lagebild)

---

### Weitere Projekte

| Projekt | Worum es geht |
| --- | --- |
| [KI-Agenten-Portfolio](https://github.com/nilsvonchossy-arch/ki-agenten-portfolio) | Agenten für kleine Betriebe (Lead-Qualifizierung, Telefonassistent) mit Nutzenrechnung, Testdatensatz und Evaluation |
| [Jobfinder](https://github.com/nilsvonchossy-arch/Jobfinder) | holt täglich neue Werkstudentenstellen in Wien und bewertet sie mit Claude gegen meinen Lebenslauf |
| [Cortex](https://github.com/nilsvonchossy-arch/Interface) | Oberfläche für mein Obsidian-Notizsystem, mit Suche, Aufgaben und Verknüpfungen |
| [Posteingangs-Assistent](https://github.com/nilsvonchossy-arch/Posteingang-demo) | Demo: sortiert Mieter-Mails einer fiktiven Hausverwaltung nach Dringlichkeit und entwirft Antworten |
| [Auslandsuni-Finder](https://github.com/nilsvonchossy-arch/Webapp) | „Wahl-O-Mat“ für das Austauschsemester an der WU, reines HTML/CSS/JavaScript |
| [TT-Automation](https://github.com/nilsvonchossy-arch/TT-Automation) · [tt-clipping](https://github.com/nilsvonchossy-arch/tt-clipping) | Pipelines, die Kurzvideos im 9:16-Format mit Untertiteln schneiden |
| [Polymarket-Agenten](https://github.com/nilsvonchossy-arch/Polymarket-agenten) | Forschungsprojekt: Agenten werten öffentliche Daten von Prognosemärkten aus, nur Papier-Trading |

**Werkzeuge:** Claude Code, Claude API, Codex, Gemini · Python, TypeScript, Node, React · GitHub Actions
