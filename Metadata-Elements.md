# Adding Technical Elements
1. Add it to `Solr::Fields`
2. Add it to app/metadata/elements.yml
3. Add it to one of the XSDs in /public
4. Add a corresponding accessor on `Entity` or one of its subclasses
5. Add code to `Deserialization::from_lrp_xml` to deserialize the entity from XML
6. Add code to `Entity.from_solr` to deserialize the entity from Solr
7. Add code to `Entity.to_solr` (or subclass overrides) to serialize the entity to Solr
8. Reindex

# Adding Descriptive Elements

1. Add it to app/metadata/elements.yml
2. Add it to one of the XSDs in /public
3. Reindex

# Removing Elements

Undo each of the above steps (depending on technical/descriptive) and reindex.