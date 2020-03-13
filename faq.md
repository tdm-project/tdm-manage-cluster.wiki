# FAQ

## How do I add a worker node to an existing cluster

### 1. Edit your cluster configuration

Edit `tf/cluster.tf` in your cluster's configuration directory. Increment the number of workers to the desired value.

### 2. Deploy:

    manage-cluster deploy CLUSTER-DIR

### 3. Deploy kubernetes

    manage-cluster deploy-k8s CLUSTER-DIR

### 4. Configure the new nodes

This step could be a bit complicated.  `manage-cluster config-cluster` runs the configuration ansible playbook that resides in the CLUSTER-DIR.  The default version, as generated be `manage-cluster template`, configures the nodes as well as the k8s cluster -- it doesn't decouple the two operations.

If you've been careful to include any k8s configuration changes in your playbook, it should be ok to simply run:

    manage-cluster config-cluster CLUSTER-DIR

If you have modified the cluster configuration without updating the playbook, then be careful:  *you risk overwriting your current configuration*.

You could work around this by running the playbook, manually, only on the worker nodes.
