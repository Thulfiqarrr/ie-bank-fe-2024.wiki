## Introduction
This document provides information about the Bank Account Management System, a project by the IT Development Department at IE Bank Corp. The goal of the project is to improve banking services and make the user experience better.

It outlines the development process and the solutions used to meet these goals. Thank you for reviewing this information about our work in banking technology.
### General System Description

Why is the software being developed?

This project aims to improve IE Bank Corp's account management system, which currently suffers from a weak architecture. Business analysts have raised concerns about missing features that impact the user experience. The goal of this development is to fill those gaps and ensure the system can scale for future growth.

Key Features and Capabilities

Main features include:

Manage user information.
Create new accounts.
Search for users by their ID.
Update user details using their ID.
Delete users by their ID.
User Info Required for the Upgrade

The upgrade includes:

A homepage accessible via the root URL.
An option for users to specify their country when creating a new account.
User Acceptance Testing (UAT) Environment

The system now supports a dedicated testing environment that mirrors the production setup, allowing thorough testing of new features before they are live.

Version Control (GitHub Workflows)

GitHub workflows are integrated to improve version control, making the deployment process more efficient.

Objectives (Software Project Goals)

Enhance user experience with a more intuitive homepage and additional fields for bank account details.
Address technical debt by following industry best practices, including comprehensive unit and functional testing.
Ensure a smooth transition from UAT to production, supporting seamless deployment and operation.
This section should also summarize the decision to develop software of a particular type. 
For some software types, certain sections are not applicable
 -->

### System Context

The IE Bank System project enhances existing banking software and operates as part of a larger ecosystem, utilizing various Microsoft Azure technologies and services. It integrates with other systems and is not a standalone application.

Front End:

Built with Vue.js.
Displays information and handles user interactions in the banking interface.
Back End:

Developed using Python’s Flask framework.
Manages server-side processes, data handling, and communication with the database.
Azure Platform:

The application is hosted on Microsoft Azure, which provides cloud infrastructure for deploying, managing, and scaling the system.
Azure also supports the integration of different services and essential resources.
Database:

PostgreSQL is used for structured data storage within the Azure environment, ensuring reliable and efficient data management.
GitHub:

Version control, issue tracking, and collaboration are handled through GitHub.
GitHub Actions is used to automate deployments and manage CI/CD workflows.
Integration:

Vue.js, Flask, Azure, PostgreSQL, and GitHub work together to provide a seamless banking solution, enabling smooth functionality, data management, and user interaction.
User Roles
Key system users include:

End-users: Can create and manage bank accounts.
Bank administrators: Oversee account activities.
IT Director: Manages technical and operational aspects of the system.
Currently, the system does not have advanced user permissions like login, but future versions will include these features for improved user access and security.

Security Measures
Protecting sensitive data, such as user passwords, is a top priority. To ensure security:

GitHub secrets and variables are used to securely manage sensitive information.
This approach ensures data confidentiality and protection from unauthorized access.

Scalability
To support growth and maintain responsiveness:

Monitoring is set up in the development and UAT environments to assess application performance.
Future improvements will focus on:

Optimizing content and database queries.
Implementing caching, load balancing, and indexing to enhance performance and scalability. -->

### Assumptions

Azure Resource Deployment:

Follows Microsoft Azure deployment standards and cloud-native best practices.
GitHub Actions orchestrates the resource deployment process, ensuring compliance with Azure’s deployment formats.
High traffic on Azure has led to resource deployment delays and failures, making resource management strategies necessary to optimize deployment.
Time and Budget Constraints:

Project Deadline:
The project must be completed by October 15th, 2023, 23:59.
Developers are limited to the resources assigned within the designated resource group.
Budget:
The project operates within predefined financial limits set by the instructor, accounting for resource allocation and licensing fees.
Tech Stack Constraints:

Backend:
Built using Flask for server-side operations.
PostgreSQL is used for persistent data storage.
Frontend:
Developed with Vue.js to manage user interfaces and interactions.
Infrastructure:
Uses Azure Bicep for resource management in the Azure cloud.
GitHub is used for version control and code hosting.
GitHub Actions automates resource deployments and CI/CD workflows.
Learning Curve:

The adoption of new technologies, such as Flask, PostgreSQL, Vue.js, Azure Bicep, and GitHub, presented a learning curve, but also enhanced skills and understanding.
B. Standards Imposed on the Solution
Deployment:

The system must be deployed on Microsoft Azure, adhering to Azure’s best practices for cloud-native applications.
GitHub Actions is used to manage continuous integration and deployment, following GitHub's recommended workflows.
C. Schedule
Fixed Deadline: October 15th, 2023, 23:59.
D. Preferred Software Programming Languages
Frontend: Vue.js.
Backend: Python with Flask.
E. Required Development Tools
Frontend Development: Vue.js.
Backend Development: Python with Flask.
CI/CD Workflows: GitHub Actions.
F. Security Requirements
Compliance: Must follow Azure’s security protocols to ensure secure data handling, access control, and encryption.




## Software Requirements
System Environments and Modes
High-Level Architecture: The Bank Account Management System utilizes a combination of a client-server model and microservices architecture, offering flexibility, modularity, and scalability. Below is a detailed overview of the system’s architecture:

Client-Server Model:

Frontend:
Built with Vue.js to manage user interactions and deliver a user-friendly interface.
Backend:
The server-side logic is managed by Flask, which handles business logic, processes HTTP requests, and communicates with the database.
Microservices Approach:

