# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>



</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 8 points)</strong>
</summary>

<bloquote>
You can get a maximum of 8 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.  

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>


Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.0 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>1.0</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: *Write here your description*

The Training Manager API can be used to manage different courses / trainings user have completed, and courses / trainings he/she should attend to. Course / training can be for example some course at university, online course or first-aid course that needs to be repeated yearly.

Training Manager API can be used by to classes of users: Trainees and Course admins. Trainees can use API to check training information and deadlines, and Course admins can check who has completed the trainings and add new trainings.

API can be used to gather trainings from several different origins to one place, so it will be useful for keeping track of your training progress overall. Admins from different organizations only see the trainings and progress of trainees of their own organization.

Training Manager API is REST style api.

This version of Training Manager API does not include full user management , only demo users of both Trainee and Admin user are included.

## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---

![](https://github.com/SeppoT/TrainingManager/blob/master/mainconcepts.png)

API allows trainee users (students) to list trainings (courses). API also allows users to open trainings, and display the contents of the training. Training is resource that return it's contents in json format and can include other media such as pictures.

Admin users (teachers and other course admins) can add and modify trainee users, and create and modify the trainings. Admin users also can list and open trainings.
Only admin users can add new users, so they need to send the account information to trainees after account creation.


:pencil2: *Write here your text and draw the diagram*



## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.0 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>2 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.5</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>1.0</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---

Example clients for API:

Client 1: Android app client

Client for trainee users to open list of available trainings and check their progress in the trainings.
This client can't be used to add or modify trainings or users.

Client 2: Web based admin client

This client can be used to add and modify training information.
Can also be used to add and modify users.

Client 3: client that get list of trainings for LMS integration

This api returns list of available trainings and can be called by LMS(learning management) software.

Client 4: Full web client (usable with desktop or mobile)

Client that uses all the functions of the API for trainee and admin users.


:pencil2: *Write here your text*



## Related work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>



</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---

Blackboard Learn API:

The Blackboard Learn API allows developers to manage announcements, courses, content, course memberships, course grades.

https://developer.blackboard.com/portal/displayApi

Style: REST api

Supported Request Formats: JSON, URI Query String/CRUD

Supported Response Formats: JSON

Authentication Model: OAuth 2

Client that uses this API: https://www.blackboardopenlms.com/

:pencil2: *Write here your text*

Moodle API:

Moodle offers APIs for LMS intergration such as Access, Data manipulation, and Navigation API.

https://docs.moodle.org/dev/Web_service_API_functions

Style: XML / json api




## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|ALL|Seppo Torniainen|| 
|||| 
|||| 
|||| 
|||| 