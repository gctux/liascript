<!-- 
version:  0.0.1
language: de
narrator: Deutsch Female
persistent: true
author:  Lutz Herrmann

edit: true

tags: GK Informatik, Programmieren in Python

comment: Präsentation zum Thema Objekte und Klassen in Python im GK Informatik.

link:     https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.css

script:   https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.js

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md
-->

# 2.4.2 Objekte und Klassen in Python


## Definition einer Klasse, Attribute und Methoden

**Klassendiagramm**

![](./images/fahrzeug.svg)



```python
# Definition der Klasse Fahrzeug

class Fahrzeug:

    # Attribute
    name = ""
    gewicht = 0.0
    leistung = 0
    farbe = ""
    geschwindigkeit = 0
    
    # Methoden
    def geschwindigkeitAendern(self, wert):
        self.geschwindigkeit += wert
        
    def lackieren(self, farbwert):
        self.farbe = farbwert
    
    def ausgabe(self):
        print("Name: ", self.name)
        print("Gewicht: ", self.gewicht,"Tommen")
        print("Leistung: ", self.leistung, "PS")
        print("Geschwindigkeit: ", self.geschwindigkeit, "km/h")

######################################
# Hauptprogramm
######################################

# Objekte der Klasse Fahrzeug erzeugen
bumblebee = Fahrzeug()
optimus = Fahrzeug()

# Die Eigenschaften eines Objekts ausgeben
bumblebee.ausgabe()

# Die Eigenschaften eines Objekts ändern
bumblebee.name = "Bumblebee (Chevrolet Camaro)"
bumblebee.gewicht = 1.7
bumblebee.leistung = 430
bumblebee.farbe = "scchwarz-gelb"
bumblebee.geschwindigkeit = 200

# Die Eigenschaften des Objekts werden nochmal ausgegeben
print()
bumblebee.ausgabe()

# Die Methode beschleunigen() wird aufgerufen und das Objekt wird nochmal ausgegeben
bumblebee.geschwindigkeitAendern(118)
print()
bumblebee.ausgabe()

```
@Pyodide.eval


## Der Konstruktor einer Klasse - `__init__()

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
    
    # Methoden
    def geschwindigkeitAendern(self, wert):
        self.geschwindigkeit += wert
        
    def lackieren(self, farbwert):
        self.farbe = farbwert
    
    def ausgabe(self):
        print("Name: ", self.name)
        print("Gewicht: ", self.gewicht,"Tommen")
        print("Leistung: ", self.leistung, "PS")
        print("Geschwindigkeit: ", self.geschwindigkeit, "km/h")
    
######################################
# Hauptprogramm
######################################

bumblebee = Fahrzeug("Bumblebee (Chevrolet Camaro)", 1.7, 430, "schwarz-gelb", 200)
optimus = Fahrzeug("Optimus Prime ((Peterbilt 379 Semi Truck))", 9.1, 565, "orange-blau", 85)
print()

bumblebee.ausgabe()

print()

optimus.ausgabe()

print()

bumblebee.geschwindigkeitAendern(118)
bumblebee.ausgabe()

```
@Pyodide.eval


## Die Methode `__str__()`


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
    
    
######################################
# Hauptprogramm
######################################

bumblebee = Fahrzeug("Bumblebee (Chevrolet Camaro)", 1.7, 430, "schwarz-gelb", 200)
optimus = Fahrzeug("Optimus Prime (Peterbilt 379 Semi Truck)", 9.1, 565, "orange-blau", 85)
print()

print(bumblebee)

print()

print(optimus)

print()

bumblebee.geschwindigkeitAendern(118)
print(bumblebee)

```
@Pyodide.eval


## Assoziation zwischen Klassen


**Darstellung im UML-Diagramm**

![](./images/fahrzeug_person.svg)

**Umsetzung in Python**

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

# Definition der Klasse Person

class Person:
    
    # Konstruktor
    def __init__(self, name, geburtsdatum, fahrerlaubnis):
        self.name = name
        self.geburtsdatum = geburtsdatum
        self.fahrerlaubnis = fahrerlaubnis
        
    # __str__
    def __str__(self):
        r = "Name: " + self.name + "\n" # "\n" Zeilenumbruch
        r = r + "Geburtsdatum: " + str(self.geburtsdatum) + "\n"
        r = r + "Fahrerlaubnis: " + str(self.fahrerlaubnis) + "\n"
        return r
    
    # Methoden
    def fahren(self,fahrzeug, wert):
        fahrzeug.geschwindigkeitAendern(wert)
    
######################################
# Hauptprogramm
######################################

bumblebee = Fahrzeug("Bumblebee (Chevrolet Camaro)", 1.7, 430, "schwarz-gelb", 0)
sam = Person("Sam Witwicky", "1986-06-11", True)
print()
print(bumblebee)
print()
print(sam)
print()
sam.fahren(bumblebee, 300)
print(bumblebee)
```
@Pyodide.eval