The system follows a microservices architecture, enabling independent development, seamless updates, and the ability to quickly adapt to new banking requirements.
Components such as Vue.js, Flask, and Azure Bicep operate independently and can scale as needed.
System Architecture Design:

Flask Application:

Manages backend logic and incoming HTTP requests using the Flask framework.
Interfaces with the PostgreSQL database through Flask-SQLAlchemy for efficient data storage and retrieval.
Resource Deployment:

Azure Bicep is used to implement Infrastructure as Code (IaC), managing the deployment of resources in the Azure cloud. This method ensures consistent and efficient resource provisioning.
Database:

The system employs PostgreSQL as the primary database, with resources managed within the Azure environment.
Flask-SQLAlchemy is used for structured data management, interfacing seamlessly with the database.
Testing:

The application is tested using the pytest framework to ensure proper functionality.
pytest-cov measures test coverage, highlighting areas that require additional testing.
Communication Protocols:

RESTful API:
The Vue.js frontend interacts with the Flask backend through RESTful APIs, managing user interactions efficiently.
Axios is used to simplify HTTP requests, enabling smooth data exchange between the frontend and backend.
POSTMAN was utilized to test various HTTP methods such as GET, POST, DELETE, and PUT requests.
The Bank Account Management System balances traditional and modern architectural principles. By incorporating a client-server model alongside microservices, the system provides a modular, scalable, and user-centric platform. The integration of Flask, Vue.js, Azure Bicep, and PostgreSQL creates a smooth, efficient workflow from frontend interactions to backend processing and resource management.
### Functional requirements
User Account Creation

Purpose: Add a new user account to the system.
Inputs: User-provided information (name, currency, country).
Validation: Check that all fields are filled, currency is ISO-compliant, and no duplicate accounts exist.
Process: Validate inputs, generate a unique account number, store in the database.
Outputs: Success confirmation or error message.
Account Viewing

Purpose: Show all active user accounts.
Inputs: Data retrieved from the backend database.
Validation: Exclude deactivated or deleted accounts.
Process: Execute database query, handle errors if the database is unreachable.
Outputs: List of active accounts (name, account number, balance, currency, status).
Account Deletion

Purpose: Remove a user account from the system.
Inputs: User selects an account to delete.
Validation: Confirm the account exists and has no dependencies.
Process: Confirm deletion, remove account from the database, handle failures.
Outputs: Deletion confirmation or error message.
User Information Update

Purpose: Modify user details like name or country.
Inputs: User-provided updated details.
Validation: Ensure valid entries and confirm the account exists.
Process: Update the database, handle validation or connectivity issues.
Outputs: Confirmation of update or error message.
Account Retrieval by ID

Purpose: Fetch specific account information using the account ID.
Inputs: User-provided account ID.
Validation: Ensure the account is valid and active.
Process: Query the backend, handle invalid ID entries.
Outputs: Display account details or error message.
Transaction History Viewing

Purpose: Display a list of transactions for a specific account.
Inputs: User-selected account ID.
Validation: Confirm the account selection is valid.
Process: Fetch transaction history from the database.
Outputs: Display list of transactions.
Account Search

Purpose: Search for accounts based on criteria such as name, ID, country, or currency.
Inputs: User-input search query.
Validation: Ensure search terms are valid and match existing accounts.
Process: Execute search query, handle cases with no matches.
Outputs: Display search results or a "no matches found" message.
Fund Transfers

Purpose: Transfer money between two accounts.
Inputs: Sender and receiver account details, along with the transfer amount.
Validation: Confirm valid accounts and ensure sufficient balance in the sender's account.
Process: Deduct from the sender’s account and credit the receiver’s, handle any transfer errors.
Outputs: Transfer confirmation or error message.
Financial Report Generation

Purpose: Generate financial reports for selected accounts.
Inputs: User-provided criteria (date range, accounts).
Validation: Confirm valid input criteria and accounts.
Process: Query the database for relevant data and format the report.
Outputs: Downloadable PDF or CSV report.
Balance Inquiry

Purpose: Display the current balance of an account.
Inputs: User-selected account.
Validation: Ensure the account is valid and active.
Process: Query the database for the account balance.
Outputs: Display the current balance.
Country Addition for Account

Purpose: Add a country field during account creation.
Inputs: Manually entered ISO-compliant country code.
Validation: Ensure the country code is valid.
Process: Update the account details.
Outputs: Success confirmation or error message.
Currency Addition for Account

Purpose: Add a currency field during account creation.
Inputs: User-provided currency code (ISO 4217).
Validation: Confirm the currency code is valid.
Process: Update the account details.
Outputs: Success confirmation or error message.
Name Addition for Account

Purpose: Add a name field during account creation.
Inputs: User-provided name.
Validation: Ensure the name is valid and not left blank.
Process: Insert the name into the account record.
Outputs: Confirmation of success or error message.
Account Status Check

Purpose: Check whether an account is active or inactive.
Inputs: User inputs the account ID.
Validation: Confirm the account exists.
Process: Query the account status from the database.
Outputs: Display account status.
Deposit Funds

Purpose: Deposit money into an account.
Inputs: Account ID and deposit amount.
Validation: Ensure the deposit amount is positive and the account is valid.
Process: Add the deposit to the account balance.
Outputs: Confirmation of successful deposit.
Fund Withdrawal

Purpose: Withdraw funds from an account.
Inputs: Account ID and withdrawal amount.
Validation: Ensure the account has sufficient balance and is valid.
Process: Deduct the withdrawal amount from the account balance.
Outputs: Confirmation of successful withdrawal.
Invalid Operation Error Handling

