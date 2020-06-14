# 1. Document Introduction

  
## 1.1 Project overview

The AEC Project Control Room is an Innovate UK grant funded project delivered in conjunction with our partner organisations Mace UK, 3DRepo, Mission Room, Imperial College London &amp; University College London.

The key aims of this project are to digitise the end to end design, planning and operation of 3 demonstrator projects, using an interactive (and as near real time) digital control room.

The goal is to provide intelligent project decision support, reducing re-work, increasing productivity and applying learnings and reporting to enhance all future projects through lessons learned and unparalleled access to project intelligence.

Vision

Our vision is better project control to improve the performance of construction in UK infrastructure through increased transparency and project benchmarking. We will create a scalable AEC Production Control Room delivering a standardised approach to Business Intelligence (BI) and project metrics visualisation. This will eventually get deployed across the Department for Transport&#39;s (DfT&#39;s) project portfolio under the wider Living Lab initiative with partners Mace, Costain and Dragados, and clients HS2, Heathrow and Highways England among others.

All project partners, including clients, have examples of management reporting but share a consistent challenge. One-off project-specific solutions, that are neither repeatable nor scalable. This is underpinned by the industry suffering from complexity of exchanging, aggregating and analysing Project Management and Control Information. Such complexity prevents high-frequency, fact-based and data-centric project management.

Unfortunately, barriers to adoption and implementation of BI in the construction industry relate to:

A high number of parties involved in programmes and construction

1. projects that require countless data exchanges;
2. Project-driven nature of construction which provides a time-limited
3. period for implementation before disbanding;
4. Adversarial and contractual culture of the industry which prevents collaborative work.

## **Objectives**

AEC Production Control Rooms will deliver a single focal point for any project with data accessible anytime over the Internet. At a physical location within the site office, touch-enabled projectors (MissionRoom) will display comparable project metrics such as EIR and RFI Coordination (3DRepo); Health &amp; Safety (i3P SafetiBase); Evidence-based Task Management (eviFile); Business Intelligence (PowerBI); 4D Planning (Synchro); etc., (full list in Q2). With the help of academic partners UCL and Imperial College, the project will focus on presentation of data so that correct informed decisions can be made within the construction process early on. Internal and external industrial partners will provide three live construction projects onto which the approach will be demonstrated.

**Focus**

The main areas of focus will be:

- Development and installation of three site-mounted physical Control Room demonstrators at Heathrow, HS2 Euston and A303 Highway by SME partner Mission Room;
- Installation of fourth physical master Control Room at DfT HQ in Whitehall.
- Deployment of a centralised data cloud for individual projects avoiding siloed information by SME partners 3DRepo and eviFile;
- Novel open source data aggregation and filtering interface by Mace, Costain and SMEs;
- Academic research establishing the industry business model transformation required. Plus RoI, impact and case studies for business exploitation upon completion by UCL and Imperial College.

<p>

- Go Live 1 (GL1) in Sept 2020 – Delivering a pilot control room for client x
- Go Live 2 (GL2) in Jan 2021 – Delivering a pilot control room for client y
- Go Live 3 (GL3) in May 2021 – Delivering a pilot control room for client z
- Publishing papers and exploitation plans for future Control Projects from July 2021

  
## 1.2 Solutions Architecture

This document is designed to envision the end solution, connecting the capabilities available in the proposed software stack and solutions already taken to market by eviFile, 3DRepo and Mission Room.

This document will also explore the gaps in these product offerings that are to be developed to meet the brief and satisfy the objectives agreed by Mace and the partners referenced above to provide the most effective solution possible. This process will also take into the account the different project parameters required to deliver against projects x, y &amp; z.

Below is a high-level overview of how the Control Room stack architecture will operate utilising current production-ready solutions.

The aim of this discovery document is to specify the art of the possible, the needs the solution will satisfy and also the delta which will be developed to bring these 3 distinct applications into a composite solution designed to deliver the demonstrator projects as well as provide a blueprint for future, & quot;digital-ready projects&quot;

  
## 1.3 Document Purpose

