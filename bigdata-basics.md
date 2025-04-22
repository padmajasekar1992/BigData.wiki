Hadoop
HDFS->when the data is stored it distributes among systems as small blocks(chunks).facebook.com/google are examples of HDFS.HDFS is constructed on top of the normal File system in OS. FS is not distributed.
HDFS works as Master-Slave concept.Node is a single computer and cluster is a collection of nodes.
edge node is the common node used to write and read the datas which connects to master.HDFS has replica(copies) of blocks in slave to prevent data loss.


