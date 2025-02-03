The **Genetica Cortex** platform is a container-based technology that leverages MongoDB as its primary database. Deploying the platform requires setting up a MongoDB account with the appropriate configurations and pulling a Docker instance from Genetica's private Docker Hub repository. Below are the essential steps to ensure a smooth and secure deployment process.

# Cortex MongoDB Setup

The Cortex platform requires access to a MongoDB server for its operations. This documentation assumes that you already have a fully functional MongoDB instance with admin access privileges. MongoDB supports various deployment configurations, ranging from a single-node setup to a multi-node sharded cluster. For a production environment, we strongly recommend deploying at least a two-node replica set to ensure fault tolerance and high availability.

To secure database access, choose a strong password for Cortex’s private connections (<password>) and use mongosh to enter the MongoDB shell. Then, create the following database users with appropriate permissions:

* cortex - (Primary application user)
* cortexrw - (Read/Write access)
* cortexr - (Read-only access)

These users will facilitate secure access control and role-based authentication, ensuring Cortex operates within a well-defined security framework.

```
> use admin
> db.createUser({ user: "cortex", pwd: <password>, roles: [ { role: "root", db: "admin" } ]})
> db.createUser({ user: "cortexrw", pwd: <password>, roles: [ { role: "readWriteAnyDatabase", db: "admin" } ]})'
> db.createUser({ user: "cortexr", pwd: <password>, roles: [ { role: "readAnyDatabase", db: "admin" } ]})'
> exit mongosh
```
edit /etc/mongod.conf and enabled authorization and restart the server

```     
   security:
      authorization: "enabled"'
```

For an optimal MongoDB deployment, we highly recommend using MongoDB Atlas, a fully managed, multi-cloud database service provided by MongoDB. Atlas simplifies database management while offering robust security, scalability, and high availability—making it an ideal choice for both development and production environments.

# Cortex Docker Setup 

The Genetica Cortex platform is a container-based technology designed for seamless deployment and scalability. It is hosted in a private repository on Docker Hub. Once access is granted, you can retrieve the desired version using the following command:

```
docker pull geneticaai/cortex:<version> 
```

Once the Cortex MongoDB and Docker setups are successfully completed, you can deploy and manage multiple instances of Cortex within a containerized cluster. The cluster configuration is defined in a YAML-formatted file, known as _cortex.yml_, which streamlines the orchestration and scaling of the Cortex platform.

Key Features of Multi-Instance Deployment:
* Scalability: Deploy multiple Cortex containers to distribute workload efficiently.
* High Availability: Ensure fault tolerance by running instances across different nodes.
* Configuration Management: cortex.yml provides a structured way to define environment variables, networking, and resource limits.
* Automation: Enables seamless integration with Docker Compose, Kubernetes, or other container orchestration platforms.

```
cluster: <cluster-name>
url: <cortex.node.url>
port: <cortex.node.port>
proxy: <proxy.address.url>
ssl: true
accessCode: <cortex-mongodb-account-password>
countryCode: us
locale: en
timeZone: America/Chicago
caching: true
logging: true
limits:
  post: 2000000000
  timeout: 1800000  
db:
  host:
   -  <cortex-mongodb-url>
  connectionOptions:
    minPoolSize: 10
  ssl:
    enabled: false
  sslKey: |
    -----BEGIN PRIVATE KEY-----
    -----END PRIVATE KEY-----   
  sslCert: |
    -----BEGIN CERTIFICATE-----
    -----END CERTIFICATE-----    
  sslCA: |
    -----BEGIN CERTIFICATE-----
    -----END CERTIFICATE-----  
  sslValidate: false
tags:
  - <tag>
  - <tag>
beckon: 5 
guarding: true
CA: |
  -----BEGIN CERTIFICATE-----
  -----END CERTIFICATE-----
certificate: |
  -----BEGIN CERTIFICATE-----
  -----END CERTIFICATE-----
privateKey: |
  -----BEGIN PRIVATE KEY-----
  -----END PRIVATE KEY-----   
OAuth2Clients:
  google:
    client_id: 
    project_id: 
    auth_uri: https://accounts.google.com/o/oauth2/auth
    token_uri: https://oauth2.googleapis.com/token
    auth_provider_x509_cert_url: https://www.googleapis.com/oauth2/v1/certs
    client_secret: 
    redirect_uris:
      - https://<cortex.node.url>:<cortex.node.port>/oauth2callback
    javascript_origins:
      - https://<cortex.node.url>:<cortex.node.port>

```

