    PREFIX dbr: <http://dbpedia.org/resource/>
    PREFIX dbo: <http://dbpedia.org/ontology/>
    PREFIX dbp: <http://dbpedia.org/property/>
    SELECT DISTINCT ?sujet
    WHERE {
    ?sujet dbo:occupation dbr:Mathematician
    }

Ceci est la première requête que j'ai effectué afin de me familiariser avec la syntaxe. Dans ce cas, le code cherche tous les sujets qui ont une occupation de mathématicien.

    PREFIX dbr: <http://dbpedia.org/resource/>
    PREFIX dbo: <http://dbpedia.org/ontology/>
    PREFIX dbp: <http://dbpedia.org/property/>
    SELECT DISTINCT ?sujet
    WHERE {
    {?sujet dbo:occupation dbr:Mathematician}
    UNION
    {?sujet dbo:occupation dbr:Astronomer}
    UNION
    {?sujet dbo:occupation dbr:Physicist}
    }

Avec ce code je pense avoir réussi à me rapprocher d'une liste qui m’intéresse. En effet, il me sort 590 résultats. Néanmoins cette liste ne me satisfait pas, car mon travail porte sur les savants ayant vécu entre les XVIe et XIXe siècle, par conséquent aussi après la distinction entre les différentes branches scientifiques. Il faut donc que je fasse un travail de tri sur cette liste.

Pour construire ma base de donnée il faut en premier lieu que je définisse une date à laquelle je cesse de considérer les astronomes ou physiciens comme des mathématiciens. Les différentes disciplines scientifiques prenant forment au cours du XVIIIe siècle, je fixe arbitrairement la date de 1800 pour laquelle je cesse de faire l'amalgame entre mathématicien et astronome. En effet, tout scientifique né après 1800 sera considéré comme mathématicien uniquement s'il est spécifiquement considéré comme mathématicien. Cette façon de faire n'est pas parfaite, mais je pense que dans le cadre de cet exercice ceci convient. En effet, faire cela me permet de mieux m'exercer à l'exploration de dbpedia.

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
    ?sujet dbo:birthYear ?birthYear
    BIND(xsd:integer(str(?birthYear)) AS ?intAn)
    FILTER (?intAn >= 1501 && ?intAn <= 1800)
    }
    UNION
    {
    {?sujet dbo:occupation dbr:Mathematician}
    ?sujet dbo:birthYear ?birthYear
    BIND(xsd:integer(str(?birthYear)) AS ?intAn)
    FILTER (?intAn >= 1801 && ?intAn <= 1900)
    }
    }
    ORDER BY ?intAn

Avec ce code j'arrive à une population de 105 personnes. Bien que ce soit une chiffre satisfaisant dans le cadre de ce cours, il me parait faible quand je le compare à la liste des mathématicien disponible sur wikipedia. Néanmoins puisque cette liste est à l'état de projet, je ne parviens pas à la trouver sur dbpedia. Néanmoins, le code qui suit est ce que j'aurais fait afin d'ajouter la liste de wikipedia dans ma base de donnée. Pour l'exercice, je nomerai cette liste : liste_des_mathématiciens

    PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
    PREFIX dbr: <http://dbpedia.org/resource/>
    PREFIX dbo: <http://dbpedia.org/ontology/>
    PREFIX dbp: <http://dbpedia.org/property/>
    SELECT (COUNT(*) as ?eff)
    where{
    SELECT DISTINCT ?sujet ?intAn
    WHERE {
    {
    {dbr:Liste_des_mathematiciens ?p ?sujet}
    UNION
    {?sujet dbo:occupation dbr:Mathematician}
    UNION
    {?sujet dbo:occupation dbr:Astronomer}
    UNION
    {?sujet dbo:occupation dbr:Physicist}
    ?sujet dbo:birthYear ?birthYear
    BIND(xsd:integer(str(?birthYear)) AS ?intAn)
    FILTER (?intAn >= 1501 && ?intAn <= 1800)
    }
    UNION
    {
    {?sujet dbo:occupation dbr:Mathematician}
    ?sujet dbo:birthYear ?birthYear
    BIND(xsd:integer(str(?birthYear)) AS ?intAn)
    FILTER (?intAn >= 1801 && ?intAn <= 1900)
    }
    }
    ORDER BY ?intAn
    }