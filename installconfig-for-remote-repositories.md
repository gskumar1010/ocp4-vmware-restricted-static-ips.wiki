```
additionalTrustBundle: '-----BEGIN CERTIFICATE-----

  MIIFozCCA4ugAwIBAgIUJs9ULYjpZrsETwUH463wQ8JPZ3swDQYJKoZIhvcNAQEL
.
.
.
  9nYOdHImAA==

  -----END CERTIFICATE-----'
apiVersion: v1
baseDomain: jimbarlow.com
compute:
- {hyperthreading: Enabled, name: worker, replicas: 0}
controlPlane: {hyperthreading: Enabled, name: master, replicas: 3}
fips: false
imageContentSources:
- mirrors: ['discon.jimbarlow.com:5000/ocp4/openshift4']
  source: quay.io/openshift-release-dev/ocp-release
- mirrors: ['discon.jimbarlow.com:5000/ocp4/openshift4']
  source: quay.io/openshift-release-dev/ocp-v4.0-art-dev
metadata: {name: ocp4}
networking: {networkType: OpenShiftSDN}
platform:
  vsphere: {datacenter: Datacenter, defaultDatastore: 860-2G, folder: /Datacenter/vm/ocp4,
    password: '', username: administrator@vsphere.local, vcenter: 192.168.29.41}
pullSecret: '{"auths": {"discon.jimbarlow.com:5000": {"auth": "YW5z...mxl",
  "email": "jdb@xxxxx.com"}}}'
sshKey: ssh-rsa AAA...Qc=
  jdb@discon
```