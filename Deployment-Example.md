![](https://github.com/HewlettPackard/Catena/blob/master/doc/Deployment%20of%20an%20Ethereum%20Blockchain.png)


## Deployment of a new Ethereum blockchain

1. The user enters all necessary information in one of the user interfaces and it gets transferred to the server using REST
2. The server creates the necessary configuration, metadata and an SSH key and saves all this information in the database (SSH key gets encrypted before saving for additional security)
3. The server uses the cloud provider api to create a new virtual machine using the previously created SSH key
4. The server uses the saved SSH key to start an ansible script. Since the newly created VM might not be accessible from the server, it can use another server as jumpbox to connect to the VM. The ansible script deploys a Docker container which contains the Docker registry
5. The ansible script then deploys a Docker container which contains the dashboard. In the future we will add other tools
6. The ansible script then deploys a Docker container which contains the etcd database

## Deployment of a new mining node in an existing Ethereum blockchain

1. The user enters all necessary information in one of the user interfaces and it gets transferred to the server using REST
2. The server creates the necessary configuration, metadata and an SSH key and saves all this information in the database (SSH key gets encrypted before saving for additional security)
3. The server uses the cloud provider api to create a new virtual machine using the previously created SSH key
4. The server uses the saved SSH key to start an ansible script. Since the newly created VM might not be accessible from the server, it can use another server as jumpbox to connect to the VM. 
5. The ansible script deploys a Docker container which contains the geth Ethereum client
6. A script in the geth container connects to etcd to register the new geth client and get connection information about other blockchain nodes in the blockchain. Using this information it connects to other nodes (if they exist) and starts synchronizing the blockchain
7. The geth client regularly send usage and status information to the dashboard

## Components

* The server orchestrates the deployment of multiple blockchains
* The controller provides:
    * The dashboard to display status information about the blockchain
    * The docker registry which provides the Docker images for all the software deployed on the nodes (incl. the controller itself)
    * The etcd database to act as service discovery for the blockchain nodes
* The mining nodes verify and store transaction in the blockchain using the geth Ethereum client