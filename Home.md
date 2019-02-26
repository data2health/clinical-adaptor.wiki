## Title: 
EMR RWD FOR FDA REGULATED SUBMISSION AND CLINICAL RESEARCH

### Proposal: 
Use the FHIR Resource model to enhance the existing CDMH infrastructure for the collection of Real World Data (RWD) from EHR for line level STDM data submission to **FDA**

### Objective: 
Extend Phase I CDMH project to develop a prototype that uses the HL7 FHIR Resource model as the “Lingua Franca” of the data flow between de-identified patient clinical data from EHR/EMR to the FDA in support of FDA's 21st Century Cures for RWD initiative.
1.	Reduce loss of data integrity and granularity (see FHIR vs CDM image),
2.	Decrease complexity and eliminate need to build separate queries for each data model and proprietary database for all existing common data models (CDMS)
3.	Reduce CDM data mapping curation and maintenance by implementing HL7 FHIR standards. 

## Proposed Data Flow:  
EHR > De-identification > ETL to FHIR > FHIR to BRIDG > ETL to SDTM > FDA Submission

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

## Phase I; CDMH Project 
The existing project called CDMH, focused on data harmonization of the four Common Data Models. Four outbound queries were generated from each CDMH query; one for each common data model.   Inbound results from the four CDMs were transformed into a single harmonized model where aggregate results could be visualized and / or exported as CSV and CDISC SDTM files.

 
## Figure 2: 
CDMH focused on data transformation from and to the 4 CDMs
Phase I: Assets Created and available from CDMH project
Architecture Design and Software development: 
•	Architectural Approach
•	Query Builder 
•	Query Transformer (When complete will transform a CDMH query to the 4 CDMs)
•	CDMH Database (Based on a subset of BRIDG)
•	CDMH Reference Database
•	Results Receipt and Ingestion
•	SDTM export
Transformational Mapping: 
•	CDMs-to-BRIDG mapping
•	CDMH/BRIDG-to-SDTM mapping
•	Controlled Terminologies
•	RxNorm to NDC
PCOR Research Community Support: 
•	Registration of cross-mappings to NCI Enterprise Vocabulary Service (EVS)
•	BRIDG updated with CDMH Data Elements 
•	Education and Data Governance

 

## Phase II: Functional Proposal Summary – Red lines = Proposed Functionality (Grey Completed)
1. Query Translator creates a universal “FHIR Query” based on the query built on the CDMH database
2. Institution runs FHIR query against de-identified FHIR data warehouse. (line from FHIR query to De-identified FHIR Server API)
3. FHIR to CDMH/BRDG Transformation
4. Optional: CDM exposure to FHIR Query Plug-In
5. Optional: Business Intelligence for end users 
6. Optional: FHIR Terminology Service used for multiple purposes including query builder, CDM Plug-In
7. Agent local administration of inbound and outbound and local ETL process (not shown below)
 
 
## Proposal
Step 1 Investigator builds query and forwards to data partners
1.	Investigator uses CDMH Query Builder to define the query (available for use)
2.	Query Translator transforms the query into a FHIR resource calls [NCATS/Adeptia?]
a.	Question: should we continue to enhance the existing JavaScript query interface?
3.	Provide query to data partner(s) by placing it in a folder using the appropriate secure protocol (e.g., TLS, sFTP) [TBD]
a.	Can we use the existing sFTP or do we need to move toward an alternative like TLS?
4.	Authentication/Authorization [TBD]
a.	Can we use native auth, vs OAuth2 vs logins.gov?

 


## Step 2 Local Institution/Data Partners processes FHIR Query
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
 



 
## Step 3 FHIR Result Exports:  BRIDG/CDMH and CSV 
1.	Mapping of FHIR Query Results to BRIDG/CDMH for FDA
a.	Note: BRIDG-to-FHIR mappings were created for the first phase of the CDMH project and should be used to inform the FHIR to BRIDG mapping.  {FDA can provide mapping document] [TBD /FDA?]
b.	Note: The BRIDG data model may need to be altered to support the FHIR resources.  Initial FHIR resources are identified form the original cancer use case.  These changes would need to be balloted through HL7 [FDA?]
2.	CSV/FHIR Export for Investors
a.	CSV/FHIR format export is a general export format more that can imported into common tools like excel or SAA or R for further analysis [Adeptia/TBD]


 

 

