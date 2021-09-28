# Overview
MIBS is short for "message in a bottle service". The MIBS will be responsible for the handling of "message in a bottle" content.

# Design
## Technology
- Python 3.9
  - Flask:
    - Will be used for the routing of HTTP requests.
  - SqlAlchemy:
    - Will be used to interact with the database through Python models.
  - Flask-OIDC:
    - Will be responsible for validating access tokens provided in requests.
    - https://flask-oidc.readthedocs.io/en/latest/
    - The OpenId Connnect provider is a [Keycloak](wiki/Keycloak-Design) server. 
- Nginx:
  - Will be used to deploy the Flask application using uWSGI.
  - The built in flask server is not suitable for production. https://flask.palletsprojects.com/en/2.0.x/deploying/
- Docker:
  - The service will be deployed as a docker container.

## Technical Requirements
- The MIBS will be a docker container.
- The MIBS will be deployed with docker-compose
- The MIBS will have build in redundancy through scalability.
  - The MIBS must be scalable.
- All requests to the MIBS will be proxied through the [reverse proxy](wiki/Reverse-Proxy-Design) to the MIBS.
  - The MIBS receive http requests on port 80.
  - The MIBS will expose port 80 to the `default` network created by docker-compose.
- The MIBS will verify user authentication through the use of OpenId Connect access tokens provided by Keycloak.

## API
TODO link to api file

## Database Schema
![Database Schema Diagram](wiki/MIBS-Database.drawio.png)
[Database Schema Diagram](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-fall-2021-team1/wiki/MIBS-Database.drawio.png)
