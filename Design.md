# Vorwort
Folgender Design basiert auf der Vorgegeben Architektur:

![](https://github.com/reikla/traffic-simulation/blob/master/doc/img/Architektur_V3.png)

Die Beschreibung erfolgt in mindestens zwei Schritten

1. Bildliche Darstellung des Klassendiagramms jeweiliger Komponente.
2. Schnittstellenbeschreibung (Die Frage ist, machen wir die Schnittstellenbeschreibung auf der Komponenteneben, wie z.B. Simulation.Engine / Simulation.WebService usw., oder auf eine Ebene höher, wie z.b. Simulation / TrafficLightControl usw.

=======================

=======IN ARBEIT=========

=======================

3. Je nach Bedarf, weitere Beschreibungen relevanten Zusammenhängen zwischen einzelnen Komponenten oder innerhalb der gleichen Komponente.

# Logging - NLog
=======================

=======IN ARBEIT=========

=======================
# Simulation

## Engine

1. Klassendiagramm SimulationEngine:

Variante 1:
![](https://github.com/reikla/traffic-simulation/blob/master/doc/img/ClassDiagramSimulationEnginde.png)

Variante 2:
![](https://github.com/reikla/traffic-simulation/blob/master/doc/img/ClassDiagramSimulationEnginde_2.png)

2. Schnittstellenbeschreibung (erst die globale Frage,siehe Vorwort, beantworten):

=======================

=======IN ARBEIT=========

=======================
## Contracts
=======================

=======IN ARBEIT=========

=======================

## Environment
=======================

=======IN ARBEIT=========

=======================
## Settings
=======================

=======IN ARBEIT=========

=======================
## Simulation Objects
=======================

=======IN ARBEIT=========

=======================
## Tests
=======================

=======IN ARBEIT=========

=======================

# Traffc Light Control
=======================

=======IN ARBEIT=========

=======================
## Contracts
=======================

=======IN ARBEIT=========

=======================
## Engine
=======================

=======IN ARBEIT=========

=======================
## Tests
=======================

=======IN ARBEIT=========

=======================
## UI
=======================

=======IN ARBEIT=========

=======================

# User Interface UI
=======================

=======IN ARBEIT=========

=======================
## Application
=======================

=======IN ARBEIT=========

=======================
## Contracts
=======================

=======IN ARBEIT=========

=======================
## Tests
=======================

=======IN ARBEIT=========

=======================
## View Model
=======================

=======IN ARBEIT=========

=======================
# WCF Demo
=======================

=======IN ARBEIT=========

=======================




# BESPRECHUNGSNOTIZEN 

Allgemein
----------------

**Was muss da sein?**

Straße soll da sein

Straße ist eine "Kante"

"Kante" bekommen eine Länge x  

Kreuzung soll da sein

Kreuzung ist ein "Knoten"

"Knoten" müssen Koordinaten haben

Auto soll fahren

Auto hat Start "Quelle" und Ziel "Senke" (Route). 

Start kann auch gleichzeitig ein Ziel sein 

Start und Ziel sind definitiv die Endpunkte vom Bildschirm

**Engine**


was soll das Ding könne?!

- Thema Tick 
    - fix in der Engine einprogrammiert
    - s

**Enviroment**

- Heimat aller Strassen Kreuzungen

- Hat fertige Objekte, die instansiert sind 

- Einfügen Basisklassen im Enviroment

Includiert:

- Knoten und Kanten
- 
    

**GUI**

- Viewe Model
    - sdf

- Simulation
    - sdf


**Setting**
----------------

Beschreibung:

- Settin ist dumm

- darf/soll nichts können, außer object - Beschreibung

-  

Statisch

- z.b. default beim "Start"
- 

--> die Statischen Werten dürfen nicht nicht von den UI werten mipuliert werden

Dynamisch

- sdf
- sdf

