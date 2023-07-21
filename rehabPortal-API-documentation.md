# rehabPortal

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Log In a User

Logs in a current user as a patient or clinician.  Requires valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "email": "john.smith@gmail.com",
    "id": 1,
    "firstName": "john"
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a Patient

Creates a new patient-user, logs them in as the current user, and returns the current user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/patients
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "profileImage": "url",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "profileImage": "url",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```
### Sign Up a Clinician

Creates a new clinician-user, logs them in as the current user, and returns the current user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/clinicians
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "stateLicenseNumber": "NC123456",
      "email": "john.smith@gmail.com",
      "city": "New York",
      "state": "New York",
      "profileImage": "url",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "stateLicenseNumber": "NC123456",
      "email": "john.smith@gmail.com",
      "city": "New York",
      "state": "New York",
      "profileImage": "url",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "firstName": "First Name is required",
        "lastName": "Last Name is required",
        "stateLicenseNumber": "State license number is required",
        "city": "City is required",
        "state": "State is required"
      }
    }
    ```

# Patient Lists 

## Get all Patient List Details
 * Returns all patients in the current clinician-user's patient list 

 * Require Authentication: false

 * Request
     * Method: GET
     * URL: /api/patientLists/current
     * Body: none
 * Successful Response
     * Status Code: 200
     * Headers:
         * Content-Type: application/json
     * * Body:
​
        ```json
        {
            "PatientLists":[
                {
                    "id": 1,
                    "clinicianId": 1,
                    "patientId": 1,
                    "email": "johndoe@example.com",
                    "status": "active",
                    "createdAt": "...",
                    "updatedAt": "..."
                },
                {
                  "id": 2,
                    "clinicianId": 1,
                    "patientId": 7,
                    "email": "sally@example.com"
                    "status": "pending",
                    "createdAt": "...",
                    "updatedAt": "..."
                }
            ]
        }
        ```


## Get details of a Patient List patient from an id 
 * Returns all the details of a patient List patient specified by their id. 

 * Require Authentication: false

 * Request
     * Method: GET
     * URL: /api/patientLists/:patientListId
     * Body: none
 * Successful Response
     * Status Code: 200
     * Headers:
         * Content*Type: application/json
     * * Body:
​
        ```json
        
            {
              "id": 1,
              "clinicianId": 1,
              "patientId": 1,
              "email": "johndoe@example.com",
              "status": "active",
              "createdAt": "...",
              "updatedAt": "...",
              "Patient": {
                "id": 1,
                "firstName": "John",
                "lastName": "Doe",
                "email": "johndoe@example.com",
                "profileImage": "url",
                "createdAt": "2023-06-21 20:39:36",
                "updatedAt": "2023-06-21 20:39:36"
              },
              "ExercisePrescriptions": [
                {
                  "id": 1,
                  "clinicianId": 1,
                  "patientId": 1,
                  "title": "Rotator Cuff Phase 1",
                  "dailyFrequency": 3,
                  "weeklyFrequency": 5,
                  "status": "current",
                  "createdAt": "2023-06-21 20:39:36",
                  "updatedAt": "2023-06-21 20:39:36"
                },
                  //... more exercisePrescriptions
                ],
                "Exercises": [
                {
                  "id": 1,
                  "exercisePrescriptionId": 1,
                  "name": "Scapular retraction",
                  "exerciseData": "exerciseDB API response object",
                  "images": "url",
                  "sets": 1,
                  "reps": 10,
                  "notes": "only go through partial ROM if you experience pain",
                  "holdTime": 1,
                  "createdAt": "2023-06-21 20:39:36",
                  "updatedAt": "2023-06-21 20:39:36"
                },
                  //... more exercises
                ],
                "messages": [
                {
                  "id": 1,
                  "patientId": 1,
                  "clinicianId": 1,
                  "senderIsClinician": false,
                  "body": "Hi Dr. Dre.  I'm excited to start my therapy program",
                  "createdAt": "2023-06-21 20:39:36",
                  "updatedAt": "2023-06-21 20:39:36"
                },
                  //... more messages
                ],
          }    
        ```


