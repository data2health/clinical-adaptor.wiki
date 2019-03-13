## Title: 
**Pluri-Potent FHIR Common Data Model (Clinical Adapter)**

### Proposal: 
Use the FHIR Resource model to enhance the reuse of Real-World Data (RWD):
1.	Query Portal:  Universal Query Builder can create a query that can run against all common data models. The query builder creates a “FHIR Query “ using HL7 CQL engine. 
2.	Query Management tool packages “FHIR query” and is security transported to data partners
3.	Deidentified FHIR Server Appliance is created behind the data partners fire wall
4.	“FHIR Query” is run against institutional research data warehouse
a.	Deidentified FHIR Server Appliance 
b.	CDM (PCORI, OMOP, ACT/i2b2, Sentinel)
5.	“FHIR Query” results are securely transported to the aggregation server
6.	Aggregated query results exported in multiple formats for different use cases
a.	FDA: Direct submission of RWD as an STDM data submission
b.	CDC: Surveillance Data to monitor cases of communicable diseases
c.	NIH: Investigative resource for scientific discovery and further analysis



* 1. FDA: Direct submission of RWD as an STDM data submission
* 2. CDC: Surveillance Data to monitor cases of communicable diseases
* 3. NIH: Investigative Resource for Scientific Discovery


1. Query Translator creates a universal “FHIR Query” based on the query built on the CDMH database
2. Institution runs FHIR query against de-identified FHIR data warehouse. (line from FHIR query to De-identified FHIR Server API)
3. FHIR to CDMH/BRDG Transformation
4. Optional: CDM exposure to FHIR Query Plug-In
5. Optional: Business Intelligence for end users 
6. Optional: FHIR Terminology Service used for multiple purposes including query builder, CDM Plug-In
7. Agent local administration of inbound and outbound and local ETL process (not shown below)


### Objective: 
Extend Phase I CDMH project to develop a prototype that uses the HL7 FHIR Resource model as the “Lingua Franca” of the data flow between de-identified patient clinical data from EHR/EMR for secondary uses.
1.	Reduce loss of data integrity and granularity (see FHIR vs CDM image),
2.	Decrease complexity and eliminate need to build separate queries for each data model and proprietary database for all existing common data models (CDMS)
3.	Reduce CDM data mapping curation and maintenance by implementing HL7 FHIR standards. 


## Proposed Data Flow:  
EHR > De-identification > ETL to FHIR Server > 
Exports of FHIR Results in multiple formats i.e. CSV, FHIR Export, CDISC SDTM


## Assumptions:
1.	FDA and NIH investigators want de-identified RWD for FDA submission and research 
2.	Data Partners will provide de-identified patient clinical data for FDA submissions
3.	EHR's are capable of exporting patient data as HL7 FHIR resource instances.

## Workflow:  
•	Investigator(s) will use existing CDMH tools to build queries. 
•	Queries will be transformed into a corresponding set of FHIR Queries (API calls).
•	The FHIR queries will be securely distributed to data partners, who will execute the search against the institutions de-identified FHIR-enabled server.  
•	The results (de-identified) will be securely distributed back to CDMH and transformed into an SDTM file for FDA submission and / or a CDM of the users choosing.

## Gaps - Summary: 
1.	Modify Query Builder to produce a FHIR query (API call) (NCATS/Adeptia?)
2.	Data Use Agreements with data partners (CD2H)
3.	De-identification for institutional clinical data warehouse (TBD MITRE MIST)
4.	HL7’s Bulk FHIR call from de-identified clinical data warehouse (TBD JHU/NCATS?)
5.	FHIR to BRIDG mapping (BRIDG to FHIR mappings are complete) (TBD?)
6.	Retest FDA Gateway Data Validation - File transformation in order to successfully submit non-study data (CDISC SDTM) (FDA?)
7.	Implement Palantir Business Intelligence for Data Results -Data received at the FDA will be imported into Palantir Business Intelligence software for further analysis and insight
FHIR Extraction Advantages
1.	Reduces loss of data both granularity and integrity
2.	Decrease complexity of cross data model and data base translation
3.	Uses HL7 and ISO data standards

 
Figure 1: FHIR Extraction allows more comprehensive data pull that from CDMs

