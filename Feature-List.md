# MVP LIST ______________________
RehabPortal is a website for rehab professionals to interact with their patients.

It allows _licensed clinicians_ to:
* create and send personalized exercise prescriptions (HEP) to their patients
* communicate with their patients via a secure online portal
* provide virtual sessions 

It allows _invited patients_ to receive a secure link to their personal portal where they can:
* view their exercise prescription and click links with video demonstrations of proper technique 
* send direct messages to their clinicians
* log their exercise sessions so their clinician can view compliance
* schedule a virtual session with their clinician if they are struggling with something or having problems with their exercises.  

## New account creation, log in, log out, and guest/demo login

* Users can sign up, log in, and log out.
     * sign up is through invitation only.  Users will receive a code from their clinician that allows them to sign up.
* Users can use a demo log in to try the site.
* Users can't use any features without logging in.
* When a user logs in they should be directed to a dashboard which will be different based on whether the user is a clinician or a patient.
     * the navigation bar should not show sign-up or log-in
     * the navigation bar should show logout
* When a user logs out they should be directed to the homepage.
    * the navigation bar should not show logout
    * the navigation bar should show sign-up or log-in

# -------------------------------

Features:
## 1. Create an HEP (home exercise program):
Methods: GET, POST, DELETE, PUT

* GET: Logged in clinician-users can search the db for the exercises they want to prescribe to their patient based on the injured muscle group/diagnosis. (for example, they can select "shoulder exercises" and it will return a list of shoulder exercises with a description of how to perform the exercise and a video link to a demo)
* POST: Logged in clinician-users can CREATE a new HEP which will include a list of the exercises prescribed for the specific patient as well as number of reps, frequency and duration of the each exercise. (for example, after searching for shoulder exercises, they would choose 3 exercises and add them to an HEP.. bicep curls 15 reps, 2 times per day) 
* PUT: Logged in clinician-users can EDIT a previously created HEP by removing some of the exercises on it, editing the number of reps, the duration, or the frequency of the exercise. (for example... bicep curls, 15 reps, 3 times per day) 
* DELETE: Logged in clinician-users can delete an HEP

* GET: Logged in patient-users can fetch an HEP that has been prescribed by their clinician

## 2. Direct message your clinician:
Methods: GET, POST, DELETE, PUT

* GET: Logged in patient-users and clinician-users can fetch a message.
* POST: Logged in patient-users and clinician-users can create a new secure message and send to one another.
* PUT: Logged in patient-users and clinician-users can edit the body of a previously created message
* DELETE: Logged in patient-users and clinician-users can delete a sent message


## 3. Book a virtual visit with your clinician:
Methods: GET, POST, DELETE, PUT

* POST: Logged in clinician-users can CREATE a list of virtual visits that have date and time they are available accept/reject bookings requested by patient-users or cancel (delete) bookings.
* PUT: Logged in clinician-users can EDIT the date/time of a previously created virtual visit time slot.
* GET: Logged in patient-users can select from available virtual visit time slots and book a virtual visit.

## 4. Create a client list:
Methods: POST, PUT, GET

* POST: Only logged in clinician-users are allowed to create a patient list.  Upon adding creating a new entry in their patient list, the patient will receive an email invitation with a secure code that will alow them to sign up.  Upon sign up,  the patient-user will be "connected" to their clinician and have access to send/receive messages, view their HEP, and book virtual visits.
* EDIT: Only logged in clinician-users are allowed to Edit a patient list (equivalent to un-following). By "un-following" the patient, the clinician is removing patient access to the clinician via dm or to their virtual visit schedule, but they will still be able to view their HEP.  This is necessary because once a patient has been discharged from therapy, the clinician-patient relationship is over and the clinician can no longer advise them.
* GET: logged in clinician-users and logged in patient-users can get current client list

# --------------------------------
