### Menge: 
Die Menge wird über `Console.ReadLine()` eingelesen und mit `int.TryParse()` in die Variable `quantity` umgewandelt.

### Ungültige Mengen:
	- Nicht-numerische Eingaben werden direkt nach der Eingabe abgefangen (`Fehler 1.4`).
	- Zahlen `<= 0` werden im ersten if-Zweig `(if (quantity <= 0))` geprüft (`Fehler 4.1`). 
		Bei einem Fehler springt das Programm per `continue` an den Anfang der äusseren Hauptschleife 
		zurück (`das Produkt muss neu gewählt werden`).

### Rabatt: 
Wird über eine if / else if-Verzweigung als Multiplikator (`discount`) berechnet:
	- 1–2 Stück: kein Rabatt (1.0 bzw. 0 %)
	- 3–4 Stück: 10 % Rabatt (0.9)
	- Ab 5 Stück: 20 % Rabatt (0.8)

### Ausgabe: 
Nach `Console.Clear()` wird eine formatierte Quittungstabelle mit Produktname, Bruttopreis (`total`), Rabatt in Prozent und dem Endpreis (`finalWithDiscount`) ausgegeben.
