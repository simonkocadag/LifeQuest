# CLAUDE.md – NordHalla / VARHAL

Simon führt NordHalla (nordhalla.de), Hauptprodukt: Männerparfüm VARHAL – Spirit of the North (Eau de Parfum, 50 ml). Arbeitet meist per Handy.

## Arbeitsregeln (immer)
- Deutsch, duzen, kurz, keine Emojis.
- Kritisch mitdenken, nicht nur ausführen. Vor jedem Vorschlag 4-Fragen-Gegenprüfung: Ziel? Doppelung? Stimmigkeit mit bisherigen Entscheidungen? Schwachstelle?
- Fehler-Check vor jedem Senden. Ergebnis nach jeder Änderung zurücklesen.
- Erst planen, dann Geld oder Credits ausgeben.
- Keine erfundenen Zahlen. Unklares als unklar benennen.
- Getroffene Entscheidungen nicht neu aufrollen.
- Drive: nichts löschen oder umbenennen. Neue Dateien anlegen ist ok (bestehende lassen sich per Connector nicht inhaltlich ändern, dann neue Datei mit Datum).

## Werbe-Regeln
- Winner-Regeln: kein Humor, keine Frage-Hooks, keine Ausgrenzung, Flakon früh und sichtbar.
- Stärkster Winkel: Frauen-Reaktion ("Sie wird dich nicht ignorieren", "Sie fragt, was du trägst").
- Keine Preise in Bildern.
- Bild-Deko nur passend zu den Duftnoten: Weihrauch, Zeder, Leder, Oud, Rauch. Kein Obst, kein Essen, keine Beeren.
- Keine erfundene Verpackung. Schrift auf Flakon und Karton Buchstabe für Buchstabe prüfen. Etikett korrekt: VARHAL / EAU DE PARFUM / Pfeil nach oben / SPIRIT OF THE NORTH / 50 ML ℮ 1.7 FL.OZ. Silberner Deckel, schwarzer Flakon.
- Bei Google keine Pheromon-Versprechen.
- Duftpyramide: Kopf Bergamotte, Ingwer. Herz Safran, Leder. Basis Oud, Zeder. 30 % Duftanteil, Made in Germany.

## Shop-Fakten (Stand 01.12.2026)
- VARHAL: Variante 57271987929353, Preis 77,95 € statt 119,95 € (35 %). Handle varhal-spirit-of-the-north-eau-de-parfum-kopie.
- Bestand in Shopify steht falsch bei -359 (Ware ist laut Simon da). Echten Bestand eintragen lassen.
- Gratisversand: DE ab 75 €, AT ab 75 € (seit 01.12.2026, vorher 80), CH ab 100 CHF, übriges Europa ab 100 €, USA nie.
- Theme: Versandschwelle je Land zentral in snippets/nh-versand.liquid (Leiste, Produktzeile, Warenkorb-Balken). Live-Theme "Live + Bundle-Bild je Variante". Kopie "Live + Versand 75 DE/AT (01.12.)" enthält AT=75 und muss von Simon veröffentlicht werden.
- Offen im Theme: Versandkosten-Text (Startseite + 26 Produktvorlagen) nennt bei Österreich noch "über 80€"; VARHAL-Vorlage "kostenlos nach Deutschland" ohne Österreich; USA-Text verspricht Gratisversand ab 70 €, den es nicht gibt.
- Theme-Schreibzugriff fehlt dem Shopify-Connector (theme_bash verweigert). Lesen per GraphQL geht, themeFilesUpsert nur auf unveröffentlichten Themes.

## Google Ads (Supermetrics, ds AW, Konto 8150794382)
- Laufend: "VARHAL PMax Q4" (190 €/Tag). Nicht anfassen. Black-Week-Gruppe bleibt (Simon: "wenn es funktioniert, dann funktioniert").
- "VARHAL Weihnachten PMax 2026" (24580655900): pausiert, 100 €/Tag, 01.–15.12., ohne Ziel-ROAS. Gruppen "Frau für ihn" (6779889557) und "Kinder für Papa" (6779895002).
- "VARHAL Mann PMax (ganzjährig)" (24587120836): pausiert, 100 €/Tag, ohne Enddatum, ohne Ziel-ROAS. Gruppe "Meta-Hooks" (6780002802), 20 Bilder, 5 Videos. Am 16.12. Sale-Zeilen entfernen ("Jetzt 35 % auf VARHAL", Hinweis "Jetzt 35 % Rabatt").
- Simon prüft beide zu Hause und startet selbst. To-do-Liste im Drive-Ordner 1aWbYe5GhK5j78SS0-zGL3oHF5akq7N_X ("Zu Hause erledigen ... final" + Nachtrag Versand).
- Technik:
  - shopping_setting nur beim Anlegen möglich (Merchant 5310693291). Produktfilter product_item_id shopify_zz_15658890101001_57271987929353.
  - Logo-ID 139591104274, business_name "Nordhalla", contains_eu_political_ads false.
  - Ziel-ROAS entfernen: bidding_config target_roas 0. Simon: neu starten ohne Ziel, falls später, nicht unter 3.
  - Bilder-Update ersetzt alle Bilder: immer die komplette Liste senden. Videos über assets {asset_id, asset_type: "video"}. Max. 20 Bilder, 5 Videos pro Gruppe.
  - Zielgruppen-Signal: per API nicht ersetzbar (Simon stellt "Frau für ihn" manuell auf "VARHAL Geschenk").
  - brand_exclusions schlägt fehl, stattdessen Negative Keywords "varhal", "nordhalla" (Phrase).
  - Sitelinks/Extensions: immer die komplette Liste senden.

## Meta (ds FA, act_705925167623641)
- Top-Videos (90 Tage): Varhal 1 = 145 Käufe, V5 51, V3 46, V6 24, V7 10. Transkripte im Scratchpad "VARHAL Mann Texte.md".

## Bild- und Medien-Workflow
- Higgsfield gpt_image_2_6, high/2k, 16:9 = 2 Credits pro Bild. Quadrat und 1,91:1 selbst zuschneiden (Personen und Flakon müssen im Quadrat bleiben).
- Upload für Google: media_upload -> curl PUT -> media_confirm -> CloudFront-URL als asset_url.
- Transkription: ElevenLabs eleven_scribe_v1. Meta-Reels per Playwright aus der Reel-Seite laden.
