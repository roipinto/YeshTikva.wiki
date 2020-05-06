<a href="https://ibb.co/LChKL2n"><img src="https://i.ibb.co/THqyVFm/use-cases-diagram-2.jpg" alt="use-cases-diagram-2" border="0"></a>
## USE CASE #1:

**Name**: Log In
<br/>**Brief Description**: The Coordinator and the Admin should be able to log in to the system 
<br/>**Actor**: Coordinator & Admin<br/>
**Basic Flow**: 
1)	The Coordinator or Admin insert their Username and Password 
2)	They submit their request

Alternate Flow<br/>
Exception Flow: 
1)	One of the fields is not correct
<br/>**Post Condition**: The Coordinator or Admin log in to the system 
<br/> <br/><br/>

## USE CASE #2: 

**Name**: Add New Shift<br/>
**Brief Description**: The Coordinator and the Admin should be able to add a new shift  <br/>
**Actor**: Coordinator & Admin  <br/>
**Basic Flow**: <br/>
1)	The Coordinator or Admin inserts information about the shift 
2)	They submit their request <br/>
**Exception Flow**: 
1)	One of the fields is empty or one of the fields is invalid<br/>
**Pre Condition**: The User is signed in to the system <br/> 
**Post Condition**: The Coordinator or Admin added a shift to the system and an email will be sent to the patient and volunteer  
<br/><br/><br/>

## USE CASE #3: 

**Name**: Add New Patient <br/>
**Brief Description**: The Coordinator and the Admin should be able to add a new patient<br/>   
**Actor**: Coordinator & Admin<br/>
**Basic Flow**: 
1)	The Coordinator or Admin inserts information about the patient
2)	They submit their request
**Exception Flow**: 
1)	One of the fields is empty or one of the fields is invalid<br/>
**Pre Condition**: The User is signed in to the system <br/> 
**Post Condition**: The Coordinator or Admin added a patient to the system

<br/><br/><br/>

## USE CASE #4:  

**Name**: Add New Coordinator <br/>
**Brief Description**: The Admin should be able to add a new coordinator  <br/>  
**Actor**: Admin <br/>
**Basic Flow**: 
1)	The Admin inserts information about the coordinator <br/>
2)	Admin submits his request<br/>
**Exception Flow**: <br/>
1)	One of the fields is empty or one of the fields is invalid<br/>

**Pre Condition**: The User is signed in to the system <br/>
**Post Condition**: The Admin added a coordinator to the system

<br/><br/><br/>

## USE CASE #5: 

**Name**: Export Data<br/>
**Brief Description**: The Coordinator and Admin should be able to export data<br/>     
**Actor**: Coordinator and Admin<br/>
**Basic Flow**: <br/>
1)	The User enters to the desired dashboard<br/>
2)	The User exports the data<br/> 
**Pre Condition**: The User is signed in to the system <br/>
**Post Condition**: The Coordinator export a CSV file
<br/><br/><br/>


## USE CASE #6:   

**Name**: Approve Volunteer Request <br/>  
**Brief Description**: The Admin should be able to decline or approve requests of new volunteers <br/>
**Actor**: Admin <br/>
**Basic Flow**: <br/>
1)	The Admin inserts information about the coordinator <br/>
2)	Admin approves the request <br/>
**Pre Condition**: The Volunteers submits his request <br/> 
**Post Condition**: The request was declined or approved. an email about the action is sent

<br/><br/><br/>

## USE CASE #7:  

**Name**: Add Volunteer Request <br/>  
**Brief Description**: The Volunteer should be able to submit a request from the system <br/>
**Actor**: Volunteer <br/>
**Basic Flow**: <br/> 
1)	The Volunteer inserts information about his request 
2)	The Volunteer submits his request <br/>
**Post Condition**: The request was sent to the system 




