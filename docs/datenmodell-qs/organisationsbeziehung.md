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
orgid | String (UTF-8) | 1 | Id der Organisation, zu der die „hat_als“-Beziehung besteht.
organisationsbeziehung | String (UTF-8) | 1..n | Beziehung aus Codeliste *Organisationsbeziehungen*.
revision | String (UTF-8) | 0..1 | Revision der Organisationsbeziehung. Wird vom Schulconnex-Server generiert. Dieser Wert kann nicht von Quellsystemen oder Diensten gesetzt werden.

Das Attribut `revision` ist übergangsweise optional, damit Schulconnex-Server, die bisher keine Revision
für Organisationsbeziehungen ausliefern, bis zur Version 2.0 rückwärtskompatibel bleiben.
