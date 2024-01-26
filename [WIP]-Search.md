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
| className | 1 + 0.25 * <found_search_word> + 1 * <found_word>   |
| title | 1 + 0.25 * <found_search_word> + 1 * <found_word>  |
| narrative | 1 + 0.25 * <found_search_word> + 1 * <found_word>  |
| features.id | 0.25 * <found_search_word> + 1 * <found_word>   | 

`sentence` = className || title || narrative || features.id

`found_search_word` = each search word in a search term that is found in the sentence

`found_word` = each word in a sentence that is found in the search term