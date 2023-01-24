Dans cette section je vais détailler les requêtes SQLite que j'ai fait afin de me familiariser avec le logiciel et la syntaxe.

## Les lieux qui sont situés en France

`SELECT name
FROM geographical_place
WHERE country = "FR"`

Ceci est la première requête que j'ai faite afin de me familiariser avec la syntaxe. Ici elle renvoie les lieux qui sont situés en France dans la classe géographical_place.

## Les personnes nés entre les années 1700 et 1799

`SELECT name, date
FROM person JOIN birth
ON (fk_birth = pk_birth)
WHERE date >= 1700-01-01 and date < 1800-01-01
ORDER BY date`

Avec cette requête je souhaitais comprendre mieux comment marchent les requêtes SQLite en utilisant plusieurs classes et en ajoutant des conditions. Ici elle renvoie les mathématiciens nés dans les années 1700 à 1799.

## Les personnes qui ne sont pas nés en France

`SELECT name, country
FROM person JOIN birth
    ON (fk_birth = pk_birth)
        JOIN geographical_place
            ON (fk_geographical_place = pk_geographical_place)
WHERE NOT country = "FR"`

