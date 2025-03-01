## Wim Wenders movies by years
```SQL
SELECT ?filmLabel ?year WHERE {
  ?film wdt:P31 wd:Q11424; 
        wdt:P57 wd:Q55411;  
        wdt:P577 ?date.  

  BIND(YEAR(?date) AS ?year) 

  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
ORDER BY ?year
```