## Phase I: CDMH Project (Completed)
The initial project called CDMH, focused on data harmonization of the four Common Data Models. Four outbound queries were generated from each CDMH query; one for each common data model.   Inbound results from the four CDMs were transformed into a single harmonized model where aggregate results could be visualized and / or exported as CSV and CDISC SDTM files.

Figure 2: CDMH Project
CDMH Project focused on data transformation from and to the 4 CDMs

### Phase I: CDMH Project Assets Created and available

**Architecture Design and Software development:**
* •	Architectural Approach
* •	Query Builder 
* •	Query Transformer (When complete will transform a CDMH query to the 4 CDMs)
* •	CDMH Database (Based on a subset of BRIDG)
* •	CDMH Reference Database
* •	Results Receipt and Ingestion
* •	SDTM export

**Transformational Mapping:**
* •	CDMs-to-BRIDG mapping
* •	CDMH/BRIDG-to-SDTM mapping
* •	Controlled Terminologies
* •	RxNorm to NDC

**PCOR Research Community Support:**
* •	Registration of cross-mappings to NCI Enterprise Vocabulary Service (EVS)
* •	BRIDG updated with CDMH Data Elements 
* •	Education and Data Governance
 
## Phase II: Pluri-Potent FHIR Common Data Model
Functional Proposal Summary – Red lines = Proposed Functionality (Grey Completed)
1. Query Translator creates a universal “FHIR Query” based on the query built on the CDMH database
2. Institution runs FHIR query against de-identified FHIR data warehouse. (line from FHIR query to De-identified FHIR Server API)
3. FHIR to CDMH/BRDG Transformation
4. Optional: CDM exposure to FHIR Query Plug-In
5. Optional: Business Intelligence for end users 
6. Optional: FHIR Terminology Service used for multiple purposes including query builder, CDM Plug-In
7. Agent local administration of inbound and outbound and local ETL process (not shown below)
 