## Step 4 Common Data Model to FHIR Adaptor (Optional Proposal) 
Common data model providers represent a very large investment by the federal government.  In addition, they have established networks and strong relationships to large data partners.  Forging alliances with the CDM providers, while at the same time helping them transition to newer technologies, would be a good use of resources.  My ask is can we build a CDM-specific ‘adaptor’ that exposes CDM data to a FHIR query.  The Adaptor pulls data from the original CDM into a FHIR representation of the specific model. The advantages for the CDM partners are that it lowers their own multiple query creation burden because now their propriety models can be accessed through a single FHIR API call.  In addition, for institution that do not have a de-identified FHIR server their support of one of the existing CDMs can be leveraged.  

Note though the FHIR API will be capable of being run against an existing CDM, the CDM results will be limited by the existing data models structure¬¬¬¬


 

## Step 5 Local Institutional Agent 
•	The “Agent” is a local tool that resides on the institution’s server and is needed because each institution will want dashboard where they control the local processing of federated data calls.  In addition, there is a need to distribute local ETL functionality as well as local business rules to insure the FHIR server’s distribution and functionality.
1.	Proposed Agent Functionality (still in the planning phase.) [Adeptia?].  
•	Local Institution Dashboard to manage query’s and outbound data
•	Local ETL for institution specific data values
•	Exe. For creation of FHIR server and de-identification process
•	Business Rules for data access 
 

## Step 6 Results are sent from local institution directly to FDA Gateway via SDTM
1.	Re-Test existing generation of SDTM file for FDA Enterprise Gateway submission. Retesting is needed because the data is now being converted from FHIR to CDMH (BRDIG) which could have impacted previous work (FDA?)
2.	Palantir business intelligence and reporting platform deployment. Palantir platform, ‘Foundry’ brings word class business intelligence to the data derived from the query results.  As part of Phase II, the resulting data sets derived from the FHIR queries will go to the FDA Enterprise Gateway and be ingested by Palantir, where users will have access to the tools and analytics contained in the Foundry. (Palantir)













 
Phase III Prospective RWD Research (incomplete section)
This would be a potential area collaboration with NCATS TIN, FDA and Transcelerate
1.	New CRF/forms builder module
a.	Data elements will be cross mapped to both regulatory trials using CDASH and Real-World Data from EMR’s using HL7 value sets
2.	EMR integration:
a.	CRF will interface with EHR and clinician workflow through HL7 CDS Hooks

 

Appendix Contacts
IBM
1.	Alexander (Sasha) Ananiev alexander@myarch.com
2.	Hastak, Smita (FDA/CDER) (CTR) Smita.Hastak@fda.hhs.gov
JHU
1.	Harold Solbrig solbrig@jhu.edu
2.	Christopher Chute chute@jhu.edu
NCATS 
1.	Gersing, Kenneth (NIH/NCATS) [E] kenneth.gersing@nih.gov
2.	Deacy, Mariam (NIH/NCATS) [E] mariam.deacy@nih.gov
3.	Schick, Lisa (NIH/NCATS) [C] lisa.schick@nih.gov
4.	Hemadri, Raju (NIH/NCATS) [C] raju.hemadri@nih.gov
Adeptia
1.	Sandeep Naredla sandeep.naredla@adeptia.com
2.	Krishna Kumar krishna.kumar@adeptia.com
FDA
1.	Rocca, Mitra (FDA/CDER) mitra.rocca@fda.hhs.gov
2.	Gordon, Gideon (Scott) Gideon.Gordon@fda.hhs.gov
CDC (Potential)
ASPE proposal – interested in working with registries 
1.	Michaels, Maria (CDC/DDPHSS/OD) <ktx2@cdc.gov>
Transcelerate (Potential)
Interested in the CDS hooks prospective project and incorporation of FHIR into study template
1.	Rob DiCicco rob.dicicco@transceleratebiopharmainc.com


Appendix HL7 relevant projects
1.	Synthetic Data Sets/ FHIR servers: http://wiki.hl7.org/index.php?title=Publicly_Available_FHIR_Servers_for_testing
2.	Argonaut Project http://argonautwiki.hl7.org/index.php?title=Main_Page
3.	Smart on FHIR:  https://smarthealthit.org/

Other HlL7 Projects
•	Touchstone NLP project: https://www.healthit.gov/techlab/ipg/node/4/submission/156
•	Clinical Decision support and CDS hooks: https://cds-hooks.org/quickstart/
•	Terminology Services: https://www.hl7.org/fhir/terminology-service.html

Appendix Cancer Use Case
ICD-9

