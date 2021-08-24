Welcome to the ocp4-vmware-restricted-static-ips wiki!


1. Set up the helper node
* Install Ansible

  `Yum install yum-utils. `

  `subscription-manager repos --enable=ansible-2.9-for-rhel-8-x86_64-rpms. `

   `yum install -y ansible`
* Set up HAProxy
[https://github.com/tosin2013/openshift-4-deployment-notes/tree/master/haproxy-configuration](https://github.com/tosin2013/openshift-4-deployment-notes/tree/master/haproxy-configuration)

* Set up dnsmasq

  sudo vi /etc/hosts

  ` 192.168.29.50 helpernode.domain.com helpernode` 

    `192.168.29.50 apps.ocp48.domain.com ` 

    `192.168.29.62 api.ocp48.domain.com `

    `192.168.29.180 bootstrap.ocp48.domain.com `
 
    `192.168.29.181 master0.ocp48.domain.com `

    `192.168.29.182 master1.ocp48.domain.com `

    `192.168.29.183 master2.ocp48.domain.com `


    `192.168.29.191 worker0.ocp48.domain.com `

    `192.168.29.192 worker1.ocp48.domain.com `

    `192.168.29.193 worker2.ocp48.domain.com   ` 
   
   sudo vim /etc/dnsmasq.conf
    -- can we have a sample conf file in here ??

  Systemctl restart dnsmasq

  ping api.ocp48.domain.com and make sure it resolves


*  Follow instructions in below link to make sure that OCP cluster is disconnected but helper has access to internet [https://github.com/jimbarlow/ocp4-vsphere-upi-automation/blob/cidr-options/restricted.md](			https://github.com/jimbarlow/ocp4-vsphere-upi-automation/blob/cidr-options/restricted.md)

*   On the helper node if public/private keys are not already generated, then use ssh-keygen and generate them 

2. git clone [https://github.com/jimbarlow/ocp4-vsphere-upi-automation.git](https://github.com/jimbarlow/ocp4-vsphere-upi-automation.git)

   Make sure to check out the correct branch

   Update group_vars/all.yaml file with the desired values. Please validate that the domain name matches with values given in /etc/hosts file, dnsmasq.conf

  `ansible-playbook -i staging restricted_static_ips_ova.yml -vvv`

3. After the cluster is Installed, then Mirror the catalog  [https://docs.openshift.com/container-platform/4.8/operators/admin/olm-restricted-networks.html#olm-mirror-catalog_olm-restricted-networks](https://docs.openshift.com/container-platform/4.8/operators/admin/olm-restricted-networks.html#olm-mirror-catalog_olm-restricted-networks)

*   podman login -u username -p password --authfile ./local_pullsecret.json helpernode.domain.com:5000

			