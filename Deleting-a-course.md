In short words deleting a course means to remove a course and all its related data. As of now, for creation of a course in openedX, we had an option in front end. But delete operation, is still done from backend only. It can only performed by admin in backend. This feature is an attempt to make the delete task easy! User just needs to enter the course-id to be deleted and in the backend XBlock will delete off the course. 


## Description and Priority
Delete a course, including all dependencies of the course, its associated data and users. It’s of high priority, as delete operation is one thing,which is very frequently performed by the system administrator. 

## Stimulus/Response Sequences
User will have to select delete option on first page. Then enter the course id respectively. In 2 pop ups that are next to appear he will have to select ok option. By now the course must be deleted. And he should get a successful acknowledgement for it on the 3rd page. 

## Functional description
It should be able to execute the UNIX deleting command of it with appropriate parameters in background and carry out the delete operation successfully. The command is studied from the documentation. And its hard coded in python script. Using the low level modules like os and subprocess in python, we are executing the commands in background. And result is sent back again to javascript and displayed to user. 

## Exceptions description
If for some reason, the course id entered by admin, isn’t available in database, it generates a course not found exception. Also, after executing the UNIX command, if we still find the course to be available in database, “course not deleted” result must be shown to user.

## Activity diagram
![](https://github.com/amolmishra23/edx-adminxblock/blob/master/images/1_activity.jpg)