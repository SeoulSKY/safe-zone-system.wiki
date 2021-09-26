# Overview
The reverse proxy is responsible for proxying requests to backend services. It will also be responsible for TLS between the client and backend services.

The reverse proxy will proxy requests as follows:
- `/auth/*` -> Keycloak
- `/cms/*` -> CMS
- `/mibs/*` -> MIBS
- `/*` -> Web services. Any requests not proxied to `/auth`, `/cms`, `/mibs` will be directed to the web service.

