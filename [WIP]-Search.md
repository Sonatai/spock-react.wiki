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
| className | 1 + 0.25 * <search_word_score> + 1 * <word_score>   |
| title | 1 + 0.25 * <search_word_score> + 1 * <word_score> |
| narrative | 1 + 0.25 * <search_word_score> + 1 * <word_score> |
| features.id | 0.25 * <search_word_score> + 1 * <word_score>  | 