The purpose of this document is to:

- Detail common application data flow across all 3 demonstrator programmes.
- Detail the components and interfaces to be created and configured for delivering a core set of tools and how they interface with each other
- Gaps and areas of focus to get to an MVP solution
- Document assumptions made for this integration work.
- Identify the patterns appropriate to the solution
- Specify the future roadmap of what needs to be developed to get the composite solution ready for delivery on the demonstrator programmes


# 2. Related Documentation



<table>
<thead>
<tr>
<th><h3>Document Title</h3></th> <th><h3>Document Link</h3></th> <th><h3>Document Purpose</h3></th></tr>
<tr>
<th>Functional Requirements Specification</th> <th>To be added</th> <th>Functional Requirements and logical definition of data.</th> <tr>

<th>Architectural Brief</th> <th>To be added</th> <th>An assessment of the business need and supporting technical information for the integration e.g. volumetrics.</th> <tr>

<th>Technical Discovery Document</th> <th>To be added</th> <th>Technical analysis and findings where applicable for existing implementation. Used to inform technical and functional documents</th> <tr>

<th>Data Mappings Document</th> <th>To be added</th> <th>Spreadsheet containing mappings of source to target.</th><tr>

<th>Unit Test Confirmation</th> <th>To be added</th> <th>Handover document from developers to the Test Team, verifying which unit tests were performed or missed.</th> <tr>

</table>

# 3. Solution Design

This section details the required flow, components and behaviour necessary to satisfy the functional and non-functional requirements. Assumptions and dependencies are listed to provide context to what informed the technical design.

  
## 3.1 Assumptions

### There are assumptions that:

- The purpose of this composite solution is to deliver against the key objectives of this Control Room demonstrator
- 3DRepo will handle all of the visualisation of 3/4D Models through their cloud application
- eviFile will manage all field data collection and integration of this data with the PowerBI reporting engine
- Mission Room will manage all of the hardware requirements for the physical demonstrator installation
- New database schema will be created for every client within the project partner ecosystem, with an instance per project to enable custom reporting requirements
- The flow of Data will be as described in the architecture overview. The user can not add data using the reporting engine, this will be managed through the composite applications.
- User will have the permission to export all data through PowerBI as the principal reporting tool
- All reports will be configured manually for every new client account created and can be customised for each demonstrator (TBC)

  
## 3.2 Dependencies

### This AEC demonstrator solution is dependent upon:

- All interfaces and connections being available between all applications and associated connections and access points within each demonstrator site
- All hardware and software minimum requirements can be met (see dedicated section below)
- Standard reporting interfaces and design/planning formats are met to ensure a smooth flow of data from design into planning and then into construction, to enable project setup reusability

Hardware &amp; Software specification questions

  
## 3.3 Considerations outside the scope of the project

- Further feature developments not already within scope of each product&#39;s current production capability

  
## 3.4 Logical Application Flows

This section provides a visual summary of existing technical solutions and the proposed future state.

    
### 3.4.1 eviFile - Current State

