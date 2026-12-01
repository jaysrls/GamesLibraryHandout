# 5.1 Datenhaltung: Database per Service

## Teil 1

- **Container `games-db`** ist die laufende Instanz des PostgreSQL-Servers mit Benutzer, Datenbank und Port-Mapping.
- **Volume `games-db-data`** speichert die Daten dauerhaft ausserhalb des Containers.
- Beim Löschen des Containers bleiben die Daten erhalten, weil das benannte Volume weiterexistiert.
- Beim Löschen des Volumes gehen alle Datenbankdaten verloren.
- `docker compose exec` führt einen Befehl im laufenden Compose-Service aus.
- `games-db` ist der Service-/Containername.
- `psql` ist der PostgreSQL-Kommandzeilenclient.
- Der rating-service darf die Tabelle `games` nicht direkt lesen, weil der games-service der Datenbesitzer ist. Der rating-service kann die Daten über die games-API oder über Events aus Block 6 erhalten.

## Teil 2

- `spring.jpa.defer-datasource-initialization: true` sorgt dafür, dass Hibernate die Tabelle zuerst anlegt und danach `data.sql` ausführt.
- Das Mapping lautet `imageUrl` → Datenbankspalte `image_url`.
- `mode: never` verhindert, dass `data.sql` bei jedem Neustart erneut ausgeführt wird und vorhandene Daten dupliziert werden.

## Teil 3

- Die Daten liegen im Volume `games-db-data`, deshalb überleben sie Container-Neustarts und `docker compose down` ohne `-v`.
- Beim Test mit `mode: always` wurden die Daten erneut eingespielt. Damit entstand eine Verdopplung auf 673 Zeilen (336 vorhandene Zeilen plus 336 weitere Startdaten), weil `data.sql` nicht idempotent ist.
- Für den rating-service ist PostgreSQL passend: Bewertungen sind relational, Sterne und Kommentare benötigen feste Felder und die Zuordnung über eine Spiel-ID.
- MongoDB wäre eher passend, wenn Bewertungen als flexible JSON-Dokumente oder mit stark variierenden Feldern gespeichert würden.

## Eventual Consistency und Saga

- **Eventual Consistency:** Mehrere Datenbanken können kurzzeitig unterschiedliche Daten enthalten. Nach der Übermittlung von Ereignissen werden sie schliesslich konsistent.
- Wenn ein Spiel gelöscht wird, sollten dessen Bewertungen über ein `game-deleted`-Ereignis oder eine API-Aktion entfernt werden. Die Bewertungen können temporär weiterexistieren, bis dieses Ereignis verarbeitet wurde.
- **Saga:** Bei einem Fachprozess über mehrere Services führt jeder Service eine lokale Transaktion aus und meldet das Ergebnis. Bei einem Fehler werden vorherige Schritte durch Kompensationsaktionen rückgängig gemacht.

## MongoDB oder PostgreSQL

MongoDB wird gewählt, wenn flexible Dokumente und die Datenhaltung innerhalb eines Dokuments im Vordergrund stehen. PostgreSQL wird gewählt, wenn ein festes relationales Modell, Fremdschlüssel und SQL-Abfragen oder Aggregationen gebraucht werden.
