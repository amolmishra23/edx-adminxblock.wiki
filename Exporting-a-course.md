In this feature, we attempt to transfer entire course contents to a git repository! It’s always good to have a record/backup in this way. Also the entire course its also possible to construct it off on another server. Earlier in section 5.2 we introduced the feature import from git, this is export to git!

## Description and Priority
Export course contents from an existing course to a git repository. It’s sort of high priority because though this operation is not something which is done on frequent basis, but is a pretty important feature. Besides its also very good to have a back up, just in case something goes wrong in the production server, we can restore it back in couple of minutes.

## Stimulus/Response Sequences
User will have to select export option on first page. Then enter the git URL respectively on 2nd page. The course will now be exported to git, and also git will take care of configuration management and any such works. And also user should get a success acknowledgement for course have been exported, on the 3rd page.

## Functional Requirements
It should be able to execute the git commands followed by the UNIX set of commands of exporting with appropriate parameters in background. And the course all the details should be then verified from the courses database and checked with the git repository too. If course details are matching, user should get a successful export message. Else he should get an export failure message. 

## Exceptions Requirements
It should generate an invalid course exception, if the course entered isn’t a valid course. Besides, if the git account settings and the project repository setting aren’t configured properly in the master script it must generate an exception. And most necessarily, we surely need internet connection on server for this feature to work well as expected. Without internet we wont be able to. 

## Activity diagram
![](https://github.com/amolmishra23/edx-adminxblock/blob/master/images/8_activity.jpg)