# unit tests:

| Test ID  |  Test description |  Pre Condition |  Test Steps |  Test Data (inputs) | Expected Results  |  Actual results |  Pass / Fail |
|:-:|---|---|---|:-:|---|---|-
|  Bot_Answering_Method  | when the Bot receives a message it must parse the message and return a suitable answer| the user must be talking with the Bot   |1- Start conversations with the Bot By pressing the Bot_Button in the HomePage 2-insert/ choose a message 3- wait for the Bot to Answer   | the users messages  |  the Bot must  return a suitable answer  |  the bot return a suitable answer  |  pass  |
| ContactUs_form_Validation | when the user press the submit button with some missing or bad Data a message must pop-up on the screen and the data must not be sent    |  the user must be in Contact us page  | 1- enter some Data and left some fields empty  or enter incorrect data in a field  2- press the submit button| the fields from the ContactUs_Form  | a pop-up massage must be displayed in the screen explaining the Error and the data must not be send   |  the massage poped-up to the Screen showing the error and the data didn't send to the server  | pass  |
|  ContactUs_form_Sending_Data | when all the fields in the ContactUs form filled correctly and when submitting button is clicked the data must be send  to an email application |  the user must be in Contact us page | 1- fill all the fields with correct Data 2- press Submit button   | the fields from the ContactUs_Form    | an email application must be open with the data that the user had filled   |an  email application has  opened  with the data from the form  | pass   |

# Integration tests:

| Test ID  |  Test description |  Pre Condition |  Test Steps |  Test Data (inputs) | Expected Results  |  Actual results |  Pass / Fail |
|:-:|---|---|---|:-:|---|---|---|
|  AdminLogin_1 |  check response on Entering valid Admin Email and Password |  react-app must be running |  1. go to /Admin 2. Enter Admin Email 3. Enter Admin Password 4. Press Login | Admin Email: mustafa99ag@gmail.com Admin Password : Mahdi2010  |  Login must be Successful  | Logged Successfully   |  pass |
| AdminLogOut_1  |  check response on logging out form the system |  Admin must be logged in |  click the logOut button in the top left side of the screen | none  | Admin must be logged out  | Admin was logged out form the system  | pass  |
|  Routing_Departments_1 | check Access for the department page throw a specific path  | react-app must be running  |  enter the Department path and wait for the page to load | department path: localhost:3000/department_name |  load the Department page |  blank page was reloaded |  failed |
|  Adding_News | when adding news using the AdminAddNewsPage the news must be added to the database and to storage and must be visible to the users in the homePage in the news section and to the Admins in the AdminEditNews page  | the Admin must be logged in and must be in the adding page in order to add news  | 1 fill the adding news form with the required data the press upload/submit   | the form required data  | the news must be added to the database and must be viable to the users in the homepage and to the Admin in the EditNewspage  |  the data was stored in the data base and was visible to users and Admins |  pass |


# testing the website form the user perspective:
| Test ID  |  Test description |  Pre Condition |  Test Steps |  Test Data (inputs) | Expected Results  |  Actual results |  Pass / Fail |
|:-:|---|---|---|:-:|---|---|---|
|  slide_show_button_Action_1 | check if the button changes slide pictures if pressed | react-app must be running  |  1.be in slide show location 2. press the right or the left button |  none | picture must change   |  pictured changed |  pass |
| HomePage_Sliding_Button  |  Check if when pressing the sliding_button the HomePage will Scroll up to the top  | must be in the HomePage  | 1- Scroll down    2- press the button   | none  |  the page will scroll up  | the page did scrolled up to the top   |  pass  |
|  Gallery_Photos_Preview | when in preview mode and pressed out side the photo the preview mode must close   | must be in Gallery page and photo must be pressed in order to be in preview mode   | 1- enter the Gallery page 2- press a photo 3-press outside the photo frame  |  none | the preview mode must close   | the preview mode didn't close   | fail  |
