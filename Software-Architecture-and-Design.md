The Wiki provides an architectural overview of the Wits Quiz Bank, a software that is meant to accompany the lecturer in the making of the exams. Following the 4+1 Architectural View Model, this wiki details the logical, process, development and physical views, as well as the scenarios. 
<table>

### Scenarios
 
This view details the requirements and use-cases of the quiz bank. 

**Functional requirements:**

REQ 1. The system should allow user access (login with username and password) while preventing access to unregistered user

REQ 2. The system should allow the lecturer to manage multiple courses, with each course being able to contain a large number of questions.

REQ 3. The system should display in a legible way the list of courses/questions, and allow the user to select any on them

REQ 4. The system should allow the lecturer to filter through the questions, using any filter (s)he sees fit.

REQ 5. The system should allow users to add/modify/delete questions

REQ 6. The system should allow the lecturer to create a test/exam (drag and drop function), and to save it either as a draft or a final test.

REQ 7. The system should allow export of a test to a LaTeX file and a pdf.

REQ 8. The system should keep track of the last time a question was used in a test

REQ 9. All functionality must be available from local PCs.



**Non-functional requirements:**

REQ 10. _Functionality_: The system should be able to perform all the necessary functions required by the Quiz Bank, without relying on another system to perform these functions

REQ 11. _Usability_: The system should be user-friendly: clear layout, function easy to find, logical flow between pages and functionalities. 

REQ 12. _Reliability_: The system needs to show accurate, correct and updated data all the time

REQ 13. _Performance_: The system should handle/process requests and retrieve data relatively fast (a few seconds) 

REQ 14. _Scalability_: The system should be scalable to allow multiple users to be able to register in the system. The system should also be able to handle large volumes of data without providing a significant time delay. 

REQ 15. _Deployment_: The system should be easy to deploy on the local device and establishes relevant connection with the servers 

REQ 16. _Testability_: The system should be easily testable and achieve good coverage to ensure it is running appropriately without any major bugs.

REQ 17. _Development_: The system should be developed so as to allow an easy updating or improving of the system and adding of new features. 

REQ 18 _Security_: The system should check that the password matched a username.

REQ 19. _Maintainability_: The System should be be easy to maintain 


**Use cases**

![Use cases diagram](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/Use%20Case%20Diagram.png)

![UC 1 2 3](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/Use%20cases/UC%201%202%203.png)
![UC 4 5](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/Use%20cases/UC%204%205%20.png)
![UC 6 7](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/Use%20cases/UC%207%206.png)
![UC 8 9](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/Use%20cases/UC%208%209.png)
![UC 10 11](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/Use%20cases/UC%2010%2011.png)
![UC 12 13](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/Use%20cases/UC%2012%2013.png)
![UC 14 15](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/Use%20cases/UC%2014%2015.png)

**Traceability Matrix**

![Traceability matrix](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/tracability%20matrix%20quiz%20bank.png)

### Logical View

This view details the services provided by the system to end-users with a class diagram.

![class diagram](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/Class%20diagram.png)

### Process View

This view highlights the dynamic aspects of the system, such as the processes and the communications between them, with some activity diagrams

![create user](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/login-create-user-activity-diagram.png)
![create course](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/activity-course-create.png)
![create question](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/SD%20activity%20diagrams-create%20question.png)
![edit course](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/SD%20activity%20diagrams-modify%20question.png)
![create test](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/SD%20activity%20diagrams-create%20test.png)

### Development View

This view, also called the implementation view, details the software from a programmer’s perspective with a component diagram

![Component diagram](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/Component%20Diagram.png)

### Physical View

This view provides an insight on the system from an engineer point of view; it draws the topology of the software components on the physical layers and of the physical connections between them with a deployment diagram

![Deployment diagram](https://github.com/awesome-5/Quiz-bank/blob/master/Diagrams/Deployment%20Diagram.png)