Purpose: Display error messages when operations fail.
Inputs: User actions that trigger errors (e.g., invalid data entry).
Validation: Identify the invalid input or action.
Process: Initiate error handling routines.
Outputs: Display appropriate error message.
Session Timeout

Purpose: Automatically log users out after a period of inactivity.
Inputs: User session data.
Validation: Set the timeout period to 15 minutes.
Process: Monitor user activity and log out inactive users.
Outputs: Redirect users to the login page.
Account Sorting and Filtering

Purpose: Sort and filter accounts by criteria such as balance, currency, or status.
Inputs: User-selected sorting and filtering criteria.
Validation: Ensure the sorting criteria are valid.
Process: Query the database and sort the results accordingly.
Outputs: Display the sorted and filtered accounts.
Currency Support Verification

Purpose: Verify which currencies are supported by the system.
Inputs: User selects a currency from the available options.
Validation: Ensure only supported currencies are shown.
Process: Query the configuration file for supported currencies.
Outputs: Display the list of supported currencies.






-->

### Non-functional requirements

Security

Importance: Ensuring robust security across DEV, UAT, and PROD environments is essential for protecting data and maintaining system integrity.
Data Encryption:

At Rest: All sensitive data stored in Azure Database for PostgreSQL must be encrypted using AES-256 encryption.
In Transit: Data transmitted between the frontend, backend, and database should be encrypted using TLS 1.2 or higher.
Access Control:

Implement Azure RBAC (Role-Based Access Control) to limit access to sensitive resources. Only authorized users should have access to critical functionalities, especially in production.
Enforce multi-factor authentication (MFA) with Azure Active Directory for accessing essential components such as the database.
Network Security:

Leverage Azure Firewall and Network Security Groups (NSGs) to manage traffic control, allowing only trusted IP addresses in production.
Use virtual network service endpoints to securely connect Azure services.
GitHub Secrets:

Safeguard sensitive information such as API keys and credentials by storing them in GitHub Secrets to ensure secure deployments.
Automated Security Scanning:

Use tools like Azure Security Center for continuous vulnerability scanning in all environments (DEV, UAT, PROD), enabling early identification of potential security risks.
Availability and Reliability

Ensuring the system is always operational and minimizing downtime is key to maintaining service efficiency.
Service Level Agreements (SLA):

Aim for an availability SLA of 99.9%, minimizing system downtime during maintenance and deployments.
Availability Zones:

Deploy the system across multiple Azure Availability Zones to ensure continued operation in case of data center outages.
Uptime Monitoring:

Use Azure Log Stream to monitor uptime in the DEV environment, and configure similar monitoring for UAT once permissions are secured.
Redundant Backups:

Implement regular automatic backups for databases and configuration files in all environments to minimize data loss.
Auto-scaling:

Use Azure App Service Autoscale to automatically adjust the number of active instances based on traffic, ensuring system reliability during usage spikes.
Recoverability

Quick recovery from failures or disasters is essential to minimize downtime and data loss.
Point-in-Time Recovery:

Enable point-in-time recovery for Azure Database for PostgreSQL, allowing the system to be restored to a previous state in case of failure.
Azure Site Recovery:

Configure Azure Site Recovery to replicate the web application to a secondary region, providing failover capabilities in case of disasters.
Disaster Recovery Plan:

Develop a disaster recovery plan with a Recovery Time Objective (RTO) of 30 minutes and a Recovery Point Objective (RPO) of 15 minutes.
Backup Testing:

Conduct regular tests of backups and recovery procedures in UAT and PROD environments to ensure readiness for disaster recovery.
Automated Failover:

Configure Azure Database for PostgreSQL Flexible Server for automatic failover to minimize downtime during failures.
Business Continuity

The system must maintain essential business operations during outages or disasters.
Critical Operations Maintenance:

Ensure that core banking operations remain functional during outages by using Azure Traffic Manager to reroute traffic to alternate regions or servers.
Communication Plan:

Use Azure Monitor to send alerts to stakeholders during incidents and establish clear communication channels for managing recovery efforts.
RTO and RPO Compliance:

Ensure a Recovery Time Objective (RTO) of 30 minutes and a Recovery Point Objective (RPO) of 15 minutes for critical operations, minimizing downtime and data loss.
Periodic Drills:

Conduct quarterly disaster recovery drills to simulate scenarios and ensure that the business continuity plan is effective and stakeholders are prepared.
Minimal Customer Impact:

Ensure the frontend maintains availability with minimal disruptions during disaster recovery efforts, preserving user trust.
Cost Management

Efficient cost management is crucial for optimizing resource usage and minimizing unnecessary expenses.
Cost Monitoring:

Use Azure Cost Management and Billing to track real-time costs across DEV, UAT, and PROD environments.
Autoscaling:

Implement Azure Autoscale to dynamically adjust resources based on demand, reducing costs during low-traffic periods.
Cost Alerts:

Set up cost thresholds and configure Azure alerts to notify the team if spending exceeds predefined limits, helping prevent unexpected cost surges.
Reserved Instances:

For long-term, predictable workloads, leverage Azure Reserved Instances to reduce costs compared to pay-as-you-go pricing.
Resource Tagging:

Use Azure Resource Tagging to categorize costs by department or project, helping identify cost-saving opportunities.
System Maintenance and Support

Regular maintenance ensures that the system remains functional and performant with minimal downtime.
Version Control:

