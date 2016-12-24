## Week 12 (19 Dec - 24 Dec)

### Meeting Notes 

**Meeting Date:** 24/12/2016

**Meeting Time:** 12:00 - 19:00

**Meeting Place:** Boğaziçi University, Computer Engineering Building

**Participants:** 

Arda OFLUOĞLU
 
Okan MENEVŞEOĞLU

Şenol KANCA

Şeyda KARADAĞ

Tolga CANER

Taner YİĞİT

**COMPLETED TASKS DURING MEETING**

1. Test Cases were written and all cases were tested.
2. The project report was completed and uploaded to github repository.

## Week 11 (12 Dec - 18 Dec)

### Meeting Notes 

**Meeting Date:** 17/12/2016

**Meeting Time:** 12:00 - 19:00

**Meeting Place:** Boğaziçi University, Computer Engineering Building

**Participants:** 

Arda OFLUOĞLU
 
Okan MENEVŞEOĞLU

Şenol KANCA

Şeyda KARADAĞ

Tolga CANER

**COMPLETED TASKS DURING MEETING**

1. Web security annotation was added.
2. Annotation elements create their own ids when being saved to db.
3. Registration server return type was fixed. If there is already a user with that nickname, a special message is returned
4. removed "/users/" from the authentication service end point was added.
5. an endpoint for deleting an annotation by id was added.
6. add method for post redirect was added. (fixed registration bug on client)


## Week 10 (29 Nov - 5 Dec)

### Meeting Notes 

**Meeting Date:** 04/12/2016

**Meeting Time:** 12:00 - 19:00

**Meeting Place:** Boğaziçi University, Computer Engineering Building

**Participants:** 

Şeyda KARADAĞ

Taner YİĞİT


**COMPLETED TASKS DURING MEETING**

1. We made directions between login page, registration page and manage annotation page
2. we created manage page
3. Taner made logout function.
4. Our login session was closed when the user refresh page. Taner fixed this bug. Now, if the user does not log out, his session continues.


## Week 9 (21 Nov - 28 Nov)

### Meeting Notes 

**Meeting Date:** 20/11/2016

**Meeting Time:** 15:00 - 19:00

**Meeting Place:** Boğaziçi University, Computer Engineering Building

**Participants:** 

Şenol KANCA

Şeyda KARADAĞ

Taner YİĞİT


**COMPLETED TASKS DURING MEETING**

1. As front-end team we worked on login and registration page.
2. we made the connection between server and our login/registration page.
3. Taner worked on annotation grouping.
***

## Week 7 (01 Nov - 08 Nov)

We met online and worked on the implementation of a prototype demonstrating basic text annotation.

**COMPLETED TASKS DURING MEETING**

1. Extended the Annotation model on both server and client sides by adding missing properties.
2. Implemented web services for url and index based queries on the server.
3. Added methods to the client for obtatining the count and annotation list from server.
4. Bugfixes.
5. Updated the project plan by adding sections for user guide, features, known bugs, and deployment.

***

## Week 6 (24 Oct - 31 Oct)

### Meeting Notes 
**Meeting Date:** 23/10/2016

**Meeting Time:** 14:00 - 19:00

**Meeting Place:** Boğaziçi University, Computer Engineering Building

**Participants:** 
                  
                  
Arda OFLUOĞLU
 
Okan MENEVŞEOĞLU

Şenol KANCA

Şeyda KARADAĞ

Taner YİĞİT

Tolga CANER

**COMPLETED TASKS DURING MEETING**

1. The diagrams are updated.
2. We completed the technological research and setup phase. we decided to write the codes with IntelliJ Idea: 
  [What is IntelliJ IDEA?](https://tr.wikipedia.org/wiki/IntelliJ_IDEA) 
3. We were divided into 2 groups. First group's members are Okan, Tolga and Arda and they are responsible for back-end. The second group members are Şenol, Şeyda and Taner and they are responsible for front- end.

***

## Week 5 (17 Oct - 23 Oct)

### Lecture Notes 
1. There should be "filtering" in the requirements. For instance, if a user wants to see only question annotations, the user should be able to see.

1. Filtering can be multi directional, such as filtering by motivation, date, user.

1. As database technologies, [Pouch.db](https://pouchdb.com/guides/) or [couch.db](http://couchdb.apache.org/) can be used for the project. 

1. There should be design details (target, body etc.) in the sequence diagrams. "Choosing target", "create body", "to show the targets as image" should be shown in the sequence diagrams.

### Meeting Notes 
**Meeting Date:** 15/10/2016

**Meeting Time:** 14:00 - 19:00

**Meeting Place:** Boğaziçi University, North Campus

**Participants:** 
                  
                  
Arda OFLUOĞLU
 
Okan MENEVŞEOĞLU

Şenol KANCA

Şeyda KARADAĞ

Taner YİĞİT

Tolga CANER

**COMPLETED TASKS DURING MEETING**

1. "Create annotation" and "view annotation" sequence diagrams were updated based on the lecture on October 10th. [Dummy text to test annotations]

2. Class diagram and activity diagram were drawn.

3. The implementation phase was started.

4. Lecture notes and meeting notes were added.

***

## Week 4 (10 Oct - 16 Oct)

**Meeting Date:** 09/10/2016

**Meeting Time:** 14:00 - 19:00

**Meeting Place:** Boğaziçi University, North Campus

**Participants:** 
                  
                  
Arda OFLUOĞLU
 
Okan MENEVŞEOĞLU

Şenol KANCA

Şeyda KARADAĞ

Taner YİĞİT

Tolga CANER

**COMPLETED TASKS DURING MEETING**

1. The requirements have been revised based on the lecture notes.
2. The sequence diagrams of "create annotation" and "view annotation" were drawn and uploaded to github.
3. The project plan was created.
4. Use case diagram was updated.
5. The personal log files were uploaded to git hub.
6. The technologies that will be used for this project were decided.
This document contains our weekly meeting notes related to our discussions, to-do's, and resolutions. We will be updating it weekly by adding new week entries to it.

***

### Tasks for next week
1. The sequence diagram for "view/create annotation" will be updated.
2. Class Diagram and Activity Diagram will be drawn.
3. Project plan will be updated.


   3.1 Set up of the technologies should be shown as an separate item in the plan.

   3.2 Assignments of the tasks should be shown in the plan.

4. The implementation phase is going to started next week.

## Week 3 (3 Oct - 9 Oct)

### Lecture Notes 
1. All requirements should be grouped by functions. Each group should include the related requirements.
1. There is no need to enumerate the main titles of the requirements but the sub categories should be enumerated
1. The requirements should cover the customers' all requirements.(completeness of the requirements)
1. There should be no conflict between the requirements.(consistency of the requirements)
1. The requirements should be written in details.
1. In the use case diagram, the admin can do more operations than a normal user. The team must fix the diagram.
1. Each team member should have a personal log file. The file should show how much time planned to spend for a specific task and how much time spent in practice.
1. All meeting notes and lecture notes should be written in GitHub.

### Tasks for next week
1. The sequence diagram for "view/create annotation" functions will be drawn.
2. The requirements will be updated based on the resolutions of the last course on October 3th.
3. Meeting notes will be written.