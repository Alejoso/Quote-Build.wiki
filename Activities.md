# 1. Working Team
| Name                  | GitHub                                  | Role (Sprint 1)                |
|-----------------------|-----------------------------------------|---------------------------------|
| **Simon Garcia**     | `@SSloan07`                         | Product Owner /Developer       |
| **Alejandro Tirado** | `@`                        | Scrum Master|
| **Jeronimo Campuzano** | `@JeronimoCampuzanoC`                        | Developer|
| **Juan Trujillo** | `@JuanTrujilloM`                        | Developer|
| **Andrés Pérez** | `@AndresPerezQ`                        | Developer|

# 2. Product Vision Board
<img width="1145" height="872" alt="image" src="https://github.com/user-attachments/assets/5b5e1f1e-e9f2-428a-aae4-081b5dfe3508" />
https://miro.com/app/board/uXjVJbdHTbc=/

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
| FR01 | THE system SHALL provide the user with the ability to add a material to the selected quote.                                                                            | M              |
| FR02 | THE system SHALL provide the user with the ability to remove a material from that quote.                                                                               | M              |
| FR03 | THE system SHALL provide the user with the ability to create a new quote.                                                                                              | M              |
| FR04 | THE system SHALL provide the user with the ability to create a new project's phase.                                                                                    | M              |
| FR05 | THE system SHALL provide the user with the ability to create a new project.                                                                                            | M              |
| FR06 | THE system SHALL provide the user with the ability to fetch all current materials stored in the database.                                                              | M              |
| FR07 | THE system SHALL provide the user with the ability to fetch all projects stored in the database.                                                                       | M              |
| FR08 | THE system SHALL provide the user with the ability to fetch all phases associated with that project.                                                                   | M              |
| FR09 | IF a user clicks on a specific quote, THEN THE system SHALL fetch each material corresponding to the clicked quote.                                       | M              |
| FR10 | IF all the materials have been added, THEN THE system SHALL  calculate the total price of the quote.                                                       | M              |
| FR11 | IF all the quotes have their prices calculated, THEN THE system SHALL calculate the total price of the phase.                                             | M              |
| FR12 | IF all the phases have their total price calculated, THEN THE system SHALL calculate the total price of the project.                                      | M              |
| FR13 | THE system SHALL generate graphs on phase prices.                                                                                                         | M              |
| FR14 | THE system SHALL PROVIDE the user WITH THE ABILITY TO check and verify the initial quoting of a project.                                                               | M              |
| FR15 | THE system SHALL PROVIDE the user WITH THE ABILITY TO check and verify the final quoting of a project.                                                                 | M              |
| FR16 | THE system SHOULD PROVIDE the user WITH THE ABILITY TO delete a quote from a phase.                                                                      | S              |
| FR17 | THE system SHOULD PROVIDE the user WITH THE ABILITY TO delete a phase from a project.                                                                    | S              |
| FR18 | THE system SHOULD fetch completed projects.                                                                                                              | S              |
| FR19 | THE system SHOULD fetch projects that are in progress.                                                                                                   | S              |
| FR20 | THE system SHOULD PROVIDE the user WITH THE ABILITY TO edit quote information.                                                                           | S              |
| FR21 | THE system SHOULD PROVIDE the user WITH THE ABILITY TO edit phase information.                                                                           | S              |
| FR22 | THE system SHOULD PROVIDE the user WITH THE ABILITY TO write the start and end dates of a phase.                                                         | S              |
| FR23 | AS SOON AS BOTH **start_date** and **end_date** ARE RECORDED FOR A PHASE THE SYSTEM SHOULD CALCULATE AND UPDATE **the duration of the phase** AS (end_date − start_date). | SHOULD |
| FR24 | AS SOON AS DURATIONS ARE RECORDED FOR **all the phases** OF A PROJECT THE SYSTEM SHOULD CALCULATE AND UPDATE **the project duration** AS the difference between the earliest PHASE start_date and the latest PHASE end_date. | SHOULD |
| FR25 | AFTER an AUTHORIZED USER sets **material** filter criteria (e.g., name, supplier, category, unit, price_range) THE SYSTEM SHOULD APPLY the filters AND DISPLAY **the filtered materials**. | SHOULD |
| FR26 | AFTER an AUTHORIZED USER sets **project** filter criteria (e.g., status, client, date_range) THE SYSTEM SHOULD APPLY the filters AND DISPLAY **the filtered projects**. | SHOULD |
| FR27 | AFTER an AUTHORIZED USER selects a PHASE THE SYSTEM COULD RETRIEVE AND DISPLAY **all the materials** THAT CORRESPOND TO THE SELECTED PHASE. | COULD |
| FR28 | IF an AUTHORIZED USER leaves the “Create Project” view THEN THE SYSTEM COULD SAVE **a local draft of the entered project data** WITHOUT INSERTING IT INTO THE DATABASE AND RESTORE the draft WHEN the user returns to that view. | COULD |
| FR29 | IN CASE the “Providers” feature IS INCLUDED AFTER an AUTHORIZED USER submits “Create Supplier” WITH **name, location, nit, phones (one or more), type, and account** THE SYSTEM COULD CREATE **a supplier** RECORD. | COULD |
| FR30 | IN CASE the “Providers” feature IS INCLUDED AFTER an AUTHORIZED USER submits “Create Material” WITH **material_name, supplier_id, category, price, unit** and (optionally) **description** THE SYSTEM COULD CREATE **a material** RECORD. | COULD |
| FR31 | IN CASE the “Providers” feature IS INCLUDED AFTER an AUTHORIZED USER submits updates to **a supplier** THE SYSTEM COULD UPDATE **the supplier information**. | COULD |
| FR32 | AFTER an AUTHORIZED USER submits updates to **a material** THE SYSTEM COULD UPDATE **the material information**. | COULD |
| FR33 | IN CASE the “Providers” feature IS INCLUDED AFTER an AUTHORIZED USER requests the provider list THE SYSTEM COULD RETRIEVE FROM the database AND DISPLAY **each provider**. | COULD |
| FR34 | IN CASE the “Providers” feature IS INCLUDED AFTER an AUTHORIZED USER selects **a provider** THE SYSTEM COULD RETRIEVE AND DISPLAY **each material related to the selected provider**. | COULD |                                       | C              |