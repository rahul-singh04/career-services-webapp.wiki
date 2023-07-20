## Video demo of the progress so far

https://drive.google.com/file/d/176OlOu4HIoXBTXK4HCoHoTX1IjxL8Oyb/view?usp=sharing

## User Stories Backlog (for next sprint - Sprint 3)

1. Candidate track application:
As a candidate, on my dashboard, I would like to have an applet to keep an eye on all the applications that I have already applied so that I could gain an understanding of where the progress is going.

2. Admin manages user profile:
As an administrator, I should be able to manage user profiles and allow users to see and modify their account settings and personal information in their user profiles.

3. Admin verifies job posts:
As a system admin, I want to verify each job offer that was added by employees so that students can see the newest job posts and choose to apply with their interests.

4. Admin manages job application track:
As an admin, on my dashboard, I want to track the status and progress of job posts from both employers and candidates and monitor the whole employment activity.

## Task Breakdown for current sprint (Sprint 2)

<h3> Sprint Board :<h3>
<table>
  <tr>
    <th>S.No.</th>
    <th>Core Feature (Epic)</th>
    <th>Issue ID</th>
    <th>User Stories Taken(Story Points)</th>
    <th>Owner</th>
   
  </tr>
  <tr>
    <td>1.</td>
    <td>Candidate and employer profile UI and APIs</td>
    <td><a href="https://github.com/theOGCodeWitcher/error404Soen6011summer2023/issues/51">#51</a></td>
    <td>
As a candidate or employer, I should be able to edit my profile page as many times as I wish to.
   </td>
   <td> jatin51997 / theOGCodeWitcher / VigneshP1505</td>
  </tr>

  <tr>
    <td>2.</td>
    <td>Resume builder UI and API</td>
    <td><a href="https://github.com/theOGCodeWitcher/error404Soen6011summer2023/issues/55">#55</a></td>
    <td>As a candidate, I should be able to build my own resume based on the information I provided in profile page.</td>
<td>
VigneshP1505
</td>
  </tr>

  <tr>
    <td>3.</td>
    <td>Add jobs feature</td>
    <td><a href="https://github.com/theOGCodeWitcher/error404Soen6011summer2023/issues/57">#57</a></td>
    <td>
As an employer, I should be able to add jobs/openings for my company.
   </td>
<td>
theOGCodeWitcher / nithincode-s /
</td>
  </tr>

  </tr>

  <tr>
    <td>4.</td>
    <td>Browse jobs feature</td>
    <td><a href="https://github.com/theOGCodeWitcher/error404Soen6011summer2023/issues/63">#63</a></td>
    <td>
As a candidate, I should be able to browse jobs posted by various employers.
   </td>
<td>
vaishu49 / theOGCodeWitcher
</td>
  </tr>

  <tr>
    <td>5.</td>
    <td>Profile avatar</td>
    <td><a href="https://github.com/theOGCodeWitcher/error404Soen6011summer2023/issues/66">#66</a></td>
    <td>
As a user (candidate/employer), I used be able to add a default user profile avatar.
   </td>
<td>
vaishu49 / VigneshP1505 
</td>
  </tr>



  <tr>
    <td>6.</td>
    <td>Apply job</td>
    <td><a href="https://github.com/theOGCodeWitcher/error404Soen6011summer2023/issues/72">#72</a></td>
    <td>
As a candidate, I should be able to apply any job that has been listed.
   </td>
<td>
theOGCodeWitcher / Liuliu-09-17
</td>
  </tr>


  <tr>
    <td>7.</td>
    <td>Show applicants</td>
    <td><a href="https://github.com/theOGCodeWitcher/error404Soen6011summer2023/issues/77">#77</a></td>
    <td>
As an employer, I should be able to see the candidates who have applied to my job posting.
   </td>
<td>
nithincode-s / theOGCodeWitcher / jatin51997
</td>
  </tr>

  <tr>
    <td>8.</td>
    <td>Edit and delete jobs</td>
    <td><a href="https://github.com/theOGCodeWitcher/error404Soen6011summer2023/issues/79">#79</a></td>
    <td>
As an employer, I can edit and delete my job postings any time, irrespective of whether there are some candidates who have already applied for my posting
   </td>
<td>
Liuliu-09-17 / vaishu49
</td>
  </tr>



</table>


## Risk management for user stories of current sprint

<table>
  <tr>
    <th>User story point (Epic)</th>
    <th>Impact</th>
    <th>Probability</th>
    <th>Counter measures</th>
  </tr>
  <tr>
    <td>Resume builder UI and API</td>
    <td>In most languages, file writing can be blocking. Since we are implementing a 3rd party library, scaling the API can be intimidating.</td>
    <td>Since this project is for academic purpose, probability of application stalling is very less</td>
    <td>Bull queue approach can be used where by a new microprocess can be spawned to carry out the write operation</td>
  </tr>
  <tr>
    <td>Browse jobs feature</td>
    <td>If an employer spams the application by adding 10000s of jobs, then it will affect the overall UX</td>
    <td>Again this is an academic project. We assume, an employer adds jobs upto a few hundreds</td>
    <td>Infinite scrolling feature, similar to instagram story feed, can be implemented.</td>
  </tr>
  <tr>
    <td>Show applicants</td>
    <td>It will be nearly impossible to view 1000s of applicants for a single job with the current UI</td>
    <td>Assuming this is for academic purposes, probability of this is also very low.</td>
    <td>Pagination can be implemented, with applicant listing based on timestamps at which they applied for this particular job.</td>
  </tr>
</table>


## Open Issues and Plan for Next Sprint

In this sprint, we finished the first two core features of this system which are for employers and candidates. While implementing these, we encountered a few issues such as build a resume from user profile (similar to that of linkedin) but we were able to close them. We reverse engineered linkedin completely and implemented this feature using 3rd party libraries. 

Following are the open issues for the next sprint (sprint 3):

https://github.com/theOGCodeWitcher/error404Soen6011summer2023/issues/92 - User story point 4
https://github.com/theOGCodeWitcher/error404Soen6011summer2023/issues/91 - User story point 3
https://github.com/theOGCodeWitcher/error404Soen6011summer2023/issues/90 - User story point 2
https://github.com/theOGCodeWitcher/error404Soen6011summer2023/issues/89 - User story point 1

For the next sprint, we planned to work on the next two features: Track the applications by candidates, and the admin will manage all user profiles, postings, and tracking. We will also try to improve the corresponding interface for different user identities such as student, employee, and admin. After each member completes the assigned tasks, we will integrate each branch and test each function. According to the feedback of our results, we will do refactoring and adjustments for our next sprint. 
 




