<details>
<summary>Deliverable 1: Project definition and Software Requirements Specification</summary>

# Deliverable 1: Project definition and Software Requirements Specification
## 1. Introduction
### 1.1 Purpose

The purpose of the Quote&Build project is to resolve an inefficient process happening in the construction company named OCIRAGA23 SAS. The action of creating project quotes for a client is usually done by hand, where this information is often misplaced, difficult to organize, and quoted prices might not be correct. Quote&Bluid aims to provide a place where engineers can quote projects, keep quotes organized, prices up to date, and have better overall visibility of project expenses. 

### 1.2 Scope

We will develop a web application named Quote&Build, which will provide engineers and financial administrators a unique place for creating, saving, and analyzing quotes. 
The main functions of the software include:
1. **Creating new project quotes:** Users will be able to create new project quotes while dividing them into the different construction phases.
2. **Modifying quotes:** The software will let users add new quotes to the different phases of the project.
3. **Completing phases:** Users will be able to input the start and end dates of every phase of the project.
4. **Analyzing quotes:** The software will provide users with different statistics of every project, displaying price by quote, phase, and project. Also, it is going to show how much time was required to complete a phase or project. 
All of these functions look forward to keeping information organized and letting users make clear decisions in the planning phase, based on the pricing and the time that has taken to complete the last projects. 

### 1.3 Product perspective
Quote&Build will be an independent web application. The project is going to use different technologies, starting with Django, which is going to be responsible for all the server-side logic, data processing, and communication with the database. 

We will use React for developing all the front-end interactions with the user. Tailwind CSS will be used for its ease at the moment of using CSS styling. Lastly, we are going to be using a relational database model, which MYSQL will be in charge of.
 
The interactions between these technologies mainly fall on Django. Django and React will act together, where the frontend, done with React, is going to be responsible for calling the APIs developed in Django. Therefore, Django will be responsible for communicating with MYSQL for all the CRUD operations related to the application. Lastly, Tailwind CSS and React will connect in a simple way, where Tailwind will help with styling our React views.  

#### System interfaces
The application runs in the latest version of Chrome browser on Windows, Linux, and Mac.
#### User interfaces
The application GUI provides menus, galleries, search bars, buttons, containers, filters, input fields, and tables, allowing for easy control by a keyboard and a mouse.
#### Memory
The application might work on a low-end device at start, while having 4GB of RAM might be sufficient. While the database grows, the system needs to do more calculations for fetching information and showing calculated data; the memory usage will increase, probably to 8-12GB of RAM.
#### Operations
The application will be deployed using Google Cloud, leveraging containerized deployment for scalability and ease of maintenance.

### 1.4 Product functions 
The Quote&Build system will include key functionalities to streamline the management of material quotes for construction projects. It will allow the users to create, save, and edit project quotes, define project phases with start and end dates, and automatically calculate the estimated time required for completion. It will store a database of materials and providers, enabling users to add new entries and filter or search by provider, material type, or project phase.  

All information will be centralized in a single digital platform, accessible and persistent across sessions, with intuitive navigation through dedicated views for quotes, projects, material, graphs, and providers. These features aim to reduce manual work, optimize response time, and improve construction project planning. 

### 1.5 User characteristics
The target demographic for Quote&Build is the construction business OCIRAGA23 SAS, which needs help when managing quotes for building materials, planning budgets, and analyzing data from previous constructions. It is expected that the user has, at a minimum, some technical knowledge regarding the business model; however, a higher-level education focused on engineering or some experience in the resource and materials management area is required to make full use of all the characteristics that the app provides.  

Also, it is focused on providing the administrators with all the data related to decision making, showing prices and time, helping them plan and identify the critical phases of the planning process.

### 1.6 Limitations

Provide a general description of any other items that will limit the supplier's options, including:  

a) Regulatory policies;  

The application is a guide for the accounting process, but no a document in the required format by the law, this means that must be interfered by a professional in the respective area (the accountant). 

According to Law 1581 of 2012 of Colombian data protection law, the system must handle data from the user and the enterprises in a secure way, which means that sensitive data shouldn't be published without permission  

 

b) Hardware limitations;  
The app can only be used with an internet connection from a supported browser, considering that the projects may take place in remote locations 

 

c) Interfaces to other applications;  

The application will have no third-party integrations.
 

d) Parallel operation; (NONE) 

 

e) Audit functions; 

The MVP must have a CRUD logging (when every action was done), but due to our limited cybersecurity knowledge, the app can be vulnerable to common attacks like social engineering, because lack of something simple like authentication factors.  

f) Control functions;  

As the MPV is not going to have a role hierarchy, any authorized user can edit a quote or project. For future releases there will be special users for each role in the business.

 
g) Signal handshake protocols;  

The software is going to run on HTTPS, so it would not involve advanced data transfer protocols 

 

h) Quality requirements (e.g., reliability); 

The solution will provide the administrative staff of the company with the possibility of redacting a quote for a final user in approximately period of 10 minutes.  

  

i) Criticality of the application;  

