The KOL Health App is created in Cordova, using the Ionic Framework. This application is structured in 4 components that are mostly independent, and a 5th module that ties the framework together.

### Auth
Responsible for authenticating against the CouchDB server, then storing session details so that the user can login again. This module has no dependencies.

### Clinic
This is a representation the clinics that Community Health Workers and other medical professionals are organized into. This module stores patient and form data that is specific to the clinic. This module depends on the Auth module.

### Messages
Messages are managed by this module. The messages only rely on a unique ID which is used to group messages together into a thread. There is a directive that makes inserting a message thread into different parts of the application. This module depends on the Auth module.

### Forms
The forms module is responsible for parsing, displaying, and saving ODK form data. This module depends on the Clinic and Auth module.

### Patients
This module registers new patients, and associates data collected from forms into a single place. This module depends on Forms, Clinic, and Auth modules.

### Main
This module provides the skin and routing for the KOL application, and interacts with all other modules to create the final application.