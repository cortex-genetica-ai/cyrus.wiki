Cortex Setup and Installation

Genetica Cortex platform is a container based technology utilizing a MongoDB as its database. The following are the necessary steps for its deployment which entails configuring a mongodb account for its operation and pulling a docker instance from Docker's Hub  private repository.


Cortex MongoDB Setup

Cortex requires access to a MongoDB server. This documentation assumes you already have a fully functional MongoDB server with admin access privileges. MongoDB comes in various configuration from a single node to a multi node sharding system. For production environment, we recommend at least a two node system for fault tolerance. 

Select a suitable password for Cortex private access (<password>) and use mongosh to enter mongodb sh and add the following db users: "cortex", "cortexrw", "cortexr" 
> use admin
> db.createUser({ user: "cortex", pwd: <password>, roles: [ { role: "root", db: "admin" } ]})
> db.createUser({ user: "cortexrw", pwd: <password>, roles: [ { role: "readWriteAnyDatabase", db: "admin" } ]})'
> db.createUser({ user: "cortexr", pwd: <password>, roles: [ { role: "readAnyDatabase", db: "admin" } ]})'
> exit mongosh

edit /etc/mongod.conf and enabled authorization and restart the server
     security:
        authorization: "enabled"'


For optimum MongoDB setup we recommend MongoDB Atlas which is a fully managed, multi-cloud database service offered by MongoDB, with added features and benefits that make it easier to use, manage, and scale.

Cortex Docker Setup 

Genetica Cortex platform is a container based technology available at Docker's Hub private repository. Once access is granted, you may pull the desired version:

docker pull geneticaai/cortex:cyrus1.0.0 