The system is important for productivity in the field, but not critical for life or property. Temporary downtime will disrupt administrative efficiency but will not compromise safety or legal obligations. 

 

j) Safety and security considerations;  

- Sensitive provider and pricing data will be stored encrypted in the database. 

  

HTTPS will be mandatory for all connections. 

 

k) Physical/mental considerations. 

The interface should be simple and intuitive, requiring minimal training. For small projects, the business’s working conditions allow the construction foreperson to use the app and support basic administrative tasks. However, adoption may be limited by accessibility challenges, as some users have limited digital literacy.

## 2. References




### 2.1 Input formats

When the user creates a project, he can create phases inside the project that will have quotes, which are going to contain materials
input data:
Project(name, ClientID, location) 
Material (name, supplier, category, description) 
Supplier (name, location, NIT, phones, type, account) 


### 2.2 Output formats

- Quote for the final client: 

This initial moment will provide administrative staff a way to generate very close estimated quotes to the reality with the information deposited in the database in a short period, reducing quotes from approximately 5 hours to only 10 minutes (since it is clear the materials and quantities to be used) 

List of materials (Item, amount, material-name, supplier-code/material, individual-price, total-price (at the end of the format)) 

- Quote for the company 

In this moment, the app will generate information according to the real cost of the project using the data received by the users on each phase of execution. In this order, the administrative staff will be able to evaluate the performance of the project and focus on the critical points. This will be the output format:  

Project Graphics (real direct cost separated by phases and period time)  

Quotes realized during execution (These quotes will use the same format as the list of materials)  

 

### Supporting or background information that can help the readers of the SRS.  

 

Campbell, M. (2022, 7 de febrero). How construction companies can use automated quoting to scale their business. Sinapi. Recuperado de https://sinapi.io/how-construction-companies-can-use-automated-quoting-to-scale-their-business/ [reddit.com+6sinapi.io+6sinapi.io+6](https://sinapi.io/blog/?utm_source=chatgpt.com) 

Without a doubt, the implementation of this solution will increase productivity in terms of quotes and project management. But also, it will provide users with the option of analyzing the critical points of execution in order to scale up the business. 

 

 

 

### Description of the problems to be solved by the software;  

Manual inefficiency at the time of quoting materials with multiple providers 

Disorganization, as every quotation is made in a non-specific format, leading to data loss and no connection. 

No easy way to analyze data in a way to compare providers and historic prices of materials and quotations 

 