SELECT count(prescribing.patid),prescribing.patid,prescribing.rx_quantity,    
      prescribing.raw_rx_med_name,diagnosis.dx,diagnosis.dx_type
  FROM public.prescribing Inner Join public.diagnosis on prescribing.patid=diagnosis.patid where diagnosis.dx in ('017.6','255.4','255.41','359.5','281.0','701.0','273','279.00','279.04','279.2','279.06','704.01','277.3','27.39','277.3','713.0','425.7','713.07','337.1','359.6','517.8','357.4','582.81','581.81','583.81','277.31','720','720.0','721.6','720.2','583.89','289.81','286.53','571.42','389.15','711.2','711.20','711.29','711.22','711.23','711.24','711.21','711.26','711.25','711.28','616.51','711.27','136.1','694.5','694.6','694.61','694.2','694.60','086.0','086.1', '086.2','V75.3','425.8','357.81','694.6','694.61','694.60','370.52', '379.51','283.0','283.2','746.86', '593.9','074.23','422.0','422.91','710.1','732.1','55','555.9','555.0','555.1','694.0','694.2','694.5','684','710.3','701','710.4','710.3','701','710.4','710.3','701','710.4','710.3','701','710.4/710.4','710.3','359','728.19','517.8','341.0','695.4','373.34','710.0','289.81','286.5','517.8','323.81','795.79','411.0','420','429.4','283.2','617','617.6','617.8','617.9','617.0','617.1','617.2','617.4','617.5','617.3','512.82','622.8','621.8','236.0','893','V87.43','530.13','728.89','695.2','017.1','017.10','010.8','017.11','017.13','017.14','017.15','017.16','713.3','091.3','273.2','287.32','283.0','729.1','516.3','516.31','714.81','516.30','446.5','446.5','359.6','80', '582', '580.8', '582.8', '580', '580.89', '580.9', '582', '582.1', '582.2', '582.89', '582.9', '580.4', '582.4', '581.1', '581.2', '580.81', '582.81', '581', '583.2', '581.3', '583','583.1' ,'581.89', '583.4', '581.9', '583.89','002.0', '016.0', '250.4', '032.89', '039.8', '070.9', '072.79', '084.9', '090.5', '091.69', '095.4', '098.19', '098.39', '274.1', '277.39', '403.9', '421', '446.0', '446.21', '581.81', '583.6', '583.7', '583.81', '583.9', '590.8', '710', '249.4', 'V18.69','446.21','446.4','242.0','357.0','245.2','283.0','287.0','646.8','279.00','583.9','567.82','359.71','560.89','595.1','714.3','710.3','446.1','358.1','447.6','697.0','701.0','372.39','694.8','710.0','583.81','386.00','446.0','710.8','370.07','696.2','340','358.00','729.1','341.0','694.6','377.30','719.3','279.49','334.9','349.89', '351.8','363.21','353.5','694.4','323.61','281.0','273.8','446.0','725','710.4','571.6','576.1','696.1','696.0','284.8','686.01','443.0','099.3','337.20','099.3','733.99','333.94','593.4','390','714.0','135','258.1','379.0','710.1','710.2','333.91','421.0','348.39','360.11','446.7','446.5','287.31','378.55','341.2','556.9','710.9','364','447.6')
  and rx_quantity >30 Group by prescribing.patid,prescribing.rx_quantity,    
      prescribing.raw_rx_med_name,diagnosis.dx,diagnosis.dx_type;


ICD-10

