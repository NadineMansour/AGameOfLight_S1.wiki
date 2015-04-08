Welcome to the AGameOfLight_S1 wiki!

                                        Documentation (Rails)
1-we used device for school admin  (Aufa)
-created school admin table and added a verified column with default value false . and now can sign in and sign up .
-added student_name, student_class, school and grade to students signup form . and generated devise views for students .
-added a boolean verified column in student table and its default is false.
-created a table for system_admin and now can sign in using active_admin gem .
-System admin sign in
-hool field for sign up
2-just modified the code in the api (save method)to save the loggs  (after it was updated in the data base ) and end game method. (Mariem)
-modify view records table to show only the students who actually played the game 
-updating table subject by adding a column school to it to enable the students to  navigate all the subjects in his school  and show all the information about the subject he wants .
-order records by date 
-view all records of students in the school of the logged in school admin:
first I get the current logged in school admin. then I select the students where their 
school is the same as the school of the school of the school admin.
finally I display the records, email, class of each student.


3-a method show was created in the subjects controller that enables the student to view the subject. The name , code and school where the subject is taken are displayed. there's a link that redirects the student back to all the subjects when the back button is pressed.(Marwa)
-An iframe  was added in the show view of the subject controller that takes in as a source lightG.html. 
-When a new School Admin is created , a check is made . If it's not verified yet the e-mail and school of the School Admin will be viewed in the requests.
-A section  was added in the dashboard and view a table of requests of school admin and link to accept or reject them
and add routes and actions in the school admin controller to update the verified attribute of the school admin whose id is found in the url
- a method view_course was created  in the student controller this method is linked to in the show view of the students . in view_course view all courses given in the student's school and their code will be displayed.
A method show_course in the student controller was created , this method is linked to in the view_course view . it shows name and code about a certain subject and enables the student to play the game.
the column school was added to the Subjects table

4-a school admin can now accept or reject a pending request from a student using the methods accept_verification and reject_verification.
they can also remove an authenticated student by suing the method remove_verified_student method(Anas)
-created a view for the requests to be viewed and authorized.
-view_requests is used to view the list of students waiting to be authorized
-Using the id , i get the current loged in user and find all students who has registered for the same school as the school admin and who are not verified. 
then I view the students to the view and view each one with 2 buttons for accepting or rejecting the request.
5-just created a a subject table and add a many to one relation between the subject and the school admin and let the school admin add a new subject and view all the subjects that they have added before.
A subject has name and a unique code and if the school admin tried to add one without unique code , an error message appears.(soha)
-First of all, the view verified students view has buttons to remove students from verified students.
I have added a route of put method with parameter (student_id) to modify the attribute verified from true to nil
In the controller of school admins , action: remove_verified_student, I get the current school admin and get the student we want to remove from the parameter(student_id) and change the attribute and save.
then I redirect to the view_verified_students
- modified the subject table to have a unique code in the scope of the school admin


