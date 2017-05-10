# Datum und Uhrzeit
09.05.2017, Beginn: 14.00 Uhr, Ende: 14.30 Uhr
# Teilnehmer
Christian Hauschke - CH; Anna Kasprzik - AK; Stefan Wolff - SW; Tatiana Walther - TW
# Agenda
## Bericht von dem VIVO Ontology Improvement 
(https://wiki.duraspace.org/display/VIVO/Ontology+Improvement+Task+Force )  - CH
## Überführung der Fächerklassifikationen von Destatis ins RDF-Format für die Anwendung in VIVO - CH
Die Fächerklassifikation von Destatis wurde bis jetzt noch nicht ins RDF konvertiert, da es keine klare Äußerung seitens des Statistischen Bundesamts zur Nutzung der Fächerklassifikation gegeben hat. Die Zuständigen verweisen auf das Copyright Vermerk auf der Webseite. Die Frage wird an die TIB-Justiziare weitergegeben.
## COAR-URIs für die Zugriffsrechte nach KDSF - TW
Nach KDSF sollte die Abbildung der Zugriffsrechte bei den Publikationen entlang der OpenAire-Guidelines erfolgen. Die OpenAire-Guidelines verweisen wiederum auf die Nutzung der Konzepte aus dem  info:eu-repo-Access-Terms vocabulary. Die Pflege von dem Vokabular wie auch von anderen ehemaligen info:eu-repo-Vokabularen wurde vor Kurzem vom COAR ([Confederation of Open Access Repositories](https://www.coar-repositories.org/)) übernommen. Die vier Zugriffs-Modi enrhielten URIs, mit denen sie auch in VIVO benutzt werden können. Der Access Mode "Closed Access" wurde zu "Metadata only access" modifiziert. Die Access-Konzepte wurden entsprechend in die KDSF-VIVO-Extension übernommen.    
## vivo:Grant vs. obo:ResearchProject - TW
Die Entscheidung für die Abbildung der Drittmittel- und eigen-finanzierten Forschungsprojekte im VIVO mittels obo:ResearchProject stieß auf Einwände ([Auflistung der Pro und Contra für vivo:Grant und obo:ResearchProject in Etherpad zum 3. Ontoloie Call](https://etherpad.net/p/VIVO-DE-Ontologie-3)) in der deutschen VIVO-Community. Da es bei dem Call die "Für-Grant-Vertreter" nicht anwesend waren, muss die Diskussion auf den nächsten Ontologie Call vertagt werden. 
Für die Anwesenden ist die Diskrepanz zwischen der Übersetzung und Definition der Klasse vivo:Grant einerseits und der Properties, die eher ein Projekt beschreiben sollen, unklar. CH nimmt Kontakt mit Mary-Jane White auf, um diese Frage zu klären.
## kdsf:Promotion, kdsf:Habilitation, kdsf:Qualifikationsschrift, kdsf:Dissertation, kdsf:Habilitationschrift - TW
Abbildung der _kdsf:Promotion_, _kdsf:Habilitation_ sowie _kdsf:Qualifikationsschrift_, _kdsf:Dissertation_, _kdsf:Habilitationschrift_ wurde ähnlich wie in VIVO-DE umgesetzt. Als Nächstes soll das Testen der _kdsf:Qualifizierungsverfahren_ als owl:equivalentClass von _vivo:EducationalProcess_ und das Mapping der oben genannten Klassen auf die entsprechende VIVO-DE-Klassen erfolgen.
## Einführung von neuen Klassen für die VIVO Ontology
* Die neuen Klassen für die Abbildung der Organisationseinheiten (siehe [Ontologie Call 2017 03 06](https://github.com/VIVO-DE/vivo-de-ontology-extension/wiki/Ontologie-Call-2017-03-06)) wurden der VIVO-Core noch nicht vorgeschlagen, da das VIVO Ontology Improvement sich erst mit den grundlegenden Fragen der Ontologie-Arbeit und VIVO-Ontology-Definition befasst.
* swc:PanelEvent - die Klasse aus der [Semantic Web Conference Ontology](http://data.semanticweb.org/ns/swc/ontology) dient der Abbildung von der Podiumdiskussionen und Panel Events in Rahmen einer Tagung. Die vivo:Presentation eignet sich zwar für die Abbildung von Vorträgen, die Klasse wie auch bibo:Workshop entspricht jedoch nicht dem Charakter einer Diskussion. event:Event ist zu allgemein. Mögliche Implementierung: swc:PanelEvent rdfs:subClassOf event:Event ; rdfs:label "Podiumdiskussion"@de-DE , "Panel Event"@en-US .  
 