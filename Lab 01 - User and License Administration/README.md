# Lab 01 - Nutzer und Lizenzen Administration

Das Unternehmen hatte noch keinen Microsoft-365-Tenant. Zwölf Mitarbeiter in vier Abteilungen brauchten Konten, Lizenzen und Gruppen, und neue Kollegen sollten später ohne viel Handarbeit angelegt werden können.

## Hinzufügen von Personen zum Admin Center

- Ich bin der IT Administrator bei Brightpath (Simuliertes Unternehmen) und habe die Aufgabe erhalten folgende Nutzer zum Admin Center hinzuzufügen:

<img width="791" height="589" alt="image" src="https://github.com/user-attachments/assets/699ec37c-d5d5-4450-95f8-15723b21d660" />

- Ich habe zuerst begonnen den ersten User individuell einzufügen, habe aber schnell gemerkt dass das zu aufwendig ist. Deswegen habe ich die Funktion "Mehrere Benutzer hinzufügen" angewendet und somit alle Nutzer ins Admin Center eingefügt, einschließlich ihrer Abteilung und Position
- Martina Keller (Teamleitung) wollte in der Lage sein Passwörter zurückzusetzen und Benutzer zu verwalten, weswegen ich ihr die Rolle Benutzeradministrator verlieh

<img width="1125" height="921" alt="image" src="https://github.com/user-attachments/assets/b95dc778-1f1b-47b8-a238-f9bd76459c66" />

## Dynamische Zuweisung der User zu Sicherheitsgruppen 

Mir wurde die Aufgabe gegeben, dass jede Abteilung eine Sicherheitsgruppe mit dynamischer Zuweisung besitzen sollte, damit User die richtigen Lizenzen erhalten. 

<img width="1656" height="620" alt="image" src="https://github.com/user-attachments/assets/e821567c-2111-4867-ac55-1f95e4c06638" />

- Für die dynamische Mitgliederverteilung musste ich zu entra.microsoft.com wechseln
- Unter Group > New Group habe ich die erste Sicherheitsgruppe SG-Sales eingerichtet:

<img width="1655" height="778" alt="image" src="https://github.com/user-attachments/assets/7b683a00-a0b6-40f9-915d-7c0558f709be" />

- Wie im Bild zusehen, wurde die neue Sicherheitsgruppe für Sales eingerichtet
- Testen wir dass ganze mit Anlegen eines neuen Users: Tom Welling, zur HR Abteilung

<img width="1656" height="826" alt="image" src="https://github.com/user-attachments/assets/b6881f47-342f-43d6-9911-f771571325ee" />

- Das Bild zeigt, dass der neue Recruiter der HR Abteilung Tom Welling, zur SG-HR hinzugefügt wurde
- Zudem wurde ihm automatisch die Lizenz zugewiesen, die für SG-HR eingestellt wurde

<img width="1656" height="777" alt="image" src="https://github.com/user-attachments/assets/bf69c533-a825-4bfe-bb47-b81b4bfb59a6" />

- Dasselbe auch für alle anderen Abteilungen

## Multi-Faktor-Authentifizierung

Ich erhielt die Aufgabe von der Teamleitung, alle Konten mit einer Multi-Faktor-Authentifizierung zu schützen. Ich wurde darauf hingewiesen, dass ein Mitarbeiter kein Smartphone besitzt (Tastenhandy) und zwei Mitarbeiter keine MFA auf ihrem privaten Handy ausführen moechten (Privatsphäre). 











