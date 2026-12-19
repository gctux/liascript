<!-- 
version:  0.0.1
language: de
narrator: Deutsch Female
persistent: true
author:  Lutz Herrmann

edit: true

tags: GK Informatik, Programmieren in Python

comment: Präsentation zum Thema Vererbung in Python im GK Informatik.

link:     https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.css

script:   https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.js

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md
-->
# 2.4.3 Vererbung

## Was ist Vererbung?

Klassen können die Eigenschaften und Methoden anderer Klassen erben. Die Basisklasse ist dann sozusagen der Oberbegriff für die abgeleiteten Klassen. Die vorhandenen Attribute und Methoden müssen nicht nochmal programmiert werden. Es können neue Attribute und Methoden programmiert werden.

![](./images/fahrzeug_vererbung_ueberblick.svg)

## Vorteile von Vererbung:

- geringere Anfälligkeit für Fehler (Attribute und Methoden werden nur einmal programmiert)
- übersichtliche logische Struktur von Programmen (Abbild der Realität)

## Umsetzung in Python

Betrachten wir zunächst unsere bisherige Klasse Fahrzeug:

```python
# Definition der Klasse Fahrzeug

class Fahrzeug:
    
    # Konstruktor
    def __init__(self, name, gewicht, leistung, farbe, geschwindigkeit):
        self.name = name
        self.gewicht = gewicht
        self.leistung = leistung
        self.farbe = farbe
        self.geschwindigkeit = geschwindigkeit
    
    # __str__
    def __str__(self):
        r = "Name: " + self.name + "\n" # "\n" Zeilenumbruch
        r = r + "Gewicht: " + str(self.gewicht) + " Tonnen\n"
        r = r + "Leistung: " + str(self.leistung) + " PS\n"
        r = r + "Farbe: " + self.farbe + "\n"
        r = r + "Geschwindigkeit: " + str(self.geschwindigkeit) + " km/h\n"
        return r
        
    # Methoden

    def geschwindigkeitAendern(self, wert):
        self.geschwindigkeit += wert
    
    def lackieren(self, farbwert):
        self.farbe = farbwert

```

### Definition von PKW

In derselben Datei kann man nun die Klasse `PKW` definieren. Dabei steht bei der Klassendefinition in Klammern die Elternklasse.

```python
class PKW(Fahrzeug):
```

### Konstruktor der Klasse PKW

Im Konstruktor übergibt man nun das zusätzliche Parameter `insassen` . Danach kann man den Konstruktor der Elternklasse Fahrzeug aufrufen. Zum Schluss legt man das Klassenattribut `self.insassen` an.

```python
	# Konstruktor
    def __init__(self, name, gewicht, leistung, farbe, geschwindigkeit, insassen):
        Fahrzeug.__init__(self, name, gewicht, leistung, farbe, geschwindigkeit)
        self.insassen = insassen
```

### `__str__` - Methode

Auch in der `__str__`- Methode kann man den Rückgabewert aus der `__str__`- Methode der Elternklasse Fahrzeug bilden. Danach hängt man die zusätzliche Eigenschaft noch an.

```python
    # __str__
    def __str__(self):
        r = Fahrzeug.__str__(self)
        r = r + "Insassen: " + str(self.insassen) + "\n"
        return r

```

### Weitere Methoden

Nun definiert man die weiteren Methoden.

```python
    # Methoden

    def einsteigen(self, anzahl):
        self.insassen += anzahl
    
    def aussteigen(self, anzahl):
        self.insassen -= anzahl
```

### Die Klasse LKW

In analoger Weise kann man nun die Klasse LKW definieren:

```python
class LKW(Fahrzeug):
    
    # Konstruktor
    def __init__(self, name, gewicht, leistung, farbe, geschwindigkeit, ladung):
        Fahrzeug.__init__(self, name, gewicht, leistung, farbe, geschwindigkeit)
        self.ladung = ladung
    
    # __str__
    def __str__(self):
        r = Fahrzeug.__str__(self)
        r = r + "Ladung: " + str(self.ladung) + " kg\n"
        return r

    # Methoden

    def beladen(self, menge):
        self.ladung += menge
    
    def entladen(self, menge):
        self.ladung -= menge

```

### Das vollständige Beispiel

Hier ist nochmal die vollständige Klassendefinition mit einem kleinen Beispielprogramm:

```python

# Definition der Klasse Fahrzeug

class Fahrzeug:
    
    # Konstruktor
    def __init__(self, name, gewicht, leistung, farbe, geschwindigkeit):
        self.name = name
        self.gewicht = gewicht
        self.leistung = leistung
        self.farbe = farbe
        self.geschwindigkeit = geschwindigkeit
    
    # __str__
    def __str__(self):
        r = "Name: " + self.name + "\n" # "\n" Zeilenumbruch
        r = r + "Gewicht: " + str(self.gewicht) + " Tonnen\n"
        r = r + "Leistung: " + str(self.leistung) + " PS\n"
        r = r + "Farbe: " + self.farbe + "\n"
        r = r + "Geschwindigkeit: " + str(self.geschwindigkeit) + " km/h\n"
        return r
        
    # Methoden

    def geschwindigkeitAendern(self, wert):
        self.geschwindigkeit += wert
    
    def lackieren(self, farbwert):
        self.farbe = farbwert


class PKW(Fahrzeug):
    
    # Konstruktor
    def __init__(self, name, gewicht, leistung, farbe, geschwindigkeit, insassen):
        Fahrzeug.__init__(self, name, gewicht, leistung, farbe, geschwindigkeit)
        self.insassen = insassen
    
    # __str__
    def __str__(self):
        r = Fahrzeug.__str__(self)
        r = r + "Insassen: " + str(self.insassen) + "\n"
        return r

    # Methoden

    def einsteigen(self, anzahl):
        self.insassen += anzahl
    
    def aussteigen(self, anzahl):
        self.insassen -= anzahl

class LKW(Fahrzeug):
    
    # Konstruktor
    def __init__(self, name, gewicht, leistung, farbe, geschwindigkeit, ladung):
        Fahrzeug.__init__(self, name, gewicht, leistung, farbe, geschwindigkeit)
        self.ladung = ladung
    
    # __str__
    def __str__(self):
        r = Fahrzeug.__str__(self)
        r = r + "Ladung: " + str(self.ladung) + " kg\n"
        return r

    # Methoden

    def beladen(self, menge):
        self.ladung += menge
    
    def entladen(self, menge):
        self.ladung -= menge

    
######################################
# Hauptprogramm
######################################

bumblebee = PKW("Bumblebee (Chevrolet Camaro)", 1.7, 430, "schwarz-gelb", 0, 0)
optimus = LKW("Optimus Prime (Peterbilt 379 Semi Truck)", 9.1, 565, "orange-blau", 0, 7000)
print()
print(bumblebee)
print()
print(optimus)

bumblebee.einsteigen(3)
bumblebee.geschwindigkeitAendern(338)
optimus.entladen(3000)
optimus.geschwindigkeitAendern(30)

print()
print(bumblebee)
print()
print(optimus)


```
@Pyodide.eval