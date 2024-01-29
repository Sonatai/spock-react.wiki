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
| className | 1 * <found_search_term> + Sum(0.25 * <found_search_word>) / <found_search_word>.length + Sum(1 * <found_word>) / <found_word>.length   |
| title | 1 * <found_search_term> + Sum(0.25 * <found_search_word>) / <found_search_word>.length + Sum(1 * <found_word>) / <found_word>.length  |
| narrative | 1 * <found_search_term> + Sum(0.25 * <found_search_word>) / <found_search_word>.length + Sum(1 * <found_word>) / <found_word>.length  |
| features.id | Sum(0.25 * <found_search_word>) / <found_search_word>.length + Sum(1 * <found_word>) / <found_word>.length | 

`sentence` = className || title || narrative || features.id

`found_search_term` = search term found in sentence

`found_search_word` = each search word in a search term that is found in the sentence

`found_word` = each word in a sentence that is found in the search term

Zu aller erst werden die strings bereinigt mittels der Function `normalizeString`. In der Funktion wird die Funktion `removeFillWords` aufgerufen. Es werden einige fill wörter entfernt, doppelte leerzeichen werden ebenfalls gelöscht sowie leere strings. Am Ende gibt die Funktion `normalizeString` einen neuen string wieder der bereinigt wurde und alle Wörter kleingeschrieben sind.

Danach werden die scores für die einzelnen strings für `className`, `title` and `narrative` berechnet und summiert. Anschließend wird für die `ExecutedFeatures` die Scores berechnet und zum gesamt Score summiert. Am Ende wird pro Specification ein Score berechnet und zusätzlich werden auch alle Features mit ihrem Score mitgegeben. 

Am Ende wird ein Array mit folgenden Schema zurück gegeben:
```ts
    interface IScore {
        id: string;
        score: number;
        featureScores: IFeatureScore[];
    }

    interface IFeatureScore {
        id: string;
        score: number;
    }
```