Use GitHub for version control, ensuring that all code changes are properly tracked and can be reverted when necessary.
Patch Management:

Apply regular patches and updates through Azure Update Management, testing changes in DEV and UAT environments before deploying them to production.
Automated Monitoring:

Use Azure Monitor and Application Insights to continuously monitor system health and trigger alerts for any performance issues.
Incident Management:

Set up Azure Service Health to notify the team of incidents and provide guidance on how to resolve them.
User Support:

Provide users with access to documentation and self-service tools, such as FAQs, to help troubleshoot common issues independently.






#Release Strategy
The application utilizes a Continuous Integration/Continuous Deployment (CI/CD) approach, managed via GitHub Actions, ensuring smooth updates and deployments to the Azure cloud. The release process is divided into three main phases:

Development Phase:

New features are developed, with individual branches created for each feature.
Code is submitted through pull requests for review and testing.
Code Review:

Submitted code is reviewed via pull requests.
Automated tests are run to verify code quality and functionality before approval.
Merge and Deploy:

Once the tests pass and the code is approved, the feature branch is merged into the main branch and automatically deployed to Azure.
Environments
Local Environment:

Used for feature development and testing prior to cloud deployment.
Development Environment:

Deployed to the cloud with limited resources to mimic real-world conditions, providing a controlled environment for testing new features.
User Acceptance Testing (UAT) Environment:

Simulates production scenarios, allowing thorough testing without impacting actual users.
Uses more powerful Azure resources than the development environment, ensuring that performance under realistic conditions is validated.
#### Security

Description: The system must maintain optimal performance during normal and peak usage, supporting concurrent users across all environments.

Performance Metrics:

Development Environment: The system should support up to 10 concurrent users with a response time of less than 2 seconds for core operations such as creating and editing accounts.
Testing/UAT Environment: It must handle up to 50 concurrent users, maintaining a response time below 2 seconds for key operations. Load testing should simulate peak usage scenarios.
Production Environment: The system should support up to 100 concurrent users, ensuring a response time under 2 seconds for key operations. Monitoring tools must be deployed to detect performance bottlenecks and automatically scale resources as needed.
Data Encryption
Description: Sensitive data must be encrypted both at rest and in transit across all environments using Azure App Service and Azure Database for PostgreSQL.

Security Controls:

Development Environment: Enable TLS for data encryption in transit between the app and the database. Utilize Azure’s disk encryption for storing data.
Testing/UAT Environment: Encrypt data in transit using TLS and apply Transparent Data Encryption (TDE) to the Azure Database for PostgreSQL for at-rest data protection.
Production Environment: TLS encryption must be enforced for all communications between Azure services. TDE must be used to secure sensitive data stored in the production database.
Audit Logging and Monitoring
Description: The system must implement detailed logging and monitoring of security-related events in Azure App Service and Azure Database for PostgreSQL.

Security Controls:

Development Environment: Use Azure Monitor and Application Insights to track key development activities, including failed access attempts and database query activity.
Testing/UAT Environment: Enable diagnostic logging to capture security events such as unauthorized access and performance issues. Regularly review logs to ensure system integrity.
Production Environment: Configure detailed audit logs to track critical activities such as database access, authentication attempts, and data changes. Logs must be securely stored and retained per compliance regulations.
System Patching and Vulnerability Management
Description: Regular patching and vulnerability management must be enforced for Azure App Service and Azure Database for PostgreSQL across all environments.

Security Controls:

Development Environment: Use tools like Azure Defender for App Service to scan code dependencies for vulnerabilities. Azure App Service must receive automatic patches from Microsoft.
Testing/UAT Environment: Apply security patches as soon as they become available. Conduct regular vulnerability assessments to maintain a secure UAT environment.
Production Environment: Enable automated patching for Azure App Service and PostgreSQL. Schedule regular vulnerability scans, and address any identified issues immediately to prevent security breaches.
Data Access and Privacy Controls
Description: Strict access controls must be implemented for Azure App Service and Azure Database for PostgreSQL to protect sensitive data and ensure compliance with privacy regulations.

Security Controls:

Development Environment: Developers should not have access to sensitive customer data. Use synthetic or anonymized data for development, and restrict database access to essential personnel only.
Testing/UAT Environment: Use anonymized or masked data in UAT to comply with data privacy regulations such as GDPR and CCPA. Control access to UAT data using Role-Based Access Control (RBAC).
Production Environment: Implement fine-grained access controls to ensure only authorized personnel have access to sensitive customer data. Apply the principle of least privilege, limiting access to necessary roles only.


#### Availability and reliability

High Availability Configuration
Description: The system must maintain 99.95% uptime in production, ensuring minimal disruptions for users.

Availability Controls:

Azure App Service: Deploy in a highly available setup with auto-scaling and usage of multiple Availability Zones.
Azure Database for PostgreSQL: Configure Flexible Server with automatic failover across Availability Zones.
Maintenance Window: Schedule maintenance activities during off-peak hours (e.g., 2 AM - 5 AM).
Zero-Downtime Deployment
Description: The system must support zero-downtime deployments, allowing new releases without impacting availability.

Availability Controls:

Azure App Service: Implement deployment strategies like blue-green or canary releases to ensure updates occur without downtime.
Azure Database for PostgreSQL: Use online migrations to make database changes without interrupting services.
Maintenance Window: Regular deployments should occur outside of business hours, utilizing a zero-downtime strategy.
Fault Tolerance and Failover
Description: The system must be resilient to hardware failures, automatically switching to backup instances or regions as needed.

