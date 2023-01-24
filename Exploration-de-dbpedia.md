    PREFIX dbr: <http://dbpedia.org/resource/>
    PREFIX dbo: <http://dbpedia.org/ontology/>
    PREFIX dbp: <http://dbpedia.org/property/>
    SELECT DISTINCT ?sujet
    WHERE {
    ?sujet dbo:occupation dbr:Mathematician
    }

Ceci est la première requête que j'ai effectué afin de me familiariser avec la syntaxe. Dans ce cas, le code cherche tous les sujets qui ont une occupation de mathématicien. Néanmoins, je vois que cette façon de faire comporte des lacunes. Par exemple la page wikipedia anglaise d'Isaac Newton n'a pas d'occupation sur dbpedia et par conséquent ne ressort pas avec cette liste. De plus la liste des mathématiciens en anglais ne semble pas utilisable (encore une fois Newton ne se trouve pas dedans). Par conséquent je vais tenter de créer moi même la base de donnée avant d'utiliser aussi les pages francophones

    PREFIX dbr: <http://dbpedia.org/resource/>
    PREFIX dbo: <http://dbpedia.org/ontology/>
    PREFIX dbp: <http://dbpedia.org/property/>
    SELECT DISTINCT ?sujet
    WHERE {
    {
    {?sujet dbo:occupation dbr:Mathematician}
    UNION
    {?sujet dbo:occupation dbr:Astronomer}
    UNION
    {?sujet dbo:occupation dbr:Physicist}
    UNION
    {?sujet dbo:academicDiscipline dbr:Physics}
    UNION
    {?sujet dbo:academicDiscipline dbr:Mathematics}
    UNION
    {?sujet dbo:academicDiscipline dbr:Astronomy}
    }
    }

Avec ce code je pense avoir réussi à me rapprocher d'une liste qui m’intéresse. En effet, il me sort 5676 résultats. Néanmoins cette liste ne me satisfait pas, car mon travail porte sur les savants ayant vécu entre les XVIe et XIXe siècle, par conséquent aussi après la distinction entre mathématique et astronomie.

