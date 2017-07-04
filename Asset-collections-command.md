In this feature, we try to run asset collections command! Asset collections in a nutshell can be said to be as - Assets will compile Sass (CSS), CoffeeScript (Javascript), and XModule assets. Optionally, it can call Django’s collectstatic command. In this particular feature of our XBlock, asset collections command is included for both CMS and LMS respectively. Only thing is, it requires to be very patient to perform this operation. As it may take 5+ minutes individually for CMS and LMS respectively. 


## Description and Priority
Asset collections command for both LMS and CMS is to be performed individually. It typically runs both the paver commands in the terminal. Its not of very high priority as it is not something which we run on daily basis. Yet something good to have in the admin XBlock. 

## Stimulus/Response Sequences
User will have to select Asset collections on first page. Then again have to click on asset collections button on 2nd page. And meanwhile it should start running in background. And he should get a successful acknowledgement for it on the 3rd page. It takes enough time. Approximately 5 min to run for LMS and 5 min for CMS.

## Functional Requirements
It should be able to execute the UNIX asset collection commands in background and carry out the operation successfully. There is no question of success or failure here. If it runs, it will surely be successful. No need of some cross verification like our previous operations. 

## Exceptions Requirements
It should give admin a failure acknowledgement just in case something goes wrong, on the final page.

## Activity diagram
![](https://github.com/amolmishra23/edx-adminxblock/blob/master/images/7_activity.jpg)
