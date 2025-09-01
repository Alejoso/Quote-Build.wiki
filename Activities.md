# 1. Working Team
| Name                  | GitHub                                  | Role (Sprint 1)                |
|-----------------------|-----------------------------------------|---------------------------------|
| **Simon Garcia**     | `@SSloan07`                         | Product Owner /Developer       |
| **Alejandro Tirado** | `@Alejoso`                        | Scrum Master|
| **Jeronimo Campuzano** | `@JeronimoCampuzanoC`                        | Developer|
| **Juan Trujillo** | `@JuanTrujilloM`                        | Developer|
| **Andrés Pérez** | `@AndresPerezQ`                        | Developer|

# 2. Product Vision Board
<img width="1145" height="872" alt="image" src="https://github.com/user-attachments/assets/5b5e1f1e-e9f2-428a-aae4-081b5dfe3508" />
[miro](https://miro.com/app/board/uXjVJbdHTbc=/)

# 3. Requirement Prioritisation (MoSCoW)

| ID   | Name                                                     | Prioritization |
| ---- | -------------------------------------------------------- | -------------- |
| FR01 | Add a new material to a quote                            | M              |
| FR02 | Delete a material from a quote                           | M              |
| FR03 | Create a new quote                                       | M              |
| FR04 | Create a new phase                                       | M              |
| FR05 | Create a new project                                     | M              |
| FR06 | Fetch all the current materials that are in the database | M              |
| FR07 | Fetch all the projects                                   | M              |
| FR08 | Fetch each project phase                                 | M              |
| FR09 | Fetch each material in a respective quote                | M              |
| FR10 | Calculate the total price of a quote                     | M              |
| FR11 | Calculate the total price of a phase                     | M              |
| FR12 | Calculate the total price of a project                   | M              |
| FR13 | Create graphs on the phases' statistics                  | M              |
| FR14 | Be able to look the initial quoting of the project       | M              |
| FR15 | Be able to look the final quoting of the project         | M              |
| FR16 | Delete a quote                                           | S              |
| FR17 | Delete a phase                                           | S              |
| FR18 | Fetch completed projects                                 | S              |
| FR19 | Fetch projects in progress                               | S              |
| FR20 | Be able to edit quotes                                   | S              |
| FR21 | Be able to edit phases                                   | S              |
| FR22 | Assign start and end dates to phases                     | S              |
| FR23 | Calculate the time a phase took                          | S              |
| FR24 | Calculate the total time a project took                  | S              |
| FR25 | Be able to filter materials                              | S              |
| FR26 | Be able to filter projects                               | S              |
| FR27 | Fetch materials that correspond to the current phase     | C              |
| FR28 | Create data persistence when creating a new project      | C              |
| FR29 | Add a new provider                                       | C              |
| FR30 | Add a new material                                       | C              |
| FR31 | Edit a provider                                          | C              |
| FR32 | Edit a material                                          | C              |
| FR33 | Fetch all providers                                      | C              |
| FR34 | Fetch materials related to a specific provider           | C              |


# 4. Requirement Specification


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

# 5. Sprint 2 
--- 
## 1.1. Deployment Diagram
![WhatsApp Image 2025-08-28 at 11 36 20](https://github.com/user-attachments/assets/b94b2435-44b9-4aea-bac0-726843d7f755)

## 1.2. Component Diagram
Para este diagrama pensamos dos opciones

### Version con un solo componente del cual se despliega toda la logica
<img width="1156" alt="Diagrama de Componentes drawio (3)" src="https://github.com/user-attachments/assets/41fae92c-126f-4d30-a696-51ef45f331d4" />

### Version con un solo componente el cual engloba subcomponentes que contienen la logica
<img width="1291" alt="Diagrama de Componentes drawio General Engloba Subcomponentes" src="https://github.com/user-attachments/assets/beced8c6-7fde-472f-a29d-22a11feafcd6" />



## 1.3. Data Model
![Entity–relationship model QuoteAndBuild](https://github.com/user-attachments/assets/a78cbd96-23ad-4f03-884f-0f2d6f9148a9)

![Workbeanch QuoteAndBuild](https://github.com/user-attachments/assets/850f8169-be62-4e03-9fd7-0ee38017871b)

## <strong>Se debe quitar el segundo modelo porque no es consistente con los nombres, además el primer diagrama debe de corregirse el nombre de Materials a Material para ser consistente con Models.py<strong/> 