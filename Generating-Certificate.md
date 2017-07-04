# Generating certificate – I
In short words generate a certificate for a particular user who is enrolled in a specific course is done in this. It can only performed by admin in backend. As of now it is done using some termincal commands. This feature is an attempt to make the certificate generation task easy by making it available through GUI itself!

## Description and Priority
Generate a certificate for a particular user who is enrolled in a specific course is done here. Its of very high priority because once a student completes his course, he will be eagerly waiting for his/her certificate. If the process becomes easy, he can get it soon. To make that possible this feature is an attempt! 

## Stimulus/Response Sequences
User will have to select generate certificate for particular user, particular course option on first page. Then enter the course id and user id respectively on second page. After clicking on ok,now the certificate must be generated. And he should get a successful acknowledgement for it on the 3rd page. 

## Functional Requirements
It should be able to execute the UNIX certificate generation command of it with appropriate parameters in background and carry out the operation successfully. Before generating the certificate, template thing also should be taken care of once, in the beginning. Later for all the users, certificate will be generated from that template itself. In the end after generation if should check from certificates table in the database, if the certificate is actually having downloadable status. If it has that status, user should be acknowledged as certificate generation successful. Else failure. 

## Exceptions Requirements
It should be able to first check if the user is a valid user and if found invalid must throw an exception. Besides, it should also be able to first check if the course is a valid course and if found as invalid course must throw an exception. Also, if due to some reason certificate couldn’t be generated, failure acknowledgement also must be showed to user. 

## Activity diagram
![](https://github.com/amolmishra23/edx-adminxblock/blob/master/images/3_activity.jpg)

# Generating certificate – II
In short words generate a certificate for all the users who are enrolled in a specific course is done in this. It can only performed by admin in backend. As of now it is done using some termincal commands. This feature is an attempt to make the certificate generation task easy by making it available through GUI itself!

## Description and Priority
Generate a certificate for all the users who are enrolled in a specific course is done here. Its of very high priority because once a student completes his course, or the course gets completed, the student of course will be eagerly waiting for their certificate. If the process becomes easy, they can get it soon. To make that possible this feature is an attempt!

## Stimulus/Response Sequences
User will have to select generate certificate for particular course option on first page. Then enter the course id respectively on second page. After clicking on ok, now the certificate must be generated. And he should get a successful acknowledgement for it on the 3rd page. Along with a list of users enrolled in that course, whose certificate is generated and whose certificate isn’t generated as such.  

## Functional Requirements
It should be able to execute the UNIX certificate generation command of it with appropriate parameters in background and carry out the operation successfully. Before generating the certificate, template thing also should be taken care of once, in the beginning. Later for all the users, certificate will be generated from that template itself. In the end after generation if should check from certificates table in the database, if the certificate is actually having downloadable status. If it has that status, user should be acknowledged as certificate generation successful. Else failure. 

## Exceptions Requirements
It should be able to first check if the user is a valid course and if found invalid must throw an exception. Also, if due to some reason certificate couldn’t be generated, failure acknowledgement also must be showed to user.

## Activity diagram
![](https://github.com/amolmishra23/edx-adminxblock/blob/master/images/4_activity.jpg)