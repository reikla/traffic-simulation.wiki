# Architektur Review Gruppe mit 5 Teilnehmern:
* Bernhofer Walter
* Eder Thomas
* Schöninger David
* Unterrainer Maximilian
* Ziegler Markus

Die Review basiert auf szenariobasierte Evaluierungsmethode SAAM „software architecture analysis method“. Diese Methode wurde ein mal in den Vorlesungen und weiteres mal als Quelle aus den vorgegeben Links im Labor vorgestellt.


Ziel der Softwarearchitekturbewertung mittels [SAAM](https://de.wikipedia.org/wiki/SAAM)  ist es, eine Softwarearchitektur auf ein oder mehrere bestimmte Qualitätsmerkmale hin zu untersuchen.

## 1: Beschreibung der Architektur

![](https://github.com/reikla/traffic-simulation/blob/master/doc/img/architktur_review.PNG)

Das System besteht aus 5 Einzelnen Komponenten, die bereits in der Abbildung deutlich erklärt werden. Die Verbindungen unter den Komponenten sind eingezeichnet und man kann den Datenfluß bzw. die Interaktion erkennen und verstehen.



## 2: Szenarien inkl. Klassifikation und Priorisierung

Die Szenarien dienen zur Beschreibung der Tätigkeiten, die das System momentan unterstützen muss oder eventuell in Zukunft unterstützen soll und werden in zwei Kategorien eingeteilt:

* Direkte Szenarien, d.h. Szenarien, die mit der vorhandenen Architektur ohne Änderungen ausgeführt werden können
* Indirekte Szenarien (Changecases oder Growthcases), d.h. Szenarien, zu deren Ausführung Änderungen an der Architektur vorgenommen werden müssen.

1. Die Simulation soll LKW's und PKW's berücksichtigen
2. Es muss ein Zusammenhängendes Straßennetz bestehen
3. Es gibt geregelte und ungeregelte Kreuzungen
4. Auf den Straßen gibt es Ampeln
5. Verhalten der Lichtsteueranlage muss parametrisierbar sein. Regelung erfolgt über eigenen Prozess.
6. Anzahl der über Einfahrtsstraßen in das System zufahrenden Fahrzeuge regelbar.
7. Grafische Darstellung und einfache Benutzerschnittstelle.
8. Konfiguration-GUI nicht unbedingt notwendig.
9. Die Simulationen sollen nun untereinander vernetzt werden. Das heißt, dass Fahrzeuge bei einer Straße einer Simulation ausfahren und dann in der anderen Simulation über eine Straße wieder einfahren können.
10. ES muss es möglich sein, beliebige Hindernisse auf der Straße ein-/ausschaltbar zu machen; z.B. per Mausklick defekte Autos bzw. Baustellen zu positionieren/definieren. Ein Umfahren der Hindernisse mit eigens dafür definierten Straßen ist nicht erlaubt.
## 3: Einzelne Bewertung der Szenarien

## 4: Untersuchung von Szenariointeraktionen

## 5: Gesamtbewertung
