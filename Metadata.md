# Rough Overview

The master list of metadata elements resides in app/metadata/metadata.yml.

From this list, XML Schema documents (in /public/schema) are derived that constrain the format of the PearTree AIP XML metadata.

During an index, entities in these XML files are deserialized into Ruby objects which are then serialized to Solr documents. The Solr document ID corresponds to the `repositoryId` element in the AIP XML schema.

PearTree requires Solr 5.2+ due to its utilization of the Solr REST API. Solr must to be set up with a ManagedSchemaIndexFactory and a mutable schema. Then, PearTree can auto-create the schema using `rake solr:update_schema`.

Currently, PearTree uses dynamicFields and copyFields exclusively. The document schema is not considered a public interface and is subject to change, but currently it looks like:

* `*_si`: technical element
* `metadata_*_txtim` multi-valued metadata field
* `metadata_*_txti` single-valued metadata field (for sorting)
* `*_facet`: multi-valued docvalues element for faceting

# Adding Technical Elements

1. Add it to `Item::SolrFields`
2. Add it to `Item.to_tsv` and `Item.tsv_header`
3. Add it to app/metadata/metadata.yml
4. Add it to one of the XSDs in /public
5. Add a corresponding accessor on `Entity` or one of its subclasses
6. Add code to `Deserialization::from_lrp_xml` to deserialize the entity from XML
7. Add code to `Entity.from_solr` to deserialize the entity from Solr
8. Add code to `Entity.to_solr` (or subclass overrides) to serialize the entity to Solr
9. Update fixtures
10. Reindex

# Adding Descriptive Elements

1. Add it to app/metadata/metadata.yml
2. Add it to one of the XSDs in /public
3. Optionally add it to `MetadataProfile::default_element_defs`
4. Update fixtures
5. Reindex

# Removing Elements

Undo each of the above steps (depending on technical/descriptive) and reindex.