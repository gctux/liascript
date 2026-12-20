<!-- 
version:  0.0.1
language: de
narrator: Deutsch Female
persistent: true
author:  Lutz Herrmann

edit: true

tags: GK Informatik, Algorithmen in Python

comment: Aufgaben zum Thema Vererbung in Python im GK Informatik.

link:     https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.css

script:   https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.js

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md
-->

# 2.4.3 Vererbung - Lösungen

In Computerrollenspielen gibt es **Spielfiguren**, die in der **Arena** miteinander agieren können.

Alle Spielfiguren haben bestimmte gemeinsame Eigenschaften und Fähigkeiten. Einige Spielfiguren haben zusätzlich besondere Fähigkeiten.

Ihre Aufgabe ist es, die Klassen zunächst in einem **grafischen Klasseneditor** zu modellieren, daraus ein **Quelltext-Gerüst** erzeugen zu lassen und anschließend das Programm in Python fertigzustellen.

## Aufgabe 1

Erstellen Sie mit dem grafischen Klasseneditor die folgenden Klassen:

**Klasse Spielfigur**

Die Klasse `Spielfigur` ist die **Elternklasse**.

Attribute:
- `name`
- `lebenspunkte`

Methoden:
- `__init__(name, lebenspunkte)`
- `angreifen(ziel)`
- `schaden_erhalten(schaden)`
- `status()`


**Klasse Krieger**

Die Klasse `Krieger` ist eine **Kindklasse** von `Spielfigur`. 
Sie erbt also alle Attribute und Methoden von `Spielfigur`.

Zusätzlich besitzt sie folgende Methode:

- `starker_angriff(ziel)`


**Klasse Magier**

Die Klasse `Magier` ist ebenfalls eine **Kindklasse** von `Spielfigur`.
Sie erbt also alle Attribute und Methoden von `Spielfigur`.

Zusätzlich besitzt sie folgende Methode:

- `heilen(ziel)`


**Klasse Arena**

Die Klasse `Arena` verwaltet mehrere Spielfiguren.
Sie besitzt folgendes Attribut:

- `figuren`

Sie besitzt folgende Methoden:

- `__init__()`
- `figur_hinzufuegen(figur)`
- `alle_anzeigen()`

**Beziehungen zwischen den Klassen**

- `Krieger` erbt von `Spielfigur`
- `Magier` erbt von `Spielfigur`
- `Arena` enthält mehrere Objekte vom Typ `Spielfigur`


Klassendiagramm:<details>
<summary>Antwort anzeigen</summary>
![](./images/rollenspiel.svg)
</details>


Erstellen Sie das Quelltextgerüst mit Hilfe des Klasseneditors in der Datei rollenspiel.py!

[[!]]
<script>
  true;
</script>
****************************************
```python
class Spielfigur:
    def __init__(self, name: str, lebenspunkte: int):
        self.name: str = name
        self.lebenspunkte: int = lebenspunkte

    def angreifen(self, ziel: "Spielfigur") -> None:
        # Implementierung ergänzen
        pass

    def schaden_erhalten(self, schaden: int) -> None:
        # Implementierung ergänzen
        pass

    def status(self) -> None:
        # Implementierung ergänzen
        pass


class Krieger(Spielfigur):
    def __init__(self, name: str, lebenspunkte: int):
        super().__init__(name, lebenspunkte)

    def starker_angriff(self, ziel: "Spielfigur") -> None:
        # Implementierung ergänzen
        pass


class Magier(Spielfigur):
    def __init__(self, name: str, lebenspunkte: int):
        super().__init__(name, lebenspunkte)

    def heilen(self, ziel: "Spielfigur") -> None:
        # Implementierung ergänzen
        pass


class Arena:
    def __init__(self):
        self.figuren: "list[figur]" = None

    def figur_hinzufügen(self, figur: "Spielfigur") -> None:
        # Implementierung ergänzen
        pass

    def alle_anzeigen(self) -> None:
        # Implementierung ergänzen
        pass


```
****************************************


## Aufgabe 2

Programmieren Sie die Methoden entsprechend den folgenden Vorgaben:

**Anforderungen an Spielfigur**

In der Methode `__init__` sollen gespeichert werden:
- der Name der Spielfigur
- die Lebenspunkte der Spielfigur

Die Methode `angreifen(ziel)` soll:
- ausgeben, wer wen angreift
- beim Ziel `5` Lebenspunkte Schaden verursachen

Die Methode `schaden_erhalten(schaden)` soll:
- die Lebenspunkte um den Schaden verringern
- verhindern, dass die Lebenspunkte kleiner als `0` werden
- ausgeben, wie viel Schaden die Figur erhalten hat

Die Methode `status()` soll:
- den Namen der Figur anzeigen
- die aktuellen Lebenspunkte anzeigen

**Anforderungen an Krieger**

Die Methode `starker_angriff(ziel)` soll:
- ausgeben, dass ein starker Angriff durchgeführt wird
- beim Ziel `10` Lebenspunkte Schaden verursachen

**Anforderungen an Magier**

Die Methode `heilen(ziel)` soll:
- ausgeben, wer wen heilt
- die Lebenspunkte des Ziels um `6` erhöhen

**Anforderungen an Arena**

In der Methode `__init__` soll:
- eine leere Liste `figuren` erstellt werden

Die Methode `figur_hinzufuegen(figur)` soll:
- die übergebene Figur zur Liste `figuren` hinzufügen
- ausgeben, dass die Figur zur Arena hinzugefügt wurde

