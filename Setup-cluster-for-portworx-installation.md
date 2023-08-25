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

`check health of portworx pods`

```
kubectl exec portwx-entrprz-clust-82523fri-h52b7  -n kube-system -it /opt/pwx/bin/pxctl status
kubectl exec [POD] [COMMAND] is DEPRECATED and will be removed in a future version. Use kubectl exec [POD] -- [COMMAND] instead.
Status: PX is operational
Telemetry: Disabled or Unhealthy
Metering: Healthy
License: PX-Enterprise IBM Cloud (expires in 222 days)
Node ID: d068dc96-f106-49b3-9f63-154ad728e990
	IP: 10.240.0.96 
 	Local Storage Pool: 0 pool
	POOL	IO_PRIORITY	RAID_LEVEL	USABLE	USED	STATUS	ZONE	REGION
	No storage pool
	Local Storage Devices: 0 device
	Device	Path	Media Type	Size		Last-Scan
	No storage device
	total		-	0 B
	Cache Devices:
	 * No cache devices
Cluster Summary
	Cluster ID: portwx-entrprz-clust-82523fri
	Cluster UUID: d2a19329-67f4-4c82-a52d-8e0a198ca5a2
	Scheduler: kubernetes
	Total Nodes: 6 node(s) with storage (6 online), 3 node(s) without storage (3 online)
	IP		ID					SchedulerNodeName	Auth		StorageNode	Used	Capacity	Status	StorageStatus		Version		Kernel				OS
	10.240.0.104	ad21b112-e00e-4f5c-9b16-0f36443d1f8b	10.240.0.104		Disabled	Yes		10 GiB	3.0 TiB		Online	Up			3.0.0.0-038005f	4.18.0-477.21.1.el8_8.x86_64	Red Hat Enterprise Linux 8.8 (Ootpa)
	10.240.0.106	abdb5fc0-6618-4c01-b036-cabd28cbe221	10.240.0.106		Disabled	Yes		10 GiB	3.0 TiB		Online	Up			3.0.0.0-038005f	4.18.0-477.21.1.el8_8.x86_64	Red Hat Enterprise Linux 8.8 (Ootpa)
	10.240.0.105	8f9acf97-77ad-4f2f-99b8-6db8d27ebc8d	10.240.0.105		Disabled	Yes		10 GiB	3.0 TiB		Online	Up			3.0.0.0-038005f	4.18.0-477.21.1.el8_8.x86_64	Red Hat Enterprise Linux 8.8 (Ootpa)
	10.240.0.103	6a3387b7-7358-4c97-b6ff-17fe2c6443aa	10.240.0.103		Disabled	Yes		10 GiB	3.0 TiB		Online	Up			3.0.0.0-038005f	4.18.0-477.21.1.el8_8.x86_64	Red Hat Enterprise Linux 8.8 (Ootpa)
	10.240.0.102	1399004a-0373-471c-aeb6-2a5c735155d0	10.240.0.102		Disabled	Yes		10 GiB	3.0 TiB		Online	Up			3.0.0.0-038005f	4.18.0-477.21.1.el8_8.x86_64	Red Hat Enterprise Linux 8.8 (Ootpa)
	10.240.0.107	08cf4a12-b2c8-435e-af96-e37f50bbc60a	10.240.0.107		Disabled	Yes		10 GiB	3.0 TiB		Online	Up			3.0.0.0-038005f	4.18.0-477.21.1.el8_8.x86_64	Red Hat Enterprise Linux 8.8 (Ootpa)
	10.240.0.96	d068dc96-f106-49b3-9f63-154ad728e990	10.240.0.96		Disabled	No		0 B	0 B		Online	No Storage (This node)	3.0.0.0-038005f	4.18.0-477.21.1.el8_8.x86_64	Red Hat Enterprise Linux 8.8 (Ootpa)
	10.240.0.97	6375b5bf-0a04-4195-8964-e54d3860c0eb	10.240.0.97		Disabled	No		0 B	0 B		Online	No Storage		3.0.0.0-038005f	4.18.0-477.21.1.el8_8.x86_64	Red Hat Enterprise Linux 8.8 (Ootpa)
	10.240.0.98	2cdc6202-e8fc-46bf-89ce-e32bdcd8e5c4	10.240.0.98		Disabled	No		0 B	0 B		Online	No Storage		3.0.0.0-038005f	4.18.0-477.21.1.el8_8.x86_64	Red Hat Enterprise Linux 8.8 (Ootpa)
Global Storage Pool
	Total Used    	:  61 GiB
	Total Capacity	:  18 TiB
```