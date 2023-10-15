Welcome to the BP_FE wiki!

In this wiki we will be discussing the project, its components, work flow, and content. 

# IE Bank Corp App- Software Requirements Specification Document 
## 1. Introduction and Brief Overview
### 	Purpose of bank:
	The purpose of this Bank is to provide customers with a user interface which allows them to create an account, choose the currency they would like to use, and pick the country the account is located in. Wow! How sophisticated! 
### 	Technologies implemented: 
	This project uses a myriad technologies in order to bridge together the front end, the infrastructure, and the back end. Azure Resources were deployed into a resource group, and Github was used as the main platform to connect the project development to Azure. 
## 2. Constraints
### 	Schedule
	The project has a set deadline of October 15th at 1159pm. By this time, it should be fully functional and documented. 
	Resource Use Budget
	This project was done by many different software developers, and in order to deploy the necessary resources to execute the project, an Azure Resource Group was created by the professor. There is a set number of resources that can be created, and each software developer had to assign themselves their own alias to implement the resources and choose their own Azure region to deploy said resources. The resources were refreshed every day, so it was up to the individual to deploy them whenever they would be used. 
### 	Frameworks Implemented
	User Interface (Vue.js):
    		Role: Responsible for managing the user interface and enhancing user experience.
    		Communication: Interacts with the backend using RESTful API connections.

	Server-side (Flask):
    		Role: Oversees the execution of business operations, API endpoints, and handling of data.
    		Communication: Offers RESTful APIs to the user interface and connects with the PostgreSQL data storage.

		Data Storage (PostgreSQL):
    		Role: Holds all continuous data, including user profiles, transaction records, and account details.
    		Communication: The Flask backend accesses it through SQL queries.

	Azure Cloud Ecosystem:
    		Role: Serves as the hosting environment for the app and supplies computational power. Utilizes Azure’s online portal and Infrastructure as Code (IaC) for handling resources.
    		Communication: Resources are administered via Azure’s online portal, CLI, and Bicep programming language for IaC.

	GitHub & GitHub Actions:
    		Role: Enables version tracking and automates the processes of testing and deployment.
    		Communication: Operations are conducted through GitHub’s online interface and Git instructions.

	Development Tools Implemented
        See Frameworks Implemented. 
	Security Requirements
		Risks
                This app is relatively insecure because you can access it immediately as an admin; it is possible for anyone with access to the website to delete and edit accounts because there is no scale of privileges. In a real scenario, there would have to be a login page specific to admins that can manage account characteristics. 
		Regulations
                There are no policies and regulations that the app is meant to comply with based on the manual given to us by the IT director. 

## 3. General System Description
	### System Architecture Design
            -The user accesses the banking system via a browser. 
            -Then, browser accesses the MainPage Vue app.
            -Via the RESTful API, the Backend Flask app is accessed.
            -The Backend app has access to the Azure Cloud, the PostgreSQL Database, and Github.
            -Azure Cloud services access Azure storage and the resources. 
            -Github accesses GitHub Actions to deploy the local files into the environment via initialization of the infrastructure (BP-INFRA), then the backend (BP-BE), and finally the frontend (BP-FE). 



### 	Release Strategy & Environments Design
        The software will adhere to a Continuous Integration/Continuous Deployment (CI/CD) workflow, enabled by GitHub Actions. This guarantees automatic testing and deployment of any modifications made to the repository to the Azure cloud platform.
1) Development Stage: Developers collaborate on feature branches, initiating pull requests  upon completion of a feature.
2) Code Assessment: Pull requests undergo review prior to merging. A series of automated tests, comprising unit tests, are executed to verify the quality of the code.
3) Integration and Deployment: After receiving approval, the alterations are integrated into the primary branch, activating an automated deployment process to the Azure cloud platform.

## 4. Requirements
	### Functional
### 	Interface
### 	Non-functional
#### 		System Maintenance and Support 
## 5. Software Modeling
	### Flow of Events
		#### Accessing bank's home page
#### 		Adding a new account
#### 		Accessing the skull
### 	Database Model
### 	Class Model
## 6. SQA Requirements
	### Quality Plan
### 	Test Plan
		#### Approach
#### 		Tasks to perform
#### 		Tests Implemented (the ones we have and the new ones to be generated)
## 7. Further comments: 
	
