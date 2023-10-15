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
Flask Application: This component serves as the backbone of the backend system, handling HTTP requests effectively. It processes incoming requests and generates responses, enabling seamless interactions with the system.

Database: The system relies on a PostgreSQL database as its data repository. The Flask-SQLAlchemy library, in conjunction with the psycopg2 library, facilitates the interaction with this database. This combination ensures that data is securely stored and persistently available for retrieval and manipulation.

Configuration: To manage system settings, environment variables, and secrets, the project utilizes the python-dotenv library. This approach allows for a flexible and secure configuration setup, ensuring that sensitive information remains protected.

Testing: Testing is an integral part of the system's development process. It leverages the pytest framework, enabling comprehensive unit testing to validate the functionality of various system components. Additionally, the pytest-cov framework is employed to analyze code coverage, providing valuable insights into how thoroughly the codebase is tested.

## Release Strategy & Environment Design

### Release Strategy:
The application adheres to a CI/CD (Continuous Integration / Continuous Deployment) model, managed via GitHub actions. This streamlines the deployment of the latest resources to the Azure cloud, automatically reflecting any code changes in the Azure resources. The release strategy encompasses three primary stages:

1. **Development Phase:** During this phase, code is developed, new features are implemented, and separate branches are created for various tasks. These branches are subsequently submitted via pull requests.

2. **Code Review:** To advance to the next stage, code undergoes a pull request review, ensuring that all changes are approved by a verified user. Automated tests validate the code.

3. **Deployment:** The workflow merges changes from different branches into the main branch, which is then deployed to the Azure Cloud.

### Environments:
1. **Local Environment:** This environment serves for local feature development and testing.
2. **Development Environment:** The primary purpose of this environment is to deploy code to the cloud with certain limitations on resource scaling.
3. **User Acceptance Environment:** This environment emulates a production-level setup and allows for thorough application testing before it reaches actual users. Notably, it utilizes more robust Azure resources compared to the Development Environment.

## Functional Requirements

### Current Features
The system currently supports the following functions:
- Addition of new users to the system.
- Querying specific users based on their UID.
- Updating specific user information, given their UID.
- Deletion of specific users from the system, based on their UID.

### New Features
The new features being added are:
- Introduction of a Home Page to greet users when accessing the site.
- Inclusion of a country field parameter for all user accounts.

### Sources of Inputs
Inputs to the system originate from:
- User Inputs: Provided through website forms for accessing webpages, creating users, or editing user names.
- API Calls: Backend API endpoints used to interact with the database.

### Input Validation
For account fields:
- During account creation, the name, currency, and country fields must be filled. The currency field only accepts '$' or '€' as valid inputs for account creation.
- When editing an account's username, the name must have a minimum length of one character for the update to proceed.

HTTP Requests:
- The system exclusively accepts GET, POST, PUT, and DELETE requests, each associated with distinct functionalities.

### Processing Requirements
- Database Operations: The PostgreSQL database handles read, create, update, and delete operations concerning user actions.
- Error Handling: Appropriate error messages are displayed when an operation fails to complete.

### Outputs
- Account Information: The system presents relevant account information as requested.
- Error Messages: Relevant error messages are displayed when necessary.

# Interface Requirements

## Main Interfaces
1. **Web User Interface:** This is the primary interface for users to interact with the application. It is built using Vue and styled with CSS. The web interface allows users to access information about various accounts.

2. **RESTful API:** The backend API acts as a bridge between the backend and frontend, handling requests and responses for account functionalities using Flask and SQLAlchemy.

3. **Database Interface:** The backend directly interacts with the PostgreSQL database to perform read, update, create, and delete operations.

4. **Azure Cloud Interface:** All application resources are hosted in Azure, providing management capabilities through the Azure CLI or Azure portal.

5. **GitHub Interface:** The codebase for the application is hosted on GitHub, organized into distinct repositories. It offers version control, code review, and automated deployment via GitHub Workflows.

# Non-functional Requirements

### System Maintenance and Support

**Maintenance Requirements**
- **Regular Updates:** The system will undergo periodic maintenance as new requirements are developed. This ensures the application's functionality and compatibility with various components.

- **Monitoring:** Azure Application Insights and Azure Monitor are employed for real-time monitoring, notifying users based on predefined thresholds, such as website traffic and performance.