Reliability Controls:

Azure App Service: Use Availability Zones to ensure automatic failover to backup zones in case of failures.
Azure Database for PostgreSQL: Configure automatic failover within the same region or across regions to maintain continuous availability.
Reliability Metric: Achieve 99.95% reliability through automatic failover systems.
Data Integrity and Consistency
Description: The system must maintain data integrity and consistency, even under high loads or system failures.

Reliability Controls:

Azure App Service: Implement transaction logging and rollback mechanisms to safeguard data operations.
Azure Database for PostgreSQL: Ensure all transactions are ACID-compliant to guarantee consistent data handling.
Reliability Metric: Ensure 99.9% of data operations are completed without any data loss or inconsistencies.
Backup and Disaster Recovery
Description: The system must have robust backup and disaster recovery mechanisms to ensure availability in the event of a regional failure.

Availability Controls:

Azure App Service: Set up automated backups and failover strategies, leveraging Azure Traffic Manager for cross-region traffic redirection.
Azure Database for PostgreSQL: Enable daily automatic backups and point-in-time recovery for quick restoration.
Maintenance Window: Schedule backup processes during non-peak hours to avoid performance impact on production.


-->

#### Recoverability


Recovery Time Objective (RTO)
Description: The system must be restored within a maximum of 1 hour after a failure or disaster to minimize downtime.

Recovery Measures:

Azure App Service: Implement automated scaling and use Azure Traffic Manager to reroute traffic to an available region within the 1-hour recovery window.
Azure Database for PostgreSQL: Set up automatic failover and replication across Availability Zones to ensure the database services are quickly restored.
RTO Target: All critical services must be back online within 1 hour after an incident.
Recovery Point Objective (RPO)
Description: The system must ensure that no more than 5 minutes of data is lost during a failure, minimizing data loss upon recovery.

Recovery Measures:

Azure App Service: Utilize continuous backups of the application state and configuration, supported by Azure Backup to maintain data retention.
Azure Database for PostgreSQL: Enable point-in-time recovery (PITR) to allow rollback to within 5 minutes of the last recorded data write.
RPO Target: Recovery must limit data loss to a maximum of 5 minutes.
Backup Frequency and Retention
Description: Backups of critical application and database data must be created every 15 minutes, ensuring minimal data loss in case of failure.

Backup Controls:

Azure App Service: Schedule automatic backups of application configurations every 15 minutes, ensuring they are replicated across regions for added protection.
Azure Database for PostgreSQL: Enable continuous backup and store database snapshots every 15 minutes, maintaining a 30-day retention policy for all backups.
Backup Target: Backup intervals must be every 15 minutes, with a minimum retention period of 30 days.
Automated Failover and Redundancy
Description: The system must automatically fail over to a backup region or instance with minimal manual intervention in the event of a failure.

Failover Controls:

Azure App Service: Enable automatic failover through redundant instances in multiple regions, utilizing Azure Traffic Manager or Azure Front Door for seamless traffic rerouting.
Azure Database for PostgreSQL: Configure geo-replication to ensure data is replicated across multiple regions, enabling automatic failover to a secondary region if the primary region fails.
Failover Target: Automatic failover must be completed within 5 minutes, with no manual intervention needed.
Disaster Recovery Testing
Description: Regular disaster recovery (DR) drills must be conducted every 6 months to ensure the effectiveness of recovery procedures.

Testing Procedures:

Azure App Service: Conduct disaster recovery simulations biannually to verify that the application can be restored to a backup region or instance, adhering to the defined RTO and RPO targets.
Azure Database for PostgreSQL: Test geo-replication and point-in-time recovery mechanisms on a regular basis to validate database recoverability.
DR Testing Target: RTO and RPO targets must be confirmed during the biannual disaster recovery testing process.



#### Business Continuity

Essential Service Continuity
Description: The system must ensure that critical business functions, such as customer account access and transaction processing, remain operational during a disaster.

Continuity Measures:

Azure App Service: Ensure high availability of essential services, including customer and admin interfaces, by hosting them across multiple regions.
Azure Database for PostgreSQL: Enable automatic failover to a backup region or instance to maintain continuous access to account and transaction data.
Continuity Target: Critical services should experience no more than 5 minutes of downtime during a disaster.
Communication and Collaboration Tools Availability
Description: Internal communication tools (e.g., email, messaging platforms) must remain accessible during a disaster to enable smooth team coordination.

Continuity Measures:

Azure Communication Services: Use Azure-hosted tools for internal team communication, ensuring their availability even if a primary region is affected.
Backup Communication Platforms: Maintain geographically distributed alternative communication platforms to ensure redundancy.
Continuity Target: Communication tools should have no more than 2 minutes of downtime during a disaster to allow uninterrupted team coordination.
Remote Access to Critical Systems
Description: The system must provide secure remote access to critical business systems for employees if physical office access is disrupted.

Continuity Measures:

Azure App Service: Enable remote access for employees through secure VPNs and role-based access controls (RBAC) to the web application.
Azure Active Directory (AD): Utilize Azure AD to provide secure, role-based access to cloud resources, allowing employees to continue their work remotely.
Continuity Target: Employees must have secure remote access to critical systems within 15 minutes of a disaster event, with minimal setup required.
Data Availability and Integrity
Description: The system must ensure that critical business data remains available and intact during and after a disaster, with no data loss beyond predefined recovery points.

Continuity Measures:

