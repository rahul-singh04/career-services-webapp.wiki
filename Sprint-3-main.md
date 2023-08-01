# **User stories backlog (for next sprint - sprint 4)**

**BELOW USER STORIES ARE FOR 2 ADDITIONAL FEATURES**


1. Admin- display top 3 skills
As an administrator, I want to find the top 3 skills in demand in the pool of applicants depending on how many candidates have included  them in their profiles. 

2. Admin- display top 3 locations
As an administrator, I would like dashboard’s displays information on the geographic distribution of applicants, highlighting the top 3 regions with the most number of candidates registered. 

3. Search Functionality for Candidate 
As a student, I want to search for job postings based on various factors such as job title, location and specific skills, so that I can efficiently find job openings that match my qualifications and preference.

4. Search functionality for Employer
As an employer, I want to have the ability to select candidates based on important factors like years of experience and education level.This will help me to find suitable candidates more quickly and effectively.  

# **Task breakdown for current sprint - (sprint 3)**

<h3> Sprint Board :<h3>


   ![image](https://github.com/theOGCodeWitcher/error404Soen6011summer2023/assets/59405012/491653cc-010e-4174-958f-4bd0dbf36688)

# **Unit and integration testing**

A well-organized testing strategy is vital to guarantee the dependability, functionality, and security of any software.Software testing is a crucial phase in the software development life cycle, aimed at identifying defects, bugs, or errors in the software so that they can be rectified before the product is released to the end-users or customers

### Unit Testing:

Unit testing is a fundamental testing technique in software engineering, where individual units or components of a software application are tested in isolation. A "unit" typically refers to the smallest testable part of the software, such as a function, method, procedure, or class. The objective of unit testing is to validate that each unit of code works as intended and to identify any defects or errors at an early stage of the development process.

In our application, we follow a test driven approach or TDD."Red-green" is a concept that comes from test-driven development (TDD), a software development approach where developers write unit tests before writing the actual code. The term "red-green" refers to the two stages of the TDD cycle. Let's go through each stage:

### Red:

In the "red" stage, you write a failing unit test. The test represents the desired behavior or functionality that you want to implement in your code.
Since you haven't written the code yet, the test should fail because the functionality it describes doesn't exist.

### Green:

In the "green" stage, you write the minimum amount of code needed to make the failing unit test pass. The goal is to make the test pass and nothing more.
Once the test passes, you have the minimum implementation of the desired functionality.

We chose **jest** library for **nodejs**


We started with three test suites for this sprint: 

*   Browse candidates functionality for employer
*   Job listings for candidates
*   Get profile for both employer and candidates

The above three test suites contains both positive and negative test scenarios. The test code coverage for the test suites were found to 80% which is pretty good for a small scale application. The screenshots for the same is shown below:

![image](https://github.com/theOGCodeWitcher/error404Soen6011summer2023/assets/59405012/12afb782-3399-4633-8b08-4a4fde95e5df)

![image](https://github.com/theOGCodeWitcher/error404Soen6011summer2023/assets/59405012/800c9495-916d-4bbc-a8ee-b879f0effedc)


We chose **jest and enzyme** library for **Reactjs**

We started with 2 test suites for this sprint:

* switch login and signup mode on click of a button
* Add job by employer

Unit test codes for FE: 

https://github.com/theOGCodeWitcher/error404Soen6011summer2023/tree/master/front-end/src/__tests__

Unit test codes for BE:

https://github.com/theOGCodeWitcher/error404Soen6011summer2023/tree/master/back-end/careerServices/app/__tests__



The test coverage for these suites is around 75% which is pretty good for a small-scale project

![image](https://github.com/theOGCodeWitcher/error404Soen6011summer2023/assets/59405012/ca12a71d-2bb9-4f0b-af52-3740e407b3e1)


### Integration Testing:

Integration testing is a software testing technique that focuses on verifying the interactions and integration points between different modules or components of a software application. The objective of integration testing is to ensure that these integrated parts work together as expected and function as a unified system.

For this sprint we started with 2 test suites:

* Browse potential candidates as an employer
* Browse potential jobs as a user

We used **supertest** library for mocking API request calls. The test coverage for this is found to be 85%.

The following screenshot contains both unit and integration test suites ( both negative and positive scenarios ):

![image](https://github.com/theOGCodeWitcher/error404Soen6011summer2023/assets/59405012/9e15e808-54b0-4ecc-a3d1-2e3929b398b9)

The console clearly shows both positive and negative test case scenarios.

### UAT:

UAT stands for User Acceptance Testing. It is the final phase of testing in the software development life cycle before a software product is released to the end-users or customers. UAT is carried out to ensure that the software meets the business requirements and is acceptable for use from the end-users' perspective.

The main objective of UAT is to involve the intended users (or representatives of users) in testing the software in a real-world scenario. It allows users to validate the functionality, usability, and overall satisfaction with the system before it goes live. UAT helps identify any issues, discrepancies, or deviations from the original requirements that may have been missed during the previous testing phases.

For this sprint, the QA team proxy tested some of the features as client:

* Signup as user/employer
* Login as user/employer
* Edit profile as user/employer
* Build resume as user
* Upload resume as user
* Apply to jobs as a user
* Browse the list of candidates who applied to a particular job as an employer
* Analytical insights of admin

<h5>Report</h5>


<table border="1">
        <tr>
            <th>Test Case ID</th>
            <th>Test Scenario</th>
            <th>Test Steps</th>
            <th>Expected Result</th>
            <th>Actual Result</th>
            <th>Pass/Fail</th>
        </tr>
      <tr>
            <td>UAT 001</td>
            <td>Signup as employer</td>
            <td>1. Enter valid credentials and role<br>2. Click on "Signup" button</td>
            <td>Employer should be registered and logged in<br>Profile page is to be displayed</td>
            <td>Employer is logged in<br>profile page is displayed</td>
            <td>Pass</td>
        </tr>
        <tr>
            <td>UAT 002</td>
            <td>Signup as user</td>
            <td>1. Enter valid credentials and role<br>2. Click on "Signup" button</td>
            <td>User should be registered and logged in<br>Profile page is to be displayed</td>
            <td>User is logged in<br>profile page is displayed</td>
            <td>Pass</td>
        </tr>
<h5>Report</h5>

<table border="1">
    <tr>
        <th>Test Case ID</th>
        <th>Test Scenario</th>
        <th>Test Steps</th>
        <th>Expected Result</th>
        <th>Actual Result</th>
        <th>Pass/Fail</th>
    </tr>
    <tr>
        <td>UAT 001</td>
        <td>Signup as employer</td>
        <td>1. Enter valid credentials and role<br>2. Click on "Signup" button</td>
        <td>Employer should be registered and logged in<br>Profile page is to be displayed</td>
        <td>Employer is logged in<br>profile page is displayed</td>
        <td>Pass</td>
    </tr>
    <tr>
        <td>UAT 002</td>
        <td>Signup as user</td>
        <td>1. Enter valid credentials and role<br>2. Click on "Signup" button</td>
        <td>User should be registered and logged in<br>Profile page is to be displayed</td>
        <td>User is logged in<br>profile page is displayed</td>
        <td>Pass</td>
    </tr>
    <tr>
        <td>UAT 003</td>
        <td>Login as employer</td>
        <td>1. Enter valid credentials (username and password)<br>2. Click on "Login" button</td>
        <td>Employer should be logged in<br>Dashboard page is to be displayed</td>
        <td>Employer is logged in<br>Home page is displayed</td>
        <td>Pass</td>
    </tr>
    <tr>
        <td>UAT 004</td>
        <td>Login as user</td>
        <td>1. Enter valid credentials (username and password)<br>2. Click on "Login" button</td>
        <td>User should be logged in<br>Dashboard page is to be displayed</td>
        <td>User is logged in<br>Home page is displayed</td>
        <td>Pass</td>
    </tr>
    <tr>
        <td>UAT 005</td>
        <td>Edit profile as employer</td>
        <td>1. Navigate to profile page<br>2. Click on "Edit"<br>3. Make necessary changes<br>4. Click "Save Profile"</td>
        <td>Employer's profile should be updated with the changes</td>
        <td>Employer's profile is updated</td>
        <td>Pass</td>
    </tr>
    <tr>
        <td>UAT 006</td>
        <td>Edit profile as user</td>
        <td>1. Navigate to profile page<br>2. Click on "Edit"<br>3. Make necessary changes<br>4. Click "Save Profile"</td>
        <td>User's profile should be updated with the changes</td>
        <td>User's profile is updated</td>
        <td>Pass</td>
    </tr>
    <tr>
        <td>UAT 007</td>
        <td>Build resume as user</td>
        <td>1. Navigate to profile page<br>2. Enter user details.<br>3. Click "Build Resume"</td>
        <td>User's resume should be generated and saved</td>
        <td>User's resume is generated and saved</td>
        <td>Pass</td>
    </tr>
    <tr>
        <td>UAT 008</td>
        <td>Upload resume as user</td>
        <td>1. Navigate to profile page<br>2. Click on "Upload Resume"<br>3. Select the resume file<br>4. Click "Upload"</td>
        <td>User's resume should be uploaded and attached to the profile</td>
        <td>User's resume is uploaded and attached</td>
        <td>Pass</td>
    </tr>
    <tr>
        <td>UAT 009</td>
        <td>Apply to jobs as a user</td>
        <td>1. Navigate to jobs page.<br>2. Click on "Apply" for a specific job<br>3. Fill out the application form<br>4. Submit the application</td>
        <td>User should apply to the selected job successfully</td>
        <td>Application is submitted successfully</td>
        <td>Pass</td>
    </tr>
    <tr>
        <td>UAT 010</td>
        <td>Browse the list of candidates who applied to a particular job as an employer</td>
        <td>1. Navigate to the jobs added page<br>2. Click on "Show Applicants"<br>3. The list of candidates who applied to the job should be displayed</td>
        <td>List of candidates who applied to the job should be visible</td>
        <td>List of candidates is displayed</td>
        <td>Pass</td>
    </tr>
    <tr>
        <td>UAT 011</td>
        <td>Access analytical insights as admin</td>
        <td>1. Log in as admin<br>2. Navigate to the dashboard page<br>3. View various analytical insights and reports</td>
        <td>Admin should have access to analytical insights and reports</td>
        <td>Admin can access analytical insights and reports</td>
        <td>Pass</td>
    </tr>
        <tr>
            <td>TC004</td>
            <td>Add to Cart</td>
            <td>1. Select item<br>2. Click on "Add to Cart"</td>
            <td>Item added to cart</td>
            <td>Item added to cart</td>
            <td>Pass</td>
        </tr>
        <tr>
            <td>TC005</td>
            <td>Checkout</td>
            <td>1. Click on "Checkout"</td>
            <td>Order confirmation page is displayed</td>
            <td>Order confirmation page is displayed</td>
            <td>Pass</td>
        </tr>
    </table>





# CI/CD

We chose netlify as PaaS and AWS EC2 as IaaS for CI/CD. For the above unit test suites, we automated a workflow for both backend and frontend. The script for the same can be found here: 

https://github.com/theOGCodeWitcher/error404Soen6011summer2023/tree/master/.github/workflows 

**"GitHub Workflow"** typically refers to a CI/CD (Continuous Integration/Continuous Deployment) workflow that automates various tasks and processes related to code integration, testing, and deployment. GitHub Actions is a powerful feature of GitHub that enables developers to define and run custom workflows directly in their repositories.

A GitHub Workflow typically consists of the following components:

**Trigger**: A workflow is triggered by specific events, such as pushes to the repository, pull requests, issue comments, or scheduled intervals.

**Jobs**: A workflow can have one or more jobs, each representing a set of tasks that need to be performed. Jobs run in parallel by default, and you can also define dependencies between jobs.

**Steps**: Each job consists of one or more steps. A step is a single task, such as running a script, executing a test suite, or deploying the code.

**Actions**: Actions are reusable units of code that perform specific tasks. They are defined in separate repositories and can be used in workflows across different projects. GitHub provides a marketplace for actions, and you can also create your own custom actions.

**Environments**: GitHub workflows can be configured to run in specific environments, allowing you to differentiate between different stages, such as development, staging, and production.

**Artifacts**: Workflows can produce artifacts, which are files generated during the workflow's execution. These artifacts can be saved and used in subsequent steps or jobs.

Any PR raised to the master branch will subsequently trigger the workflow script to run the test cases on three different environments of node.js (14.x,15.x,16.x). On merging, automatic deployment jobs will be run which will subsequently deploy FE to netlify and BE to EC2 (EC2 setup is yet to be done).

### Workflow architecture for FE

![image](https://github.com/theOGCodeWitcher/error404Soen6011summer2023/assets/59405012/a3148bb0-6eb6-4dc8-abf7-b9d349986584)


### Workflow architecture for BE



![image](https://github.com/theOGCodeWitcher/error404Soen6011summer2023/assets/59405012/eb48b061-24f5-400f-a006-2e9e3d023aa9)




# **Risk management**

![image](https://github.com/theOGCodeWitcher/error404Soen6011summer2023/assets/59405012/281ed1a5-98d5-485d-9df7-cdcc0c727e61)

# **Open issues and plan for next sprint**
In this sprint, we finished the remaining two core features of the system which are for candidates and admin.While implementing these, we encountered a few issues such as admin managing job application track to monitor the whole employment activity but we were able to close them. 

 Following are the open issues for next sprint 
https://github.com/theOGCodeWitcher/error404Soen6011summer2023/issues/125
https://github.com/theOGCodeWitcher/error404Soen6011summer2023/issues/124


For the next sprint, we planned to work on the additional two features : Insight Panel for admin to view top 3 skills in demand and top 3 locations based on registered users and different types of users registered with their counts . The second feature  will be to add search functionality for both employers and candidates. We will continue our unit testing and will work on the User Acceptance Test. 
