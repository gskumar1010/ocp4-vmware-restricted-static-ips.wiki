Welcome to the ocp4-vmware-restricted-static-ips wiki!


1. Set up the helper node

* Ensure hostname is set 
  `sudo hostnamectl set-hostname podman.example.com `

* Install Ansible

  `subscription-manager repos --enable=ansible-2.9-for-rhel-8-x86_64-rpms. `

  `sudo dnf -y install yum-utils vim wget git python3 ansible dnsmasq haproxy. `

* Set the firewall 

$ sudo firewall-cmd --add-port={80/tcp,443/tcp,6443/tcp,22623/tcp,32700/tcp,1936/tcp,5000/tcp} --permanent
$ sudo firewall-cmd --reload

`
sudo semanage port  -a 22623 -t http_port_t -p tcp
sudo semanage port  -a 6443 -t http_port_t -p tcp
sudo semanage port  -a 32700 -t http_port_t -p tcp
sudo semanage port  -a 1936 -t http_port_t -p tcp
sudo semanage port  -l  | grep -w http_port_t
`

$ sudo firewall-cmd --reload

* Set up HAProxy
[https://github.com/tosin2013/openshift-4-deployment-notes/tree/master/haproxy-configuration](https://github.com/tosin2013/openshift-4-deployment-notes/tree/master/haproxy-configuration)

* Sample HAProxy Config File

[HAProxy config file ](https://raw.githubusercontent.com/jimbarlow/ocp4-config-files/master/haproxy.cfg)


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
  
  We will be using the organization's DNS, but should for some reason we want to delegate a lab range, this can help
  sudo vim /etc/dnsmasq.conf  *Note: the following DNS file imports the /etc/hosts file for its entries other than the wild cards.

[Sample dnsmasq file](https://raw.githubusercontent.com/jimbarlow/ocp4-config-files/master/dnsmasq.conf)



  Systemctl restart dnsmasq

  ping api.ocp48.domain.com and make sure it resolves


*  Follow instructions in below link to make sure that OCP cluster is disconnected but helper has access to internet [https://github.com/jimbarlow/ocp4-vsphere-upi-automation/blob/cidr-options/restricted.md](			https://github.com/jimbarlow/ocp4-vsphere-upi-automation/blob/cidr-options/restricted.md)


*   On the helper node if public/private keys are not already generated, then use ssh-keygen and generate them 

2. git clone [https://github.com/jimbarlow/ocp4-vsphere-upi-automation.git](https://github.com/jimbarlow/ocp4-vsphere-upi-automation.git)

   All updates are in the master branch at this point.

   Update group_vars/all.yaml file with the desired values. Please validate that the domain name matches with values given in /etc/hosts file, dnsmasq.conf

  `ansible-playbook -i staging restricted_static_ips_ova.yml -vvv`

