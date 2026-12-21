# Halton Auslegungstool – Hinweise für Copilot

## Projekt
Single-File-HTML-Tool (`Auslegungstool.html`) für Halton Foodservice GmbH. Es kalkuliert Küchenlüftungshauben (KVF/UVF, KVI/UVI, KWF/UWF, KWI/UWI, CMW, KVX/KVD/KVV, KSR/USR, Abluftfelder CK/AK/CKI/AKI/MK/UA), erzeugt Angebotstexte und exportiert Angebote als .txt, .json und Word (.docx). Läuft komplett lokal im Browser, ohne Server und ohne externe Bibliotheken.

## Dateistruktur (`Auslegungstool.html`)
1. `<style>` – CSS inkl. Utility-Klassen (`.cell`, `.num`, `.btn-block` …)
2. HTML-Formular (links: Eingaben, rechts: Preis, Positionen, Volltext)
3. Script 1 – **Daten**: `DATA` (Preismatrizen), `CATALOG` (Festpreis-Artikel), Langtexte (`LONGTEXT_*`)
4. Script 2 – **Word-Vorlage**: `TEMPLATE_DOCX_B64` (aus MUSTER.docx), `CLOSING_BOILERPLATE_XML`
5. Script 3 – **Logik**: `PRODUCT_LINES`, `UV_PRODUCTS`, Preisberechnung, Optimierer, Positionen, Speichern/Laden, DOCX-Export, Event-Listener

## Wichtige Regeln
- Alles bleibt in **einer HTML-Datei**; keine Build-Tools, keine externen Abhängigkeiten.
- Funktionsnamen wie `movePosition`, `removePosition`, `updatePosition*`, `togglePositionText`, `setPositionTextMode` bleiben global (werden per `onclick`/`onchange` in generiertem HTML aufgerufen).
- Preisformel (Haube): `ROUNDUP(basis·1,43·0,95/(1−Nachlass_max) + Lieferpreis·Module + HCL-Zuschlag, 0)`; Abluftfelder (`directPrice`) übernehmen den Listenpreis unverändert. Zwischenwerte werden linear interpoliert, Extrapolation ist begrenzt (`MAX_EXTRAPOLATION_RATIO`).
- Zahlenformat deutsch (`fmtEUR`, `toLocaleString('de-DE')`); UI-Texte auf Deutsch.
- Preise/Texte stammen aus `Preisliste Domestic_2025_03.xlsm` bzw. den Langtext-Dateien (`HH-KVF-HCL…txt`, `HH-UVF5-HCL…txt`). Preisdaten nicht „aufräumen“ oder runden.
- Neue Produkte: Eintrag in `PRODUCT_LINES` bzw. `UV_PRODUCTS`, Matrix in `DATA`, `<option>` im Dropdown `#produkt`, ggf. `PRODUKTE_OHNE_ZULUFT`.
- Neue Katalogartikel: in `CATALOG` und, falls neue Gruppe, im Dropdown `#katGruppe`.

## Prüfen nach Änderungen
- Datei im Browser öffnen, Konsole auf Fehler prüfen.
- Je Produktfamilie eine Haube berechnen, Position hinzufügen, Angebot speichern/laden.
- Optimierer (Länge/Breite) und Word-Export testen (Datei muss in Word öffnen).

## Stil
- Kommentare nur, wo nötig, auf Deutsch.
- Kleine, gezielte Änderungen; vorhandenes Verhalten nicht verändern.

## Bereits umgesetzte Funktionen (Stand 2026-12-21)
- Breite/Länge als freie Zahlenfelder mit linearer Interpolation/Extrapolation (begrenzt über `MAX_EXTRAPOLATION_RATIO`).
- Längen- und Breiten-Optimierer (DP/"Münzwechsel") für Übergrößen; bei gleichzeitiger Übergröße in Breite UND Länge automatisches 2D-Raster (`optimizeGrid`).
- Montage: EIN konsolidierter Posten für das ganze Angebot (`syncMontagePosition`), live nachgeführt bei jeder Positions-/Mengen-/Checkbox-Änderung – nicht mehr pro Haube einzeln.
- „OZ neu nummerieren"-Button, inkl. Mitführen von Wiederholungs-Referenzen (Kurztext „siehe Position OZ X") und Montage-Referenzen.
- OZ-Feld in der Positionstabelle frei editierbar.
- „Vorläufige Preisanpassung (%)" (Default 3 %) wirkt pauschal auf alle Preise (Hauben, Optionen, Montage, Katalogartikel) – gedacht als Übergangslösung, bis eine neue offizielle Preisliste vorliegt; `teuerungsFaktor()`.
- Nachlass-Zeile per Checkbox „im Angebot anzeigen" ein-/ausblendbar (Text- und Word-Export), Betrag bleibt dabei trotzdem in der Summe enthalten.
- Festpreisbindung/Preissteigerung-pro-Jahr-Feature wieder entfernt (war verwirrend/unnötig) – NICHT zu verwechseln mit dem Satz „Festpreisbindung: bis 31. Dezember …" im Word-Abschluss (`CLOSING_BOILERPLATE_XML`), der ist fester Bestandteil der Vorlage und bleibt bestehen.
- KVD/KVV bekommen laut Preisliste KEINEN HCL-Zuschlag (die beiden sind serienmäßig mit LED statt HCL beleuchtet) – Flag `ohneHclZuschlag` in `PRODUCT_LINES`.
- `PRODUKTE_OHNE_ZULUFT`: Produktfamilien ohne Zuluft (KVV, KVI, KWI, CMWI, KVX/1, KVX-F, KVX/M, UVI, UWI, sowie CK/AK/AK-M/MK/UA ohne CJ-Zuluft) blenden das Zuluftmenge-Feld aus und setzen es auf 0.
- Angebot speichern/laden als lokale `.json`-Datei (Kunde, Positionen, Nachlass, MwSt).
- Katalogartikel-Gruppe „UV-Steuerung & Inbetriebnahme" (HMI RiW 1/2, GOT 1, FERN, Inbetriebnahme) ergänzt.
- Offizieller LV-Text für die einfache „LFU"-Gruppe (nicht für „LFU/H"-Modulluftschirme) ergänzt.
- Offizielle Langtexte NUR für KVF3/UVF3 hinterlegt (`LONGTEXT_KVF`/`LONGTEXT_UVF`); alle anderen Produktfamilien nutzen weiterhin die kurze generische Beschreibung (`getShortDescriptionText`) – ein früherer Versuch, das für ~45 weitere Produkte auf offizielle Texte aus Halton-LV-Textdateien umzustellen, wurde auf Wunsch des Nutzers vollständig wieder rückgängig gemacht.

## Offene Punkte / mögliche nächste Schritte
- Offizielle LV-Texte für weitere Produktfamilien (aktuell nur KVF3/UVF3 und die einfache LFU-Gruppe).
- `/Users/philippmissbach/Desktop/claude/texte/` enthält ~300 offizielle Halton-Textbausteine (cp1252-codiert, `Typ: HH-...`-Zeile als Artikel-Code) als Rohmaterial dafür.