### Main Technologies
| #  | Source & Link                                                                 | Description                                                                                              |
|---:|-------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| 1  | Django Generic Views — [docs.djangoproject.com](https://docs.djangoproject.com/en/stable/topics/class-based-views/) | Provides base classes such as `ListView` and `DetailView` for implementing common data presentation patterns with minimal code. |
| 2  | Bootstrap 5 Components — [getbootstrap.com](https://getbootstrap.com)         | Front-end framework offering responsive layout utilities, pre-built components, and a consistent design baseline. |
| 3  | ISO/IEC/IEEE 29148                                                             | International standard defining best practices for requirements engineering and specification structure. |
| 4  | Django CSRF Protection — [docs.djangoproject.com](https://docs.djangoproject.com/en/stable/ref/csrf/) | Built-in middleware and utilities to protect against Cross-Site Request Forgery attacks.                  |
| 5  | GitHub Markdown / Wiki Syntax — [docs.github.com](https://docs.github.com/en)  | Lightweight markup language for structuring project documentation in repositories and wikis.             |
| 6  | MySQL — [dev.mysql.com/doc](https://dev.mysql.com/doc/)                        | Relational database management system for structured storage, querying, and transactional operations.    |
| 7  | React — [react.dev](https://react.dev)                                         | JavaScript library for building interactive and reusable user interface components.                      |
| 8  | Google Cloud — [cloud.google.com](https://cloud.google.com)                    | Cloud computing platform for hosting, deploying, and scaling containerized web applications.             |
| 9  | Tailwind CSS — [tailwindcss.com](https://tailwindcss.com)                       | Utility-first CSS framework enabling rapid UI development with a flexible, responsive design system.     |


## 3. Specific requirements
## Functional requirements


| ID   | Name                                                                                                                                                     | Prioritization |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- |
| FR01 | AFTER an AUTHORIZED USER submits “Add Material to Quote” WITH **quantity, actual_price and provider_name** THE SYSTEM SHALL ADD the specified MATERIAL TO THE SELECTED QUOTE AND UPDATE the quote item list IF AND ONLY IF the QUOTE exists                                       | M              |
| FR02 | AFTER an AUTHORIZED USER requests “Remove Material” FOR A SELECTED QUOTE LINE THE SYSTEM SHALL REMOVE the MATERIAL FROM THE SELECTED QUOTE IF AND ONLY IF the QUOTE exists.                                | M              |
| FR03 | AFTER an AUTHORIZED USER submits “Create Quote” WITH **phase_name** and (optionally) **description** THE SYSTEM SHALL CREATE a QUOTE LINKED TO THE SPECIFIED PHASE.                                                                                              | M              |
| FR04 | AFTER an AUTHORIZED USER submits “Create Phase” WITH **project_name, name** and (optionally) **description** THE SYSTEM SHALL CREATE a PHASE LINKED TO THE SPECIFIED PROJECT.                                                                                  | M              |
| FR05 | AFTER an AUTHORIZED USER submits “Create Project” WITH **name and location** THE SYSTEM SHALL CREATE a PROJECT into the database.                                                                                           | M              |
| FR06 | AFTER an AUTHORIZED USER requests the materials catalog THE SYSTEM SHALL RETRIEVE FROM the database AND DISPLAY **ALL THE MATERIALS** available for selection.                                                           | M              |
| FR07 | AFTER an AUTHORIZED USER requests the project list THE SYSTEM SHALL RETRIEVE FROM the database AND DISPLAY **ALL THE PROJECTS**.                                                                      | M              |
| FR08 | AFTER an AUTHORIZED USER selects a PROJECT THE SYSTEM SHALL RETRIEVE AND DISPLAY **EACH PHASE** ASSOCIATED WITH THE SELECTED PROJECT.                                                                  | M              |
| FR09 | AFTER an AUTHORIZED USER selects a QUOTE THE SYSTEM SHALL RETRIEVE AND DISPLAY **EACH MATERIAL ITEM** ASSOCIATED WITH THE SELECTED QUOTE.                                     | M              |
| FR10 | AS SOON AS a MATERIAL is added, removed, or its quantity or actual_price changes THE SYSTEM SHALL CALCULATE AND UPDATE **THE TOTAL PRICE OF THE SELECTED QUOTE** AS the sum of (quantity × actual_price) FOR ALL THE MATERIAL ITEMS.                                                  | M              |
| FR11 |AS SOON AS ANY QUOTE TOTAL within a PHASE is updated THE SYSTEM SHALL CALCULATE AND UPDATE **THE TOTAL PRICE OF THE PHASE** AS the sum of the TOTALS OF ALL THE QUOTES IN THAT PHASE.                                           | M              |
| FR12 | AS SOON AS ANY PHASE total price within a PROJECT is updated THE SYSTEM SHALL CALCULATE AND UPDATE THE TOTAL PRICE OF THE PROJECT AS the sum of the TOTALS OF ALL THE PHASES IN THAT PROJECT. |	M |
| FR13 | AFTER PHASE TOTALS are available THE SYSTEM SHALL DISPLAY A GRAPH OF PHASE TOTAL PRICES FOR THE SELECTED PROJECT. | M |
| FR14 | AFTER an AUTHORIZED USER requests “Initial Quoting” FOR A PROJECT THE SYSTEM SHALL DISPLAY THE INITIAL QUOTE OF THE PROJECT. | M |
| FR15 | AFTER an AUTHORIZED USER requests “Final Quoting” FOR A PROJECT THE SYSTEM SHALL DISPLAY THE FINAL QUOTE OF THE PROJECT. | M |
| FR16 | AFTER an AUTHORIZED USER confirms deletion of A SELECTED QUOTE FROM A PHASE THE SYSTEM SHOULD DELETE the QUOTE IF AND ONLY IF its STATUS = DRAFT and it has no dependent approvals. | S |
| FR17 | AFTER an AUTHORIZED USER confirms deletion of A SELECTED PHASE FROM A PROJECT THE SYSTEM SHOULD DELETE the PHASE IF AND ONLY IF the PHASE has no NON-DRAFT QUOTES. | S |
| FR18 | AFTER an AUTHORIZED USER applies the “Completed” status filter THE SYSTEM SHOULD RETRIEVE AND DISPLAY ALL THE PROJECTS WITH its STATUS = COMPLETED. | S |
| FR19 | AFTER an AUTHORIZED USER applies the “In Progress” status filter THE SYSTEM SHOULD RETRIEVE AND DISPLAY ALL THE PROJECTS WITH its STATUS = IN_PROGRESS. | S |
| FR20 | AFTER an AUTHORIZED USER submits changes to QUOTE fields (e.g., date, descriprion) THE SYSTEM SHOULD UPDATE the QUOTE AND DISPLAY the updated values. | S |
| FR21 | AFTER an AUTHORIZED USER submits changes to PHASE fields (e.g., name, desription) THE SYSTEM SHOULD UPDATE the PHASE AND DISPLAY the updated values. | S |
| FR22 | AFTER an AUTHORIZED USER submits start_date and end_date FOR A PHASE THE SYSTEM SHOULD RECORD the start_date and end_date FOR THAT pase_interval. | S |
| FR23 | AS SOON AS BOTH **start_date** and **end_date** ARE RECORDED FOR A PHASE THE SYSTEM SHOULD CALCULATE AND UPDATE **the duration of the phase** AS (end_date − start_date). | S |
| FR24 | AS SOON AS DURATIONS ARE RECORDED FOR **all the phases** OF A PROJECT THE SYSTEM SHOULD CALCULATE AND UPDATE **the project duration** AS the difference between the earliest PHASE start_date and the latest PHASE end_date. | S |
| FR25 | AFTER an AUTHORIZED USER sets **material** filter criteria (e.g., name, supplier, category, unit, price_range) THE SYSTEM SHOULD APPLY the filters AND DISPLAY **the filtered materials**. | S |
| FR26 | AFTER an AUTHORIZED USER sets **project** filter criteria (e.g., status, client, date_range) THE SYSTEM SHOULD APPLY the filters AND DISPLAY **the filtered projects**. | S |
| FR27 | AFTER an AUTHORIZED USER selects a PHASE THE SYSTEM COULD RETRIEVE AND DISPLAY **all the materials** THAT CORRESPOND TO THE SELECTED PHASE. | C |
| FR28 | IF an AUTHORIZED USER leaves the “Create Project” view THEN THE SYSTEM COULD SAVE **a local draft of the entered project data** WITHOUT INSERTING IT INTO THE DATABASE AND RESTORE the draft WHEN the user returns to that view. | C |
| FR29 | IN CASE the “Providers” feature IS INCLUDED AFTER an AUTHORIZED USER submits “Create Supplier” WITH **name, location, nit, phones (one or more), type, and account** THE SYSTEM COULD CREATE **a supplier** RECORD. | C |
| FR30 | IN CASE the “Providers” feature IS INCLUDED AFTER an AUTHORIZED USER submits “Create Material” WITH **material_name, supplier_id, category, price, unit** and (optionally) **description** THE SYSTEM COULD CREATE **a material** RECORD. | C |
| FR31 | IN CASE the “Providers” feature IS INCLUDED AFTER an AUTHORIZED USER submits updates to **a supplier** THE SYSTEM COULD UPDATE **the supplier information**. | C |
| FR32 | AFTER an AUTHORIZED USER submits updates to **a material** THE SYSTEM COULD UPDATE **the material information**. | C |
| FR33 | IN CASE the “Providers” feature IS INCLUDED AFTER an AUTHORIZED USER requests the provider list THE SYSTEM COULD RETRIEVE FROM the database AND DISPLAY **each provider**. | C |
| FR34 | IN CASE the “Providers” feature IS INCLUDED AFTER an AUTHORIZED USER selects **a provider** THE SYSTEM COULD RETRIEVE AND DISPLAY **each material related to the selected provider**. | C |                                       | C              |


### Usability requirements
| ID   | Name |
| ---- | ---- |
| **US01** | After creating, deleting, or updating a quote, the system shall show a confirmation pop-up|
| **US02** | The system shall have consistent colors between action buttons, increasing the user's understanding of the buttons' functionalities|
| **US03** |The system should have a clean UI, where action buttons are visible at a glance| 
| **US04** |The system could have animations, making the user's experience smoother|
| **US05** |The system should have a consistent color palette| 
| **US06** |The system could be responsive for any resolution scale|

### Performance requirements
| ID   | Name |
| ---- | ---- |
| **PR01** |The system shall load each available material within 5 seconds| 
| **PR02** |After clicking complete on a new quote, the system shall insert it within 2 seconds|
| **PR03** |The system shall add a new material to the quote list within 0.5 seconds|
| **PR04** |The system shall delete a material from the quote list within 0.5 seconds|
| **PR05** |The system could apply filters to the materials table within 2 seconds| 
| **PR06** |The system should load the graph's view within 5 seconds| 

### Logical database requirements

| ID | Requirement |
|---|---|
| **LDR-01** | A **Material** has `material_id (PK)`, `name`, `description`, `category`. |
| **LDR-02** | A **Supplier** has `nit (PK)`, `name`, `supplier_type`, `phone`, `bank_account`, `location`. |
| **LDR-03** | A **SupplierMaterial** stores `nit (FK)`, `material_id (FK)`, `unit_of_measure`, `unit_price` (quoted), `actual_price` (latest). |
| **LDR-04** | A **Project** has `project_id (PK)`, `name`, `location`, `cedula (FK→Worker)` as responsible. |
| **LDR-05** | A **Client** has `cedula (PK)`, `first_name`, `last_name`, `email (optional)`, `phone`. |
| **LDR-06** | A **ClientProject** stores `project_id (FK)`, `cedula (FK→Client)`, `role`. |
| **LDR-07** | A **Worker** has `cedula (PK)`, `first_name`, `last_name`, `phone`, `email (optional)`. |
| **LDR-08** | A **Phase** has `phase_id (PK)`, `project_id (FK)`, `name`, `description`. |
| **LDR-09** | A **PhaseMaterial** stores `phase_id (FK)`, `material_id (FK)`, `quantity_estimate`, `unit_price_estimate`. |
| **LDR-10** | A **PhaseInterval** has `interval_id (PK)`, `phase_id (FK)`, `start_date`, `end_date (optional)`, `reason (optional)`. |
| **LDR-11** | A **Quote** has `quote_id (PK)`, `phase_id (FK)`, `date`, `description`, `is_first_quote (boolean)`, `total_price` (derived). |
| **LDR-12** | A **QuoteMaterial** stores `quote_id (FK)`, `material_id (FK)`, `quantity`, `unit_price`, `subtotal` (derived). |
| **LDR-13** | A **QuoteWorker** stores `quote_id (FK)`, `cedula (FK→Worker)` to record the preparer(s). |
| **LDR-14** | A **Project** has many **Phases**; each **Phase** belongs to exactly one **Project**. |
| **LDR-15** | A **Phase** has many **Quotes**; each **Quote** belongs to exactly one **Phase**, |
| **LDR-16** | A **Quote** has many **QuoteMaterials**; each **QuoteMaterial** references exactly one **Material**. |
| **LDR-18** | A **Supplier** offers many **Materials** through **SupplierMaterial** (price + unit). |
| **LDR-19** | A **Project** can have many **Clients** via **ClientProject**; a **Client** can join many **Projects**. |



### Constraints
| ID   | Name |
| ---- | ---- |
| **DC01** | The application is designed as a standalone system, but it must support interoperability with internal tools used by OCIRAGA23 SAS—such as Excel-based quotes and manual records—especially to assist in the initial data migration phase|
| **DC02** | The system will operate exclusively in a cloud-based environment and must be accessed via modern web browsers (Chrome, Firefox, Edge, and Opera). Offline functionality is not supported, as all system features depend on cloud-hosted services including data storage, API communication, and business logic|
| **DC03** | The system will receive frequent updates to material pricing, which may impact performance over time. Efficient database structure and optimized queries must be implemented to handle the increasing data load without significant slowdowns|
| **DC04** | The system will be developed strictly using Django (Python) for the backend, React for the frontend, Tailwind CSS for styling, and MySQL for the database. Any feature or integration requiring technologies outside this stack is considered out of scope for the current project|


## 4. Video
Click [here](https://youtu.be/eo1MufHEOOg) to watch the video.

</details>

<details>
<summary>Deliverable 2: Solution design + Functionality preview</summary>

# Deliverable 2: Solution design + Functionality preview
## 1. Architecture & Data
### 1.1. Deployment Diagram
<img width="1200" alt="Deployment Diagram drawio-2" src="https://github.com/user-attachments/assets/2878c6dc-9bde-4217-a931-380848c0a7f6" />

**Brief description**
- Users on PC/mobile access the app via HTTP.
- The Django project runs on a Linux VM (AWS server).
- OS tools: Python, TypeScript, pip, git, npm.
- Project deps from requirements.txt: Django, django-cors-headers, djangorestframework, django-extensions
- Apps: quote&BuildApp
- DB: SQLite3.
- External over HTTP: Bootstrap (UI). 

**Note: This diagram reflects the intention to deploy the project on AWS Server, although it currently runs on a Django Server on localhost.**

### 1.2. Component Diagram
<img width="1156" alt="Diagrama de Componentes drawio (9)" src="https://github.com/user-attachments/assets/92867295-b62c-429c-aae8-62123ef4879e" />

**Brief description**
The component diagram consists of only one component, which is responsible for executing all actions related to reading, creating, deleting, and updating the different models. Also, it manages the creation and interpretation of data, creating graphs. 

### 1.3. Data Model

![GeneralImageDataModel](https://github.com/user-attachments/assets/8c690854-4985-4592-aeb3-1be7f9c1d2c4)
![FirstPartImageDataModel](https://github.com/user-attachments/assets/c2087982-e9eb-4202-92f1-edd6b3fe72ad)
![SecondPartImageDataModel](https://github.com/user-attachments/assets/186bfbee-8ea5-4788-9cdc-de32fd4c4a88)

**Brief description**
The model defines the main entities of the system, their attributes, and the relationships between them. In simple words, it is designed to support the composition between materials, suppliers, quotes, phases, and projects. This diagram is also thought for relations with clients and workers. (Might be used in the future of the project)

## 2. Mockup
<img width="933" height="820" alt="image" src="https://github.com/user-attachments/assets/2c4eb7a1-7e16-4344-b4cb-381b5d4546a6" />

<img width="837" height="765" alt="image" src="https://github.com/user-attachments/assets/785643dd-7d38-4e8d-b7fb-d0704bbdf935" />

<img width="599" height="813" alt="image" src="https://github.com/user-attachments/assets/789f3d98-e089-46c7-be46-6a95b5685de4" />

<img width="906" height="597" alt="image" src="https://github.com/user-attachments/assets/2f1f3e39-dc87-4cdd-a438-24dec775af80" />

<img width="1376" height="686" alt="image" src="https://github.com/user-attachments/assets/45d5c4fa-77a1-4cec-8f3a-4eea789107f1" />

<img width="972" height="764" alt="image" src="https://github.com/user-attachments/assets/f30ef066-eac4-4a76-97e2-a693d4045c43" />


<img width="534" height="559" alt="image" src="https://github.com/user-attachments/assets/803af882-c1a0-4526-89f4-e65f29a4ddc2" />

<img width="542" height="569" alt="image" src="https://github.com/user-attachments/assets/7f0cd4c4-0229-4e14-afd1-72aaf04ed19d" />

<img width="1266" height="794" alt="image" src="https://github.com/user-attachments/assets/2e3b638d-7e30-46e1-993f-e6a131c65111" />

Link for the mockup [Here](https://excalidraw.com/#room=084c85490864ce815010,uqqbXi9CIb6WNMfmowVA8A) (No need to create an account)

## 3. Repository



### Links

* **Repo:** [https://github.com/Alejoso/Quote-Build](https://github.com/Alejoso/Quote-Build)
* **Wiki:** [https://github.com/Alejoso/Quote-Build/wiki](https://github.com/Alejoso/Quote-Build/wiki)
* **PRs:** [https://github.com/Alejoso/Quote-Build/pulls](https://github.com/Alejoso/Quote-Build/pulls)
* **Issues:** [https://github.com/Alejoso/Quote-Build/issues](https://github.com/Alejoso/Quote-Build/issues)
* **Actions:** [https://github.com/Alejoso/Quote-Build/actions](https://github.com/Alejoso/Quote-Build/actions)

### Branching & PRs (TL;DR)

* **Default branch:** `main` 
* **Development branch:** `develop`
* **Work branches:** `feature/<short-name>` (e.g., `feature/phase-filter`)
* **Pull Requests:** required into `develop`; at least **1 peer review**; squash & merge. Releases are merged from `develop` → `main`.

### Commit Convention (TL;DR)

Use short, clear, imperative messages prefixed with a type:

* `feat:` new feature
* `fix:` bug fix
* `docs:` docs-only change
* `chore:` tooling/maint
* `refactor:`, `test:`, `style:`, `ci:` as needed

**Example:** `feat: add phase cost pie chart`

### Quick Repo Map

```
Quote-Build/
├── BackEnd/
│   └── quoteAndBuild/        # Django project (manage.py, apps, settings, urls)
├── FrontEnd/
│   └── quoteAndBuild/        # React + TypeScript app (Vite or similar)
├── requirements.txt          # Python deps
├── package.json              # Frontend scripts & deps
├── README.md
└── LICENSE
```

## 4. Video

https://youtu.be/AyWzze5l8AM

## 5. Project Management
https://github.com/Alejoso/Quote-Build/wiki/Weeklies
</details>





<details>

<summary>Deliverable 3: MVP</summary>

# Deliverable 3: MVP
## 1. Architecture & Data
### 1.1. Deployment Diagram
<img width="1200" alt="Deployment Diagram drawio (2)" src="https://github.com/user-attachments/assets/8fc0a6dc-b3aa-4761-b268-e2ac374f1373" />

We created split our app into two components (FrontEnd and BackEnd) and updated the pip3 package manager.

**Brief description**
- Users on PC/mobile access the app via HTTP.
- The Django project runs on a Linux VM (AWS server).
- OS tools: Python, TypeScript, pip, git, npm.
- Project deps from requirements.txt: Django, django-cors-headers, djangorestframework, django-extensions
- Apps: quote&BuildApp
- DB: SQLite3.
- External over HTTP: Bootstrap (UI). 

**Note: This diagram reflects the intention to deploy the project on AWS Server, although it currently runs on a Django Server on localhost.**

### 1.2. Component Diagram
<img alt="Diagrama de Componentes drawio (11)" src="https://github.com/user-attachments/assets/032eee04-f311-4c23-a476-118e8c4cfada" />


**Brief description**
Initially, the component diagram consisted of only one component responsible for executing all actions related to reading, creating, deleting, and updating the different models, as well as managing data creation, interpretation, and graph generation. We decided to split it into two components to better represent our system structure: one for the frontend and another for the backend.

### 1.3. Data Model

![GeneralImageDataModel](https://github.com/user-attachments/assets/8c690854-4985-4592-aeb3-1be7f9c1d2c4)
![FirstPartImageDataModel](https://github.com/user-attachments/assets/c2087982-e9eb-4202-92f1-edd6b3fe72ad)
![SecondPartImageDataModel](https://github.com/user-attachments/assets/186bfbee-8ea5-4788-9cdc-de32fd4c4a88)

**Brief description**
The model defines the main entities of the system, their attributes, and the relationships between them. In simple words, it is designed to support the composition between materials, suppliers, quotes, phases, and projects. This diagram is also thought for relations with clients and workers. (Might be used in the future of the project)

## 2. Corporate Image

### Logo

<img width="156" height="94" alt="image" src="https://github.com/user-attachments/assets/eed0e1ef-2916-479f-a059-13b865a4024e" />


### Slogan

"COTIZA CON RAZON, CONSTRUYE CON VISION"

###  Color palette

<img width="1103" height="309" alt="image" src="https://github.com/user-attachments/assets/f446ab8c-73ce-4bd5-b584-a4d377ca5785" />




### Main Interfaces

<img alt="image" src="https://github.com/user-attachments/assets/b0df9235-5181-4889-a2b4-50ccd7cb9240" />

<img alt="image" src="https://github.com/user-attachments/assets/33a92988-fb96-4966-adc8-411538f432b4" />

<img alt="image" src="https://github.com/user-attachments/assets/8bd35353-2cb4-4fc1-8163-45744ff03c29" />

<img alt="image" src="https://github.com/user-attachments/assets/6b0e2814-269d-4f09-8c49-30fa65c91f8b" />

<img width="1917" height="990" alt="image" src="https://github.com/user-attachments/assets/e5f72873-b9a8-43ed-a9ab-0a0f8c95214e" />

<img width="1918" height="990" alt="image" src="https://github.com/user-attachments/assets/bbefb478-d054-4eec-ae41-d239a814e268" />


## 3. Repository

### Links

* **Repo:** [https://github.com/Alejoso/Quote-Build](https://github.com/Alejoso/Quote-Build)
* **Wiki:** [https://github.com/Alejoso/Quote-Build/wiki](https://github.com/Alejoso/Quote-Build/wiki)
* **PRs:** [https://github.com/Alejoso/Quote-Build/pulls](https://github.com/Alejoso/Quote-Build/pulls)
* **Issues:** [https://github.com/Alejoso/Quote-Build/issues](https://github.com/Alejoso/Quote-Build/issues)
* **Actions:** [https://github.com/Alejoso/Quote-Build/actions](https://github.com/Alejoso/Quote-Build/actions)

### Branching & PRs (TL;DR)

* **Default branch:** `main` 
* **Development branch:** `develop`
* **Work branches:** `feature/<short-name>` (e.g., `feature/phase-filter`)
* **Pull Requests:** required into `develop`; Releases are merged from `develop` → `main`.

### Commit Convention

* `feat:` new feature
* `fix:` bug fix
* `docs:` docs-only change
* `chore:` tooling/maint
* `refactor:`, `test:`, `style:`, `ci:` as needed

### Quick Repo Map

```
Quote-Build/
├── BackEnd/
│   └── quoteAndBuild/        # Django project (manage.py, apps, settings, urls)
├── FrontEnd/
│   └── quoteAndBuild/        # React + TypeScript app (Vite or similar)
├── requirements.txt          # Python deps
├── package.json              # Frontend scripts & deps
├── README.md
└── LICENSE
```

## 4. Video

Click [here](https://youtu.be/Un9nPiFz3QM) to watch the video.

## 5. Project Management

### 5.1 Backlog
https://github.com/users/Alejoso/projects/3/views/1


### 5.2 Weekly Meetings
https://github.com/Alejoso/Quote-Build/wiki/Weeklies



### 5.3 Retrospective
[Record Sprint Retrospective after the Sprint Review. Answer the questions: What should we continue to do
(best practices)? What should we start doing (process improvements)? What should we stop doing (process
problems and bottlenecks)?]

</details>


<details>
<summary>Deliverable 4: PMV + Documentation </summary>

# Deliverable 4: MVP + Documentation

## 1. Project Requirements

| Requirement Identifier | Requirement Description | Developed (Yes/No) | Sprint |
|------------------------|--------------------------|--------------------|---------|
| FR1 | Add a new material to a quote | Yes | Sprint 1 |
| FR2 | Delete a material from a quote | Yes | Sprint 1 |
| FR3 | Create a new quote | Yes | Sprint 1 |
| FR4 | Create a new phase | Yes | Sprint 1 |
| FR5 | Create a new project | Yes | Sprint 1 |
| FR6 | Fetch all the current materials that are in the database | Yes | Sprint 1 |
| FR7 | Fetch all the projects | Yes | Sprint 1 |
| FR8 | Fetch each project phase | Yes | Sprint 1 |
| FR9 | Fetch each material in a respective quote | Yes | Sprint 1 |
| FR10 | Calculate the total price of a quote | Yes | Sprint 1 |
| FR11 | Calculate the total price of a phase | Yes | Sprint 1 |
| FR12 | Calculate the total price of a project | Yes | Sprint 1 |
| FR13 | Create graphs on the phases' statistics | Yes | Sprint 2 |
| FR14 | Be able to look the project statistics | Yes | Sprint 2 |
| FR15 | Be able to look the phases statistics of the project | Yes | Sprint 2 |
| FR16 | Delete a quote | Yes | Sprint 2 |
| FR17 | Delete a phase | Yes | Sprint 2 |
| FR18 | Fetch completed projects | Yes | Sprint 3 |
| FR19 | Fetch projects in progress | Yes | Sprint 3 |
| FR20 | Be able to edit quotes | Yes | Sprint 2 |
| FR21 | Be able to edit phases | Yes | Sprint 2 |
| FR22 | Assign start and end dates to phases | Yes | Sprint 2 |
| FR23 | Calculate the time a phase took | Yes | Sprint 2 |
| FR24 | Calculate the total time a project took | Yes | Sprint 2 |
| FR25 | Be able to filter materials | Yes | Sprint 3 |
| FR26 | Be able to filter projects | Yes | Sprint 2 |
| FR27 | Fetch materials that correspond to the current phase | Yes | Sprint 4 |
| FR28 | Create data persistence when creating a new project | Yes | Sprint 2 |
| FR29 | Add a new provider | Yes | Sprint 3 |
| FR30 | Add a new material | Yes | Sprint 3 |
| FR31 | Edit a provider | Yes | Sprint 3 |
| FR32 | Edit a material | Yes | Sprint 3 |
| FR33 | Fetch all providers | Yes | Sprint 3 |
| FR34 | Fetch materials related to a specific provider | Yes | Sprint 3 |
| FR35 | Edit materials in a quote | Yes | Sprint 2 |
| FR36 | Create graphs on material cost of each provider | Yes | Sprint 3 |
| HotFix | Create an interval for planning or not planning phase | Yes | Sprint 2 |
| HotFix | Change Quote status from draft to complete | Yes | Sprint 2 |
| HotFix | PhaseInterval marked as is_planning must have end date | Yes | Sprint 3 |
| HotFix | When calculating the executed total time of a phase with opened interval | Yes | Sprint 3 |
| HotFix | Update total cost from a Quote when editing it | Yes | Sprint 2 |
| HotFix | Add attribute state (completed / not completed) for project | Yes | Sprint 3 |
| HotFix | Set titles to the graphs axis | Yes | Sprint 3 |
| HotFix | Navbar Refactor | Yes | Sprint 3 |
| HotFix | Enable inline editing of a material’s price in the Quote view | Yes | Sprint 4 |
| HotFix | Ensure “View Materials” shows full material details consistent with the Quote view | Yes | Sprint 4 |
| HotFix | Add an asterisk (*) to all required fields | Yes | Sprint 4 |
| HotFix | Clarify checkbox label for “First Phase / Quotation” | Yes | Sprint 4 |
| HotFix | Add breadcrumb navigation | Yes | Sprint 4 |
| HotFix | Paginate material lists | Yes | Sprint 4 |
| HotFix | Add quick access to material analytics | Yes | Sprint 4 |

## 2. System design

### 2.1 Deployment View

<img width="1200" alt="Deployment Diagram drawio (2)" src="https://github.com/user-attachments/assets/8fc0a6dc-b3aa-4761-b268-e2ac374f1373" />

We created split our app into two components (FrontEnd and BackEnd) and updated the pip3 package manager.

**Brief description**
- Users on PC/mobile access the app via HTTP.
- The Django project runs on a Linux VM (AWS server).
- OS tools: Python, TypeScript, pip, git, npm.
- Project deps from requirements.txt: Django, django-cors-headers, djangorestframework, django-extensions
- Apps: quote&BuildApp
- DB: SQLite3.
- External over HTTP: Bootstrap (UI). 

**Note: This diagram reflects the intention to deploy the project on AWS Server, although it currently runs on a Django Server on localhost.**

### 2.2 Implementation View  

<img alt="Diagrama de Componentes drawio (11)" src="https://github.com/user-attachments/assets/032eee04-f311-4c23-a476-118e8c4cfada" />


**Brief description**
Initially, the component diagram consisted of only one component responsible for executing all actions related to reading, creating, deleting, and updating the different models, as well as managing data creation, interpretation, and graph generation. We decided to split it into two components to better represent our system structure: one for the frontend and another for the backend.

### 2.3 Data Model 

![GeneralImageDataModel](https://github.com/user-attachments/assets/8c690854-4985-4592-aeb3-1be7f9c1d2c4)
![FirstPartImageDataModel](https://github.com/user-attachments/assets/c2087982-e9eb-4202-92f1-edd6b3fe72ad)
![SecondPartImageDataModel](https://github.com/user-attachments/assets/186bfbee-8ea5-4788-9cdc-de32fd4c4a88)

**Brief description**
The model defines the main entities of the system, their attributes, and the relationships between them. In simple words, it is designed to support the composition between materials, suppliers, quotes, phases, and projects. This diagram is also thought for relations with clients and workers. (Might be used in the future of the project)

## 3. Usability analysis

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|------------------------|-----------------------------|---------------------------------------|
| Edit the price of a material directly in the quotation view. | Apply an edit function on the quotation view, so the user could edit materials directly without the necessity of going to a different page | Yes |
| The materials in the “View Materials” section are incomplete; they don’t show all the data as they do in the quotation view. | Fetch the supplier-materials table instead of the material table  | No |
| Add an asterisk to the mandatory fields. | Add asterisk on the mandatory fields | Yes |

## 4. Repository 
https://github.com/Alejoso/Quote-Build

## 5. Video
https://youtu.be/Ryw3-Y8L4xg

## 6. Project Management

### 6.1 Backlog
https://github.com/users/Alejoso/projects/3/views/1


### 6.2 Weekly Meetings
https://github.com/Alejoso/Quote-Build/wiki/Weeklies

### 6.3 Retrospective
[Record Sprint Retrospective after the Sprint Review. Answer the questions: What should we continue to do
(best practices)? What should we start doing (process improvements)? What should we stop doing (process
problems and bottlenecks)?]

</details>
