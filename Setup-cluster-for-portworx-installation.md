Welcome to the terraform-ibm-portworx-enterprise wiki!
```
list nodes with master label
oc get nodes -l node-role.kubernetes.io/master=

list nodes with storage-workerpool label
oc get nodes -l ibm-cloud.kubernetes.io/worker-pool-name=storage-workerpool

remove the master label from nodes with the storage-workerpool lable 
oc label nodes -l ibm-cloud.kubernetes.io/worker-pool-name=storage-workerpool node-role.kubernetes.io/master-

add storage label to nodes with the storage-workerpool label
oc label nodes -l ibm-cloud.kubernetes.io/worker-pool-name=storage-workerpool node-role.kubernetes.io/storage=

add portworx.io/node-type=storage label to nodes with the storage-workerpool label
oc label nodes -l ibm-cloud.kubernetes.io/worker-pool-name=storage-workerpool portworx.io/node-type=storage

get nodes with portworx.io/node-type=storage label
oc get nodes -l portworx.io/node-type=storage

add portworx.io/node-type=storageless label to nodes with the master label
oc label nodes -l node-role.kubernetes.io/master= portworx.io/node-type=storageless

list nodes with portworx.io/node-type column
oc get nodes -L portworx.io/node-type

check pods in kube-system and port-entprz-service namespaces 
oc get pods -n kube-system
oc get pods -n port-entprz-service

get the portworx pods
kubectl exec port-entprz-clust-82323wed-hbbnx  -n port-entprz-service -it /opt/pwx/bin/pxctl status
kubectl exec port-entprz-clust-82323wed-nrmtq  -n port-entprz-service -it /opt/pwx/bin/pxctl status

list nodes by region,zone and instance-type
oc get nodes --label-columns failure-domain.beta.kubernetes.io/region,failure-domain.beta.kubernetes.io/zone,beta.kubernetes.io/instance-type
```
