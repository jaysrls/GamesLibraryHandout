# GamesLibrary REST-Endpunkte

| Methode | Pfad | Zweck |
|---|---|---|
| GET | `/api/games` | Alle Spiele abrufen |
| GET | `/api/games/{id}` | Ein Spiel anhand seiner ID abrufen |
| GET | `/api/games/search?title=...` | Spiele nach Titel durchsuchen |
| POST | `/api/games` | Neues Spiel erstellen |
| PUT | `/api/games/{id}` | Bestehendes Spiel aktualisieren |
| DELETE | `/api/games/{id}` | Bestehendes Spiel löschen |
| GET | `/api/steam/search?term=...` | Steam nach Spielen suchen |
| GET | `/api/steam/game/{appId}` | Steam-Spieldetails abrufen |

OpenAPI-JSON: `http://localhost:8080/v3/api-docs`  
Swagger UI: `http://localhost:8080/swagger-ui.html`
