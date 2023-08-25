uninstall portworx

https://docs.portworx.com/portworx-enterprise/operations/operate-kubernetes/uninstall/uninstall-operator


Uninstall Portworx and wipe all drives add this to spec
kubectl edit -n kube-system storagecluster <storagecluster-name>

```
apiVersion: core.libopenstorage.org/v1
kind: StorageCluster
metadata:
  name: portworx
  namespace: kube-system
spec:       
  deleteStrategy:
    type: UninstallAndWipe
```

https://ibm.box.com/s/q3258rteh9ob1hykjt4umgy1iyzwqxwd



kubectl delete deployment -n <namespace> portworx-operator ??
uninstall operator ?



[Removing Portworx from your cluster](https://cloud.ibm.com/docs/openshift?topic=openshift-storage_portworx_removing#:~:text=sh%20./px_cleanup.sh-,Removing%20Portworx%20from%20your%20cluster,-To%20stop%20billing)



```
kubectl edit -n port-entprz-service storagecluster port-entprz-clust-82323wed #added deleteStrategy in specs
kubectl delete -n port-entprz-service storagecluster port-entprz-clust-82323wed
kubectl delete deployment portworx-operator -n port-entprz-service 
oc delete volumeattachments --all
oc delete pvc -n port-entprz-service --all
oc delete pv -n port-entprz-service --all
oc delete project portworx
oc delete project port-entprz-service
oc delete secret/px-osb -n kube-system 
oc delete configmap/px-attachdriveset-lock  -n kube-system
oc delete sc px-replicated-rf3 
oc delete cm/stork-controller-config   -n kube-system
oc delete cm/stork-objlock-config  -n kube-system
oc delete cm/stork-version -n kube-system
oc delete clusterrolebinding portworx-operator 
oc delete clusterroles/portworx-operator
```