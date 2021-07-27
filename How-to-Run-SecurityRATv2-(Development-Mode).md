### Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)
- Java 11
- Apache Maven
- Screen ([Linux](https://linuxize.com/post/how-to-use-linux-screen/) or [MacOS](https://formulae.brew.sh/formula/screen))

### Steps to start the application

1. Create a folder and clone all SecurityRATv2 projects in it.
  - [Gateway](https://github.com/SecurityRAT/gateway)
  - [Requirement Management](https://github.com/SecurityRAT/requirement-management)
  - [Case Management](https://github.com/SecurityRAT/case-management)
2. Pull **keycloak, consul and jhipster/consul-config-loader** docker images as follows
  ```bash
  docker pull jboss/keycloak:10.0.0
  docker pull consul:1.7.3
  docker pull jhipster/consul-config-loader:v0.4.1
  ```
3. Copy and save the following bash script in the parent folder containing all repositories previously cloned. Run the script to start the applications in different screens.
  - The screen "keycloak" run docker-compose to start the services keycloak, consul, consul-config-loader
  - The screen "gateway" starts the Gateway microservice.
  - The screen "requirement-management" starts the Requirement Management microservice.
  - The screen "case-management" starts the Case Management microservice.
  ```bash
  #! /bin/bash

  set -e

  screen -dmSL keycloak docker-compose -f gateway/src/main/docker/app.yml up keycloak consul consul-config-loader
  
  sleep 5

  cd gateway

  screen -dmS gateway ./mvnw

  cd ../requirement-management

  screen -dmS requirement-management ./mvnw

  cd ../case-management

  screen -dmS case-management ./mvnw
  ```