Die Methode `alle_anzeigen()` soll:
- alle Figuren in der Arena durchlaufen
- für jede Figur die Methode `status()` aufrufen

[[!]]
<script>
  true;
</script>
****************************************
```python
class Spielfigur:
    def __init__(self, name: str, lebenspunkte: int):
        self.name: str = name
        self.lebenspunkte: int = lebenspunkte

    def angreifen(self, ziel):
        print(self.name, "greift", ziel.name, "an.")
        ziel.schaden_erhalten(5)

    def schaden_erhalten(self, schaden):
        self.lebenspunkte = self.lebenspunkte - schaden
        if self.lebenspunkte < 0:
            self.lebenspunkte = 0
        print(self.name,"erhält",schaden,"Schaden.")

    def status(self):
        print(self.name,"hat",self.lebenspunkte,"Lebenspunkte.")


class Krieger(Spielfigur):
    
    # Methode ist nicht unbedingt nötig
    def __init__(self, name: str, lebenspunkte: int):
        # auch möglich Spielfigur.__init__(name, lebenspunkte)
        super().__init__(name, lebenspunkte)

    def starker_angriff(self, ziel):
        print(self.name,"führt einen starken Angriff gegen",ziel.name,"aus.")
        ziel.schaden_erhalten(10)


class Magier(Spielfigur):
    
    # Methode ist nicht unbedingt nötig
    def __init__(self, name: str, lebenspunkte: int):
        # auch möglich Spielfigur.__init__(name, lebenspunkte)
        super().__init__(name, lebenspunkte)

    def heilen(self, ziel):
        print(self.name,"heilt",ziel.name,".")
        ziel.lebenspunkte = ziel.lebenspunkte + 6


class Arena:
    def __init__(self):
        self.figuren = []

    def figur_hinzufügen(self, figur):
        self.figuren.append(figur)
        print(figur.name,"wurde zur Arena hinzugefügt.")

    def alle_anzeigen(self):
        print("\nFiguren in der Arena:")
        for figur in self.figuren:
            figur.status()


```
****************************************

## Aufgabe 3

Schreiben Sie ein Testprogramm.

Das Testprogramm soll:

- eine Arena erstellen
- einen Krieger mit dem Namen `"Aron"` und `30` Lebenspunkten erstellen
- einen Magier mit dem Namen `"Mira"` und `20` Lebenspunkten erstellen
- beide Figuren zur Arena hinzufügen
- den Status aller Figuren anzeigen
- den Krieger den Magier angreifen lassen
- den Magier sich selbst heilen lassen
- den Krieger einen starken Angriff auf den Magier ausführen lassen
- den Magier den Krieger heilen lassen
- am Ende erneut den Status aller Figuren anzeigen

[[!]]
<script>
  true;
</script>
****************************************
```python
# Testprogramm
arena = Arena()

krieger = Krieger("Aron", 30)
magier = Magier("Mira", 20)

arena.figur_hinzufuegen(krieger)
arena.figur_hinzufuegen(magier)

arena.alle_anzeigen()

krieger.angreifen(magier)
magier.heilen(magier)
krieger.starker_angriff(magier)
magier.heilen(krieger)

arena.alle_anzeigen()
```
****************************************

**Vollständiges Programm:**

[[!]]
<script>
  true;
</script>
****************************************
```python
class Spielfigur:
    def __init__(self, name: str, lebenspunkte: int):
        self.name: str = name
        self.lebenspunkte: int = lebenspunkte

    def angreifen(self, ziel):
        print(self.name, "greift", ziel.name, "an.")
        ziel.schaden_erhalten(5)

    def schaden_erhalten(self, schaden):
        self.lebenspunkte = self.lebenspunkte - schaden
        if self.lebenspunkte < 0:
            self.lebenspunkte = 0
        print(self.name,"erhält",schaden,"Schaden.")

    def status(self):
        print(self.name,"hat",self.lebenspunkte,"Lebenspunkte.")


class Krieger(Spielfigur):
    
    # Methode ist nicht unbedingt nötig
    def __init__(self, name: str, lebenspunkte: int):
        # auch möglich Spielfigur.__init__(name, lebenspunkte)
        super().__init__(name, lebenspunkte)

    def starker_angriff(self, ziel):
        print(self.name,"führt einen starken Angriff gegen",ziel.name,"aus.")
        ziel.schaden_erhalten(10)


class Magier(Spielfigur):
    
    # Methode ist nicht unbedingt nötig
    def __init__(self, name: str, lebenspunkte: int):
        # auch möglich Spielfigur.__init__(name, lebenspunkte)
        super().__init__(name, lebenspunkte)

    def heilen(self, ziel):
        print(self.name,"heilt",ziel.name,".")
        ziel.lebenspunkte = ziel.lebenspunkte + 6


class Arena:
    def __init__(self):
        self.figuren = []

    def figur_hinzufuegen(self, figur):
        self.figuren.append(figur)
        print(figur.name,"wurde zur Arena hinzugefügt.")

    def alle_anzeigen(self):
        print("\nFiguren in der Arena:")
        for figur in self.figuren:
            figur.status()

# Testprogramm
arena = Arena()

krieger = Krieger("Aron", 30)
magier = Magier("Mira", 20)

arena.figur_hinzufuegen(krieger)
arena.figur_hinzufuegen(magier)

arena.alle_anzeigen()

krieger.angreifen(magier)
magier.heilen(magier)
krieger.starker_angriff(magier)
magier.heilen(krieger)

arena.alle_anzeigen()
```
@Pyodide.eval
****************************************