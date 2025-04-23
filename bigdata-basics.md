Hadoop
HDFS->when the data is stored it distributes among systems as small blocks(chunks).facebook.com/google are examples of HDFS.HDFS is constructed on top of the normal File system in OS. FS is not distributed.
HDFS works as Master-Slave concept.Node is a single computer and cluster is a collection of nodes.
edge node is the common node used to write and read the datas which connects to master.HDFS has replica(copies) of blocks in slave to prevent data loss.
RACK algo is used to decide which blocks to be repeated and put in which slave node.
request sent from edgenode->API client->Master->gives rsponse back to API client.
pipeline is used to seperate and allocate the blocks in particular slave nodes.
Data->block and metadata(has block allocation details and replication details)
node->Master and slave
blocks in slave(client machines)
metadata in master(server)
Failure->slaves has temporary and permanent failure. if permanent failure then master tries to use metadata and replicate the blocks in failure node.temporary failure means it makes it as permanent failure and does replication
Master failure->High availability helps the slaves to run even the master fails.Hadoop 1 version does not have so need to troubleshoot and wait until the master is up
**Hadoop2** has overcome the master failure by High Availabilty(creating a passive node as like master active node).onlly 1 active node must be available.
Zookeeper is the technology that monitors the master failure and assigns the next passive node to be the active node.It follows leader->followers method to assign the active master
journal node-->machine to handle the metadata that is common for both active and passive master
Hadoop0,1->Name Node(master),Data Node(slave@java process1),task traker(used in hive),job traker(used in hive),secondary name node(slave)
Hadoop 2->Active name node(master),passive name node(master),Data node(slave),zoo keeper(to assign active and passive),journal node(to maintain metadata),Resource manager,node manager.
Types of node hadoop1-Master Node(NN+TT),slave node(DN+JT),SNN(checkpointing node)
Types of node hadoop2-Active name node(ANN+RM),passive name node(PNN+NM),secondary name node(if there is no passive),ZK,JN
Types of clusters-singlenode(all node in same cluster),distributednode

