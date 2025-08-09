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
Quote&Build will be an independent web application. The project is going to use different technologies, starting with Django, which is going to be responsible for all the server-side logic, data processing, and communication with the database. We will use React for developing all the front-end interactions with the user. Tailwind CSS will be used for its ease at the moment of using CSS styling. Lastly, we are going to be using a relational database model, which MYSQL will be in charge of. 
The interactions between these technologies mainly fall on Django. Django and React will act together, where the frontend, done with React, is going to be responsible for calling the APIs developed in Django. Therefore, Django will be responsible for communicating with MYSQL for all the CRUD operations related to the application. Lastly, Tailwind CSS and React will connect in a simple way, where Tailwind will help with styling our React views.  

#### System interfaces
The application runs in the latest version of Chrome browser on Windows, Linux, and Mac.
#### User interfaces
The application GUI provides menus, galleries, search bars, buttons, containers, filters, input fields, and tables, allowing for easy control by a keyboard and a mouse.
#### Memory
The application might work on a low-end device at start, while having 4GB of RAM might be sufficient. While the database grows, the system needs to do more calculations for fetching information and showing calculated data; the memory usage will increase, probably to 8-12GB of RAM.
### Operations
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

The application is a guide for the accounting process, but no a document in the required format by the law, this means that must be interfered by a professional in the respective area (the accountant) 
According to Law 1581 of 2012 of Colombian data protection law, the system must handle data from the user and the enterprises in a secure way, which means that sensitive data shouldn't be published without permission  

 

b) Hardware limitations;  
The app can only be used with an internet connection from a supported browser, considering that the projects may take place in remote locations 

 

c) Interfaces to other applications;  

Considering the version of the resources used to develop and test the app, the app might have some incompatibilities with different versions. 

 

d) Parallel operation; (NONE) 

 

e) Audit functions; 

-The MVP must have a CRUD logging (when every action was done), but due to our limited cybersecurity knowledge, the app can be vulnerable to common attacks like social engineering, because lack of something simple like authentication factors.  

- Full audit trail 

f) Control functions;  

-As the software is not going to have a role hierarchy, any authorized user can edit a quote or project 

 

g) Signal handshake protocols (e.g., XON-XOFF, ACK-NACK);  

-The software is going to run on HTTPS, so it would not involve advanced data transfer protocols 

 

h) Quality requirements (e.g., reliability); 

The solution will provide the administrative staff of the company with the possibility of redacting a quote for a final user in approximately period of 10 minutes.  

  

i) Criticality of the application;  

The system is important for productivity in the field, but not critical for life or property. Temporary downtime will disrupt administrative efficiency but will not compromise safety or legal obligations. 

 

j) Safety and security considerations;  

- Sensitive provider and pricing data will be stored encrypted in the database. 

  

HTTPS will be mandatory for all connections. 

 

k) Physical/mental considerations. 

- The interface must be simple, intuitive, and require minimal training, but the work conditions of the business allow that for small projects, the construction foreman can interact with the app to make parts sections and support the administrative area. This can be a limitation due to the inaccessibility for these people, who in some cases can be digitally illiterate. 

## 2. References
The SRS should contain additional supporting information, including: 

 a) Sample input/output formats, descriptions of cost analysis studies, or results of user surveys;  

Input  
Project(project-name, client-name, location, client-phone, client-address) 

Material (material-name, supplier, cost, type (related to the phases of the project)) 
Supplier (supplier-name, location, phone, supplier-type, address(optional)) 

 

 

Output 

Quote for the final client: 

This initial moment will provide administrative staff a way to generate very close estimated quotes to the reality with the information deposited in the database in a short period, reducing quotes from approximately 5 hours to only 10 minutes (since it is clear the materials and quantities to be used) 

Project Graphics (estimated direct cost separated by phases) 

List of materials (Item, amount, material-name, supplier-code/material, individual-price, total-price (at the end of the format)) 

Quote for the company 

In this moment, the app will generate information according to the real cost of the project using the data received by the users on each phase of execution. In this order, the administrative staff will be able to evaluate the performance of the project and focus on the critical points. This will be the output format:  

Project Graphis (real direct cost separated by phases and period time)  

Quotes realized during execution (These quotes will use the same format as the list of materials)  

 

b) Supporting or background information that can help the readers of the SRS.  

 

Campbell, M. (2022, 7 de febrero). How construction companies can use automated quoting to scale their business. Sinapi. Recuperado de https://sinapi.io/how-construction-companies-can-use-automated-quoting-to-scale-their-business/ [reddit.com+6sinapi.io+6sinapi.io+6](https://sinapi.io/blog/?utm_source=chatgpt.com) 

