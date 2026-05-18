\# Continuous Integration and Delivery with Jenkins



\## Project Overview

This project demonstrates Continuous Integration (CI) using Jenkins with Selenium WebDriver and TestNG. The Jenkins pipeline automatically builds the project and executes automated test cases whenever code changes are pushed to the GitHub repository.



\---



\## Technologies Used

\- Java

\- Maven

\- Selenium WebDriver

\- TestNG

\- Jenkins

\- Git \& GitHub



\---



\## Project Structure



QA\_Testing

│

├── src

│   └── test

│       └── java

│           └── tests

│               └── LoginTest.java

│

├── pom.xml

├── Jenkinsfile

├── testng.xml

├── README.md



\---



\## Test Scenarios

The following Selenium test cases are implemented:



1\. Valid Login Test

2\. Invalid Login Test

3\. Empty Username/Password Test



Website used for testing:

https://the-internet.herokuapp.com/login



\---



\## Jenkins Pipeline Stages



1\. Build Project

2\. Run Selenium Tests

3\. Publish Test Reports



\---



\## Prerequisites



Before running the project, install:



\- Java JDK

\- Maven

\- Jenkins

\- Git

\- Chrome Browser



\---



\## How to Run the Project



\### Clone Repository



git clone https://github.com/bairavijayavel/SeleniumTestNG\_Project.git



\### Navigate to Project Folder



cd SeleniumTestNG\_Project



\### Run Tests Using Maven



mvn test



\---



\## Jenkins Setup



1\. Open Jenkins

2\. Install required plugins:

&#x20;  - Git Plugin

&#x20;  - Maven Plugin

&#x20;  - TestNG Plugin

&#x20;  - Blue Ocean Plugin



3\. Create Pipeline in Blue Ocean

4\. Connect GitHub repository

5\. Jenkins automatically detects Jenkinsfile

6\. Run pipeline



\---



\## Jenkins Reports



After pipeline execution, Jenkins generates:

\- Build reports

\- Test execution reports

\- Passed/failed test results



\---



\## GitHub Repository



Repository Link:

https://github.com/bairavijayavel/SeleniumTestNG\_Project



\---





