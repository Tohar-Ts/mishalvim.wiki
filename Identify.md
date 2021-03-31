# Use case Diagram
![use case diagram](https://github.com/Tohar-Ts/mishalvim/blob/main/use%20case%20diagram.png?raw=true)
#  Use case Templates
### Name: <u>“Fill out form”</u>.
**Brief Description:** The guide or volunteer will select and open a form and will be able to fill out the various questions presented in the form with answers.

**Actors:** Volunteer, Guide.

**Preconditions:** The form must be open to the volunteer, and the user must be logged in.

**Basic flow:**
1. User Selects a form.
2. The system directs to the form page.
3. User Selects a question text box.
4. User Answers the question.
5. The system saves temporary changes.
6. Once all questions have been answered - the user can click to save & send .
7. The System saves answers and sends the finished form to the guide.
8. The system will redirect the User back to the view forms page.

**Alternate Flows:**  In stage 5, If there are additional questions to answer or if the User wants to edit an answer - he returns to stage 2.

**Exception Flows:** User closed the app without saving - all temporary changes will be deleted.
If a Guide and a volunteer try to fill out the same form, the system will block the guide and pop out a relevant message.

**Post Conditions:** The User and the guide will be able to see the saved answers.

### Name: <u>“Add new form”</u>.

**Brief Description:** The admin has the ability to add a new form to the database.

**Actors:**  Admin.

**Preconditions:** Admin must be logged in and in the “view forms” tab.

**Basic flow:**     
1. Admin clicks on the “add new form” button.
2. The system directs to a “create form” page and asks for the form name.
3. Admin enters the form name.
4. System saves and directs to an empty edit form page.
5. Admin clicks on “add a question” and edits the question text.
6. System saves and asks for the answer type  - checkbox or text box.
7. Admin chooses answer type.
8. Admin clicks “save question”.
9. Admin clicks “save form”.
10. System saves and adds the new form to the database.
11. The system will redirect the Admin back to the view forms page.

**Alternate Flows:** In stage 4, if the admin chooses a checkbox answer, he can edit the answer text.
In stage 8 - If the admin wants to add another question - he can go back to stage 5.

**Exception Flows:** Admin closed the app without saving:
if admin already entered the form name,  all temporary changes will be saved in the new form and admin can access and edit the form again.
if admin did not enter a form name, all temporary changes will be deleted.

**Post conditions:** the admin can see the new form in the “view all forms” page.

### Name: <u>“Edit volunteer”</u>.

**Brief Description:** The guide can select a volunteer and edit his details or delete the volunteer from the system. 

**Actors:** Guide.

**Preconditions:** User is Guide, and must be logged in.

**Basic flow:**
1. The Guide chooses the “edit volunteer” button for a specific volunteer.
2. The system redirects the guide to the relevant page.
3. The guide chooses between editing volunteer details or adding access to form.
4. The system redirects to the relevant edit page.
5. The guide edits the relevant details.
6. The guide clicks the “save changes” button.
7. The system will save the changes and redirect the guide back to the volunteers list view page.

**Alternate Flows:** In stage 3, if the guide chooses to edit volunteer personal details, in stage 5 he will be able to choose the detail field to be 
changed and save specific fields. 
Otherwise, if the guide chooses to give access to a new form for the volunteer, the guide will choose a form from a list to give the access and then press a button to confirm the change.

**Exception Flows:** Guide closed the app without saving - all temporary changes will be deleted.

**Post conditions:**  All changes will be saved in the database and both admin and volunteer will see the update.
