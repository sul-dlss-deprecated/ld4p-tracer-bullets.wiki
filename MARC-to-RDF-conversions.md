# Converting MARC binary files to RDF using this and other projects

### Shell Scripts
  - available in https://github.com/sul-dlss/ld4p-tracer-bullet-scripts
  - install these scripts to a path on the unix $PATH
  - these scripts have various dependenecies, including:
    - java-8
    - XSLT dependencies for LC converter
    - a java classpath with access to conversion artifacts
    - access to a Symphony authorities database
      - MARC to MARC-XML conversion uses authority lookups

### Install conversion artifacts of this project
  - configure the maven artifacts repository
    - the default repository is in `$HOME/.m2/repository`
    - how is this changed to something else?
    - how is it configured for a remote host?
  - `mvn clean && mvn package` will install the artifacts in the repository
  - the maven repository must be added to the JAVA classpath

- where to put MARC binary data files
  - how to configure the path for those files
- how to convert MARC to MARC-XML data files
  - to configure the path for those files
  - what script to run for that conversion
  - what artifacts/classes does it require from this project
- how to convert MARC-XML to RDF data files
  - to configure the path for those files
  - what script to run for that conversion
  - what artifacts/classes does it require from this project
  - what artifacts/classes does it require from external projects
