---
tags:
- Verbindlich
---
# Organisationsbeziehung

Das Datenmodell Organisationsbeziehung beschreibt die Beziehung zweier Organisationen.

Das Attribut `organisationsbeziehung` ist in der Form „hat_als“ zu verstehen. Ist eine
Organisation A mit Organisationsbeziehung `"SchBeh"` zur `orgid` einer Organisation B
angegeben, so **hat** Organisation A die Organisation B als Schulbehörde.

Attribut | Typ | Anzahl | Bemerkung
--- | --- | --- | ---
id | String (UTF-8) | 0..1 | ID der Organisationsbeziehung. Wird vom Schulconnex-Server vergeben und ist eindeutig. Dieses Attribut ist unveränderbar (immutable). Aus Gründen der Rückwärtskompatibilität bis Version 2.0 optional.
mandant | String (UTF-8) | 0..1 | ID des Mandanten, dem die Organisationsbeziehung zugeordnet ist. Wird vom Schulconnex-Server vergeben und ist eindeutig. Dieses Attribut ist unveränderbar (immutable). Aus Gründen der Rückwärtskompatibilität bis Version 2.0 optional.
orgid | String (UTF-8) | 1 | Id der Organisation, zu der die „hat_als“-Beziehung besteht.
organisationsbeziehung | String (UTF-8) | 1..n | Beziehung aus Codeliste *Organisationsbeziehungen*.
revision | String (UTF-8) | 0..1 | Revision der Organisationsbeziehung. Wird vom Schulconnex-Server mit der Erstellung des Datensatzes sowie Aktualisierung generiert. Dieser Wert kann nicht von Quellsystemen oder Diensten gesetzt werden. Wird bereits geführt, damit später zusätzliche Attribute sowie Aktualisierungen per HTTP-PUT oder HTTP-PATCH ergänzt werden können, ohne das Datenmodell anpassen zu müssen. Aus Gründen der Rückwärtskompatibilität bis Version 2.0 optional.

Organisationsbeziehungen können nur erstellt und gelöscht werden, da sie keine veränderlichen Attribute haben.
Das Attribut `revision` wird dennoch geführt, damit später zusätzliche Attribute sowie Aktualisierungen per
HTTP-PUT oder HTTP-PATCH ergänzt werden können, ohne das Datenmodell anpassen zu müssen.
