Die organisatorischen Gliederungen deutscher Universitäten unterscheideten sich nicht nur untereinander, sondern auch wesentlich von amerikanischen Universitäten, weswegen es nötig ist zum einen neue Klassen einzuführen zum anderen die Inkompatibilität der amerikanischen Strukturklassen zu erläutern.

## Ausgangspunkt Core-Ontologie

In der Core-Ontologie stehen folgende Klassen zur Verfügung:

* _University_ 
* _Division_
* _College_, _School_
* _Department_ -> _Academic Department_
* _Institute_
* _Center_

### Diskussion und Analyse

**Allgemeines**

* Es scheint kein etabliertes Datenmodell für Universitätsstrukturen zu geben, weswegen in VIVO der eigene Namespace verwendet wird, um Einrichtungen und Organisationsstrukturen der Universität zu beschreiben. VIVO beschreibt in erster Linie amerikanische Universitäten.
* Die oben genannten Klassen sind Unterklassen von foaf:Organization.

**Fakultät vs. faculty**

* In VIVO wird _faculty_ als _Lehrkörper_, _Lehrerschaft_ o.ä. verstanden. Deswegen gibt es keine eigene Klasse _Faculty of Law_ im Sinne einer Juristischen Fakultät.
* Zum Verständnis von "Fakultät" im englisch-amerikanischen Unisystem siehe auch: https://en.wikipedia.org/wiki/Faculty_%28division%29
* Am ehesten entspräche einer Fakultät ein _College_; ebenso kann _School_ kann auf einer Ebene mit _College_ verwendet werden. Diese beiden Begriffe sind jedoch für eine deutsche Entsprechung irreführend.
* _Academic Department_ ist eine Untereinheit von _College_. Es entspricht also einer Fächergruppierung unterhalb der Fakultät, z.B. _Lehrstühle für das Zivilrecht_, vgl. http://vivo.cornell.edu/display/individual21089

**Struktureinrichtungen allgemeiner Bedeutung**

* _Division_ und _Department_ werden sehr allgemein definiert und von Uni zu Uni austauschbar verwendet.
* Das _Institute_ ist sehr allgemein gemeint. Kann eine Untereinheit einer Fakultät, z.B. als Zusammenschluss mehrerer Lehrstühle sein, aber auch als eigenständige Einrichtung verwendet werden. 
* Ein _Center_ ist - wie _Institute_ - sehr weit gefasst.
* Lehrstühle als Organisationseinheit gibt es im amerikanischen System nicht.

## Neue Vivo-de-Klassen

Folgende Klassen sind notwendig:

* Fakultät
* Lehrstuhl
* [[Zentrale Einrichtung]]
* [[Einrichtungen mit spezifischer Aufgabe]]