## Create a Patient List
Creates and returns a new patient list.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/patientLists
  * Headers:
    * Content-Type: application/json
  * Body:
​
    ```json
    {
      "id": 1,
      "clinicianId": 1,
      "patientId": 7,
      "email": "sally@example.com",
      "status": "pending"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
​
    ```json
    {
      "id": 1,
      "clinicianId": 1,
      "patientId": 7,
      "email": "sally@example.com",
      "status": "active",
      "createdAt": "...",
      "updatedAt": "..."
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "status": "Status is required"
      }
    }
    ```

## Edit Patient List
 Update and return an existing patient list

 * Require Authentication:true
 * Require proper authorization: patient list must belong to the current user
 * Request
     * Method: PUT
     * URL: /api/patientLists/:patientListId
     * Headers:
      * Content-Type: application/json
     * Body: 
          ```json
          { 
            "id": 1,
            "clinicianId": 1,
            "patientId": 7,
            "email": "sally@example.com",
            "status": "active"
          }
          ```

 * Successful Response
     * Status Code: 200
     * Headers:
         * Content-Type: application/json
     * Body:
          ```json
          {
            "id": 1,
            "clinicianId": 1,
            "patientId": 7,
            "email": "sally@example.com",
            "status": "active",
            "createdAt": "2023-06-21 20:39:36",
            "updatedAt": "2023-06-22 20:39:36"
          }
          ```

 * Error Response: Body validation error
     * Status Code: 400
     * Headers:
          * Content-Type: application/json
          * Body:
          ```json
          {
            "message": "Validation Error",
            "statusCode": 400,
            "errors": {
              "clinicianId": "ClinicianId is required",
              "patientId": "PatientId is required",
              "email": "Email is required",
              "status": "Status is required"
            }
          }
          ```

* Error response: Couldn't find a Patient List with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Patient List couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Patient List

Deletes an existing patient list.

* Require Authentication: true
* Require proper authorization: Patient list must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/patientLists/:patientListId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Patient List with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Patient List couldn't be found",
      "statusCode": 404
    }
    ```


## Exercise Prescriptions (HEP--home exercise program/prescription)

### Get all Exercise Prescriptions of the Current User
  * Returns all the Exercise Prescriptions prescribed to the current patient-user

  * Require Authentication: true
  * Request
      * Method: GET
      * URL: /api/exercisePrescriptions
      * Body: none

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

          ```json
            { 
                "ExercisePrescriptions": [
                {
                  "id": 1,
                  "clinicianId": 1,
                  "patientId": 1,
                  "title": "Rotator Cuff Phase 1",
                  "dailyFrequency": 3,
                  "weeklyFrequency": 5,
                  "status": "current",
                  "createdAt": "2023-06-21 20:39:36",
                  "updatedAt": "2023-06-21 20:39:36",
                  "Patient": {
                    "id": 1,
                    "firstName": "John",
                    "lastName": "Smith",
                    "email": "johndoe@example.com",
                    "profileImage": "url"
                  },
                  "Exercises": [
                  {
                    "id": 1,
                    "exercisePrescriptionId": 1,
                    "name": "Scapular retraction",
                    "exerciseData": "exerciseDB API response object",
                    "images": "url",
                    "sets": 1,
                    "reps": 10,
                    "notes": "only go through partial ROM if you experience pain",
                    "holdTime": 1,
                    "createdAt": "2023-06-21 20:39:36",
                    "updatedAt": "2023-06-21 20:39:36"
                  },
                    //... more exercises
                  ],
                },
                  //... more exercisePrescriptions
                ]
            }    
        ```
