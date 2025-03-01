## Wim Wenders movies by by years
```SQL
SELECT ?filmLabel ?year WHERE {
  ?film wdt:P31 wd:Q11424;  # Instance of film
        wdt:P57 wd:Q55411;  # Directed by Wim Wenders
        wdt:P577 ?date.  # Publication date

  BIND(YEAR(?date) AS ?year)  # Extract year from date

  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
ORDER BY ?year
```