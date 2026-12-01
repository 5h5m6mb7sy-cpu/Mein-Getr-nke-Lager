MEIN GETRÄNKE-LAGER – ERSTE TESTVERSION

Diese Version ist ein erster funktionsfähiger Prototyp mit:
- lokaler Speicherung über IndexedDB
- Artikeln, Lieferanten und individuellen Gebinden
- Suche
- Wareneingang und Verkaufsbuchungen
- Lagerbestand
- Mengenstatistik
- JSON-Datensicherung und Wiederherstellung
- einfacher PWA-/Offline-Grundlage

WICHTIGE GRENZEN DIESER ERSTEN VERSION:
- Noch kein Kamera-Barcode-Scanner.
- Noch keine Lieferscheine/Bestellungen.
- Noch kein gesonderter Tagesabschluss.
- Noch keine automatische Jahresvergleichsansicht.
- Kein Mehrgeräte-Abgleich.
- Die Artikel-Stammdatenänderung ändert nicht rückwirkend frühere Buchungen.
- Gebinde-Umrechnungen sind artikelbezogen. Bitte vor echten Buchungen sorgfältig testen.

INSTALLATION / BEREITSTELLUNG:
Die App benötigt für IndexedDB und den Service Worker eine sichere HTTPS-Adresse.
Lege den Inhalt dieses Ordners als Repository bei GitHub an und aktiviere GitHub Pages
(Deploy from branch, Branch main, Folder /root). Die Pages-Adresse kann kostenlos sein.
Danach auf dem iPhone in Safari öffnen > Teilen > Zum Home-Bildschirm.
Für die eigentliche Lagerführung bitte vorzugsweise nur ein Gerät verwenden.

DATENSICHERUNG:
Regelmäßig unter „Datensicherung“ eine JSON-Datei exportieren und außerhalb des
iPhones/iPads sicher ablegen. Die App speichert Daten nur im Browser-Speicher dieses Geräts.
Browserdaten löschen oder Gerätewechsel kann Datenverlust verursachen.
