Please replcae your nodenames as per your server names in below api in step 3 and 4 , here I am assuming 
node1= your current node which have the collection
node2= one of the new node
node3= one of the new node

All of this steps must be done from node 1
1. Take backup of collection for safety.
-
#mkdir /path/to/my/backup/dir
#kinit -kt <ambari infra keytab> <principle>
#curl -ikv --negotiate -u: "http://$(hostname -f):8886/solr/admin/collections?action=BACKUP&name=ranger_audits_backup&collection=ranger_audits&location=/path/to/my/backup/dir"

2.Then keep splitting shards for ranger_audit collection until we have 6 active shards.
Splitting shard may take some time so please check number of active shards at every step.
#curl -ikv --negotiate -u: "http://$(hostname -f):8886/solr/admin/collections?action=SPLITSHARD&collection=ranger_audits&shard=shard1&async=10001"
#curl -ikv --negotiate -u: "http://$(hostname -f):8886/solr/admin/collections?action=SPLITSHARD&collection=ranger_audits&shard=shard1_0&async=10002"
#curl -ikv --negotiate -u: "http://$(hostname -f):8886/solr/admin/collections?action=SPLITSHARD&collection=ranger_audits&shard=shard1_1&async=10003" 
#curl -ikv --negotiate -u: "http://$(hostname -f):8886/solr/admin/collections?action=SPLITSHARD&collection=ranger_audits&shard=shard1_0_0&async=10004"
#curl -ikv --negotiate -u: "http://$(hostname -f):8886/solr/admin/collections?action=SPLITSHARD&collection=ranger_audits&shard=shard1_0_1&async=10005"

3.Then please go to UI or use below api to add the replicas per node for 6 shards.
Please select node 2 for first three replica creation and node 3 for rest of replicas.
-
#curl -i --negotiate -u : "http://$(hostname -f):8886/solr/admin/collections?action=ADDREPLICA&collection=ranger_audits&shard=shard1_1_0&node=<node2 fqdn>:8886_solr"
#curl -i --negotiate -u : "http://$(hostname -f):8886/solr/admin/collections?action=ADDREPLICA&collection=ranger_audits&shard=shard1_1_1&node=<node2 fqdn>:8886_solr"
#curl -i --negotiate -u : "http://$(hostname -f):8886/solr/admin/collections?action=ADDREPLICA&collection=ranger_audits&shard=shard1_0_0_0&node=<node2 fqdn>:8886_solr"
#curl -i --negotiate -u : "http://$(hostname -f):8886/solr/admin/collections?action=ADDREPLICA&collection=ranger_audits&shard=shard1_0_0_1&node=<node3 fqdn>:8886_solr"
#curl -i --negotiate -u : "http://$(hostname -f):8886/solr/admin/collections?action=ADDREPLICA&collection=ranger_audits&shard=shard1_0_1_0&node=<node3 fqdn>:8886_solr"
#curl -i --negotiate -u : "http://$(hostname -f):8886/solr/admin/collections?action=ADDREPLICA&collection=ranger_audits&shard=shard1_0_1_1&node=<node3 fqdn>:8886_solr"
Add last two replica again two two nodes (one replica per node) to balance collection.
#curl -i --negotiate -u : "http://$(hostname -f):8886/solr/admin/collections?action=ADDREPLICA&collection=ranger_audits&shard=shard1_0_1_0&node=<node2 fqdn>:8886_solr"
#curl -i --negotiate -u : "http://$(hostname -f):8886/solr/admin/collections?action=ADDREPLICA&collection=ranger_audits&shard=shard1_0_1_1&node=<node3 fqdn>:8886_solr"

4.
After this step you will see 6 shards on node1 , 4 on node 2 and 4 on node 3.
You will see shard1_0_1_0 and shard1_0_1_1 have three replicas while other shards have 2 replicas.
Then please delete this extra replicas from from node1 via solr UI or via curl call
#curl --negotiate -u : 'http://$(hostname -f):8886/solr/admin/collections?action=DELETEREPLICA&collection=ranger_audits&shard=shard1_0_1_0&replica=<name of replica from node1>'
#curl --negotiate -u : 'http://$(hostname -f):8886/solr/admin/collections?action=DELETEREPLICA&collection=ranger_audits&shard=shard1_0_1_1&replica=<name of replica from node1>'