Azure Database for PostgreSQL: Implement geo-replication and frequent backups to ensure that data is accessible in multiple regions.
Azure Storage: Store essential business documents in geo-redundant storage (GRS) to maintain availability in the event of a regional disaster.
Continuity Target: Ensure zero data corruption and limit data loss to no more than 5 minutes (RPO) during a disaster.
Incident Response and Recovery Planning
Description: The organization must have a comprehensive incident response and recovery plan in place that can be executed immediately to minimize downtime and business impact.

Continuity Measures:

Business Continuity Management Program (BCMP): Implement an Azure-based BCMP outlining the steps for incident response and recovery to minimize business disruption.
Incident Response Teams: Designate and train teams to execute the recovery plan promptly, ensuring minimal impact on operations.
Continuity Target: Incident response teams should begin recovery within 10 minutes of detecting a disaster, with full execution of the continuity plan within 1 hour.

#### Cost management
NFR-001: Resource Auto-Scaling and Cost Optimization

Description: The system must automatically scale resources up or down based on demand to avoid over-provisioning and reduce costs.
Cost Management Controls:
Azure App Service: Enable auto-scaling based on real-time traffic and resource usage (e.g., CPU, memory) to ensure only the required number of instances are running.
Azure Database for PostgreSQL: Implement auto-scaling for database resources, such as storage and compute, to scale according to demand and avoid under-utilization of resources.
Cost Metric: Minimize unnecessary resource consumption, targeting a cost reduction of 20% through auto-scaling optimization.
NFR-002: Cost Monitoring and Alerts

Description: The system must continuously monitor resource consumption and provide real-time cost alerts when spending exceeds predefined thresholds.
Cost Management Controls:
Azure Cost Management and Billing: Set up real-time cost monitoring using Azure's built-in cost management tools. Configure alerts to notify the finance or operations team when costs exceed budget thresholds.
Budget Planning: Implement monthly and quarterly budget limits for services such as App Service and PostgreSQL.
Cost Metric: Generate cost alerts when expenses exceed 80% of the allocated monthly budget, preventing unexpected overruns.
NFR-003: Reserved Instance Utilization

Description: The system must leverage reserved instances for predictable workloads to minimize long-term cloud expenses.
Cost Management Controls:
Azure App Service: Utilize reserved instance pricing for services with predictable usage patterns, reducing hourly costs.
Azure Database for PostgreSQL: Purchase reserved compute and storage resources for long-term database workloads to lower costs compared to pay-as-you-go pricing.
Cost Metric: Achieve a cost reduction of 30% by shifting predictable workloads to reserved instance plans.
NFR-004: Optimize Storage and Data Retention Policies

Description: The system must optimize storage costs by implementing efficient data retention and archival strategies.
Cost Management Controls:
Azure Blob Storage: Move infrequently accessed data to cool or archive storage tiers to reduce costs while retaining data for compliance.
Azure Database for PostgreSQL: Implement automatic data archiving for old or unused data, minimizing the storage footprint and related costs.
Cost Metric: Reduce storage costs by 25% through optimized data retention policies and use of lower-cost storage tiers.
NFR-005: Cost Reporting and Forecasting

Description: The system must provide detailed monthly and quarterly cost reports to forecast future expenses and adjust spending as needed.
Cost Management Controls:
Azure Cost Management: Generate detailed reports that break down costs by service (e.g., App Service, PostgreSQL) and usage. Use forecasting tools to predict future costs based on historical usage.
Cost Analysis: Analyze trends and implement strategies (e.g., reserved instances, auto-scaling) to optimize costs moving forward.
Cost Metric: Forecast future expenses with an accuracy of 95%, enabling proactive budget adjustments and cost optimizations.
#### System maintenance and support


Automated Monitoring and Alerting
Description: The system must automatically monitor performance, health, and availability in real-time, with alerts triggered for any anomalies or failures.

Maintenance and Support Measures:

Azure Application Insights: Enable real-time monitoring for performance, user behavior, and error detection.
Azure Monitor: Track key performance indicators (KPIs) such as CPU usage, memory, and response times.
Automated Alerts: Set up alerts for critical issues, like server downtime or database errors, to immediately notify the support team.
Maintenance Target: All critical system issues must trigger alerts within 2 minutes of detection to minimize downtime.
Self-Healing Mechanisms
Description: The system must include self-healing capabilities to automatically recover from minor failures without requiring human intervention.

Maintenance and Support Measures:

Azure Database for PostgreSQL: Enable automatic failover and resource scaling to handle system overloads or minor failures.
Azure App Service: Implement auto-restart for services that fail unexpectedly, ensuring system recovery without manual input.
Auto-Healing: Configure scripts that automatically restart failing components or scale resources as needed.
Maintenance Target: At least 95% of minor issues should be resolved automatically through self-healing processes.
Centralized Log Management
Description: The system must consolidate logging from all services to simplify error tracking and troubleshooting.

Maintenance and Support Measures:

Azure Log Analytics: Collect logs from various components like the web application and database, centralizing them for easier access.
Error Tracking: Set up real-time dashboards to give support teams instant insights into system behavior and potential issues.
Log Retention: Ensure logs are stored for a minimum of 30 days for historical troubleshooting and audits.
Maintenance Target: Centralized logs must be available in near real-time, with retention for at least 30 days.
Scheduled Maintenance Windows
Description: The system must have predefined maintenance windows for updates and patches, minimizing disruption for users.

Maintenance and Support Measures:

