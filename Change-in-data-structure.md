## Overview
The general familiarization with the project proved to be too complicated and time-consuming over a long period of time. For the reasonably small functionalities that are required, a too complex and nested system was created. This complexity severely hampered further work on the project, which is why it was decided to make a change to the data structure.
## Nesting in the old data structure
![old backend datastructure](https://github.com/informatik-heilbronn/transparenz-cockpit/blob/main/documentation/plantUML/old_backend_datastructure.svg)

_Figure 1.1: old datastructure from ProjectReportTemplate_

![](https://github.com/informatik-heilbronn/transparenz-cockpit/blob/main/documentation/plantUML/old_frontend_datastructure.svg)

_Figure 1.2: old datastructure from ProjectReport_

The basis of the project was designed to be relatively flexible and expandable. Thus, great value was placed on generalization in the code. Sadly, this did not continue through the whole project, such as in the communication between frontend and backend. Here, the forwarding of reports was hard-coded and thus the flexibility and generalization was destroyed. The nesting of several classes and variables becomes particularly clear here, since different data structures are used for the backend, frontend and database.

Compatibility between these different data structures was solved with complicated and hard-coded mappers.

![image](https://user-images.githubusercontent.com/79991722/174494932-2bb8d5cc-814d-4e7d-b489-e2be70a25faa.png)

_Figure 2: A code snippet of a mapper_

These mappers reach a code length of more than 100 lines, in which the nesting of maps is completely iterated through and checked. Flexibility is destroyed by constant checking, such as checking the size of the input or other characteristics. As a result, the input is only checked for a certain size, which means that flexible inputs that have a different size are not accepted and processed.

In addition, when the data is received from the frontend to the backend, the complete template of the report is sent, which results in a very large amount of data being exchanged.

## Approach and implementation of the new data structure

![](https://github.com/informatik-heilbronn/transparenz-cockpit/blob/main/documentation/plantUML/new_backend_datastructure.svg)

_Figure 3.1: New ProjectReportTemplate data structure_

![](https://github.com/informatik-heilbronn/transparenz-cockpit/blob/main/documentation/plantUML/new_frontend_datastructure.svg)

_Figure 3.2: New ProjectReport data structure_

The planning of the new data structures was based on the data structure of a report in the database. The approach was to gradually change the data structure in small steps. The remaining code in the system was adjusted between the steps to ensure that no functionalities failed and that the overview of the code was not lost. A major change was to combine the various input classes into one general input class. The possible input types are therefore determined by a variable instead of several classes. This variable is located as "InputType" in the BaseInput class.

The previous input classes (Figure 1.1 & 1.2) were simply combined into the input class. This summary alone provided a better overview of the structure and made the process easier. This change already enabled a shorter implementation of the mapper classes. In addition, it became possible to remove the large number of restrictions, after which the mappers became even more compact. The flexibility of the data structure has also been restored. This was done by removing all hardcoded checks in the mappers. This made the system agile and easily adaptable to new changes.

The report properties name, ID and group were moved from the old group class (Figure 1.1 & 1.2) to the main class "ProjectReportTemplate" and the system was thus further smoothed. The old group class has been updated to a section class.