<!-- 
version:  0.0.1
language: de
narrator: Deutsch Female
persistent: true
author:  Lutz Herrmann

edit: true

tags: GK Informatik, Algorithmen in Python

comment: Aufgaben zum Thema Objekte und Klassen in Python im GK Informatik.

link:     https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.css

script:   https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.js

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md
-->

# 2.4.2 Klassen und Objekte in Python - Lösungen

## Aufgabe 1

Ein Hund besitzt verschiedene Eigenschaften, die seinen Zustand beschreiben, und er kann bestimmte Handlungen ausführen. Jeder Hund hat einen Namen und ein bestimmtes Alter. Außerdem kann er hungrig sein und manchmal auch krank. Zu den typischen Verhaltensweisen eines gehören, dass er bellen kann, wenn er aufgeregt ist und dass er frisst, wenn er Hunger hat.  Viele Hunde fangen gern Gegenstände wie Bälle oder Stöckchen und sind danach hungrig.

UML-Diagramm für eine Klasse Hund:

![](./images/hund.svg)

a) Implementieren Sie die Klasse Hund in Python (hund.py) und füllen Sie die Methoden mit sinnvollem Inhalt:
- Wenn der Hund gesund ist bellt er laut, ansonsten leise.
- Wenn der Hund frisst, ist er danach nicht mehr hungrig, ansonsten frisst er nicht.
- Die Methode `istKrank()` gibt zurück, ob der Hund krank ist (True) oder nicht krank ist (False) zurück.
- Wenn der Hund einen Gegenstand gefangen hat ist er danach hungrig.
- Die Methode `__str__()` gibt die Eigenschaften des Hundes aus.

b) Erzeugen Sie einen Hund "Mephisto", der gesund hungrig und zwei Jahre alt ist! Geben Sie die Eigenschaften von Mephiso aus!

c) Mephisto soll jetzt der Reihe nach folgendes ausführen:
- bellen
- fressen
- fressen
- einen "Tennisball" fangen
- fressen
- krank werden
- gesund werden

(Hinweis: Für die Lösung der Aufgabe gibt es mehrere Möglichkeiten.)

[[!]]
<script>
  true;
</script>
****************************************
```python
class Hund:
    
    def __init__(self, name, alter, krank, hungrig):
        self.name = name
        self.alter = alter
        self.krank = krank
        self.hungrig = hungrig
        
    def bellt(self):
        if self.krank:
            print(self.name,"bellt leise.")
        else:
            print(self.name,"bellt laut.")
            
    def frisst(self):
        if self.hungrig:
            print(self.name,"frisst jetzt und ist satt.")
            self.hungrig = False
        else:
            print(self.name,"ist nicht hungrig.")
            
    def istKrank(self):
        return self.krank
    
    def fangen(self, gegenstand):
        print(self.name,"bellt laut.",gegenstand,"!")
        self.hungrig = True
        
    def wirdKrank(self):
        self.krank = True
        print(self.name,"wurde krank.")
        
    def wirdGesund(self):
        self.krank = False
        print(self.name,"wurde gesund.")
    
    def __str__(self):
        r = "Name: " + self.name + "\n" # "\n" Zeilenumbruch
        r = r + "Alter: " + str(self.alter) + "\n"
        if self.istKrank():
            r += (self.name + " ist krank.\n")
        else:
            r += (self.name + " ist gesund.\n")
        if self.hungrig:
            r += (self.name + " ist hungrig.\n")
        else:
            r += (self.name + " ist satt.\n")
        return r
    
        
        
hund1 = Hund("Mephisto",2,False,True)
print(hund1)
hund1.bellt()
hund1.frisst()
hund1.frisst()
hund1.fangen("Tennisball")
hund1.frisst()
hund1.frisst()
hund1.wirdKrank()
hund1.wirdGesund()
```
@Pyodide.eval
****************************************




## Aufgabe 2

Da Hunde leider offensichtlich krank werden können, muss es Tierarzt geben, die diese behandeln können. In dem Modell, das für die folgenden Aufgaben verwendet wird, hat der Tierarzt einen Namen und kann entweder im Urlaub sein oder eben nicht. Der Tierarzt kann mit einer Untersuchung feststellen, ob der Hund krank ist und kann mit einer Behandlung den Gesundheitszustand des Hundes positiv beeinflussen. Außerdem kann der Tierarzt in den Urlaub fahren und zurück kommen.

![](./images/hund_tierarzt.svg)



