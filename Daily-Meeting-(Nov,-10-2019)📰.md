
| Assistant  | Role  |  
|---|---|
| Cervera, Ricard  | Full-Stack Developer  |
| Onrubia, Jordi  | Scrum Master  |
| Orellana, Guillem |  Full-Stack Developer |  
| Ortiz, Marcel  | Full-Stack Developer  |

## Problems/Difficulties
| Problem  | Task  | Owner | Description |
|---|---|---|---|
| Angular Drag and Drop does not work | Front-end | Cervera, Ricard and Onrubia, Jordi | Angular Material Library it is not compatible with Bootstrap |
| Relationship issues | Back-end | Orellana, Guillem | Automatic relation from user to cities to create automatically the city if this one does not exist and assign the proper id to the user field |
| Java versions with Travis | Back-end | Ortiz, Marcel | Problem with the backend language version which we decided (Java 8),TravisCI does not support Java8 anymore, We've decided to switch into the immediate next version (Java9), New problems appeared by the side of Maven, Java9 include some errors related to the MavenCompiler|
| Spring Security Problems | Back-end | Ortiz, Marcel & Orellana Guillem |Spring Security problems while trying to define different roles and trying to log into the application using default SpringSecurity endpoint "/login" API always return 404 Not found, error seems to be related to endpoints specification |
## Actions

| Type  | Description  | Owner | Deadline |
|---|---|---|---|
| D | Look for another way of implementing a Drag and Drop | Cervera, Ricard and Onrubia, Jordi| 11/11/2019|
| D | Research if there is a way to do it | Orellana Guillem | 11/11/2019|
| T | Migrate to Java11 | Ortiz, Marcel | 11/11/2019 |
| D | Reduce the amount of roles to one and start a deep research about SpringSecurity configuration using the Spring docs | Ortiz, Marcel & Orellana Guillem | 11/11/2019 |

T: Task
D: Decision
I: Information
