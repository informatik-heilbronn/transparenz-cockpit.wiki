## Overview
The general familiarization with the project proved to be too complicated and time-consuming over a long period of time. For the reasonably small functionalities that are required, a too complex and nested system was created. This complexity severely hampered further work on the project, which is why it was decided to make a change to the data structure.
## Nesting in the old data structure
![old backend datastructure](https://github.com/informatik-heilbronn/transparenz-cockpit/blob/main/documentation/plantUML/old_backend_datastructure.svg)

_Figure 1: old datastructure from the backend_

The basis of the project was designed to be relatively flexible and expandable. Thus, great value was placed on generalization in the code. Sadly, this did not continue through the whole project, such as in the communication between frontend and backend. Here, the forwarding of reports was hard-coded and thus the flexibility and generalization was destroyed. The nesting of several classes and variables becomes particularly clear here, since different data structures are used for the backend, frontend and database.

Compatibility between these different data structures was solved with complicated and hard-coded mappers.

![image](https://user-images.githubusercontent.com/79991722/174494932-2bb8d5cc-814d-4e7d-b489-e2be70a25faa.png)

_Figure 2: A code snippet of a mapper_

These mappers reach a code length of more than 100 lines, in which the nesting of maps is completely iterated through and checked. Flexibility is destroyed by constant checking, such as checking the size of the input or other characteristics. As a result, the input is only checked for a certain size, which means that flexible inputs that have a different size are not accepted and processed.

In addition, when the data is received from the frontend to the backend, the complete template of the report is sent, which results in a very large amount of data being exchanged.

## Approach and implementation of the new data structure