# hiring-workflow-camunda
Hiring workflow automation using Camunda 8 and Spring Boot with dynamic candidate routing and job workers.

✨ Features
BPMN-based workflow design
Candidate data collection using Camunda Forms
Domain-based routing (Backend / Frontend)
Experience-based decision handling
Backend job workers using Spring Boot
Event-driven workflow execution using Zeebe

🛠 Tech Stack
Java
Spring Boot
Camunda 8 (Zeebe)
BPMN 2.0
Maven

🔄 Workflow
Candidate enters details (Domain, Experience)
Domain is validated using Job Worker
Gateway routes candidate:
Backend → Backend Interview
Frontend → Frontend Interview
Interview scheduling message is generated

▶️ How to Run
Start Camunda 8 (SaaS or local)
Run the Spring Boot application
Deploy the BPMN model
Start a process instance

📌 Sample Output
Backend interview scheduled successfully
Frontend interview scheduled successfully

👨‍💻 Author
Ayush Charde
