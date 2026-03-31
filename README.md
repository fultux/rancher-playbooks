# Repository for customer Adenza

Before launching the playbooks please look at the documentation [here](/docs/README.md)

### Install Rancher Cluster

`ansible-playbook playbooks/install_rancher.yml`

### Install Workload Cluster

`ansible-playbook playbooks/install_cluster.yml -e cluster=<cluster_name>`

### Delete Workload Cluster
`ansible-playbook playbooks/delete_cluster.yml -e cluster=<cluster_name>`

### Delete a node
`ansible-playbook playbooks/delete_node.yml -e node_name=<node_name>`

### Remove all the Kubernetes components on the Rancher nodes (uninstalls rancher on the local cluster).
`ansible-playbook playbooks/cleanup_rancher.yml`

### Update the RKE2 version for the Rancher cluster
`ansible-playbook playbooks/update_rke2_rancher.yml -e kubernetes_version=<new_rke2_version>`

### Update the RKE2 version for a downstream cluster
`ansible-playbook playbooks/update_rke2_cluster.yaml -e cluster_name=<cluster_name> -e kubernetes_version=<new_rke2_version>`

### Update Rancher
`ansible-playbook playbooks/update_rancher.yml`
