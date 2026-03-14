# SKILL-13 – Deployment of Full-Stack Application (Spring Boot + React)

This project demonstrates how to deploy a full-stack application.

Structure:
backend/  -> Spring Boot backend
frontend/ -> React frontend

Steps:

1. Generate React build
   cd frontend
   npm install
   npm run build

2. Package Spring Boot backend
   cd backend
   mvn clean package

3. Run backend JAR
   java -jar target/backend.jar

4. Deploy React build
   Copy build files to:
   backend/src/main/resources/static/

5. Run backend again and open:
   http://localhost:8080

Note:
- Update API URL in frontend .env before build when deploying to a different host.