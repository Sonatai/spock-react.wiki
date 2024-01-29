The search currently consists of two parts:
The search component and the search algorithm. 
Later, I may offer a connection to a search provider (e.g. Algolia).

## Search Component
Path: ./src/components/Search

Die Such-Komponente ist eine Composition aus meheren Komponenten. `Search` ist die Hauptkomponente, die von der `MainNav` Komponente konsumiert wird. `Search` erwartet eine Summery als Input.

**Look:**

![grafik](https://github.com/Sonatai/spock-react/assets/11456320/9d6eb9da-1e68-472e-9754-69814958d193)
![grafik](https://github.com/Sonatai/spock-react/assets/11456320/99f64b01-80d6-4b3a-94bc-27b9df861703)


### SearchButton

Der `SearchButton` öffnet das Modal. Als Input erwartet es sich ein `dialog` vom Modal.

**Look:**

![grafik](https://github.com/Sonatai/spock-react/assets/11456320/6fd88ea7-f624-4065-bc4c-05128a667b98) ![grafik](https://github.com/Sonatai/spock-react/assets/11456320/0ebd09c6-47c7-4435-b2c9-0d476008721e)

### SearchHits

**Looks:**

#### SearchCard

**Looks:**

### SearchInput

**Look:**

### SearchFooter
Der `SearchFooter` gibt die Möglichkeit extra Informationen bereit zu stellen. Per Default zeigt es eine Verlinkung zum GIthub Repo, eine Verlinkung zum Profile und eine Verlinkung zu einer Project Page. Diese sind in der `./environment.json` hinterlegt.

**Look:** 
![grafik](https://github.com/Sonatai/spock-react/assets/11456320/c7e60b05-4025-4d15-9efb-58d3da72c710)
![grafik](https://github.com/Sonatai/spock-react/assets/11456320/290cca4e-6ab9-4fd2-8deb-8fa0c5e6e02c)

## Search Algorithm
Path: ./src/components/Search/getSearchScore

The search algorithm takes the following properties into consideration:
| Property | Weighting|
|---|---|
| className | 1 * <found_search_term> + Sum(0.25 * <found_search_word>) / <found_search_word>.length + Sum(1 * <found_word>) / <found_word>.length   |
| title | 1 * <found_search_term> + Sum(0.25 * <found_search_word>) / <found_search_word>.length + Sum(1 * <found_word>) / <found_word>.length  |
| narrative | 1 * <found_search_term> + Sum(0.25 * <found_search_word>) / <found_search_word>.length + Sum(1 * <found_word>) / <found_word>.length  |
| features.id | Sum(0.25 * <found_search_word>) / <found_search_word>.length + Sum(1 * <found_word>) / <found_word>.length | 

`sentence` = className || title || narrative || features.id

`found_search_term` = search term found in sentence

`found_search_word` = each search word in a search term that is found in the sentence

`found_word` = each word in a sentence that is found in the search term

Firstly, the strings are cleaned up using the function `normalizeString`. The function `removeFillWords` is called. Some fill words are removed, duplicate spaces are also deleted as well as empty strings. At the end, the function `normalizeString` returns a new string that has been cleaned up and all words are in lower case.

The scores for the individual strings for `className`, `title` and `narrative` are then calculated and summed up. Then the scores for the `ExecutedFeatures` are calculated and added up to the total score. At the end, a score is calculated for each specification and all features are also provided with their score. 

At the end, an array with the following scheme is returned:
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