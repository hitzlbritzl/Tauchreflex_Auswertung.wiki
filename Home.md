1. Packages importieren (wir brauchen auf jeden Fall Pandas, Numpy & NeuroKit2 und vielleicht noch weitere Packages)
2. txt. Dateien (ECG & ICG) einlesen
3. ECG resamplen (von 1000 Hz auf 500Hz, weil ICG = 500Hz)
4. ECG & ICG Daten grafisch darstellen und übereinander legen (x-Achse = Zeit von Beginn bis Ende der Messung)
5. Signale glätten
6. R-Zacken markieren = Maxima im EKG finden & markieren... Kubios nutzt "pan" & "tompkins".
7. B-Punkt im IKG markieren = Plateau (= Nullstelle der 2. Ableitung des IKG, wenn ich mich nicht täusche) im IKG finden & markieren.
8. Artefakte checken & ggf. korrigieren (die Methode, die mir vielversprechend erscheint ist die Median-Glättung [oder so ähnlich])

An dieser Stelle ist ggf. die Frage, ob es effizienter ist, einfach weiter zu machen oder hier eine neue txt/csv Datei mit dem aktuellen Stand zu erstellen. Weil ab hier kann alles völlig automatisiert laufen. D.h. falls wir neue Dateien mit den aufbereiteten Signalen erstellen, könnten wir (hoffe ich) über eine Ordnerstruktur o.ä. das Skript über sämtliche Bedingungen & Probanden iterieren & uns die Pre-ejection Period (PEP) Werte ausgeben lassen.

9. Intervall/Zeitraum zwischen den einzelnen R-Zacken & B-Punkten bestimmen. 
10. Mittelwert dieser Zeiträume über die 30s bestimmen = PEP des Probanden in der jeweiligen 30s Bedingung
11. PEP in die csv-Tabelle an die entsprechende Stelle (Proband x; Bedingung y) übertragen