# Introduction
## Product Description
### Purpose of the Software
The bank account management system is being developed to modernize and enhance the account management processes at IE Bank Corp. This software will provide customers and bank staff with a user-friendly and efficient platform to manage accounts and keep track of them. The primary objective is to cater to evolving user requirements and business demands, thereby offering an enhanced and competitive banking solution. 

### Key Features and Capabilities
* Improved User Interface to provide increased user engagement, easier access to key features, and better navigation.
* GitHub Flow Implementation as the branch-based workflow strategy. This enforces structured version control, streamlined collaboration, and efficient code review processes.
* Users can specify the country associated with a new bank account during the account creation or editing process.
* Unit Testing to verify the functionality of backend API code, promoting code quality and reliability.
* Functional Testing to ensure that the software meets specified requirements and functions as intended.
* Integration of Azure Application Insights for real-time monitoring of the web application.
* Deployment of a UAT environment that mirrors the production environment. That allows for testing to verify the application's reliability, functionality, and adherence to quality standards before release.

### Objectives
1. Improved Experience for Users
* Simplify the online application's navigation, boost user interaction, and enhance information availability.
2. Enhancement of Data
* To improve the depth of customer data, add a new option that lets consumers enter the "country" when opening a new bank account.
* Assure the accuracy and applicability of the data related to client accounts.
3. Simplified Process for Development Work
* As the branch-based workflow approach, use the GitHub Flow to promote cooperation, version control, and code review.
* Boost the effectiveness of project management and development procedures.
4. Tracking Applications:
* Use Azure Application Insights to keep an eye on the application's uptime, user interactions, and performance in real time.
* To ensure high application quality, make sure proactive issue identification and quick remediation are in place.
5. Environment for User Acceptance Testing (UAT)
* To thoroughly test the application before releasing it, set up a UAT environment that is identical to the production configuration.
* Make sure the application satisfies strict functionality and reliability requirements to reduce the possibility of production problems.

## Constraints
### Standards (including hardware and software) Imposed on the Solution
* Data Security and Privacy: Strong encryption and data protection measures must be implemented to ensure the security and privacy of user data
* Regulatory and Compliance Requirements: The project must adhere to industry-specific regulations, such as financial or healthcare compliance standards.
* Compatibility with existing systems and databases.
* The software's user interface and user experience must follow specific design and usability guidelines.

### Schedule and Budget
The project has a predefined schedule that imposes time constraints and delivers all the requested features.. It is to be delivered on October 15th at 11:59. There is a predefined budget for the project, which includes costs associated with development, testing, deployment, and ongoing maintenance. Hence we have limited resource groups to deploy. 

### Preferred Software Programming Language(s) and Development Tools
Specific programming languages and development tools should be used in the project as preferred by the organization. Backend, Frontend, and Infrastructure each have different requirements. 

BackEnd:
Constructed using the Flask Framework in Python with a PostgreSQL database to store data.

FrontEnd:
constructed using Vue.js to handle backend request processing and generate the  web pages that are presented to the user.

Infrastructure:
Using bicep technologies to be able to deploy the necessary resources to Azure

In addition, Github and Azure were used to connect all these workflows.

### Handling of Security Requirements (if any)
* Comprehensive security measures, including data encryption, access controls, and security audits, must be in place to protect sensitive information.
* Security measures used in this case are github secrets and variables.

## General System Description
### System
The financial software system is a comprehensive platform designed to manage and facilitate various aspects of financial transactions, account management, and user interactions. It is intended to provide a user-friendly and secure environment for customers to access and manage their financial information. It uses materials from different sources and combines them all to output a user friendly platform that connects to a postgreSQL in the backend.

### System Architecture design


### Release strategy & environments design








