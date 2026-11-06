Welcome to the SokoIur-eRechnung-Zugferd wiki!


===========================================
1. HAFTUNGSAUSSCHLUSS
===========================================
Das Programm "SokoIur eRechnung" wird Ihnen unentgeltlich (als Gefälligkeit / Schenkung) zur Verfügung gestellt. 
Eine Gewährleistung für die inhaltliche und technische Fehlerfreiheit, insbesondere für die 100%ige korrekte technische Umsetzung der komplexen ZUGFeRD/XRechnung-Spezifikationen, wird hiermit ausdrücklich ausgeschlossen. 
Es wird ausdrücklich darauf hingewiesen, dass auch für das Anerkennen der erstellten Rechnungen durch die Adressaten oder die Finanzämter keinerlei Gewähr oder Haftung übernommen wird.
Die Haftung ist gemäß § 521 BGB auf Vorsatz und grobe Fahrlässigkeit beschränkt. Die Nutzung im geschäftlichen Verkehr erfolgt auf Ihre eigene Gefahr. Bitte prüfen Sie erzeugte Rechnungen stichprobenartig.

===========================================
2. PROGRAMMBESCHREIBUNG & AUFRUF (CLI / GUI)
===========================================
SokoIur eRechnung ist ein Rechnungstool zur Erstellung ZUGFeRD-konformer PDFs. 
Es kann entweder komplett über die grafische Oberfläche (GUI) gesteuert werden, oder 
es fungiert als "Druck-Engine" für externe Programme.

Aufruf über Kommandozeile (CLI):
erechnung_generator.exe --auto [Parameter]   -> Generiert direkt unsichtbar im Hintergrund
erechnung_generator.exe --edit [Parameter]   -> Öffnet die GUI (Manuelle Eingabe) mit den übergebenen Daten, ohne die Rechnungsnummer automatisch hochzuzählen. Ideal, um eine von außen übergebene Rechnung vor dem Druck nochmal zu sichten.

Verfügbare CLI-Parameter (überschreiben temporär die config.json):
  --firma          Pfad zur firma.csv
  --rechnung       Pfad zur rechnung.csv
  --briefbogen     Pfad zur briefbogen.pdf
  --zusatz         Pfad zur zusatz.csv
  --gruss          Pfad zur gruss.csv
  --header         Pfad zur header.csv
  --einleitung     Pfad zur einleitung.csv
  --ausgabe        Ordner, in dem die fertigen PDFs landen sollen.

===========================================
3. KUNDENDATENbank & PRODUKTDATENbank
===========================================
Kundenbank:
Unten links im Reiter "Manuelle Eingabe" finden Sie die Checkbox "Kunde speichern/updaten". 
Ist diese angehakt, wird der eingegebene Kunde (inkl. Kunden-Nr. und Aktenzeichen) dauerhaft gespeichert. Über das Dropdown "Kunde Name" oder den Suchbutton (🔍) neben der Kundennummer können Sie diese Kunden jederzeit wieder abrufen; alle zugehörigen Felder füllen sich automatisch.

Produktebank:
In der Positionserfassung (Klick auf "+ Position hinzufügen") ist das Feld "Bezeichnung" ein Dropdown. 
Wählen Sie ein Standardprodukt aus, werden Preis, Menge, Einheit und Steuer automatisch ausgefüllt.

Manager:
Im Reiter "Einstellungen" finden Sie unten die Buttons zur Verwaltung dieser Datenbanken. 
Dort können Sie Kunden und Produkte komfortabel in einer übersichtlichen Liste bearbeiten, neu anlegen oder löschen.

===========================================
4. RECHNUNGSPOSITIONEN & LEISTUNGSZEITRAUM
===========================================
Nach Vorgaben der Finanzämter muss ein Leistungszeitraum für die erbrachte Leistung vorliegen.
WICHTIG: Ist im Kopf UND in der Position ein Zeitraum angegeben, muss der Positionszeitraum ZWINGEND kalendarisch INNERHALB des Kopf-Zeitraums liegen. Das System überprüft dies vollautomatisch.

Negative Preise (Rabatte/Gutschriften): 
Dürfen Sie wie gewohnt mit z.B. "-100" erfassen. Die Norm (BR-27) verbietet eigentlich negative Preise. Das Programm rechnet das im Hintergrund automatisch konform um (Positiver Preis, Negative Menge).

===========================================
5. DATUMSEINGABEN
===========================================
Zulässige Formate: TTMMJJ, TT,MM,JJ, TT.MM.JJJJ, TT,MM,JJJJ oder JJJJ-MM-TT.

===========================================
6. TEXTFORMATIERUNGEN & TEXTE MERKEN
===========================================
Zeilenumbruch in der CSV: ~cr
Fett drucken:  ~f Ihr Text f~
Kursiv drucken:~k Ihr Text k~

Standard-Texte (Checkbox):
In der Text-Maske (📝 Texte) können Sie festlegen, ob ein Text (Einleitung, Gruß) für die nächste NEUE Rechnung im System gemerkt werden soll (Häkchen gesetzt). Fehlt das Häkchen, leert das Programm das Feld bei der nächsten neuen Rechnung.

===========================================
7. JOURNAL & AUSWERTUNGEN
===========================================
Das Programm erstellt bei jedem Speichervorgang im Hintergrund eine Monats-CSV (z.B. re202611.csv). 
Im Reiter "Auswertungen" können Sie für einen Monat oder ein ganzes Jahr mit einem Klick eine saubere, aufsummierte PDF-Tabelle mit der korrekten Trennung aller Steuerbeträge erzeugen.

===========================================
8. TASTATUR-STEUERUNG (SHORTCUTS)
===========================================
  + oder Numpad + : Neue Position hinzufügen
  Alt + L         : Aktuelle CSV laden
  Alt + T         : Texte bearbeiten
  Alt + S         : Nur Speichern (CSV)
  Alt + P         : Speichern, PDF erstellen und öffnen
  Tab / Shift+Tab : Zwischen Feldern wechseln
  Enter / Leer    : Fokussierten Button auslösen

