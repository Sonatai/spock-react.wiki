Die Suche setzt sich aktuell aus zwei Teilen zusammen:
Die Such-Komponente und den Such-Algorithmus. 
Später werde ich noch eine Anbindung zu einem Suchanbieter (z.B. Algolia) anbieten.

## Search Component
Pfad: ./src/components/Search

## Search Algorithm
Pfad: ./src/components/Search/getSearchScore
Der Such-Algorithmus zieht folgende Eigenschaften in betracht:
| Eigenschaft | Gewichtung |
|---|---|
| className | |
| title | |
| narrative | |
| features.id | | 