**Corporate Employee Portal (React Routing Assignment)**
Project Overview

The Corporate Employee Portal is a React-based web application that demonstrates the implementation of client-side routing using React Router DOM.
The application simulates a simplified internal portal used by organizations to manage employee information, view department details, and access individual employee profiles.

The project focuses on important React routing concepts such as route parameters, nested routes, protected routes, and navigation handling while maintaining a structured and user-friendly interface.

**Key Features**

**Dashboard**

Displays a welcome message for users accessing the portal.
Provides quick organizational statistics such as total employees and departments.
Acts as the main landing page of the application.

**Employee Directory**

Displays a list of employees registered in the system.
Each employee entry contains a link to view their individual profile.
Demonstrates the use of dynamic routing using route parameters.

**Departments**

Provides an overview of company departments.
Demonstrates nested routing for department-specific pages.
Includes the following departments:
  Human Resources (HR)
  Finance
  
**Employee Profile**

Displays information related to a selected employee.
Uses dynamic route parameters (/profile/:id) to identify employees.

**Protected Routes**

Access to the Profile page is restricted.
The application simulates authentication using a boolean state.
If the user is not logged in, they are redirected to the dashboard.

**404 Page Handling**

Displays a custom 404 Page Not Found message for invalid URLs.

**Routing Structure**
Route	Description
/dashboard	Displays the dashboard with portal overview
/employees	Shows the list of employees
/departments	Displays department overview
/departments/hr	HR department details (nested route)
/departments/finance	Finance department details (nested route)
/profile/:id	Displays employee profile using route parameter
*	404 page for invalid routes
  
**Technologies Used**

React.js
React Router DOM
JavaScript (ES6+)
HTML5
CSS3

**Concepts Demonstrated**

This project demonstrates the following React concepts:

Client-side routing
Route parameters using useParams
Nested routing using Outlet
Navigation using Link
Protected routes using conditional rendering and Navigate
Error handling with a 404 fallback route

**Project Structure**

<img width="333" height="351" alt="image" src="https://github.com/user-attachments/assets/fa4781d1-fe60-4cca-aded-935b85197bd6" />


**Screenshots**

Include screenshots of the following pages for demonstration:

Dashboard Page

<img width="1919" height="472" alt="image" src="https://github.com/user-attachments/assets/1ea886b0-47c0-4315-8052-a0d4e10def3f" />


Employee Directory

<img width="1652" height="449" alt="image" src="https://github.com/user-attachments/assets/12867aec-d893-4ec5-8f0e-b134d23fb42d" />

Employee Profile Page

<img width="1919" height="390" alt="image" src="https://github.com/user-attachments/assets/84703d2c-27b6-43cb-b549-24e73e2020a6" />

Department

<img width="607" height="336" alt="image" src="https://github.com/user-attachments/assets/cb7ee11a-ea18-4bb7-a019-2a0a0885ccf8" />

HR Department Page

<img width="1919" height="414" alt="image" src="https://github.com/user-attachments/assets/68cc5896-f6d3-4e75-b323-4f1abcc4ea37" />

Finance Department Page

<img width="1919" height="423" alt="image" src="https://github.com/user-attachments/assets/12436f30-59b7-4062-8364-70cf804af136" />


404 Error Page

<img width="591" height="378" alt="image" src="https://github.com/user-attachments/assets/b9cd21bb-a04a-431a-9b14-fb83d3513125" />


**Learning Outcome**

Through this project, the following skills were developed:
Understanding of React Router DOM
Implementing dynamic routes
Structuring nested routes
Creating protected routes
Building modular React components
Managing navigation within a React application

**Author**
Andrea Narcis

