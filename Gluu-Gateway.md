This page shows how you can run Gluu Gateway Server using `docker-compose`

For the server to run smoothly, there are some preparations that need to be done. That includes preparing the TLS certificates. 

To create a self-signed certificate, `openssl req -newkey rsa:2048 -new -nodes -x509 -days 3650 -keyout key.pem -out certificate.pem`. Place the files in the same directory with `docker-compose.yaml`. The directory should look like the one shown below 
```
 ├── README.md
 ├── certificate.pem
 ├── docker-compose.yaml
 └── key.pem

```

Provided below is the `docker-compose.yaml` the file used to orchestrate Gluu Gateway Server.

```
version: "3"

networks:
 kong-net:
  driver: bridge

services:

  #######################################
  # Postgres: The database used by Kong
  #######################################
  kong-database:
    image: postgres:10.6
    restart: always
    networks:
      - kong-net
    environment:
      POSTGRES_USER: kong
      POSTGRES_DB: kong
      POSTGRES_PASSWORD: kong 
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "kong"]
      interval: 5s
      timeout: 5s
      retries: 5

  #######################################
  # Kong database migration
  #######################################
  kong-migration:
    image: gluufederation/gluu-gateway:4.1.0_dev
    command: "kong migrations bootstrap"
    networks:
      - kong-net
    restart: on-failure
    environment:
      KONG_PG_HOST: kong-database
      KONG_PG_USER: kong 
      KONG_PG_PASSWORD: kong
    links:
      - kong-database
    depends_on:
      - kong-database

  #######################################
  # Kong: The API Gateway
  #######################################
  gg-kong:
    image: gluufederation/gluu-gateway:4.1.0_dev
    networks:
      - kong-net
    restart: on-failure
    environment:
      KONG_PG_HOST: kong-database
      KONG_DATABASE: postgres
      KONG_PG_USER: kong 
      KONG_PG_PASSWORD: kong
      KONG_PROXY_ACCESS_LOG: /dev/stdout
      KONG_ADMIN_ACCESS_LOG: /dev/stdout
      KONG_PROXY_ERROR_LOG: /dev/stderr
      KONG_ADMIN_ERROR_LOG: /dev/stderr
      KONG_PROXY_LISTEN: 0.0.0.0:8000
      KONG_ADMIN_LISTEN: 0.0.0.0:8001,0.0.0.0:8444 ssl
    depends_on:
      - kong-database
      - kong-migration
    links:
      - kong-database
    healthcheck:
      test: ["CMD", "curl", "-f", "http://gg-kong:8001"]
      interval: 5s
      timeout: 2s
      retries: 15
    ports:
      - "8001:8001"
      - "8000:8000"
      - "8443:8443"
      - "8444:8444"

  #######################################
  # Konga/ UI database prepare
  #######################################
  ui-prepare:
    image: gluufederation/gluu-gateway-ui:4.1.0_dev 
    command: "-c prepare -a postgres -u postgresql://kong:kong@kong-database:5432/kong"
    volumes:
      - ./certificate.pem:/etc/certs/certificate.pem
      - ./key.pem:/etc/certs/key.pem
    environment: 
      DB_ADAPTER: postgres
      DB_HOST: kong-database
      DB_USER: kong
      DB_PASSWORD: kong  
      DB_SSL: "false"
      DB_ADAPTER: postgres
      DB_PORT: 5432
      POSTGRES_VERSION: 9.6
      SSL_KEY_PATH: /etc/certs/key.pem
      SSL_CERT_PATH: /etc/certs/certificate.pem
      CLIENT_SECRET: km1GUr4RkcQD7DewhJPNXrCuZwcKmqjb
      DB_DATABASE: kong
      NODE_ENV: production
      PORT: 1337
      OXD_SERVER_URL: oxd-example.gluu.org 
      OP_SERVER_URL: gluu-example.gluu.org # --->> This gluu's server URL
      OXD_ID: 43rt5
      CLIENT_ID: kjb9kabgsa64r46gu
      CLIENT_SECRET: 7byug56dhkafds
      OXD_SERVER_VERSION: 4.0 
      GG_HOST: demoexample.gluu.org
      GG_UI_REDIRECT_URL_HOST: demoexample.gluu.org 
      EXPLICIT_HOST: 127.0.0.1
      GG_VERSION: 4.1
    networks:
      - kong-net
    restart: on-failure
    links:
      - kong-database
    depends_on:
      - kong-database

  # #######################################
  # # gg-ui: GG GUI
  # #######################################
  gg-ui:
    image: gluufederation/gluu-gateway-ui:4.1.0_dev 
    restart: always
    volumes:
      - ./certificate.pem:/etc/certs/certificate.pem
      - ./key.pem:/etc/certs/key.pem
    networks:
        - kong-net
    environment: 
      DB_ADAPTER: postgres
      DB_HOST: kong-database
      DB_USER: kong
      DB_PASSWORD: kong  
      DB_SSL: "false"
      DB_ADAPTER: postgres
      DB_PORT: 5432
      POSTGRES_VERSION: 9.6
      SSL_KEY_PATH: /etc/certs/key.pem
      SSL_CERT_PATH: /etc/certs/certificate.pem
      CLIENT_SECRET: km1GUr4RkcQD7DewhJPNXrCuZwcKmqjb
      DB_DATABASE: kong
      NODE_ENV: production
      PORT: 1337
      OXD_SERVER_URL: oxd-example.gluu.org 
      OP_SERVER_URL: gluu-example.gluu.org # --->> This gluu's server URL
      OXD_ID: 43rt5
      CLIENT_ID: kjb9kabgsa64r46gu
      CLIENT_SECRET: 7byug56dhkafds
      OXD_SERVER_VERSION: 4.0 
      GG_HOST: demoexample.gluu.org
      GG_UI_REDIRECT_URL_HOST: demoexample.gluu.org 
      EXPLICIT_HOST: 127.0.0.1
      GG_VERSION: 4.1
    depends_on:
      - kong-database
      - ui-prepare
    ports:
      - "1337:1337"

```
Follow these docs [here](https://gluu.org/docs/gg/4.1/tutorials/oidc-uma-tutorial/) to connect Gluu Gateway with OXD server and Gluu server.

One thing to take note of is that in the `environment` block of docker-compose there are sensitive data that can be exposed if a user decides to store this in a public repository. i.e `CLIENT_ID`, `CLIENT_SECRET` etc.  

One way to mitigate this is to create a `.env` file with these details as shown in the example below.

`.env`

```
DB_ADAPTER=postgres
DB_HOST=kong-database
DB_USER=kong
DB_PASSWORD=kong
DB_SSL=false
DB_ADAPTER=postgres
DB_PORT=5432
POSTGRES_VERSION=10.6
SSL_KEY_PATH=/etc/certs/key.pem
SSL_CERT_PATH=/etc/certs/certificate.pem
CLIENT_SECRET=km1GUr4RkcQD7DewhJPNXrCuZwcKmqjb
DB_DATABASE=kong
NODE_ENV=production
PORT=1337
OXD_SERVER_URL=https://docker.for.mac.localhost:8443
OP_SERVER_URL=https://demoexample.gluu.org
OXD_ID=c936dca1-95c6-4c74-8a45-54b8145fef15
CLIENT_ID=e025fbcd-05f5-4e61-98cd-241b7aa53e98
CLIENT_SECRET=25235607-7169-428e-a401-831e8c972435
OXD_SERVER_VERSION=4.1
GG_HOST=https://demoexample.gluu.org
GG_UI_REDIRECT_URL_HOST=https://localhost:1337
EXPLICIT_HOST=0.0.0.0
GG_VERSION=4.1

```

Once this has been created, you can go ahead and change the `environment` definition block in `docker-compose.yaml` for the 2 services - `ui-prepare` and `gg-ui`. It can be changed to the following.

From 
```
    environment: 
      DB_ADAPTER: postgres
      DB_HOST: kong-database
```

To 

```
    env_file: 
      - ./.env 
``` 

With all that in place, run `docker-compose up` to start Gluu Gateway Server