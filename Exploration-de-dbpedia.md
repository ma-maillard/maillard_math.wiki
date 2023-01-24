    PREFIX dbr: <http://dbpedia.org/resource/>
    PREFIX dbo: <http://dbpedia.org/ontology/>
    PREFIX dbp: <http://dbpedia.org/property/>
    SELECT DISTINCT ?sujet
    WHERE {
    ?sujet dbo:occupation dbr:Mathematician
    }

Ceci est la première requête que j'ai effectué afin de me familiariser avec la syntaxe. Dans ce cas, le code cherche tous les sujets qui ont une occupation de mathématicien. Néanmoins, je vois que cette façon de faire comporte des lacunes. Par exemple la page wikipedia anglaise d'Isaac Newton n'a pas d'occupation sur dbpedia et par conséquent ne ressort pas avec cette liste. De plus la liste des mathématiciens en anglais ne semble pas utilisable (encore une fois Newton ne se trouve pas dedans). Par conséquent je vais tenter de créer moi même la base de donnée.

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

Avec ce code je pense avoir réussi à me rapprocher d'une liste qui m’intéresse. En effet, il me sort 5676 résultats. Néanmoins cette liste ne me satisfait pas, car mon travail porte sur les savants ayant vécu entre les XVIe et XIXe siècle, par conséquent aussi après la distinction entre les différentes branches scientifiques. Ne parvenant pas à trouver la liste des mathématiciens sur dbpedia car la page wikipedia est à l'état de projet, je tacherai de construire ma base de donnée.

Pour construire ma base de donnée il faut en premier lieu que je définisse une date à laquelle je cesse de considérer les astronomes ou physiciens comme des mathématiciens. Les différentes disciplines scientifiques prenant forment au cours du XVIIIe siècle, je fixe arbitrairement de 1750 pour laquelle je cesse de faire l'amalgame entre mathématicien et astronome. En effet, tout scientifique né après 1750 ne sera considéré comme mathématicien uniquement s'il est spécifiquement considéré comme mathématicien. Cette facon de faire n'est pas parfaite, mais je pense que dans le cadre de cet exercice ceci convient. En effet, faire cela me permet de mieux m'exercer à l'exploration de dbpedia.

    PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
    PREFIX dbr: <http://dbpedia.org/resource/>
    PREFIX dbo: <http://dbpedia.org/ontology/>
    PREFIX dbp: <http://dbpedia.org/property/>
    SELECT DISTINCT ?sujet ?intAn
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
    ?sujet dbo:birthYear ?birthYear
    BIND(xsd:integer(str(?birthYear)) AS ?intAn)
    FILTER (?intAn >= 1501 && ?intAn <= 1750)
    }
    UNION
    {
    {?sujet dbo:occupation dbr:Mathematician}
    UNION
    {?sujet dbo:academicDiscipline dbr:Mathematics}
    ?sujet dbo:birthYear ?birthYear
    BIND(xsd:integer(str(?birthYear)) AS ?intAn)
    FILTER (?intAn >= 1751 && ?intAn <= 1900)
    }
    }
    ORDER BY ?intAn