![](https://raw.githubusercontent.com/aecpcr/aec-production-control-room/master/image/eviFile_Current%20State.png)
  
## 3.5 Composite Design

This section details the communication methods, file formats, 3rd party systems, sequence of data transfers, and error handling or communication breakdowns between systems. The intent is to describe the interactions and dependencies between systems.

    
### 3.5.1 Communication Protocols

Power BI uses REST API for integration. The communication flows as shown below

![](https://raw.githubusercontent.com/aecpcr/aec-production-control-room/master/image/Screenshot%202020-06-14%20at%2019.09.40.png)

    
### 3.5.2 3D Repo Systems
    
### 3.5.3 Mission Room Systems
    
### 3.5.4 eviFile Systems

The systems and technologies which need to interact for this integration are:

- Power BI Desktop
- Power BI Cloud Services
- PostgreSQL Database
- Enterprise Power BI Gateway
- Azure Active Directory
- Azure Embedding Capacity

eviFile Architecture – Component Ecosystem

![](https://raw.githubusercontent.com/aecpcr/aec-production-control-room/master/image/Component%20Ecosystem.png)

eviFile Architecture – High Level

![](https://raw.githubusercontent.com/aecpcr/aec-production-control-room/master/image/Architecture%20%E2%80%93%20High%20Level.png)

Current State - Integrations
![](https://raw.githubusercontent.com/aecpcr/aec-production-control-room/master/image/Current%20State%20-%20Integrations.png)

Future State - Integrations

![](https://raw.githubusercontent.com/aecpcr/aec-production-control-room/master/image/Future%20State%20-%20Integrations.png)
    
### 3.5.5 Frequency and duration

Each client will have a separate connected instance of both 3DRepo and eviFile as well as connectivity into a PowerBI reporting resource/database. Each reporting database will be updated on an ad-hoc basis dependent on client requirements. However, the report dataset in Power BI services will take minimum of 15 minutes to be refreshed.

  
## 3.6 Data Architecture

This section details design decisions relating to storage and classification of the data used in the integration.

    
###  Data Stores

| Ref | Data Store Type | Product | Exists? | Purpose |
| --- | --- | --- | --- | --- |
| **1.** | Main Database | PostgreSQL | Y | Holds Data for Web eviFile web application, |
| **2.** | Report Database | PostgreSQL | N | Holds Data for Power BI Reporting Services |
| **3** | File | Excel | N | Report&#39;s Details Such as Workspace ID, Report ID, Application ID etc., |

    
### 3.6.2 Data Quality

Data Provided by the Reporting Database is taken to be accurate. The content in the report is dependent on the accuracy of the Reporting Database. This may require correction in Power BI Desktop later, if a field was out of context.

    
### 3.6.3 Information Classification

Please refer the company&#39;s data production policy.

    
### 3.6.4 Database naming conventions

The following conventions are suggested, subject to restrictions on filename length.

A Table should consist of:

\&lt;Target\&gt;\_\&lt;Source\&gt;\_\&lt;Table Name\&gt;

Examples

    - RPT\_MD\_USERWithRole
    - RPT\_MD\_EviFileWithState

Composed of:

- RPT- Report Database
- MD-Main Database

    
### 3.6.5 Data lifecycle

To be added

    
### 3.6.6 Data locations

To be added

  
## 3.7 Key User Stories

This section covers the key user stories, systems and interactions that the proposed solution will cover to deliver the IUK Control Room

Scenario 1 - Designer

1. BIM Models are implemented in 3DRepo and linked into eviFile - with all tasks aligned with the plans (4D planning)
2. Designs are synched with eviFile and all design information is exchanged from the field through eviFile into 3DRepo to manage feedback and issue tracking
3. Design changes are updated and versions maintained between eviFile and 3DRepo and the correct data transfer is configured
4. All reports are updated on a daily basis in Power BI

| **User Story ID** | **User Story Title** | **User Story Description** | **Notes** |
| --- | --- | --- | --- |
| US.001
 | Federate Model | Planner opens all the BIM models and federates them (most likely in Solibri or Navisworks or 3D Repo) | Creates and shares the model with the wider project team |
| US.002 | Create Planning View | To connect the model to the plan and to deliver a 4D view of the programme | Through Synchro and potentially linked to BIM 360 field |
| US.003 | Create Relevant Planning Activities | Map out the design with the plan to create a pre-construction and construction based view |
 |
| US.004 | Export into a sub-plan and share | To deliver 2/6 and 8 week files for works to be completed via the construction manager | Delivering the key baseline priorities on a regular read to assess progress and re-adjust the main baseline |
| US.005 | Exporting/Data Access | Data can be exported and shared with the team construction team based on priority tasks and keeping the programme on schedule | Providing an overview at any point in time of actual progress versus plan |
| US.006 | Provide detailed design information in a visible tool | Enabling the construction team to work with the model to provide key guidance information, clash detection etc to avoid costly mistakes | Providing the control room with a linked 4D file, also connected with a real time field data collection tool, linked to both the model and the plan |
| US.007 | Access to real-time progress reporting | The planner will require a real time view on activities as they progress in the field, from the Control Room. This will include progress metrics, digital evidence (pictures/video), Inspection test plans and quality issues, as they happen, linked to the model | Greater visibility will increase quality, speed up decision making &amp; subsequently increase productivity. This will also handle RFi and NCR&#39;s in real time |
| US.008 | Track issues and remedial action required | As the user I want to flag so that all work carried out for an activity can be visible under a single model, linked to a WBS record. | The issue workflow will be measured and handled within the planning tool to ensure a value can be calculated on quality and against rework. |
| US.009 | Activity Allocation | The design tool should be able to link to automated task allocation for data to be captured on a connected mobile device on site, providing a visual view of all key points of interest | To provide real time updates and data feeds, directly back into the design &amp; planning tool and reporting engine. |

**Scenario 2- Planner**

1. Project plans updated in Power Project/P6 on a weekly basis by the planner (updates are passed back into the plans from eviFile in advance of this).
2. Plans are synched with eviFile for the following 4 weeks of activities, pushing activities to the right team members on site
3. Work packages are completed and evidenced in eviFile and that information flows back into the plans in real time
4. All reports are updated on a daily basis in Power BI

User Stories

| **User Story ID** | **User Story Title** | **User Story Description** | **Notes** |
| --- | --- | --- | --- |
| US.010
 | Create Project WBS | The planner needs to be able to utilise their preferred planning tool solution to create a WBS (Work Breakdown Structure) to cover the activities across an entire project. | Enables a complete, end-to-end view of all tasks that require completion across a baseline to ensure on time project delivery. This also includes estimates of each task and the ability to update actual time, costs &amp; materials required for each task. Provides a visual (Gannt view of the project from start to finish).. |
| US.011 | Create Reports | The selected package should be able to show progress and produce reports around progress (s-curve), digital earned value and at an individual task level.. | This ensures that the project can be effectively managed and decisions can be made based on retrospectively analysed completion data, issues, resources available and priorities to meet the baseline. |
| US.012 | Multiple User | The planning tool must have the capability to enable multiple users to view, edit and publish files to a web accessible location. | To provide complete visibility on current status of the project and to be displayed and reviewed in the control room |
| US.013 | API accessible | The project data file MUST be web accessible through an API to enable other applications to securely connect to it and work with the data the project file contains. | Disparate versions of the same file stored on multiple computers is not an option. A single version of the plan/schedule is required |
| US.014 | Exporting/Data Access | Activities and branches of the WBS will need to be linked or exported into third party applications such as eviFile/3DRepo. | To provide a coherent and interconnected project solution to drive the decision solution to be delivered by the Control Room |
| US.015 | Provide look ahead/behind data | There is a need to provide access to specific data cuts to power the planning process, such as 2/4/8 week look ahead files, used to do short to medium term task allocation and feedback. | The need to apply lessons learned, deviations to the base line as well as re-prioritising tasks based on issues, new findings and priorities is a key outcome of the Control Room |
| US.016 | Access to real-time progress reporting | The planner will require a real time view on activities as they progress in the field, from the Control Room. This will include progress metrics, digital evidence (pictures/video), Inspection test plans and quality issues, as they happen. | Greater visibility will increase quality, speed up decision making &amp; subsequently increase productivity. |
| US.017 | Track issues and remedial action required | As the user I want to flag further work or issues functionality so that all work carried out for an activity can be visible under a single linked WBS record. | The issue workflow will be measured and handled within the planning tool to ensure a value can be calculated on quality and against rework. |
| US.018 | Activity Allocation | The planning tool should be able to create automated task allocation for data to be captured on a connected mobile device on site. | To provide real time updates and data feeds, directly back into the planning tool and reporting engine. |

![](RackMultipart20200610-4-1ofz1vc_html_4630ce6285537193.png)

![](RackMultipart20200610-4-1ofz1vc_html_6345001f2474412.png)

![](RackMultipart20200610-4-1ofz1vc_html_4e9f8186952dfba.png)

Scenario 3 - Field User

1. Field users receive their current work packages on the mobile app and can update and close down all active work packages through to completion of the task (linked to WBS codes)
2. All evidence is captured and synched with the eviFile cloud platform to provide real time feedback and progress reporting
3. All reports are updated in real time and managed through the web platform to best support remote working and real time reporting

![](RackMultipart20200610-4-1ofz1vc_html_acf70e17ec5c38ae.gif)

eviFile

 ![](RackMultipart20200610-4-1ofz1vc_html_478ff8bd95a3b178.png)

Scenario 4 - Site/Construction Manager

1. Site/construction manager can access the AEC Control Room and have interactive access to the Planning Tool, BIM Models and eviFile reporting outputs (PowerBI)
2. Site/construction manager can adjust the plans and work packages in real time and can then resync those with eviFile and deploy to the field
3. eviFile will be the gateway to real time reporting on progress and planning
4. 3D Repo will be the graphical interface to site progress through the link to eviFile (as well as having standard task access to the eviFile dashboard
5. There will be therefore 3 distinct routes to navigate the data in the Control Room;
  1. From the planning tool linked to eviFile/3DRepo
  2. From 3DRepo linked to eviFile
  3. Through eviFile - linked into PowerBI

Construction / Site Manager

- I want to be able to view all work allocated to my site by WBS Code with visible start and end dates
- I want to be able to allocate work to site staff and contractors by WBS Code and track progress each day
- I want to log the plant type used and the hours spent using it for each WBS code activity
- I want to log which site staff or contractor has been working on a specific WBS code including the hours spent
- I want to log which site staff or contractor has been working on a specific WBS code including the hours spent
- I want to the ability to feedback if there are any delays or problems in completing tasks associated by WBS Code
- I want the ability to log down every person on site including contractors and visitors.
- I want to be able to log regular attendees on site via a staff list
- I want to know what permits and certifications every site member and visitor has
- I want to log against each site member when they had their site induction including a digital signature
- I want to log on a daily basis which site members attended toolbox talks, Wamitab, daily briefings etc.
- I want to be able to log what plant has been delivered to site, it&#39;s condition (including digital evidence), from which company and how long is has been hired for.
- I want my plant log to be visible and editable so I can manage plant in and out of site
- I want to be able to log H&amp;S incidents against the personnel log of the person who has an accident
- I want to understand if the plan has changed first thing on a morning
- I want to be able to log all accident and near misses, including who was involved, where it was and the remedial action being taken
- I want to be able to log all snags reworks and NCR&#39;s and this feedback to the plan to enable works to be re-planned if required

1.
# The end to end PPC Process (As-is)

[Taken from the attached document](mailto:https://drive.google.com/open?id=1Ueko72yVeGzY6VNFXtpwomL9AQOsrQIA)

![](RackMultipart20200610-4-1ofz1vc_html_391bae565363dd48.png)

High Level Overview

![](RackMultipart20200610-4-1ofz1vc_html_783e08d250682180.png)

**Data Flow Diagram**

- How does 2/8 week look ahead get broken into work packages and distributed?
- Is this done f2f and if so, does Power Project have the concept of a Work Package and resource allocation?
- Do Mace utilise PP in this way?
- Would we circumvent this process and synch work packages into eviFile and automate the reporting, DPA and issue management directly
- Then report back through PowerBI

1.
# Security and Access Control

  1.
## Interface Security

Access to the eviFile application will be secured via username/password and 2FA along with HTTPS provided by the existing Web application interface. It is reliant on correct configuration of user permission in Web application. Row Level Security (RLS) also can be applied while developing the report in Power BI Desktop.

  1.
## Authentication

Access to the eviFile application and Power BI services will rely on existing authorisation configured in eviFile &amp; Microsoft Portal.

  1.
## Audits, Logs and Monitoring

Access to the eviFile platform and any of the reporting outputs will be logged, and it can be viewed in eviFile Control Panel &amp; Power BI portal, or using PowerBICMlets.

  1.
## Access Control

The end user will need appropriate permission to access eviFile and any reports available and edit, delete or export any eviFile or report. It can be configured in the eviFile Control Panel or the Power BI platform based on the roles defined within eviFile.

A Client Admin user role should be used to grant permission to the users.

1.
# Build and Deployment

    1.
### Phase 1 – Requirements Discovery
 ![](RackMultipart20200610-4-1ofz1vc_html_325436111148f70a.gif)

The eviFile BI team compiles requirements via interviews, to uncover areas where BI needs are not being met within the scope of a business intelligence environment. This may include surveys and interviews to understand reporting and analytical needs.

Constraints related to time, budget, and staffing are identified which serve to drive the scope for this project.

 ![](RackMultipart20200610-4-1ofz1vc_html_19672ca7626d3db.gif)

    1.
### Phase 2 – Strategic Prototyping

Explicitly seek out feedback from stakeholders during prototyping sessions, for the purpose of solidifying requirements, needs, and use cases related to:

- Data sources, structure, completeness, complexity (data profiling)
- Semantic interface (field names, hierarchies, data groupings)
- Calculations and business rules
- Report layout
- Report interactivity needs (such as drill-down or drill-through)

    1.
### Phase 3 – Blueprinting

 ![](RackMultipart20200610-4-1ofz1vc_html_e4f8cb41d7b05991.gif)

With the information in hand that was learned from prototyping, an assessment of the most appropriate technologies can be conducted. The following factors affect technology decisions including:

New data source(s)

- A complete or partial data model, including naming conventions
- Rules for business calculations and hierarchies
- A proper way to visualize the data
- Use cases which will may influence security or deployment decisions
- Specific needs such as exporting, drill-down interactivity, or automated scheduling

 ![](RackMultipart20200610-4-1ofz1vc_html_f3cc884aba181917.gif)

Refinements to project scope and the project plan based on what was learned during prototyping sessions and the outcome of blueprinting activities.

 ![](RackMultipart20200610-4-1ofz1vc_html_6225d6d20e8aa0d9.gif)

    1.
### Phase 4 – Development

Development activities including data integration processes, data modelling, semantic layer, and security. Various on-premises and cloud data sources populate a data warehouse built in SQL Server using dimensional modelling principles. Master Data Services (MDS) augments and standardizes data in the data warehouse.

All calculations required for reporting are part of the Tabular model and are developed as DAX formulas. Row-level security is implemented within application roles for security of the data displayed on reports.

Power BI report views are created in Power BI Desktop and/or directly in the Power BI Service, typically leveraging the source data via live connection from the tabular model. In this situation, it is very important to expose all useful items in the page filters, so the report is useful for the greatest number of uses. Once the reports are published in the Power BI Service, a dashboard is created which focuses on the most important information.

 ![](RackMultipart20200610-4-1ofz1vc_html_e3900a98f1d468f4.gif)

The eviFile development and BI team works with business users for user acceptance testing within the standard Development =\&gt; Staging =\&gt; Production cycle. Purpose of this step is to confirm what was developed meets the business needs. This often includes one iteration of an overall solution, in an effort to frequently deliver small components of the solution.

Within the Power BI Service, relevant group workspace(s) are created, and membership is defined for each group to ensure only selected group members can view the reports and dashboards. Group setup and membership is handled by the eviFile BI Team.

The enterprise gateway is installed in the server environment to ensure that the connectivity functionality works as intended. Queries will pass the effective username which will invoke the roles set up in Web Application for implementing row-level security.

Preparation of documentation, in accordance with IT standards.

    1.
### Phase 5 – Support, Training, and Expansion
 ![](RackMultipart20200610-4-1ofz1vc_html_9daec5035650995f.gif)

At this point, reports and dashboards can be consumed by authorized users in the Power BI Service, via the Web applications.

Based on feedback received from business users, incremental improvements and enhancements can be introduced. This may mean an additional data source, a new calculation, or new reports.

Once value is being delivered, the solution remains being monitored. Ongoing training, support, and sharing of knowledge is important and should not be overlooked.

Page **1** of **29**