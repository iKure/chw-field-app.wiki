### Client
Client refers to a specific installed instance of the application. Each client replicates its own database instance from the Couch Server.

### Couch Server
The CouchDB server instance that is responsible for syncing data between client applications.

### User
A person who has been logged into the KOL Health App with the combination of username and password.

### Health Worker
Any user that is a Health Worker is able to access all application functionality. This is the default role of a user in the system.

### Doctor
Any user that has the role of a doctor has the same abilities as a health worker, but may have additional permissions that are configured on specific forms.

### Clinic
A clinic is the unit that different users add patient and form data to. A clinic is represented in CouchDB as a single database instance. 

### Patient
This is a representation of the client that a Health Worker or Doctor are working with. This is not a active user role, and the person isn't able to log in or interact directly with the KOL Health App.

### Patient Record
This is a collection of all the forms that have been filled out and assigned to a patient. The record simply lists these forms in order and doesn't attempt any data integration or summarization.

### Form
An ODK formatted XML document that is can be filled out and associated with a patient. Forms can have specific permissions associated with them that restricts their use to specific roles (like doctors).

### Field
The data that is associated with a patient once a form is entered by a user. Fields can be updated and modified by any user.

### Message Thread
A collection of messages that are associated with a field. Message threads can have multiple users participating in the form, all of who will be notified of new messages that are entered.