**Support Requirements**
- **Documentation:** Comprehensive documentation is provided and continuously updated. It offers clear instructions for development in external environments and addresses functionality issues as they arise.
# 7-Software Designing
## 7.1 Use Cases & Flowcharts
### Homepage Access
| Attribute  | Description |
|------------|-------------|
| Use Case   | Homepage Access |
| Summary    | The user views the IE Bank Homepage, navigating to either the skull section or the accounts segment. |
| Basic Flow | 1. User initiates and views the application. 2. User interacts with the Skull section. 2.1 The database's details are integrated into the site. 3. User interacts with the Accounts section. 3.1 The application retrieves all user data via its API. 3.2 The displayed data shows all users from the database. |
| Postconditions | The homepage is displayed to the user. |

### Add New account
| Attribute  | Description |
|------------|-------------|
| Use Case   | Account Registration |
| Summary    | User inputs a new account into the bank system with necessary details. |
| Basic Flow | 1. User navigates to the accounts page and selects the add account option. 2. A form appears for the user's input. 3. After completing the form, a request is sent to the backend to register a new user via API. 4. Backend acknowledges the successful user registration. 5. A request is made to retrieve all users from the backend. 6. Updated user information is showcased. |
| Postconditions | The new account details are visible and updated correctly. |

### Editing account 

| Attribute     | Description                                                                  |
|---------------|------------------------------------------------------------------------------|
| Use Case      | Altering the name of a pre-existing account                                  |
| Summary       | The user has the capability to modify the name linked to an existing account |
| Basic Flow    | 1. The user activates the edit feature on a given account.                   |
|               | 2. A modification form is presented to the user.                             |
|               | 3. User provides a fresh name and activates the save feature.                |
|               | 4. A check determines if the new name is valid.                              |
|               | 5. Upon valid name entry, the interface auto-updates and informs the backend. |
|               | 6. The backend processes the API request to amend the name.                  |
| Postconditions| The account's name is updated and reflects the change.                       |

##  7.2 Class Diagram
## Account Class Overview

The `Account` class offers a deeper look into the existing class of our program. The image below showcases six distinct attributes:

- Account_name
- Account_country
- Account_number
- Account_balance
- Account_currency
- Account_status

It's crucial to highlight that the `account_number` is composed of 20 random digits, guaranteeing each account has a unique identifier.

###Account Attributes

| Attribute       | Data Type |
|-----------------|----------|
| account_name    | String   |
| account_country | String   |
| account_number  | int      |
| account_balance | float    |
| account_currency| Char     |
| account_status  | String   |

## Database Design

The project's database design is straightforward, focusing on a single primary table that houses account details. This table encompasses:

- Account_name
- Account_country
- Account_number
- Account_balance
- Account_currency
- Account_status

The design's simplicity mirrors the depicted Account class, thus no additional visual representation is offered.

# Quality Assurance Criteria

## Testing Strategy

Our testing strategy aligns with the app development requirements, aiming to guarantee consistent quality and reliability for the newly integrated functionalities. Two principal testing methods were employed: 

- *Unit Testing*: Concentrates on validating individual attributes of the Account class.
- *Functional Testing*: Ensures correct route responses within the system.

These tests are automated and initiated during backend workflow processes, ensuring seamless data operations.

### Added Tests

#### Functional Test Cases:

*1. Account Deletion Verification*:
   - *Purpose*: Validate the delete operation's functionality and its respective response.
   - *Procedure*:
     - Initiate a Flask app.
     - Delete an account on the '/accounts' route.
     - Ensure a 200 status response.

*2. Account Retrieval by ID*:
   - *Purpose*: Verify the capability to fetch an account using its unique ID.
   - *Procedure*:
     - Start a Flask app.
     - Request an account from the '/accounts' route.
     - Confirm a 200 status response.

#### Unit Test Cases:

*1. 'repr' Attribute Check*:
   - *Purpose*: Confirm that each account's 'repr' attribute correctly identifies its origin.
   - *Procedure*:
     - Launch a Flask app.
     - Create a new Account.
     - Ascertain the 'repr' method's accuracy.

*2. Account Deactivation Method Verification*:
   - *Purpose*: Ensure the account's deactivation function operates as intended.
   - *Procedure*:
     - Start a Flask app.
     - Instantiate a new Account.