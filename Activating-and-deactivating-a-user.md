# Activating a user

In short words activating a user, is to activate the user who has completed his registration successfully! In the test server, it is particularly the admin’s job to do this. The admin basically changes the active credentials of the user in backened and user gets activated. In production server it is done automatically using E-mail verification link or it can be done by admin too. 

## Description and Priority
On entering the email id of the registered user, it activates him from the back end. Only once the user is activitated (it may be student/teacher) only then they can have access to their account and complete their job. It’s of high priority because new users are created all the time and thus their activation is important.

## Stimulus/Response Sequences
User will have to select activate user option on first page. Then enter the email id of the user respectively on 2nd page. And the user must be activated. And he should get a successful acknowledgement for activation of user on the 3rd page. 

## Functional Requirements
It should be able to change active credentials for user in the MySQL table in the backend. And check for validity of activation, after changing of the active credentials of the user. Based on the value of active credentials of user, must  give appropriate response to admin! MySQL table is not something strictly enforced. As openedX server maintains 2 databases in parallel (MySQL and mongoDB) which always maintain consistency even performing same set of operations in the mongoDB would give us same result as such. 

## Exceptions Requirements
It should be able to first check if the user is a valid user and if invalid must throw an exception, that user isn’t present in the database. Secondly if due to some reason user couldn’t be activated, failure acknowledgement also must be showed to user. 

## Activity diagram
![Activating a user](https://github.com/amolmishra23/edx-adminxblock/blob/master/images/5_activity.jpg)




# Deactivating a user

In short words deactivating a user, is to deactivate the user who has completed his registration successfully! In the test server, it is particularly the admin’s job to do this. The admin basically changes the active credentials of the user in backened and user gets deactivated. In production server it is done automatically using E-mail verification link or it can be done by admin too. 

## Description and Priority
On entering the email id of the registered user, it deactivates him from the back end. Only once the user is activitated (it may be student/teacher) only then they can have access to their account and complete their job. It’s of high priority because at times deactivation of account is an important task.

## Stimulus/Response Sequences
Admin will have to select deactivate user option on first page. Then enter the email id of the user respectively on 2nd page. And the user must be deactivated. And he should get a successful acknowledgement for deactivation of user on the 3rd page. 

## Functional Requirements
It should be able to change active credentials for user in the MySQL table in the backend. And check for validity of deactivation, after changing of the active credentials of the user. Based on the value of active credentials of user, must  give appropriate response to admin! MySQL table is not something strictly enforced. As openedX server maintains 2 databases in parallel (MySQL and mongoDB) which always maintain consistency, even performing same set of operations in the mongoDB would give us same result as such. 

## Exceptions Requirements
It should be able to first check if the user is a valid user and if invalid must throw an exception, that user isn’t present in the database. Secondly if due to some reason user couldn’t be activated, failure acknowledgement also must be showed to user. 

## Activity diagram
![Deactivating a user](https://github.com/amolmishra23/edx-adminxblock/blob/master/images/6_activity.jpg)