Azure App Service and PostgreSQL: Schedule updates, patches, and backups during off-peak hours, such as weekends or early mornings, to avoid user impact.
Maintenance Notifications: Provide end users with at least 24 hours’ notice before any scheduled maintenance that could affect system availability.
Maintenance Target: All scheduled maintenance must occur within predefined windows, with a maximum of 2 hours of downtime per event.
Tiered Support and Documentation
Description: The system must offer tiered support for end users and provide accessible documentation to troubleshoot common issues.

Maintenance and Support Measures:

Tiered Support: Implement a multi-tiered support structure, with Level 1 handling basic issues and Level 2 managing more advanced technical problems.
Documentation: Maintain comprehensive, up-to-date resources such as troubleshooting guides, FAQs, and user manuals for both support staff and end users.
Support Response Time: Guarantee response times of 15 minutes for critical issues and 1 hour for non-critical ones.
Maintenance Target: Achieve a first-contact resolution rate of at least 90% for Level 1 issues and maintain a response time under 15 minutes for critical incidents.


## Software modelling

### Use Case and Sequential model

Summary: Users create a bank account by providing necessary details, including "name," "currency," and "country."

Basic Flow:

The use case begins when a user selects "Create Account."
The system prompts the user to enter the account name, currency, and country.
The user submits the details.
The system validates the input fields.
The system creates the account and links it to the user.
A confirmation message is displayed to the user.
Alternative Flows:

If required fields are missing, the system prompts the user to complete them.
If invalid data (e.g., an incorrect country code) is submitted, the system displays an error message.
Extension Points:

Account validation rules can be expanded.
Preconditions:

The user is on the website.
Postconditions:

A new account is created and linked to the user.
Business Rules:

All fields must be provided.
The country field must use a valid ISO code.
Use Case: Edit Bank Account Details
Summary: Users edit the details of an existing bank account, such as the name or country.

Basic Flow:

The use case begins when a user selects "Edit Account."
The system displays the current account details.
The user updates the account information.
The system validates the input fields and saves the changes.
A confirmation message is displayed to the user.
Alternative Flows:

If required fields are missing, the system prompts the user to fill them in.
Extension Points:

Additional fields could be made editable in future updates.
Preconditions:

The user is on the website.
Postconditions:

The account details are successfully updated.
Business Rules:

All fields must pass validation.
Use Case: Delete Bank Account
Summary: Users can delete an existing bank account.

Basic Flow:

The use case begins when a user selects "Delete Account."
The system prompts the user for confirmation.
The user confirms the deletion.
The system deletes the account and displays a success message.
Alternative Flows:

If the user cancels the process, the account is not deleted.
Extension Points:

N/A
Preconditions:

The user is on the website.
Postconditions:

The account is deleted from the system.
Business Rules:

The account must exist in the system to be deleted.


### GUI mockups
Interface Requirements
Main Interfaces in the Project

Frontend User Interface (Vue.js)

Function: Provides an intuitive interface for customers to interact with the system. Key components include:
User Registration Interface: Allows users to create accounts, capturing details like name, currency, and country. Developed with Vue.js and styled with CSS, it offers clear instructions and error handling.
Account Viewing Interface: Designed for administrators to view account details in an organized format.
Connection Testing Button: A button for users to test their connection to the backend, offering immediate feedback on connection status.
RESTful API Interface (Flask)

Function: Serves as the communication layer between the frontend and backend.
Methods: Provides RESTful endpoints for handling GET, POST, PUT, and DELETE requests.
Purpose: Manages account operations, receiving and processing requests through Flask and SQLAlchemy.
Database Interface (PostgreSQL via Flask-SQLAlchemy)

Function: Facilitates interactions between the backend and PostgreSQL database.
Operations: Supports CRUD (Create, Read, Update, Delete) operations on data.
Tools: Utilizes Flask-SQLAlchemy to perform queries, retrieve data, and update records.
Azure Cloud Interface

Function: Manages interactions with the Azure cloud platform.
Operations: Handles the deployment and management of resources using Azure CLI or the Azure portal.
Purpose: Ensures all resources are hosted in the cloud, offering scalability and cloud-native services integration.
GitHub Interface

Function: Provides tools for version control and collaboration among developers.
Operations: Manages repositories for various application components, enabling pull requests, code reviews, and versioning.
Purpose: Supports streamlined development workflows, branching, and automated deployment using GitHub Workflows.
Testing Interface (Pytest)

Function: Ensures the application’s quality and functionality through unit testing.
Operations: Includes test cases, fixtures, and assertions to validate different parts of the system.
Purpose: Enables continuous testing to ensure the application meets its functional requirements.


### Environments design

Local Development Environment
Description: The local development environment is where developers work individually on their machines to build and test new features before integrating them into the development branch. This setup allows for quick iteration, experimentation, and isolated testing without the risk of affecting live environments.

Key Features:

Developers can freely experiment with code changes and new features.
Enables testing of features in isolation, ensuring no deployment issues arise during early development.
Cloud Development Environment
Description: The cloud-based development environment closely mimics the production setup, enabling developers to run more extensive tests. It provides a collaborative space for large-scale changes and more thorough testing before the code is promoted to production.

Key Features:

Provides a production-like environment for more comprehensive testing.
Supports team collaboration on larger changes and allows for testing scalability and performance under cloud conditions.
User Acceptance Testing (UAT) Environment
Description: The UAT environment is where stakeholders test and validate that the system meets all specified requirements before it is deployed to production. This environment focuses on testing from the end-user’s perspective, ensuring functionality and performance align with expectations.

Key Features:

Validates that the system meets business and user requirements.
Simulates real-world scenarios to ensure the system performs as expected in production.

