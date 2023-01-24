## Classes

* person(pk_person, name, definition, death, fk_birth, notes)

* influence(pk_influence, name, definition, notes)

* master(pk_master, name, definition, notes)

* birth(pk_birth, date, fk_geographical_place, notes)

* geographical_place(pk_geographical_place, name, definition, country, fk_geographical_place_type)

* geographical_placetype(pk_geographical_playe_type, name, definition, fk_parent_geographical_playe_type)

* poursuit(pk_poursuit, begin_date, end_date, fk_person, fk_occupation, fk_formation, fk_organisation)

* formation(pk_formation, name, definition, fk_geographical_place)

* occupation(pk_occupation, name, definition)

* organisation(pk_organisation, name, definition, fk_geographical_place)

## Relation

* is_studen_of(pk_is_student_of, fk master, fk person, notes)

* is_influenced_by(pk_is_influenced_by, fk_influence, fk_person, notes)