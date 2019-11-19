This documentation will give information about Wikidata. Some API tests will done and queries, their results will be illustrated here.

### Wikidata 
Wikidata is free and collection of structured data to provide support for Wikipedia, Wikimedia and some other wikis. It is a central storage repository that can be accessed by others, such as the wikis maintained by the Wikimedia Foundation.

For accessing Wikidata there are several ways such as built-in tools, external tools or programming interfaces. [Wikidata query tool](https://query.wikidata.org/) is one of the tools that I will use for this task. 

_Query : 1_ : Number of humans in Wikidata / Using the count function

```SELECT (COUNT(?item) AS ?count)
WHERE {
	?item wdt:P31 wd:Q5 .
} 
```
Result : 
count
5448399

***

_Query : 2_ : Items about authors with a Wikispecies page
```SELECT ?author ?authorLabel (COUNT(?paper) AS ?count)
WHERE
{
	?article 	schema:about ?author ;
			schema:isPartOf <https://species.wikimedia.org/> .
    ?author wdt:P31 wd:Q5.
    ?paper wdt:P50 ?author.
	SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en" }
}
GROUP BY ?author ?authorLabel
ORDER BY DESC(?count)
LIMIT 200  
```
Result : 

| Author ID| Author Info |Count of Papers |
| --- | --- | ---|
| wd:Q915676 | Didier Raoult |2467|
| wd:Q19001826 | Rudolf Schmid |758|
| wd:Q1929839 | Michael Wink | 546|
| wd:Q7329022 | Richard Shine | 419|
| wd:Q599839 | Frans Stafleu | 412|
| wd:Q2348034 | Michael S. Engel | 373|
