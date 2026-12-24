# NordHalla – feste Regeln für alle Sitzungen

## Datenquellen Werbung
- **Kein Supermetrics mehr.** Die Lizenz ist seit 21.12.2026 abgelaufen und wird nicht genutzt. Nicht mehr versuchen, nicht als Fallback nennen.
- **Google Ads:** nur über die eigene Apps-Script-Bridge (Projekt "ads" im Konto infonordhalla, Customer 8150794382).
  - Aufruf: `curl -sS -L -H 'Content-Type: application/json' --data @body.json "<Web-App-URL>"` (kein -X POST, wegen Redirect).
  - Body: `{"action":"search","query":"<GAQL>","version":"v24","key":"<Key>"}`. Für Änderungen `"action":"mutate"`, nur mit Simons OK.
  - Web-App-URL und Key liegen in Simons Google Drive (infonordhalla). Key nur in Datei mit chmod 600, nie ausgeben, nie committen.
  - Nicht googleads.googleapis.com direkt ansprechen (kein OAuth hinterlegt, gibt 401).
- **Meta:** direkt über die Meta-API (wie in der Drive-Statusdatei beschrieben), nicht über Supermetrics.
- **Shopify:** über den Shopify-Connector (GraphQL), für echte Bestellungen und UTM-Zuordnung.

## Allgemein
- Nichts in Werbekonten oder Kampagnen ändern ohne Simons ausdrückliches OK.
- Auswertungen nach dem Skill nordhalla-break-even.
- Antworten an Simon: Deutsch, kurz, ohne Emojis und ohne Gedankenstriche.
