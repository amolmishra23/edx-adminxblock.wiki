# Importing a course from git into project

In short words importing a course means, importing it from git repository. Normal import and export from tar file into the course is already available in front-end of cms. But it lacks the feature to directly import and install a course from github. As of now this feature can only be done by executing a set of UNIX commands sequentially through the terminal. This particular feature in the XBlock adds the ability to do it, directly from front end, through the GitHub URL which is inputted by user!

## Description and Priority
Import course contents (by creating a new course at the time of import) from git repository. It’s of high priority because this operation is something which is done on frequent basis. Besides its also very good to have a back up, just in case something goes wrong in the production server, we can restore it back in couple of minutes.

## Stimulus/Response Sequences
User will have to select import option on first page. Then enter the git URL respectively on 2nd page. The course will be first imported from git and then installed as a new course on the server. And also user should get a success acknowledgement for course been created, on the 3rd page.

## Functional Requirements
It should be able to execute the git commands followed by the UNIX set of commands of importing with appropriate parameters in background and carry out the installation of course successfully. And the course all the details should be then verified from the courses database. If course details are available in database, user should get a successful import message. Else he should get an import failure message. 

## Exceptions Requirements
It should generate an invalid URL exception, if the URL entered isn’t a valid git repo/git repo doesn’t contain a valid course that can be installed on the test/production server. Besides, if the course wasn’t been able to install for some reason that also should be shown on final page that the import of course failed. And most necessarily, we surely need internet connection on server for this feature to work well as expected. Without internet we wont be able to git clone. 

## Activity diagram
![Activity diagram for importing a course from GIT](https://github.com/amolmishra23/edx-adminxblock/blob/master/images/2_activity.jpg)