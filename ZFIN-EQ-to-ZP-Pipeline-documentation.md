The pipeline comprises the following components:

* Updating the ZFIN-EQ to ZP ID map
* Mapping ZFIN-EQs to DOSDP patterns
* Identifying unsatisfiable classes and removing them from the pipeline

The pipeline can be executed by:
* In your terminal, navigate to `zebrafish-phenotype-ontology/src/curation`
* Run `sh zp_pipeline.sh`. This script runs the following make commands:
  * `# python3 ../scripts/zp_annotation_to_id_map.py id_map.tsv` <----- THIS IS TO INITIALISE ZP FROM SCRATCH. DO NOT UNCOMMENT UNLESS YOU WANT TO BREAK CURRENT ZP (this part of the pipeline is commented in the python script in detail)
  * make reserved_iris.txt
  * `python3 ../scripts/zp_update_id_map.py id_map.tsv deprecated_id_map.tsv reserved_iris.txt 100000`: Updating the ZFIN-EQ to ZP mapping
  * `python3 ../scripts/zp_dosdp.py id_map.tsv ../patterns/data/auto pattern_assignments.txt`: Mapping the ZFIN-EQ to DOSDP patterns 
  * `python3 ../scripts/zp_kb.py id_map.tsv zp_annotations_to_iri.tsv kb_zp.ttl`: Dumping an RDF version of the ZFIN phenotype annotations which allows browsing the actual annotations in Protege. This is particularly interesting for semantic search (show me all annotations to phenotypes affecting the morphology of a part of the head).

After this pipeline is run, the 

