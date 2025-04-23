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