### Get all Exercise Prescriptions of a patient by patient id
  * Returns all the Exercise Prescriptions prescribed to a patient specified by patient id.

  * Require Authentication: false
  * Request
      * Method: GET
      * URL: /api/patients/:patientId/exercisePrescriptions
      * Body: none

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

          ```json
            { 
                "ExercisePrescriptions": [
                {
                  "id": 1,
                  "clinicianId": 1,
                  "patientId": 1,
                  "title": "Rotator Cuff Phase 1",
                  "dailyFrequency": 3,
                  "weeklyFrequency": 5,
                  "status": "current",
                  "createdAt": "2023-06-21 20:39:36",
                  "updatedAt": "2023-06-21 20:39:36",
                  "Patient": {
                    "id": 1,
                    "firstName": "John",
                    "lastName": "Smith",
                    "email": "johndoe@example.com",
                    "profileImage": "url"
                  },
                  "Exercises": [
                  {
                    "id": 1,
                    "exercisePrescriptionId": 1,
                    "name": "Scapular retraction",
                    "exerciseData": "exerciseDB API response object",
                    "images": "url",
                    "sets": 1,
                    "reps": 10,
                    "notes": "only go through partial ROM if you experience pain",
                    "holdTime": 1,
                    "createdAt": "2023-06-21 20:39:36",
                    "updatedAt": "2023-06-21 20:39:36"
                  },
                    //... more exercises
                  ],
                },
                  //... more exercisePrescriptions
                ]
            }    
        ```
 * Error response: Couldn't find a patient with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Patient couldn't be found",
      "statusCode": 404
    }
    ```
### Create An Exercise Prescription for a patient based on the patient's id
  * Creates and returns a new Exercise Prescription for a patient specified by patient id.

  * Require Authentication: true
  * Request
    * Method: POST
    * URL: /api/patients/:patientId/exercisePrescriptions
    * Headers:
      * Content-Type: application/json
    * Body:

      ```json
      { 
        "clinicianId": 1,
        "patientId": 1,
        "title": "Rotator Cuff Phase 1",
        "dailyFrequency": 3,
        "weeklyFrequency": 5,
        "status": "current"
      }
      ```
    * Successful Response
    * Status Code: 201
    * Headers:
      * Content-Type: application/json
    * Body:

          ```json
            { 
              "clinicianId": 1,
              "patientId": 1,
              "title": "Rotator Cuff Phase 1",
              "dailyFrequency": 3,
              "weeklyFrequency": 5,
              "status": "current",
              "createdAt": "2023-06-21 20:39:36",
              "updatedAt": "2023-06-21 20:39:36",
            }   
        ```
 * Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "title": "Title is required",
        "dailyFrequency": "Daily frequency must be an integer.",
        "weeklyFrequency": "Weekly frequency must be an integer.",
        "status": "Status is required."
      }
    }
    ```
 
 * Error response: Couldn't find a patient with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Patient couldn't be found",
      "statusCode": 404
    }
    ```
### Edit An Exercise Prescriptions
  * Updates and returns an existing Exercise Prescription

  * Require Authentication: true
  * Require proper authorization: Exercise Prescription must belong to the current clinician-user
  * Request
    * Method: PUT
    * URL: /api/exercisePrescriptions/:exercisePrescriptionId
    * Headers:
      * Content-Type: application/json
    * Body:

      ```json
      { 
        "clinicianId": 1,
        "patientId": 1,
        "title": "Rotator Cuff Phase 1",
        "dailyFrequency": 1,
        "weeklyFrequency": 3,
        "status": "current"
      }
      ```
    * Successful Response
    * Status Code: 201
    * Headers:
      * Content-Type: application/json
    * Body:

          ```json
            { 
              "clinicianId": 1,
              "patientId": 1,
              "title": "Rotator Cuff Phase 1",
              "dailyFrequency": 1,
              "weeklyFrequency": 3,
              "status": "current",
              "createdAt": "2023-06-21 20:39:36",
              "updatedAt": "2023-06-21 20:39:36",
            }   
        ```
 * Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "title": "Title is required",
        "dailyFrequency": "Daily frequency must be an integer.",
        "weeklyFrequency": "Weekly frequency must be an integer.",
        "status": "Status is required."
      }
    }
    ```
 
 * Error response: Couldn't find an exercise prescription with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Exercise Prescription couldn't be found",
      "statusCode": 404
    }
    ```
### Delete An Exercise Prescription
  * Deletes an existing Exercise Prescription

  * Require Authentication: true
  * Require proper authorization: Exercise Prescription must belong to the current clinician-user
  * Request
    * Method: DELETE
    * URL: /api/exercisePrescriptions/:exercisePrescriptionId
    * Headers:
      * Content-Type: application/json
    * Body: none

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    { 
      "message": "Successfully deleted",
      "statusCode": 200
    }   
    ```

 * Error response: Couldn't find an exercise prescription with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Exercise Prescription couldn't be found",
      "statusCode": 404
    }
    ```
## Exercises 

### Get all Exercises of the Current User
  * Returns all the Exercises belonging to the current user

  * Require Authentication: true
  * Request
      * Method: GET
      * URL: /api/exercises/current
      * Body: none

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      { 
        "Exercises": [
            {
              "id": 1,
              "exercisePrescriptionId": 1,
              "name": "Scapular retraction",
              "exerciseData": "exerciseDB API response object",
              "images": "url",
              "sets": 1,
              "reps": 10,
              "notes": "only go through partial ROM if you experience pain",
              "holdTime": 1,
              "createdAt": "2023-06-21 20:39:36",
              "updatedAt": "2023-06-21 20:39:36"
            },
              //... more exercises
            ]
      }    
    ```