SELECT count(prescribing.patid),prescribing.patid,prescribing.rx_quantity,    
      prescribing.raw_rx_med_name,diagnosis.dx,diagnosis.dx_type
  FROM public.prescribing Inner Join public.diagnosis on prescribing.patid=diagnosis.patid where diagnosis.dx in ('E27.1', 'A18.7', 'G73.7', 'D51.0','D80.0', 'D80.1','L63','L63.8','L63.9','L63.0', 'L63.1','L63.2','E85','E85.9','E85.2','E85.4','E85.8','E85.89','E85.0','E85.1','E85.3', 'E85.8','E85.81','E85.82','I68.0','G63','H42','I43','H42','I43','J99','K77','G99.0','N08','G99.8','D77','L99','N29','I79.8','M14.8','G73.7','G32.8','M45','M45.0','M45.1','M45.2','M45.3','M45.3','M45.4','M45.4','M45.5','M45.6', 'M45.7','M45.8', 'M45.9','M08.1', 'J99','D68.61','K75.4','E06.3','E31.0','K75.4','D89.82','D59.0','D59.1','M30-M36','D68.311','E10','D27.1','E35.9','D69.0','E06.9','L30.8','M35.2','N77.0','L12.0','L12.9','L12.1','L12.2','B57','B57.2','B57.30','B57.40','B57.5','B57.3','B7.4','B57.0','B57.1','B57.31','B57.32','B57.41','B57.42','B57.39','B57.49','Z11.6','M86.31' , 'M86.311', 'M86.312', 'M86.319', 'M86.32' , 'M86.321', 'M86.322', 'M86.329', 'M86.33', 'M86.331', 'M86.332', 'M86.339', 'M86.3', 'M86.341', 'M86.342', 'M86.349', 'M86.35', 'M86.351','M86.352', 'M86.359', 'M86.36' , 'M86.361', 'M86.362', 'M86.369', 'M86.37', 'M86.371', 'M86.372', 'M86.379', 'M86.38', 'M86.39','L12.1', 'L12.9','H16.32', 'H51.8','D59.1', 'D59.6','Q24.6','I52','H49.81','B33.22','M34.1','M34.9','K50' ,  'K50.0',   'K50.00',  'K50.01',   'K50.011',  'K50.012',  'K50.013',  'K50.014',  'K50.018',  'K50.019', 'K50.1',   'K50.10',  'K50.11',   'K50.111',  'K50.112',  'K50.113',  'K50.114',  'K50.118',  'K50.119',  'K50.8', 'K50.80',  'K50.81',   'K50.811',  'K50.812',  'K50.813',  'K50.814',  'K50.818',  'K50.819',  'K50.9',  'K50.90', 'K50.91',  'K50.911', 'K50.912', 'K50.913', 'K50.914', 'K50.918', 'K50.919','L13.0','L12.2', 'K90.0','L12.0','M33.0','M33.1', 'M33.03', 'M33.13', 'D49.9', 'M33.90', 'M36.0','M33.20','M33.21','M33.22','M33.29','M33.2','I27.21','M33.90','M61.10','G36.0','H01.121','H01.122','H01.123','H01.124','H01.125','H01.126','H01.129','L93.0', 'H01.12', 'D68.62', 'M32.10','M32.9', 'L93.1', 'L93.2', 'M32.0', 'M32.11', 'M32.12','M32.13','M32.14','M32.15', 'M32.8', 'M32.19', 'D68.312','R76.0','I24.1','97.0','N80.0','N80.1','N80.2','N80.3','N80.4','N80.5','N80.6','N80.9','N80.8','J93.12','D39.0','K20.0','M35.4','L52', 'M14.8','A18.4','D89.1', 'J99','D69.41','M79.7','J84.112', 'J84.10','M31.5', 'M31.6','M31.5','M31.6', 'G73.7','N04.2','N04.7','N06.2','N06.7','N04.5','N06.5','N00.2','N00.5','N00.7','N03.2','N03.5','N03.7','N04.3','N04.4','N05.2','N05.5', 'NO05.7','N06.3','N06.4','N07.2', 'N07.5','N07.7','N00.3','N00.4','N00.4','N01.2','N01.5','N01.7','N02.2','N02.5','N02.7', 'N03.3','N03.4','N05.4','N08','N07.3','N07.4','N01.3','N01.4','N02.3','N02.4','N04.6','N04.8','N06.6','N06.8','N00.6','N00.8','N03.6','N03.8','N05.6','N05.8','N01.6','N01.8','N02.6','N02.8','N07.6','N04.1','N06.1','N00.1','N03.1','N05.1','N01.1','N02.1','N07.1','A40','C90.0','D57','N00','N05','N07','A01.09','A41.9','A50.59','B52.0','B65.9','B78.9','C88.0','C90.00','D59.3','D65','D69.0','D89.1','E11.9','E75.21','E78.6','E85.4','I33.0','M31.0','M31.1','M31.31','M31.7','M32.14','N00.9','N01.9','N03.9','N05.0','N05.9','M31.0','E05.0','G61.0','E06.3','D55-D59','D69.0','O26.4','D80','G72.41','K50-K52','N30.1','M08','M30.3','G73.1','L43','L90.0', 'N90.4', 'N48.0','H10.51','L93','M32','H81.0','M31.7','M35.1','H16.05','L41.0','G35','G70.0','G47.4','G36.0','L12.1','H46','M12.3','H30.2','G54.5','L10','D51.0','D51.0','M30.0','M35.3','M33.2','K74.3','L40','L40.52','D60','D60','L88','I73.0','G90.5','M02.3','M02.3','M94.1','G25.81','I00-I02','M05', 'M06','D86.85','E31.0','H15.0','M34', 'L94','M34', 'L94','M35.01','G25.82','I33','M31.4','M31.4','M31.4','M31.5', 'M31.6','D69.3', 'M31.1','G37.3','K51','H35.06')
  and rx_quantity >30 Group by prescribing.patid,prescribing.rx_quantity,    
      prescribing.raw_rx_med_name,diagnosis.dx,diagnosis.dx_type;

