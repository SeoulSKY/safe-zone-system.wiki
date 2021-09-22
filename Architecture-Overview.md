# TODO 
* Add architecture diagram image instead of link to DrawIO.
* Finish responsibilities sections.
* Add technology.

***

[Architecture Diagram](https://drive.google.com/file/d/1tsvXT_HNs26p8Bam5ZV5nuFxIJSBy3KI/view?usp=sharing)

# Services

## Reverse Proxy
### Responsibilities
* Central location for client request. 
* Proxy requests depending on the URL to different backend services.
  * Services include:
    * CMS
    * MIBS
    * Gluu
* Proxy content over HTTPand HTTPS.
  * Content between services will not need SSL as this service will encrypt content between the client and the web server.
### Technology

## Content Management Service (CMS)
### Responsibilities
* Responsible for providing and managing user content.
* Content includes:
  * User content
    * Permissions / Roles.
    * Profile.
    * Account Management (This may be provided by Gluu directly, or we will need to use Gluu's API for user account CRUD operations).
  * Risk Assessment
    * Provide risk assessment quiz content.
    * Evaluate risk assessment quiz and return result.
    * Allow CRUD operations for risk assessment quiz(s?) (details will be discussed later).
  * Safe Plan
    * Allow CRUD operations for user created safe plan (details will be discussed later).
  * Resources (From Safe Zone System PDF)
    * Operation Runaway Overview.
    * List of places where youth can go, and associated information (e.g., when open, qualifying criteria).
    * List of community services to which a youth can go for help.  This includes general resources such as mobile crisis centre, street outreach, safe house, lighthouse, salvation army friendship inn,but also topic-specific resources such as treatment centres, detox centres, etc.).
### Technology

## Message in a Bottle Service (MIBS)
### Responsibilities
* Operations for "message in a bottle" (MIB).
  * Includes:
    * Custom message content.
    * User location.
    * Send time.
    * One or more recipients
      * How to deliver message to recipient:
        * SMS
        * Push notifications for other app users
        * Email (SMTP)
    * CRUD operations
* Delivering MIBs to recepients.
  * Poll database periodically for any MIBs that should be sent.
  * Send MIBs for all MIBs that should be sent with respect to their deliverable type (SMS, push notifications, Email). 
### Technology

## Web
### Responsibilities
### Technology

## Gluu
### Responsibilities
### Technology

## PostgreSQL
### Responsibilities
### Technology

## SMTP (Email)
### Responsibilities
### Technology

## Firebase Cloud Messaging (FCM)
### Responsibilities
### Technology

## SMS
### Responsibilities
### Technology