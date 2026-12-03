---
tags:
- Verbindlich
---
# Organisation

Eine Organisation stellt eine Schule oder sonstige relevante Organisation im Kontext eines
Schulconnex-Services dar. Personen werden diesen Organisationen über ihre Personenkontexte mit
entsprechenden Rollen zugeordnet. Datensätze des Datentyps Organisation können über die API erstellt,
aktualisiert und gelöscht werden. Diese Funktionen sind häufig nur als interne API für den Betreiber
eines Schulconnex-Servers zur Durchführung administrativer Funktionen verfügbar.

Attribut | Typ | Anzahl | Bemerkung | Qualifizierter Name
--- | --- | --- | --- | ---
id | String (UTF-8) | 1 | ID der Organisation. Wird vom Schulconnex-Server vergeben und ist eindeutig. Dieses Attribut ist unveränderbar (immutable). |
kennung | String (UTF-8) | 0..1 | Die optionale Kennung (Identifikations-ID) einer Organisation muss innerhalb eines Organisationstyps eindeutig sein. Dies kann beispielsweise die offizielle Schulnummer sein. | `urn:schulconnex:de:kern:organisation:kennung`
name | String (DIN 91379.B) | 0..1 | Offizieller Name einer Organisation.
namensergaenzung | String (DIN 91379.B) | 0..1 | Ergänzender Name einer Organisation.
kuerzel | String (64) (DIN 91379.B) | 0..1 | Kurzname einer Organisation, maximal 64 Zeichen.
anschrift | *[Anschrift](anschrift)* | 0..1 | Anschrift der Organisation.
typ | String (Code) | 0..1 | Typ der Organisation, Referenz auf einen Code der Codeliste *Organisationstyp*. | `urn:schulconnex:de:kern:organisation:typ`
traegerschaft | String (Code) | 0..1 | Art der Trägerschaft bei Schul-Organisationen, Referenz auf einen Code der Codeliste *Trägerschaft*. | `urn:schulconnex:de:kern:organisation:traegerschaft`
revision | String (UTF-8) | 0..1 | Revision der Organisation. Wird vom Schulconnex-Server mit der Erstellung des Datensatzes sowie Aktualisierung generiert. Dieser Wert kann nicht von Quellsystemen oder Diensten gesetzt werden.

Das Attribut `revision` ist übergangsweise optional, damit Schulconnex-Server, die bisher keine Revision
für Organisationen ausliefern, bis zur Version 2.0 rückwärtskompatibel bleiben.
