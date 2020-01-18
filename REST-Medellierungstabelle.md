| Ressource | HTTP-Verb | Beschreibung | Statuscode | Beschreibung Statuscode | Content type | Body | Response | 
|-----------|-----------|--------------|------------|-------------------------|--------------|------|----------|
| /products | POST | Erstellt ein neues Produkt mit einem mitgegebenem Namen, einer Marke und einer Haltbarkeit und speichert dieses in der Liste | 201 | Created | JSON | "name", "marke", "datum" | "id", "name", "marke", "haltbarkeit" |
|||| 400 | Bad Request |||| 
| /products/{scanId} | POST | Erstellt ein neues Produkt anhand einer scanId | 201 | Created | JSON | "datum" | "id", "name", "marke", "haltbarkeit" |
|||| 404 | Not Found ||||
| /products | GET | Präsentiert dem Nutzer die gesamte Produktliste | 200 | OK | JSON |  | "produktliste" |
| /products/{id} | GET | Präsentiert dem Benutzer ein bestimmtes Produkt aus der Liste | 200 | OK | JSON |  | "id", "name", "marke", "haltbarkeit" |
|||| 404 | Not Found ||||
| /products/{rezepte} | GET | Präsentiert anhand des Produktlisteninhalts passende Rezepte aus einer lokalen Rezept-Datenbank| 200 | OK | JSON |  | "rezeptliste" |
|||| 404 | Not Found ||||
| /products/{id} | PUT | Der Benutzer kann bei einem bestimmten Produkt dessen Eigenschaften bearbeiten | 200 | OK | JSON |"name", "marke", "datum"|"id", "name", "marke", "haltbarkeit"|
|||| 400 | Bad Request |||| 
|||| 404 | Not Found ||||
| /products{id} | DELETE | Löscht ein bestimmtes Produkt aus der Liste | 204 | OK | JSON |  |  |
|||| 404 | Not Found ||||
