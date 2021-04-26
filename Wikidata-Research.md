Wikidata can be described as the database for Wikimedia projects, including Wikipedia. It has more than 50 million data items and can be edited and used for free by everyone similar to Wikipedia. Various kinds of data reside in Wikidata. Wikidata is free and the data inside can be read and edited by both humans and the machines.

Wikidata uses SPARQL as a query language. Unlike relational tables in SQL, there is no link between items and tables. Instead, the items are linked to each other similar to a graph or a network. The relation can be described using three main elements: subject, predicate and object. An example is as following:

France(Subject) has the capital(predicate) Paris(object). The European Union(Subject) has the member(predicate) France(object).

To construct a query, we need the identifiers of the subject and the predicate

An example query is like below:

SELECT ?country

WHERE { ?country wdt:P463 wd:Q458.

#country #member of #European Union

}

In this example, countries that are included in the European Union are queried. According to the subject-predicate-object statement, countries that holds the condition: the country(?country) is a member of (wdt:P463) the European Union(wd:Q458) are selected. The result of the above query from "[https://query.wikidata.org/](https://query.wikidata.org/)" is shown in **Figure 1**.

The results include only the identifier codes of the EU member countries. In order to also see the names these countries, we need to use a label service in the query. After this, query looks like following:

SELECT ?country ?countryLabel

WHERE

{

?country wdt:P463 wd:Q458.

SERVICE wikibase:label { bd:serviceParam wikibase:language

&quot;en&quot;. }

}

The result of this query also includes the names of the countries as given in **Figure 2.**

Before constructing a query, it is necessary to specify the items to be searched and the relations between them. For the example given, the relation is &quot;Being a member of&quot; and its identifier is found out to be wdt:P463. This specification is done by inspecting the Wikidata item of France. As can be seen in **Figure 3** , first France is searched from Wikidata, then its membership relations are observed from the member of table. Finally as can be observed from **Figure 4** , the identifier of the European Union item is extracted as wd:Q458

![Fig1](https://github.com/bzgnc/SWE-573/blob/master/Figures/Fig1.png)

**Figure 1: Select All EU Member Countries**

![Fig2](https://github.com/bzgnc/SWE-573/blob/master/Figures/Fig2.png)

**Figure 2: Query Results with Country Names**

![Fig3](https://github.com/bzgnc/SWE-573/blob/master/Figures/Fig3.png)

**Figure 3: France Memberships**

![Fig4](https://github.com/bzgnc/SWE-573/blob/master/Figures/Fig4.png)

**Figure 4: European Union Item Code and Details**![](C:\Users\Ulas\Desktop\Figures)

**References**

[https://wikidata.org](https://wikidata.org)