`PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX dbp: <http://dbpedia.org/property/>
SELECT DISTINCT ?sujet
WHERE {
?sujet dbo:occupation dbr:Mathematician
}`

Ceci est la première requête que j'ai effectué afin de me familiariser avec la syntaxe. Dans ce cas, le code cherche tous les sujets qui ont une occupation de mathématicien. Néanmoins, je vois que cette façon de faire comporte des lacunes. Par exemple la page wikipedia anglaise d'Isaac Newton n'a pas d'occupation sur dbpedia et par conséquent ne ressort pas avec cette liste.