### Get all Exercises of an Exercise Prescription based on Exercise Prescription id
  * Returns all the Exercises of an Exercise Prescription specified by exercise prescription id.

  * Require Authentication: false
  * Request
      * Method: GET
      * URL: /api/exercisePrescriptions/:exercisePrescriptionId/exercises
      * Body: none

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      { 
          "Exercises": [
            {
              "id": 1,
              "exercisePrescriptionId": 1,
              "name": "Scapular retraction",
              "exerciseData": "exerciseDB API response object",
              "images": "url",
              "sets": 1,
              "reps": 10,
              "notes": "only go through partial ROM if you experience pain",
              "holdTime": 1,
              "createdAt": "2023-06-21 20:39:36",
              "updatedAt": "2023-06-21 20:39:36"
            },
            {
              "id": 5,
              "exercisePrescriptionId": 1,
              "name": "internal rotation",
              "exerciseData": "exerciseDB API response object",
              "images": "url",
              "sets": 1,
              "reps": 10,
              "notes": "only go through partial ROM if you experience pain",
              "holdTime": 1,
              "createdAt": "2023-06-21 20:39:36",
              "updatedAt": "2023-06-21 20:39:36"
            },
              //... more exercises
            ]
      }    
    ```
 * Error response: Couldn't find an exercise prescription with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Exercise Prescription couldn't be found",
      "statusCode": 404
    }
    ```

### Create An Exercise for an Exercise Prescription based on the exercise prescription's id
  * Creates and returns a new Exercise for an Exercise Prescription specified by exercise prescription id.

  * Require Authentication: true
  * Request
    * Method: POST
    * URL: /api/exercisePrescriptions/:exercisePrescriptionId/exercises
    * Headers:
      * Content-Type: application/json
    * Body:

      ```json
      { 
        "exercisePrescriptionId": 1,
        "name": "Scapular retraction",
        "exerciseData": "exerciseDB API response object",
        "images": "url",
        "sets": 1,
        "reps": 10,
        "notes": "only go through partial ROM if you experience pain",
        "holdTime": 1
      }
      ```
    * Successful Response
    * Status Code: 201
    * Headers:
      * Content-Type: application/json
    * Body:

          ```json
            { 
              "id": 1,
              "exercisePrescriptionId": 1,
              "name": "Scapular retraction",
              "exerciseData": "exerciseDB API response object",
              "images": "url",
              "sets": 1,
              "reps": 10,
              "notes": "only go through partial ROM if you experience pain",
              "holdTime": 1,
              "createdAt": "2023-06-21 20:39:36",
              "updatedAt": "2023-06-21 20:39:36",
            }   
        ```
 * Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
        "sets": "Sets must be an integer.",
        "reps": "Reps must be an integer.",
        "holdTime": "Hold time must be an integer."
      }
    }
    ```
 
 * Error response: Couldn't find an exercise prescription with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Exercise prescription couldn't be found",
      "statusCode": 404
    }
    ```
