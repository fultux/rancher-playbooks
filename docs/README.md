## Inventory and variables configuration

### How it works
In the inventory folder, you will need to place at the root of the folder
an inventory definition for the rancher cluster, the downstream clusters and localhost.
These would define the various hosts for the platform.


Then in the group_vars folder you will find a folder called all that will contain
the variables for all the hosts.

You will also find a folder for the rancher hosts and the downstream clusters.
Bear in mind that the folder must have the same name as the host group defined in
your inventories or it will not work.

Here's an example below of the structure with a downstream cluster named cluster-production:

 ```
├── group_vars
│   ├── all
│   │   ├── main.yml
│   │   ├── registries.yml
│   │   └── yum_repo.yml
│   ├── cluster-production
│   │   └── main.yml
│   └── rancher
│       └── main.yml
├── localhost.yml
├── cluster-production.yml
└── rancher.yml
```

### Global variables
In the group_vars folder you will find the folder called all. In this folder there
are 3 files that will need to be edited accordingly to your desired configuration.
```
├── main.yml
├── registries.yml
└── yum_repo.yml
```


First there is the main.yml file:
```
---
# Ansible Configuration
ansible_user: "{{ vault_ansible_user }}"
ansible_ssh_private_key_file: "{{ vault_ansible_ssh_private_key_file }}"
ansible_become: yes

# General Config
selinux: true ## If set to true the yum_repo need to be configured to at least point to a yum repository where the selinux-rke2 and selinux-rancher rpm are present.
custom_ntp_servers:
  - ntp.p6lab.net # Must point to your ntp server

# Global Settings (do not change)
project_path: "{{ [playbook_dir, '..' ] | path_join | realpath }}"
```


Then there's the registry.yml. This file needs to be edited to point the various external
registries to your private one.
Here's a sample of the file:
```
rke2_registries:
  mirrors:
    docker.io:
      endpoint:
        - "https://harbor.lan.ping6.nl"
      rewrite:
        "(.*)": "docker.io/$1"
```


Then lastly ther's the yum_repo.yml. This needs to be configured if selinux set to true:
```
yum_update: false
custom_repos: false # Set to true if you want to configure the system with custom repositories like in the custom_repo_list below.
custom_repo_list:
  - id: baseos
    description: Rocky Linux 9.4 custom baseos repository
    baseurl: https://rpm.p6lab.net/repo/pub/rocky/9.4/BaseOS/x86_64/os/
  - id: appstream
    description: Rocky Linux 9.4 custom appstream repository
    baseurl: https://rpm.p6lab.net/repo/pub/rocky/9.4/AppStream/x86_64/os/
  - id: extras
    description: Rocky Linux 9.4 custom extras repository
    baseurl: https://rpm.p6lab.net/repo/pub/rocky/9.4/extras/x86_64/os/

# Must be setup if we're using the CIS profile
rancher_repo_list:
  - id: rke2-selinux
    description: SUSE RKE2 SELINUX reposistory
    baseurl: # Url for the custom rke2 Selinux repository
  - id: rancher-selinux
    description: SUSE Rancher SELINUX reposistory
    baseurl: Url for the custom Rancher Selinux repository
```

Documentation for the public repository for the rancher rpms: https://ranchermanager.docs.rancher.com/reference-guides/rancher-security/selinux-rpm/about-rancher-selinux#1-set-up-the-yum-repo

Documentation for the public repository for the rke2 rpms: https://docs.rke2.io/install/methods?_highlight=rpm#enterprise-linux-789




### Rancher
In the inventory folder.

Edit the name and ip address for your rancher nodes:
```
rancher:
  hosts:
    rancher-node-1:
      ansible_host: 192.168.99.50
    rancher-node-2:
      ansible_host: 192.168.99.51
    rancher-node-3:
      ansible_host: 192.168.99.52
```

Then, in the group_vars folder you'll find a main.yml file in the rancher folder
you will need to edit according to the desired configuration.
Below is a configuration sample
```
---
# Global Settings
rancher_hostname:  #hostname for Rancher
rancher_registration_hostname: #Registration hostname, generally should be the same as the rancher hostname

# RKE2 Settings
node_type: ["etcd", "controlplane"] #Node type let these values as they are.
kubernetes_version: v1.30.3+rke2r1 # Rke2 version
cis_profile: "" # CIS hardening profile. Possible values cis for enabled or "" for disabled.
rke2_token: "{{ vault_rke2_token }}"

# Rancher Settings
rancher_repo_url: https://charts.rancher.com/server-charts/prime/ #Chart repository for Rancher Prime
rancher_version: 2.9.5 #Rancher version
rancher_username: "{{ vault_rancher_username }}"
rancher_password: "{{ vault_rancher_password | b64decode }}"
rancher_initial_password: "{{ vault_rancher_initial_password | b64decode }}"

# TLS Certificate for rancher_hostname
tls_key_path: "{{ vault_tls_key_path }}" #Rancher certificate path in vault
tls_cert_path: "{{ vault_tls_cert_path }}" #Rancher certificate path in vault
```


### Downstream cluster
For the downstream cluster, first you need to create an inventory file that will keep
the following structure as the cluster-production.yml:

```
# Definition of the host group and children
cluster-production:
  children:
    controlplane:
    workers:

# Host definition of the controlplane nodes
controlplane:
  hosts:
    cluster-production-cp-1:
      ansible_host: 192.168.99.60
    cluster-production-cp-2:
      ansible_host: 192.168.99.61
    cluster-production-cp-3:
      ansible_host: 192.168.99.62
  vars:
    node_type: ["etcd", "controlplane"]

# Host definition of the worker nodes
workers:
  hosts:
    cluster-production-worker-1:
      ansible_host: 192.168.99.70
    cluster-production-worker-2:
      ansible_host: 192.168.99.71
    cluster-production-worker-3:
      ansible_host: 192.168.99.72
  vars:
    node_type: ["worker"]
```

Then if you want to override values that are setup globaly for this specific cluster
you will need to create a folder with the name of the host group in the group_vars folder
like this:
```
├── group_vars
│   ├── all
│   │   ├── main.yml
│   │   ├── registries.yml
│   │   └── yum_repo.yml
│   ├── cluster-production
│   │   └── main.yml
│   └── rancher
│       └── main.yml
```

Then you can setup or edit the following values:
```
#cis_profile: # Optional -Should be setup in the global group_vars
#selinux:  # Optional - Should be setup in the global group_vars
cni: #If not present the default will be canal
kubernetes_version: v1.30.3+rke2r1 #Kubernetes version
```