![sss](https://i.ibb.co/LZBkCx9/EMR-to-FDA.jpg)
## Project Outline
### Step 1 Investigator builds query and forwards to data partners
1.	Investigator uses CDMH Query Builder to define the query (available for use)
2.	Query Translator transforms the query into a FHIR resource calls [NCATS/Adeptia?]
a.	Question: should we continue to enhance the existing JavaScript query interface?
3.	Provide query to data partner(s) by placing it in a folder using the appropriate secure protocol (e.g., TLS, sFTP) [TBD]
a.	Can we use the existing sFTP or do we need to move toward an alternative like TLS?
4.	Authentication/Authorization [TBD]
a.	Can we use native auth, vs OAuth2 vs logins.gov?

 


### Step 2 Local Institution/Data Partners processes FHIR Query
1.	The local institution processes the FHIR query via one of the following options;
a.	Option 1. Direct FHIR Search of identified clinical data warehouse (https://hl7.org/fhir/search.html) Query is run against the institution’s data warehouse (identified data). And de-identification is accomplished within the query limiting the transfer of PHI.  
1.	Note: This may be politically much less appealing to the local CIO because of fear of a data breach.
b.	Option 2:  Creation of a de-identified FHIR Research data warehouse.  A Bulk FHIR data request is run against the institution’s identified data warehouse pulling all data into a FHIR de-identified server (https://github.com/smart-on-fhir/fhir-bulk-data-docs/blob/master/export.md).  The bulk load or the FHIR data warehouse must be repeated on a regular basis (~ every night) in order to update the information.   is automatic The FHIR query is run against the institutions de-identified FHIR Sever.
1.	Note: Preferred option because it removes some institutional roadblocks for data access.



2.	The de-identified result set is encrypted and transmitted using the FHIR Bulk Data Export standard or analogous approach such as sFTP, etc.  See: https://www.hl7.org/documentcenter/public_temp_55017B08-1C23-BA17-0C6E8EAF09AE3EF0/calendarofevents/himss/2018/HL7%20FHIR%20Bulk%20Data%20API.pdf

Step 2 Continued: Create a De-identified FHIR Server API wrapper for the Local Data Warehouse.
De-identification Process - Create a HIPPA / Safe Harbor compliant de-identification service that will consume search or bulk query results and will remove, encrypt, or obfuscate identifying attributes within resources and will recognize and remove small result groups that may provide identification by their uniqueness. [TBD?]
a.	Note de-identification resources
i.	MITRE MIST (MITRE Identity Scrubber Toolkit) created a de-identification process. https://www.mitre.org/research/technology-transfer/open-source-software/mist-mitre-identity-scrubber-toolkit-version-13  This is potentially available to HHS as an open source project 
ii.	IBM created a de-identification process for another project for the FDA in the past.  We need to check if this algorithm is available to use in this project. [FDA can confirm availability?]
iii.	Travis May, CEO of Datavant. They have developed algorithms that remove identifying patient data from clinical records and can merge a patient's data from different clinical data sets.
iv.	
2.	FHIR Server - Build FHIR Server using HL7 Bulk FHIR to create a research data warehouse.  The assumption is that EPIC EMR support FHIR Search API (http://www.hl7.org/fhir/search.html) and/or the FHIR Bulk Data API (https://github.com/smart-on-fhir/fhir-bulk-data-docs). [TBD JHU?]
a.	Note initial pull will be limited to cancer use case and/or US core. 
 



 
###  Step 3 FHIR Result Exports:  BRIDG/CDMH and CSV 
1.	Mapping of FHIR Query Results to BRIDG/CDMH for FDA
a.	Note: BRIDG-to-FHIR mappings were created for the first phase of the CDMH project and should be used to inform the FHIR to BRIDG mapping.  {FDA can provide mapping document] [TBD /FDA?]
b.	Note: The BRIDG data model may need to be altered to support the FHIR resources.  Initial FHIR resources are identified form the original cancer use case.  These changes would need to be balloted through HL7 [FDA?]
2.	CSV/FHIR Export for Investors
a.	CSV/FHIR format export is a general export format more that can imported into common tools like excel or SAA or R for further analysis [Adeptia/TBD]


 

 

###  Step 4 Common Data Model to FHIR Adapter (Optional Proposal) 
Common data model providers represent a very large investment by the federal government.  In addition, they have established networks and strong relationships to large data partners.  Forging alliances with the CDM providers, while at the same time helping them transition to newer technologies, would be a good use of resources.  My ask is can we build a CDM-specific ‘adapter’ that exposes CDM data to a FHIR query.  The Adapter pulls data from the original CDM into a FHIR representation of the specific model. The advantages for the CDM partners are that it lowers their own multiple query creation burden because now their propriety models can be accessed through a single FHIR API call.  In addition, for institution that do not have a de-identified FHIR server their support of one of the existing CDMs can be leveraged.  

Note though the FHIR API will be capable of being run against an existing CDM, the CDM results will be limited by the existing data models structure


 

###  Step 5 Local Institutional Agent 
•	The “Agent” is a local tool that resides on the institution’s server and is needed because each institution will want dashboard where they control the local processing of federated data calls.  In addition, there is a need to distribute local ETL functionality as well as local business rules to insure the FHIR server’s distribution and functionality.
1.	Proposed Agent Functionality (still in the planning phase.) [Adeptia?].  
•	Local Institution Dashboard to manage query’s and outbound data
•	Local ETL for institution specific data values
•	Exe. For creation of FHIR server and de-identification process
•	Business Rules for data access 
 

### Step 6 Results are sent from local institution directly to FDA Gateway via SDTM
1.	Re-Test existing generation of SDTM file for FDA Enterprise Gateway submission. Retesting is needed because the data is now being converted from FHIR to CDMH (BRDIG) which could have impacted previous work (FDA?)
2.	Palantir business intelligence and reporting platform deployment. Palantir platform, ‘Foundry’ brings word class business intelligence to the data derived from the query results.  As part of Phase II, the resulting data sets derived from the FHIR queries will go to the FDA Enterprise Gateway and be ingested by Palantir, where users will have access to the tools and analytics contained in the Foundry. (Palantir)













 


Appendix HL7 relevant projects
1.	Synthetic Data Sets/ FHIR servers: http://wiki.hl7.org/index.php?title=Publicly_Available_FHIR_Servers_for_testing
2.	Argonaut Project http://argonautwiki.hl7.org/index.php?title=Main_Page
3.	Smart on FHIR:  https://smarthealthit.org/

Other HlL7 Projects
•	Touchstone NLP project: https://www.healthit.gov/techlab/ipg/node/4/submission/156
•	Clinical Decision support and CDS hooks: https://cds-hooks.org/quickstart/
•	Terminology Services: https://www.hl7.org/fhir/terminology-service.html