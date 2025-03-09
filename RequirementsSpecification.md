# Software Requirements Specification
## 1. Introduction
### 1.1 Purpose
The purpose of this document is to define the functional and non-functional requirements for Connecting The Dots application. It is a collaborative platform designed for research, brain-storming and knowledge-sharing. The application aims to provide an interactive environment where users can explore topics, share ideas and engage in discussions collaboratively. This specification document outlines the requirements of the platform, ensuring the alignment with the objectives.

### 1.2 Scope
The platform designed to encourage collaboration in research, problem-solving and knowledge-sharing where users can create and join topic based spaces to discuss and develop ideas.
The platform allows multiple users to engage in the same subject with contributing to the discussions and interactive graph of the subject.

## 2. Functional Requirements

### 2.1 User Authentication and Profiles

* 2.1.1 The system shall allow users to sign up and log in using email and password authentication.

* 2.1.2 Each user shall have a profile displaying their contribution activity, information, expertise and joined spaces.


### 2.2 Spaces and Discussions

* 2.2.1 Users shall be able to create, join and leave spaces based on the topics of their interest.

* 2.2.2 The system shall allow users to join discussion in the forum with text posts and images.

* 2.2.4 The system shall allow each space to be assigned one or more predefined tags for categorization and show the tag information in the space.

* 2.2.5 The predefined tags shall be curated by the admins to maintain consistency and avoid duplicates.

* 2.2.6 The system shall maintain a list of contributors who actively participate in discussions and content creation.

* 2.2.7 Users shall be able to see the list of contributors to the space.

* 2.2.8 Users shall be able to join spaces of their interest. 




### 2.3 Search and Discovery

* 2.3.1 The system shall provide a search bar for users to find spaces and discussions of their interests.

* 2.3.2 Users shall be able to filter spaces based on predefined tags in the discovery page to find relevant topics easily.

* 2.3.3 Users shall be able to search for usernames and visit other users' profile page.




### 2.4 User Roles
* 2.4.1 The system shall have two primary user roles: Normal Users and Admin Users.

* 2.4.2 Normal users shall be able to create and join spaces, contribute to discussions and interact with the relations graph.

* 2.4.3 Admin Users shall have elevated privileges to manage users, moderate content and involve convenience activities.



### 2.5 Graph Representation

* 2.5.1 The system shall provide a relations graph feature, allowing users to visually structure and connect ideas.

* 2.5.2 Users shall be able to add nodes representing concepts, ideas, or entities within a space.

* 2.5.3 Users shall be able to define and edit relationships between nodes, specifying the type of connection.

* 2.5.4 Users shall be able to search within the relations graph to navigate large sets of information efficiently.

* 2.5.5 Admin Users shall have the ability to moderate and manage relations graphs within spaces to ensure content quality.

* 2.5.6 Users shall be able to edit and delete all the created nodes.



## 3. Non-Functional Requirements

### 3.1 Performance

* 3.1.1 The system shall support at least 1000 users simultaneously without performance degradation.

* 3.1.2 API response times shall not exceed 1000ms for common operations. 

### 3.2 Usability

* 3.2.1 The platform shall have a responsive UI that is optimized for both desktop and mobile devices.


## 4. Constraints

* 4.1 The initial version of the platform will be deployed as a web application.



