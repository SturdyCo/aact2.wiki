#  AACT 2.0 - Assigning Domains and CNames

AACT 2.0 will consist of 2 components:

1.  **Database: ** A cloud-based, publicly accessible, postgres database that contains ClinicalTrials.gov data.  
2.  **Knowledgebase:**  A comprehensive set of documentation that includes instructions for accessing/using AACT, data dictionary, schema diagram, points to consider when conducting research, background information, etc.
 
One of the most important aspects of AACT Phase 1 will be to make access to this information as easy as possible.

Access Points:

*  AACT database (direct access)
*  AACT 2.0 API
*  AACT Knowledgebase


We expect users will typically access the database via one of the following methods: 

*  database clients: postgreSQL Master, AquaData Studio, pgAdmin3, etc.
*  statistical tools: SAS, R, etc.
*  visualization tools:  Tableau, D3, etc.
*  AACT API - A RESTful web interface that serves database content upon request