The following is the description of cortex.yml properties

* **cluster**: this is a user defined unique name that all running cortex containers share with each other
* **url**: the network address associated with the running cortex in the container   
* **port**: the network port associated with the running cortex in the container   
* **proxy**: the network proxy address in the organization where outgoing addresses are forwarded to
* **ssl**:  boolean switch to run the cortex service in SSL mode
* **accessCode**: the primary password  for the cluster which is used for accessing Cortex MongoDB database
* **countryCode**: preferred country code assigned to the cluster
* **locale**:  preferred locale assigned to the cluster databases
* **timeZone**: preferred time zone assigned to the cluster
* **caching**: boolean switch to run the cortex container in caching mode. When on, all the cortex related metadata are cached thus reducing the load on the Cortex database. 
* **logging**: boolean switch to run the cortex container in the logging mode for increased debugging
* **limits.post**: max size of posted data in bytes
* **limits.timeout**: number of msecs before issuing a timeout and force a 202 status response.
* **db**: Cortex MongoDB configurations including host and connection options
* **tags**: user defined string values assigned to this Cortex container. Certain objects of classes ML trainers, predictors, encoders, and guardian with corresponding services of ML trainers:train(), predictors:getPredictions(), encoders:getPredictions(), and guardians:activate() may include tags in form of <tag-value>@node in the metadata.categories. All such incoming calls (e.g., train(), getPredictions(), etc.) with defined tags will be routed to the container nodes having similar tags defined in their config file
* **beckon**: cluster heartbeat in number of seconds used for nodes to announce their presence to the cluster and refresh their local membership
* **guarding**: boolean switch to run the Cortex container in supervisory mode for guardian operation. There should be ONLY one guardian supervisor per cluster. This means in a multiple node cluster, only one of the cortex.yml file should have this field set to true
* **CA, certificate, privateKey**:  properties for running the Cortex container in SSL mode
* **OAuth2Clients**:  properties for enabling OAuth authentication for the running the Cortex container

# Cortex Run Command

In its simplest form, with the right Cortex container successfully pulled from the Docker's hub and configuration file in hand and , you may start a Cortex container with the following command

```
docker run --network host -p <cortex.node.port>:<cortex.node.port> geneticaai/cortex:<version> "$(<./cortex.yml)" 

``` 

You may also use CORTEX_CONFIG  environmental variable for passing cortex configuration to the running instance

```
export CORTEX_CONFIG="$(<./cortex.yml)"
docker run --network host -p <cortex.node.port>:<cortex.node.port> -e CORTEX_CONFIG="$CORTEX_CONFIG" geneticaai/cortex:<version> 

```

# Cortex Initialization

On the first run, the **server** will connect to the database engine and check for the existence of the ```<cluster>@cortex``` database. If the database is not found, the system will initiate the **initialization phase**, during which it will **automatically import and build** Cortex’s internal schema, along with all its microservices and APIs.

# Initialization Phase Considerations:

* The **cluster should be started with only one instance** to **prevent conflicts** during the database setup process.
* This phase typically lasts a few minutes, depending on system resources and database size.
* User logins will be disabled during initialization to ensure data integrity.

### First Admin Login:
Once the initialization phase is complete, you may log in to the server for the first time as an **administrator** using the following credentials to create user accounts.

```
username: cortex
password: <cluster-password-in-the-config-file>
```

 

 
    


