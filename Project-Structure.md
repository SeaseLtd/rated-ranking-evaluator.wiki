The RRE repository has been structured as an Apache Maven multi-module project, which consists of the modules listed below. Beside each of them, there's a link to a dedicated Wiki page, where you can find detailed information.  

* **rre**
    * **rre-core**: the core libraries, where all the magic happens
    * **rre-maven-archetypes** [Maven Archetypes](Maven%20Archetype)
        * **rre-maven-elasticsearch-archetype**: Maven archetype for Elasticsearch-based projects
        * **rre-maven-solr-archetype**: Maven archetype for Apache Solr-based projects
    * **rre-maven-plugin** [Maven Plugin](Maven%20Plugin)
        * **rre-maven-elasticsearch-plugin**: Maven plugin for Elasticsearch-based projects
        * **rre-maven-solr-plugin**: Maven archetype for Apache Solr-based projects
        * **rre-maven-report-plugin** [Maven Reporting Plugin](Maven%20Reporting%20Plugin)
    * rre-search-platform [Search Platform Framework] (Search%20Platform%20Framework)
        * **rre-search-platform-api**: search platform abstraction layer 
        * **rre-search-platform-elasticsearch-impl**: Elasticsearch binding
        * **rre-search-platform-solr-impl**: Apache Solr binding 
    * **rre-server** [RRE Server](RRE%20Server)