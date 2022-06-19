## Overview
The general familiarization with the project proved to be too complicated and time-consuming over a long period of time. For the reasonably small functionalities that are required, a too complex and nested system was created. This complexity severely hampered further work on the project, which is why it was decided to make a change to the data structure.
## Nesting in the old data structure
![old backend datastructure](https://github.com/informatik-heilbronn/transparenz-cockpit/blob/main/documentation/plantUML/old_backend_datastructure.svg)

_Figure 1: old datastructure from the backend_

The basis of the project was designed to be relatively flexible and expandable. Thus, great value was placed on generalization in the code. Sadly, this did not continue through the whole project, such as in the communication between frontend and backend. Here, the forwarding of reports was hard-coded and thus the flexibility and generalization was destroyed. The nesting of several classes and variables becomes particularly clear here, since different data structures are used for the backend, frontend and database.


## Approach and implementation of the new data structure