Without a doubt, the implementation of this solution will increase productivity in terms of quotes and project management. But also, it will provide users with the option of analyzing the critical points of execution in order to scale up the business. 

 

 

 

c) A description of the problems to be solved by the software;  

Manual inefficiency at the time of quoting materials with multiple providers 

Disorganization, as every quotation is made in a non-specific format, leading to data loss and no connection. 

No easy way to analyze data in a way to compare providers and historic prices of materials and quotations 

 

d) Special packaging instructions for the code and the media to meet security, export, initial loading, or other requirements. The SRS should explicitly state whether or not these information items are to be considered part of the requirements. 

Backend: Django (Python) will serve as the main backend framework. 

 https://docs.djangoproject.com/en/5.2/  

Database: MySQL will be used for data storage and persistence. 

https://dev.mysql.com/doc/  

  

Frontend: The application will be styled with Bootstrap to ensure responsive (TO BE DEFINED). 

https://getbootstrap.com/docs/4.1/getting-started/introduction/

## 3. Specific requirements
## Functional requirements


| ID   | Name                                                                                                                                                     | Prioritization |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- |
| FR01 | THE system SHALL provide the ability to add a material to the selected quote.                                                                            | M              |
| FR02 | THE system SHALL provide the ability to remove a material from that quote.                                                                               | M              |
| FR03 | THE system SHALL provide the ability to create a new quote.                                                                                              | M              |
| FR04 | THE system SHALL provide the ability to create a new project's phase.                                                                                    | M              |
| FR05 | THE system SHALL provide the ability to create a new project.                                                                                            | M              |
| FR06 | THE system SHALL provide the ability to fetch all current materials stored in the database.                                                              | M              |
| FR07 | THE system SHALL provide the ability to fetch all projects stored in the database.                                                                       | M              |
| FR08 | THE system SHALL provide the ability to fetch all phases associated with that project.                                                                   | M              |
| FR09 | IF a user clicks on a specific quote, THEN THE system SHALL  fetch each material corresponding to the clicked quote.                                       | M              |
| FR10 | IF all the materials have been added, THEN THE system SHALL calculate the total price of the quote.                                                       | M              |
| FR11 | IF all the quotes have their prices calculated, THEN THE system SHALL calculate the total price of the phase.                                             | M              |
| FR12 | IF all the phases have their total price calculated, THEN THE system SHALL calculate the total price of the project.                                      | M              |
| FR13 | THE system SHALL generate graphs on phase prices.                                                                                                         | M              |
| FR14 | THE system SHALL PROVIDE the user WITH THE ABILITY TO see the initial quoting of a project.                                                               | M              |
| FR15 | THE system SHALL PROVIDE the user WITH THE ABILITY TO see the final quoting of a project.                                                                 | M              |
| FR16 | THE system SHOULD PROVIDE the user WITH THE ABILITY TO delete a quote from a phase.                                                                      | S              |
| FR17 | THE system SHOULD PROVIDE the user WITH THE ABILITY TO delete a phase from a project.                                                                    | S              |
| FR18 | THE system SHOULD fetch completed projects.                                                                                                              | S              |
| FR19 | THE system SHOULD fetch projects that are in progress.                                                                                                   | S              |
| FR20 | THE system SHOULD PROVIDE the user WITH THE ABILITY TO edit quote information.                                                                           | S              |
| FR21 | THE system SHOULD PROVIDE the user WITH THE ABILITY TO edit phase information.                                                                           | S              |
| FR22 | THE system SHOULD PROVIDE the user WITH THE ABILITY TO write the start and end dates of a phase.                                                         | S              |
| FR23 | IF the user filled in the start and end date of a phase, THEN THE system SHOULD calculate the time a phase took.                                         | S              |
| FR24 | IF all the phases have their total time calculated, THEN THE system SHOULD calculate the total time a project took.                                      | S              |
| FR25 | THE system SHOULD PROVIDE the user WITH THE ABILITY TO filter materials.                                                                                 | S              |
| FR26 | THE system SHOULD PROVIDE the user WITH THE ABILITY TO filter projects.                                                                                  | S              |
| FR27 | THE system COULD fetch the materials that correspond to the current phase.                                                                               | C              |
| FR28 | IF the user leaves the application on the create new project view, THE system COULD save the current information without inserting it into the database. | C              |
| FR29 | THE system COULD PROVIDE the user WITH THE ABILITY TO add a new provider.                                                                                | C              |
| FR30 | THE system COULD PROVIDE the user WITH THE ABILITY TO add a new material.                                                                                | C              |
| FR31 | THE system COULD PROVIDE the user WITH THE ABILITY TO edit provider information.                                                                         | C              |
| FR32 | THE system COULD PROVIDE the user WITH THE ABILITY TO edit material information.                                                                         | C              |
| FR33 | THE system COULD fetch EACH provider in the database.                                                                                                    | C              |
| FR34 | IF the user clicks on a provider, THEN THE system COULD fetch EACH material related to the clicked provider.                                             | C              |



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