a) Speichere hund.py unter den namen hund_tierarzrt.py. Lege eine Klasse Tierarzt an und fülle die Methoden mit sinnvollem Inhalt:
- In der `__init__` - Methode werden die Klassenattribute festgelegt. Bei Übergabe eines Parameters soll der Tierarzt nicht im Urlaub sein. (Vorbelegung von `imUrlaub` mit False) 
- `inDenUrlaub()` setzt das Klassenattribut `imUrlaub` auf `True` und gibt aus das der Tierarzt im Urlaub ist.
- `zurueck()` setzt das Klassenattribut `imUrlaub` auf `False` und gibt aus das der Tierarzt aus dem Urlaub zurück ist.
- In der Methode `untersucht()` soll zunächst getestet werden, ob der Tierarzt im Urlaub ist. Wenn ja, soll dies ausgegeben werden. Anderenfalls stellt der Tierarzt an Hand des Klassenmethode `istKrank()`der Hundeklasse fest, dass der Hund Krank bzw. nicht krank ist.
- In der Methode `wirdBehandelt()` soll zunächst getestet werden, ob der Tierarzt im Urlaub ist. Wenn ja, soll dies ausgegeben werden. Anderenfalls wird die Methode `wirdGesund()`der Hundeklasse aufgerufen.
- Zum Schluss wird noch in der Methode `untersucht()` für den Fall, dass der Hund krank ist, die Methode wird behandelt aufgerufen.
- Die Methode `__str__()` gibt die Eigenschaften des Tierarztes aus.

b) Löschen Sie das alte Hauptprogramm aus der Datei hund.py und programmieren sie das folgende Szenario:
- Der Tierarzt "Dr. Dolittle", der nicht im Urlaub ist, wird erzeugt und seine Eigenschaften werden ausgegeben.
- Der dreijährige Hund "Jip", der gesund und satt ist, wird erzeugt und ausgegeben.
- Jip fängt einen Ball.
- Jip frisst.
- Das Essen war nicht gut und Jip wird krank.
- Dr. Dolittle untersucht und behandelt Jip.
- Jip fängt ein Stöckchen.
- Dr. Dolittle fährt in den Urlaub.
- Geben Sie jetzt die Eigenschaften von Jip und Dr. Dolittle aus!


[[!]]
<script>
  true;
</script>
****************************************
```python
class Hund:
    
    def __init__(self, name, alter, krank, hungrig):
        self.name = name
        self.alter = alter
        self.krank = krank
        self.hungrig = hungrig
        
    def bellt(self):
        if self.krank:
            print(self.name,"bellt leise.")
        else:
            print(self.name,"bellt laut.")
            
    def frisst(self):
        if self.hungrig:
            print(self.name,"frisst jetzt und ist satt.")
            self.hungrig = False
        else:
            print(self.name,"ist nicht hungrig.")
            
    def istKrank(self):
        return self.krank
    
    def fangen(self, gegenstand):
        print(self.name,"bellt laut.",gegenstand,"!")
        self.hungrig = True
        
    def wirdKrank(self):
        self.krank = True
        print(self.name,"wurde krank.")
        
    def wirdGesund(self):
        self.krank = False
        print(self.name,"wurde gesund.")
        
    def __str__(self):
        r = "Name: " + self.name + "\n" # "\n" Zeilenumbruch
        r = r + "Alter: " + str(self.alter) + "\n"
        if self.istKrank():
            r += (self.name + " ist krank.\n")
        else:
            r += (self.name + " ist gesund.\n")
        if self.hungrig:
            r += (self.name + " ist hungrig.\n")
        else:
            r += (self.name + " ist satt.\n")
        return r
        
        
class Tierarzt:
    
    def __init__(self, name, imUrlaub = False):
        self.name = name
        self.imUrlaub = imUrlaub
        
    def inDenUrlaub(self):
        self.Urlaub = True
        print(self.name, "ist jetzt im Urlaub.")
        
    def zurueck(self):
        self.Urlaub = False
        print(self.name, "ist jetzt aus dem Urlaub zurück.")
        
    def untersucht(self, hund):
        if self.imUrlaub:
            print(self.name,"ist im Urlaub.")
        else:
            if hund.istKrank():
                print(hund.name,"ist krank.")
            else:
                print(hund.name,"ist krank.")                
                
    def behandelt(self, hund):
        if self.imUrlaub:
            print(self.name,"ist im Urlaub.")
        else:
            self.untersucht(hund)
                  
    def __str__(self):
        r = "Name: " + self.name + "\n" # "\n" Zeilenumbruch
        if self.imUrlaub:
            r += (self.name + " ist im Urlaub.\n")
        else:
            r += (self.name + " ist zu Hause.\n")
        return r 
            
dolittle = Tierarzt("Dr. Dolittle")
print(dolittle)

jip = Hund("Jip", 3, False, False)
print(jip)

jip.fangen("Ball")
jip.frisst()
jip.wirdKrank()
dolittle.untersucht(jip)
dolittle.behandelt(jip)
jip.fangen("Stöckchen")

        
print(jip)
print(dolittle)
```
@Pyodide.eval
****************************************
