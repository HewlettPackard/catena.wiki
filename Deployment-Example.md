![](https://github.com/HewlettPackard/Catena/blob/master/doc/Deployment%20of%20an%20Ethereum%20Blockchain.png)


## Deployment of a new Ethereum blockchain

1. The user enters all necessary information in one of the user interfaces and it gets transferred to the server using REST
2. The server creates the necessary configuration, metadata and an SSH key and saves all this information in the database (SSH key gets encrypted before saving for additional security)
3. The server uses the cloud provider api to create a new virtual machine using the previously created SSH key
4. The server uses the saved SSH key to start an ansible script
   1. The ansible script then deploys the dashboard. In the future we will add other tools
   2. The ansible script then deploys a non-mining geth client

## Deployment of a new mining node in an existing Ethereum blockchain

1. The user enters all necessary information in one of the user interfaces and it gets transferred to the server using REST
2. The server creates the necessary configuration, metadata and an SSH key and saves all this information in the database (SSH key gets encrypted before saving for additional security)
3. The server uses the cloud provider api to create a new virtual machine using the previously created SSH key
4. The server uses the saved SSH key to start an ansible script. Since the newly created VM might not be accessible from the server, it can use another server as jumpbox to connect to the VM. The ansible script deploys the geth Ethereum client.
5. The geth client connects to all the other geth clients to form the blockchain
6. The geth client regularly send usage and status information to the dashboard

## Components

* The server orchestrates the deployment of multiple blockchains
* The controller provides:
    * The dashboard to display status information about the blockchain
    * The docker registry which provides the Docker images for all the software deployed on the nodes (incl. the controller itself)
    * The etcd database to act as service discovery for the blockchain nodes
* The mining nodes verify and store transaction in the blockchain using the geth Ethereum client