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
- Testen wir dass ganze mit Anlegen einer neuen Sicherheitsgruppe `SG-HR` für die HR Abteilung und dem neuen User `Tom Welling`

<img width="1656" height="826" alt="image" src="https://github.com/user-attachments/assets/b6881f47-342f-43d6-9911-f771571325ee" />

- Das Bild zeigt, dass der neue Recruiter der HR Abteilung Tom Welling, zur `SG-HR` hinzugefügt wurde
- Zudem wurde ihm automatisch die Lizenz zugewiesen, die für SG-HR eingestellt wurde

<img width="1656" height="777" alt="image" src="https://github.com/user-attachments/assets/bf69c533-a825-4bfe-bb47-b81b4bfb59a6" />

- Dasselbe auch für alle anderen Abteilungen

## Multi-Faktor-Authentifizierung

Die Versicherung von Brightpath fragte, ob alle Konten per MFA geschützt sind. Das konnte die Teamleiterin nicht beantworten. Zusätzlich gab es Einschränkungen: Clara hat kein Smartphone, Nina und Paul wollen keine App installieren, und niemand durfte ausgesperrt werden.

Meine Aufgabe ist es MFA für alle zwölf Mitarbeiter und die Admin-Konten durchzusetzen, eine Alternative zur App anzubieten und das Notfallkonto abzusichern.

### Aktionen
- Vorhandene Richtlinien für Bedingten Zugriff geprüft (interne Benutzer, Administratoren, Gäste, ältere Anmeldeprotokolle) und die für interne Benutzer und Administratoren angepasst. Ausgenommen sind nur Admin-Rollen, die eine eigene Richtlinie haben, sowie Notfallkonto.
- Methoden geprüft: Passkey (FIDO2) für alle aktiv, Authenticator für alle außer der Ausnahmegruppe `SG-MFA-NoGroup`. SMS und Anruf sind aus.

<img width="1656" height="898" alt="MFA-exclusion" src="https://github.com/user-attachments/assets/7b6fa6fa-7f77-4862-b1ef-5b215770aff6" />
<img width="1655" height="503" alt="02-mfa-exclusion" src="https://github.com/user-attachments/assets/cb6ddd4b-9f8d-4208-b815-a8328344d1d1" />

- Für das Notfallkonto über einen befristeten Zugriffspass einen Passkey registriert. (Im Produktivbetrieb wäre für das Notfallkonto ein Hardwareschlüssel und ein zweites Notfallkonto besser!)
- Getestet: Martina wurde bei der ersten Anmeldung zur MFA-Registrierung aufgefordert und konnte sie abschließen.

<img width="444" height="370" alt="01-proof-mfa" src="https://github.com/user-attachments/assets/faca1df5-f0ac-4266-9198-f81b158b2233" />\
<img width="440" height="497" alt="02-proof-mfa" src="https://github.com/user-attachments/assets/9154f661-3206-48da-809b-37f5a2d7dc2e" />
<img width="1920" height="1032" alt="03-proof-mfa" src="https://github.com/user-attachments/assets/63c1b46c-f9b9-44e0-9068-fde8c6df132e" />
<img width="1655" height="990" alt="04-proof-mfa" src="https://github.com/user-attachments/assets/1ea597b6-d98d-41d8-91d1-28b61557b476" />