### Edit An Exercise
  * Updates and returns an existing Exercise

  * Require Authentication: true
  * Require proper authorization: Exercise Prescription must belong to the current clinician-user
  * Request
    * Method: PUT 
    * URL: /api/exercises/:exerciseId
    * Headers:
      * Content-Type: application/json
    * Body:

      ```json
      { 
        "exercisePrescriptionId": 1,
        "name": "Scapular retraction",
        "exerciseData": "exerciseDB API response object",
        "images": "url",
        "sets": 2,
        "reps": 15,
        "notes": "only go through partial ROM if you experience pain",
        "holdTime": 1
      }
      ```
    * Successful Response
    * Status Code: 201
    * Headers:
      * Content-Type: application/json
    * Body:

      ```json
        { 
          "exercisePrescriptionId": 1,
          "name": "Scapular retraction",
          "exerciseData": "exerciseDB API response object",
          "images": "url",
          "sets": 2,
          "reps": 15,
          "notes": "only go through partial ROM if you experience pain",
          "holdTime": 1,
          "createdAt": "2023-06-21 20:39:36",
          "updatedAt": "2023-06-21 20:39:36",
        }   
      ```
 * Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
        "sets": "Sets must be an integer.",
        "reps": "Reps must be an integer.",
        "holdTime": "Hold time must be an integer."
      }
    }
    ```
 
 * Error response: Couldn't find an exercise with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Exercise couldn't be found",
      "statusCode": 404
    }
    ```
### Delete An Exercise 
  * Deletes an existing Exercise

  * Require Authentication: true
  * Require proper authorization: Exercise must belong to the current clinician-user
  * Request
    * Method: DELETE
    * URL: /api/exercises/:exerciseId
    * Headers:
      * Content-Type: application/json
    * Body: none

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    { 
      "message": "Successfully deleted",
      "statusCode": 200
    }   
    ```

 * Error response: Couldn't find an exercise with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Exercise couldn't be found",
      "statusCode": 404
    }
    ```
## Messages

### Get all Messages of the Current User
  * Returns all the Messages belonging to the current user

  * Require Authentication: true
  * Request
      * Method: GET
      * URL: /api/messages/current
      * Body: none

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      { 
        "Messages": [
            {
              "id": 1,
              "clinicianId": 1,
              "patientId": 1,
              "senderIsClinician": false,
              "body": "Dr. the exercises are really helping my shoulder!  Thank you!",
              "createdAt": "2023-06-21 20:39:36",
              "updatedAt": "2023-06-21 20:39:36"
            },
              //... more messages
            ]
      }    
    ```

### Create A Message based on the sender's id
  * Creates and returns a new Message specified by sender's id.

  * Require Authentication: true
  * Request
    * Method: POST
    * URL: /api/patients/:patientId/messages
    * URL: /api/clinicians/:clinicianId/messages
    * Headers:
      * Content-Type: application/json
    * Body:

      ```json
      { 
        "clinicianId": 1,
        "patientId": 1,
        "senderIsClinician": false,
        "body": "Dr. the exercises are really helping my shoulder!  Thank you!"
      }
      ```
    * Successful Response
    * Status Code: 201
    * Headers:
      * Content-Type: application/json
    * Body:

      ```json
        { 
          "clinicianId": 1,
          "patientId": 1,
          "senderIsClinician": false,
          "body": "Dr. the exercises are really helping my shoulder!  Thank you!",
          "createdAt": "2023-06-21 20:39:36",
          "updatedAt": "2023-06-21 20:39:36"
        }   
      ```
 * Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "senderIsClinician": "senderIsClinician is required",
        "body": "Message body can not be empty."
      }
    }
    ```
 
 * Error response: Couldn't find an message with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Message couldn't be found",
      "statusCode": 404
    }
    ```

### Delete A Message
  * Deletes an existing Message

  * Require Authentication: true
  * Require proper authorization: Message must belong to the current clinician-user
  * Request
    * Method: DELETE
    * URL: /api/messages/:messageId
    * Headers:
      * Content-Type: application/json
    * Body: none

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    { 
      "message": "Successfully deleted",
      "statusCode": 200
    }   
    ```

 * Error response: Couldn't find a message with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Message couldn't be found",
      "statusCode": 404
    }
    ```