| ID     | Requirement |
|--------|-------------|
| **DB01** | **Material** shall store: `material_id (PK)`, `name`, `description`, `category`. |
| **DB02** | **Supplier** shall store: `nit (PK)`, `name`, `supplier_type`, `phone`, `bank_account`, `location`. |
| **DB03** | **SupplierMaterial** (Supplier ↔ Material) shall store: `nit (FK→Supplier)`, `material_id (FK→Material)`, `unit_of_measure`, `unit_price` (quoted), `actual_price` (latest). Uniqueness: `(nit, material_id)`. |
| **DB04** | **Project** shall store: `project_id (PK)`, `name`, `location`, `cedula (FK→Worker)` as responsible owner. |
| **DB05** | **Client** shall store: `cedula (PK)`, `first_name`, `last_name`, `email (optional)`, `phone`. |
| **DB06** | **ClientProject** (Project ↔ Client) shall store: `project_id (FK→Project)`, `cedula (FK→Client)`, `role`. Uniqueness: `(project_id, cedula)`. |
| **DB07** | **Worker** shall store: `cedula (PK)`, `first_name`, `last_name`, `phone`, `email (optional)`. |
| **DB08** | **Phase** shall store: `phase_id (PK)`, `project_id (FK→Project)`, `name`, `description`. |
| **DB09** | **PhaseMaterial** (Phase ↔ Material, estimates) shall store: `phase_id (FK→Phase)`, `material_id (FK→Material)`, `quantity_estimate`, `unit_price_estimate`. Uniqueness: `(phase_id, material_id)`. |
| **DB10** | **PhaseInterval** shall store: `interval_id (PK)`, `phase_id (FK→Phase)`, `start_date`, `end_date (optional)`, `reason (optional)`. |
| **DB11** | **Quote** shall store: `quote_id (PK)`, `phase_id (FK→Phase)`, `nit (FK→Supplier)`, `date`, `description`, `is_first_quote (boolean)`, `total_price (derived)`. |
| **DB12** | **QuoteMaterial** (line items) shall store: `quote_id (FK→Quote)`, `material_id (FK→Material)`, `quantity`, `unit_price`, `subtotal (derived)`. |
| **DB13** | **QuoteWorker** (Quote ↔ Worker) shall store: `quote_id (FK→Quote)`, `cedula (FK→Worker)`. Uniqueness: `(quote_id, cedula)`. |
| **DB14** | A **Project** shall have one-to-many **Phases**; each **Phase** belongs to exactly one **Project**. |
| **DB15** | A **Phase** shall have one-to-many **Quotes**; each **Quote** belongs to exactly one **Phase** and one **Supplier**. |
| **DB16** | A **Quote** shall have one-to-many **QuoteMaterials**; each **QuoteMaterial** references exactly one **Material**. |
| **DB17** | A **Phase** shall use many **Materials** via **PhaseMaterial** for estimates. |
| **DB18** | A **Supplier** shall offer many **Materials** via **SupplierMaterial** with unit and prices. |
| **DB19** | A **Project** shall relate to many **Clients** via **ClientProject**; a **Client** may join many **Projects** with a `role`. |
| **DB20** | A **Quote** may be prepared by one or more **Workers** via **QuoteWorker**. |
| **Derived Fields** | `QuoteMaterial.subtotal = quantity × unit_price` <br> `Quote.total_price = SUM(QuoteMaterial.subtotal)` |



### Constraints
| ID   | Name |
| ---- | ---- |
| **DC01** | The application is designed as a standalone system, but it must support interoperability with internal tools used by OCIRAGA23 SAS—such as Excel-based quotes and manual records—especially to assist in the initial data migration phase|
| **DC02** | The system will operate exclusively in a cloud-based environment and must be accessed via modern web browsers (Chrome, Firefox, Edge, and Opera). Offline functionality is not supported, as all system features depend on cloud-hosted services including data storage, API communication, and business logic|
| **DC03** | The system will receive frequent updates to material pricing, which may impact performance over time. Efficient database structure and optimized queries must be implemented to handle the increasing data load without significant slowdowns|
| **DC04** | The system will be developed strictly using Django (Python) for the backend, React for the frontend, Tailwind CSS for styling, and MySQL for the database. Any feature or integration requiring technologies outside this stack is considered out of scope for the current project|
