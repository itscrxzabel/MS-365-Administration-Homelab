# Microsoft 365 Administration Homelab

In diesem Lab übernehme ich die Rolle des IT-Administrators bei **Brightpath**, einem simulierten Unternehmen mit zwölf Mitarbeitern in vier Abteilungen. Ich bearbeite typische Support- und Administrationsanfragen in einem eigenen Microsoft-365-Testtenant und dokumentiere Ausgangslage, Umsetzung und Ergebnis mit Screenshots.

> Brightpath und alle Personen sind fiktiv. Das Lab enthält keine echten Unternehmens- oder Personendaten.

## Labs

| Lab | Anfrage | Umsetzung | Status |
|---|---|---|---|
| [01 – Benutzer, Lizenzen und MFA](Lab%2001%20%E2%80%93%E2%80%93%20User%20and%20License%20Administration/README.md) | Zwölf Mitarbeiter brauchen Konten, Lizenzen und einen geschützten Zugang | Benutzer angelegt, dynamische Sicherheitsgruppen mit Lizenzzuweisung eingerichtet, MFA über Conditional Access konfiguriert | Abgeschlossen |
| [02 – Exchange Online](Lab%2002%20%E2%80%93%E2%80%93%20Exchange%20Online%20%26%20Mailbox%20Administration/README.md) | Kundenmails an den Vertrieb werden mehrfach beantwortet | Freigegebenes Postfach eingerichtet und Versand unter der Abteilungsadresse getestet | Abgeschlossen |
| [03 – SharePoint Online](Lab%2003%20-%E2%80%93%20Sharepoint%20Online%20%26%20Berechtigungen%20Administration/README.md) | Personalakten brauchen eine Ablage, auf die nur HR zugreifen kann | HR-Website und Dokumentbibliotheken erstellt, abgestufte Berechtigungen folgen | In Arbeit |

## Beispiele für gelöste Probleme

- **MFA ohne Smartphone:** Nicht alle Mitarbeiter konnten oder wollten eine Authenticator-App nutzen. Als Alternative habe ich FIDO2-Passkeys freigegeben. Das Notfallkonto ist separat mit einem Passkey abgesichert.
- **Fehlende Mails im Ordner „Gesendet“:** Mails aus dem freigegebenen Postfach waren dort für das Team nicht sichtbar. Ich habe die Postfacheinstellung angepasst und die Lösung mit einer zweiten Testmail bestätigt.

## Technologien

- **Microsoft 365:** Admin Center, Exchange Online, SharePoint Online
- **Identität und Zugriff:** Microsoft Entra ID, dynamische Sicherheitsgruppen, Conditional Access, MFA, FIDO2-Passkeys

## Kontakt

Abel Tamrat · [Website](https://abeltamrat.tech) · [LinkedIn](https://linkedin.com/in/abel-tamrat)