### Release strategy

Release Strategy
To deploy code and infrastructure using GitHub Actions to Azure Web App, a structured release strategy has been designed to include continuous integration (CI) and continuous delivery (CD). This approach ensures that code is properly tested and validated for each environment—local, cloud development, and UAT—and that infrastructure is provisioned consistently using Bicep templates.

GitHub Actions Pipeline Design
Continuous Integration (CI):

Triggered on Push to Feature Branch: A GitHub Actions workflow runs when code is pushed to a feature branch.
Unit Tests: Backend tests for Flask are executed.
Code Linting: Vue and Flask code is linted to ensure clean code.
Artifact Builds: The Vue app is built, Docker images are created for Flask, and Bicep templates are verified.
Build Triggers: Once tests pass and linting is successful, developers can submit a pull request for code review.
Continuous Delivery (CD):

Cloud Development Deployment:

After Merging to Development Branch:
Azure Infrastructure Deployment: The infrastructure is deployed/updated using Bicep templates, provisioning or modifying Azure resources like the Web App, PostgreSQL, and networking configurations.
Frontend Deployment: The Vue application is built and deployed to Azure Web App.
Backend Deployment: The Flask app is containerized with Docker and deployed with necessary environment configurations (e.g., database connection strings).
Integration Tests: Run tests to ensure smooth operation of the cloud development environment.
UAT Environment Deployment:

When Development Code is Stable:
Triggered on Pull Request to UAT: The same workflow used for the cloud development environment is applied, deploying consistent infrastructure and code to UAT.
Smoke Tests: Basic functionality is verified through smoke tests in the UAT environment.
Infrastructure as Code (IaC) with Bicep
Infrastructure Templates:

Bicep Templates: All Azure resources, such as Web Apps and PostgreSQL databases, are provisioned using version-controlled Bicep templates.
GitHub Actions Integration:
Resource Group Creation: If not already present, a resource group is created.
Deploy Web App: Set up or update Azure Web App for both Vue (frontend) and Flask (backend).
Database Setup: Provision or update the Azure Database for PostgreSQL.
Networking: Apply networking, firewall, and security configurations.
Automated Rollbacks: In case of a failure during deployment, the GitHub Actions workflow will revert to the previous stable infrastructure using Bicep's incremental deployment capabilities.
Release to Production
Final Deployment:

Triggered on Pull Request from UAT to Main: Once UAT passes, a pull request from UAT to the main branch initiates production deployment.
Production Deployment Workflow: The same workflow as UAT is followed to ensure consistency in infrastructure and code deployment.
Monitoring with Azure Application Insights: Real-time performance metrics and logs are monitored in production.
Monitoring and Rollbacks
Monitoring:

Azure Application Insights: Tracks key performance metrics (response times, error rates) and captures logs for debugging in both UAT and production environments. Custom alerts are set for critical metrics such as downtime and high response times.
Rollback Strategy:

Automatic Rollback: If a deployment fails in production, the system automatically reverts to the last stable release.
Manual Rollback: The team can manually trigger a rollback if critical issues are found after release.
Elements Required for Each Environment
Local Development:

Docker or virtual environments for Flask and Vue.
Mock databases or local PostgreSQL instances.
Tools for Bicep validation to test infrastructure code.
Cloud Development:

Azure Web App and PostgreSQL Database.
GitHub Actions for automated deployment and testing.
Azure App Service for hosting both frontend (Vue) and backend (Flask).
UAT:

Azure Web App and PostgreSQL, mirroring the production environment.
Full integration with Azure Application Insights for monitoring.
Complete CI/CD pipeline for automated testing and deployment to UAT.

## Software Quality Assurance (SQA)

### Test plan



The API will be tested through a combination of unit and functional tests to ensure both individual components and the overall system work as expected.

Unit Tests
Unit tests focus on testing the smallest components of the application, such as individual functions and methods, to ensure the models and business logic perform as intended.

Key Entities to Test:

Bank Account Creation: Validate that bank account creation logic functions correctly.
Account Fields: Ensure fields like name, currency, account number, balance, and status are properly handled.
Functional Tests
Functional tests evaluate the broader functionality of the system by testing the entire application stack, including routing and handling HTTP requests.

Key Functionalities to Test:

Fetching Bank Accounts: Ensure that accounts are retrieved correctly.
Creating Accounts: Test the creation of accounts through the API.
Error Handling: Check that incorrect routes return the proper error responses.
Testing Tools
Pytest: Used for writing unit and functional tests.
Flask Test Client: Utilized to simulate HTTP requests and test API routes.
Tests to Be Performed
Unit Tests:
test_create_account:

Purpose: Verify that when a new bank account is created, all attributes are correctly assigned and initialized.
Test Plan:
Create a new Account object.
Check that the name and currency match the input values.
Confirm that an account number is generated.
Ensure the balance is initialized to 0.0.
Verify the account status is set to "Active."
Functional Tests:
test_get_accounts:

Purpose: Ensure the /accounts route returns the correct response when accessed via a GET request.
Test Plan:
Make a GET request to /accounts.
Check that the response status code is 200.
test_dummy_wrong_path:

Purpose: Verify that accessing an invalid route returns the correct error response.
Test Plan:
Make a GET request to a non-existent route.
Check that the response status code is 404.
test_create_account:

Purpose: Ensure that a bank account can be created using a POST request.
Test Plan:
Make a POST request to /accounts with input data.
Check that the response status code is 200 and the account is created.

